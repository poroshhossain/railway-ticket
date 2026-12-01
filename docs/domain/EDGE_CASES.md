# Edge Cases

**Status:** Draft v0.2 — domain edge cases. The product baseline D1–D8 is not yet approved, and the proposed domain decisions D9–D17 in `BUSINESS_RULES.md` §12 are undecided. Nothing here authorizes implementation.

**Purpose:** Apply the domain rules to boundary situations so that later design and tests have a single reference. `BUSINESS_RULES.md` is normative; this document shows how its rules are expected to behave at the edges.

**Change note (v0.2):** §4 now covers checkout abandonment instead of seat holds; §6 covers seat conflicts during payment instead of late-payment voiding.

## 1. Time and Identity Conventions

- Server time is authoritative. Timestamps are stored in UTC and displayed in `Asia/Dhaka`.
- A checkout is abandoned at `now >= createdAt + 30 minutes`; a booking is cancellable only while `now < departure`.
- A checkout reserves no seat. Availability is revalidated inside the payment transaction.
- The booking reference is issued only on confirmation. Internal identifiers are never exposed as references.
- All examples are synthetic. No real station, train, schedule, fare, or operator is represented.

## 2. Search and Journey Segments

| Case | Expected handling |
| --- | --- |
| Origin equals destination | Validation error; no search and no checkout. |
| Station is not in the demo catalogue | Validation error; no results. Stations are selected from the catalogue, not free-typed. |
| Reverse direction is searched | A→B and B→A are distinct searches; there is no implicit reverse match. |
| Travel date is in the past or malformed | Validation error; no query. |
| Travel date is today but departure has passed | The schedule is excluded from results; a direct link is not bookable. |
| Departure is exactly `now` | Not bookable; search excludes it and a checkout is rejected. |
| Schedule arrives after midnight | Matched by its local departure date; arrival is displayed with its own date. No separate “travel date” is inferred from arrival. *(Overnight handling is proposed; see §12.)* |
| No schedules match | Empty state with a clear message, not an error; the demo disclosure remains visible. |
| Schedule is archived | Excluded from search. A direct link shows a read-only unavailable state; no seats or checkout. |
| One class is sold out | The schedule may still appear; the sold-out class is visibly disabled. Other classes remain selectable. |
| Search result is stale | Search is a snapshot. The payment transaction revalidates availability and the fixed total, and may return a conflict. |
| Fare changes after search | The checkout fixes the fare snapshot at creation; that total holds for the booking. |
| Round trip, multi-city, intermediate stop, or partial segment is requested | Unsupported. Only the full origin–destination segment of one schedule is bookable. |
| Search is submitted repeatedly | Read-only and safe to repeat; no seat is reserved. |
| Guest attempts to start a checkout | Redirect to authentication or deny; nothing is reserved before authentication. |

## 3. Seat Allocation

| Case | Expected handling |
| --- | --- |
| Zero seats, more than six seats, duplicate seat in the request, or seats from different classes or schedules | Reject the whole request; no booking and no partial selection. |
| A requested seat is not in the class inventory | Reject the whole request. |
| Some requested seats are available and others are already booked, at checkout | Reject the whole request; no partial checkout. The seat map is refreshed and unavailable seats stay disabled. |
| Some requested seats become unavailable before payment | The payment transaction aborts; nothing is allocated or captured; the passenger sees the conflict and refreshed availability. |
| Seat is already booked | Conflict; no allocation. Refresh the seat map. |
| Seat is inactive | Not selectable; a checkout or payment for it is rejected. |
| Two payments target the same seat | At most one active allocation wins; the loser's attempt is `FAILED` with no capture. |
| Two payments target disjoint seats | Both may allocate if capacity and per-booking limits allow. |
| Same passenger double-submits checkout | Exact replay is idempotent and returns the original checkout. |
| Passenger changes seats before paying | Allowed. Nothing is allocated, so the checkout updates and the total is recomputed. |
| Passenger changes seats after confirming | Rejected. Cancel and rebook. |
| Admin deactivates a seat while a payment is allocating it | One operation wins. If deactivation wins, the payment fails without capture; the seat is never both inactive and allocated. |
| Admin changes a fare while a checkout exists | The existing checkout keeps its fixed total; only new checkouts use the new fare. |
| Seat map is stale | The server is authoritative; the payment transaction revalidates the allocation. |
| Admin saves duplicate seat labels in one class | Rejected by validation. |
| All seats in a class are inactive or booked | The class is sold out and cannot be selected. |
| Seat map or booking view exposes another passenger | Prohibited. Only availability states are shown, never identity. |

## 4. Checkout and Abandonment

| Case | Expected handling |
| --- | --- |
| Checkout is created minutes before departure | Allowed while `now < departure`; payment must complete before departure or the booking expires. |
| Checkout is requested at or after departure | Rejected; no booking. |
| Passenger sits on the checkout page | Nothing is reserved; another passenger may book the same seats. |
| Clock reaches `createdAt + 30 minutes` | The checkout is abandoned; payment is rejected before capture. |
| Payment starts before the window closes but completes after | The payment fails as `CHECKOUT_CLOSED`; nothing is captured. |
| Passenger refreshes, retries, logs out, or closes the browser | The checkout window is not extended. |
| Application restarts | The checkout persists with its absolute creation time; abandonment is derived, not stored. |
| Client clock differs from server time | Ignored; server time decides. |
| Abandonment has not yet been persisted | Every operation that touches the booking treats it as abandoned. |
| Passenger explicitly abandons | Booking becomes `EXPIRED` with reason `ABANDONED`; no capture; no refund. |
| Abandon is repeated, or arrives after timeout | Idempotent no-op; return the existing expired result. |
| Passenger tries to abandon after confirmation | Invalid; use the cancellation flow instead. |
| Non-owner tries to view or abandon a checkout | Denied without exposing booking data. |
| Passenger opens several checkouts for the same schedule | Allowed in v1; none reserves inventory. Endpoints are rate-limited. |
| Abandoned checkout appears in history | Read-only, clearly labelled incomplete, with no ticket or refund. *(Proposed; see §12.)* |
| Checkout is abandoned, then the passenger returns | The old checkout cannot be revived; start a new one. |
| Schedule is archived after the checkout is created | The checkout may complete within its window; new checkouts are blocked (D15). |
| Departure arrives before the checkout window closes | The booking expires at departure. |
| Checkout creation races with seat deactivation | Both may succeed; the later payment fails without capture. |
| Checkout creation races with archive | If archive commits first, the new checkout is rejected. If the checkout commits first, it may complete within its window. |
| Class is sold out at checkout time | Rejected; the class is shown as sold out and no checkout is created. |
| Client submits a price or seat list that differs from the server state | A submitted price is ignored; an invalid seat list is rejected. The server recalculates and validates. |

## 5. Passenger Details and Booking Lifecycle

| Case | Expected handling |
| --- | --- |
| A requested seat has no passenger record | Payment is blocked until every seat has one. |
| More passenger records than requested seats | Rejected; counts must match exactly. |
| Name or age is invalid | Field-level validation; payment is blocked. |
| National ID, passport, card, or bank fields are submitted | Not requested and not stored; the request is rejected or the extra fields are ignored. |
| Passenger edits details before confirmation | Allowed. |
| Passenger edits details after confirmation | Rejected; the ticket snapshot and booking are immutable. |
| Confirmed booking reaches departure | It remains `CONFIRMED`; “departed” is a derived label only (D14). |
| Pending checkout reaches departure | It becomes `EXPIRED` with reason `DEPARTED`; no allocation existed to release. |
| Abandoned checkout appears in history | Read-only, with no ticket or refund. |
| Owner, schedule, class, seats, or passenger details are changed after confirmation | Rejected. The passenger must cancel and rebook. |
| Booking reference is requested before confirmation | None is issued. |
| Booking total changes after confirmation | Prohibited. |
| Booking total changes before confirmation | Allowed only by changing the seat selection, which re-fixes the total. |
| Payment is attempted without complete details | Rejected. |
| Details are edited concurrently with payment | Payment revalidates; if details are no longer valid, confirmation is blocked without capture. |

## 6. Payment Failure and Seat Conflicts

| Case | Expected handling |
| --- | --- |
| Simulated payment fails | The attempt becomes `FAILED`; the booking stays `PENDING_PAYMENT`; the passenger may retry. |
| Several payments fail | Each retry is a separate failed attempt; no ticket is issued and the checkout is not extended. |
| Payment succeeds but a seat was taken meanwhile | The transaction aborts, the attempt is `FAILED` / `SEAT_UNAVAILABLE`, nothing is captured, and the passenger returns to a refreshed seat map. |
| Payment succeeds but a seat was deactivated meanwhile | Same as a taken seat: `FAILED` with no capture. |
| Payment succeeds but the total no longer matches | `FAILED` / `TOTAL_MISMATCH`; no capture; the passenger reviews the updated total. |
| Payment succeeds before the window closes | Allocation, capture, confirmation, reference, and ticket commit atomically. |
| Payment success arrives at or after the checkout window | `FAILED` / `CHECKOUT_CLOSED`; no capture; booking `EXPIRED`. |
| Payment success arrives after departure | Rejected or failed; no capture; booking `EXPIRED`. |
| Duplicate success callback or request | Return the original outcome; do not allocate or capture twice. |
| Two payment requests run concurrently for one booking | One confirm wins via compare-and-set; the other returns the existing result. |
| Payment is attempted after confirmation | Return the existing confirmation; do not capture or issue again. |
| Payment is attempted after cancellation or expiry | Rejected; no ticket and no capture. |
| Simulated adapter returns an unknown outcome | Fail closed: no ticket, no capture, the booking stays pending if still open, and the attempt is reconciled. |
| Client supplies a different total | Ignored; the server recalculates from stored fares. |
| Confirmation transaction fails while writing the ticket or reference | Roll back the whole transaction; no allocation, no capture, no confirmed booking without a ticket. |
| Reference generation collides | Retry the transaction until a unique reference is issued. |
| Session expires during payment | Re-authenticate; the checkout may still be open; no booking data is exposed to another user. |
| Checkout window closes while the payment page is open | The page shows the closure; retry is blocked and a new checkout is required. |
| Adapter reports conflicting outcomes | The first committed terminal outcome is authoritative; the anomaly is logged. |
| Passenger asks for a refund after a seat conflict | None is needed: no money was captured. The attempt is shown as failed, not refunded. |

## 7. Ticket Issuance

| Case | Expected handling |
| --- | --- |
| Booking is confirmed | Exactly one ticket is issued. |
| Confirmation is repeated | The existing ticket is returned; it is not reissued. |
| Non-owner requests the ticket | Denied without revealing its contents. |
| Administrator views a ticket | Allowed, read-only. |
| Booking is cancelled | The ticket becomes `VOIDED` and is not valid for travel. |
| Checkout abandoned or payment failed | No ticket is ever created. |
| Schedule is archived after ticketing | The existing ticket remains valid. |
| Fare or schedule changes later | The ticket snapshot is unchanged; material schedule changes are blocked while pending or confirmed bookings exist. |
| Reference is exposed in a URL or list | It is unique and non-sequential; no internal database ID is exposed. |
| Ticket generation fails | The confirmation transaction rolls back; there is no confirmed booking without a ticket and nothing was captured. |
| Ticket is viewed on mobile or printed | The view remains usable and the demo disclosure is visible; PDF and QR are out of scope. |
| Booking has departed | Ticket remains `ISSUED`; the UI may show a derived “departed” label. |
| Passenger logs out | The ticket is no longer accessible without re-authentication. |
| Seat map is viewed | It never exposes ticket or passenger data. |
| Cancellation is repeated after the ticket is voided | The ticket remains voided; no reissue. |

## 8. Cancellation and Refunds

| Case | Expected handling |
| --- | --- |
| Confirmed booking is cancelled before departure | Booking becomes `CANCELLED`, all seats are released, the ticket is voided, and one simulated refund is created atomically. |
| Cancellation is requested at or after departure | Rejected; the booking remains `CONFIRMED`. |
| Pending checkout is “cancelled” | Unsupported; abandon the checkout or let it time out. No refund. |
| Expired booking is cancelled | Rejected; no refund. |
| Already-cancelled booking is cancelled again | Return the existing result; no second refund. |
| Two cancellation requests race | One transition and one refund; the other returns the existing result. |
| Cancellation races with payment while pending | Cancellation is rejected while the booking is pending. If payment confirms first, the passenger may retry cancellation. |
| Schedule is archived | Cancellation before departure is still allowed. |
| Partial or seat-level cancellation is requested | Unsupported; cancellation covers the entire booking. |
| Refund is calculated | It equals the stored booking total, with no cancellation fee (D11). It is a simulated record only. |
| Cancellation is retried after a network timeout | Idempotent; return the existing cancellation and refund. |
| Payment failed because a seat was taken | Not a refund; no capture occurred. The attempt is labelled as failed. |
| Administrator attempts a manual refund | Not supported in the MVP. |
| Non-owner attempts cancellation | Denied. |
| Client shows an outdated cancellable state | The server revalidates `CONFIRMED` and `now < departure`. |
| Multi-seat booking is cancelled | Every seat in the booking is released. |

## 9. Schedule Changes

| Case | Expected handling |
| --- | --- |
| Administrator creates a valid future schedule | It becomes `ACTIVE` and searchable. |
| Arrival is not after departure | Rejected, unless an approved overnight policy allows a next-day arrival. |
| Fare is negative, a seat label repeats, or a class has no valid inventory | Rejected by validation. Zero-fare and zero-seat policy is still to be confirmed. |
| Material fields are edited while a pending or confirmed booking exists | Rejected. Material fields are route, train, departure, arrival, and seat labels. |
| Fare is edited while bookings exist | Allowed; existing checkouts and bookings keep their fixed totals, and only new checkouts use the new fare. |
| New seats are added | Allowed; they become available for new bookings only. |
| An available seat is deactivated | Allowed. |
| A booked seat is deactivated | Rejected. |
| Schedule with bookings is archived | Allowed; it leaves search and blocks new checkouts, but existing bookings and tickets remain valid. |
| A future archived schedule is reactivated | Allowed if departure is future and material-change rules are satisfied. |
| A departed schedule is reactivated | Rejected as a booking source; existing history remains. |
| Schedule with any booking is hard-deleted | Rejected. Unreferenced schedules may be deleted. |
| Administrator tries to cancel a schedule with confirmed bookings | Not supported; archive instead (D13). |
| Departure passes | The schedule remains `ACTIVE` but is no longer bookable; existing bookings and tickets are unaffected. |
| Admin edit races with checkout creation | One operation wins. If the checkout wins, the material edit is rejected; if the edit wins, the checkout uses the new state. |
| Admin changes a fare while a checkout is being created | The checkout total is fixed by the serialized commit order. |
| Schedule changes occur | No email or SMS is sent; passengers see status in the application. |
| Administrator tries to edit passenger, payment, or refund data | Not supported in the MVP. |

## 10. Concurrency and Duplicate Requests

| Case | Expected handling |
| --- | --- |
| Overlapping payments for the same seat | Exactly one active allocation wins; the other attempt fails with no capture. |
| Payments for disjoint seats | Both may succeed if capacity allows. |
| Two payments for the same booking | One confirmation wins; the other returns the confirmed result. |
| Cancellation races with cancellation | One `CANCELLED` transition and one refund; the other returns the existing result. |
| Confirmation races with cancellation | Cancellation is invalid while pending. If confirmation wins first, the passenger may retry cancellation. |
| Duplicate checkout, payment, or cancellation command | Return the original result; do not create a second booking, confirmation, ticket, or refund. |
| Admin deactivation races with payment | One wins; no seat is both inactive and allocated, and a losing payment is not captured. |
| Archive races with checkout | Archive blocks new checkouts. A checkout committed first may complete within its window (D15). |
| Reference generation races | Unique constraint and transaction retry; only one reference is issued. |
| Duplicate registration with the same email | Rejected with a safe, non-enumerating message. |
| Search result is stale at payment time | The transaction revalidates; no guarantee from the earlier read. |
| Request times out after the server commit | The client retries with the same idempotency identity and receives the original result. |
| Request times out before the server commit | A retry may create the operation; a client idempotency key is required to make this safe (proposed; see §12). |
| Abandon races with payment | One wins. If payment confirms, abandon is invalid; if abandon commits first, the payment fails without capture. |
| Multiple application instances process the same operation | Database constraints and transactional checks decide; in-memory locks alone are insufficient. |
| Transaction deadlock or retry | The operation retries or fails without partial state; no seat, ticket, or refund is half-written. |

## 11. Security and Privacy Boundaries

| Case | Expected handling |
| --- | --- |
| Passenger requests another passenger's booking or ticket | Denied without revealing whether it exists or exposing its contents. |
| Non-administrator requests admin routes | Denied server-side, not only hidden in the UI. |
| Registration attempts to self-assign `ADMIN` | Rejected; only seeded administrators exist. |
| Session expires during checkout | Re-authenticate; the open checkout remains; no data leaks to another user. |
| Logs are inspected | No passwords, tokens, full booking payloads, or unnecessary passenger data. |
| Errors are shown | No stack traces, internal identifiers, or another passenger's data. |
| Seat map is displayed | Availability only; no passenger or booking identity. |
| Demo disclosure is required | Visible on search, results, checkout, ticket, and admin screens, including empty and error states. |
| Prohibited personal or financial data is entered | Not requested or stored; the demo warns against real sensitive data. |
| Authentication or booking endpoints are abused | Rate limiting, CSRF protection, and server-side authorization apply. |
| Duplicate email is registered | Safe, non-enumerating response. |

## 12. Approval Gate and Open Questions

The following proposals are referenced by the domain documents and require explicit approval before implementation. Their full definitions are in `BUSINESS_RULES.md` §12.

| ID | Proposed decision | Status |
| --- | --- | --- |
| D9 | A payment that cannot allocate is `FAILED`, never captured, and not a refund. | Pending |
| D10 | No cap on open checkouts; checkout and payment endpoints are rate-limited; replay is idempotent. | Pending |
| D11 | Refund equals the stored booking total, with no cancellation fee; simulated only. | Pending |
| D12 | Material schedule fields lock while pending or confirmed bookings exist; fare changes affect only new checkouts. | Pending |
| D13 | No administrator mass cancellation; archive instead. | Pending |
| D14 | Four booking states only; `PENDING_PAYMENT` is a checkout with nothing allocated; “departed” is derived. | Pending |
| D15 | Archive blocks new checkouts but preserves existing checkouts, bookings, and tickets; future schedules may be reactivated. | Pending |
| D16 | No seat hold in v1; a checkout reserves nothing and expires 30 minutes after creation; holds are deferred and will be additive. | Pending |
| D17 | A lost seat race fails the payment without capture; the passenger returns to a refreshed seat map with details retained. | Pending |

Additional points to confirm before coding:

1. **Overnight schedules:** allow next-day arrival, index by local departure date, and validate absolute arrival after departure? Proposed: yes.
2. **Idempotency identity:** require a client-supplied key for checkout, payment, and cancellation commands; scope it to passenger and operation; exact replay returns the original result; same key with a different payload conflicts? Proposed: yes.
3. **Checkout window:** 30 minutes from creation, not extended by activity. Confirm the value.
4. **History:** should abandoned checkouts appear read-only in passenger history? Proposed: yes, labelled incomplete, with no ticket or refund.
5. **Archived direct link:** view-only unavailable page, or a not-found response? Proposed: view-only unavailable page.
6. **Unknown payment outcome:** fail closed as `FAILED`, never capture, and stay pending if still open? Proposed: yes.
7. **Admin validation:** require positive fares and at least one seat per class? Proposed: yes.
8. **Abuse limits:** what rate limit applies to checkout and payment endpoints per passenger and per IP? Proposed: a small per-minute cap, tunable, with no inventory effect.

Until D1–D17 and these points are approved, no application code should be created.
