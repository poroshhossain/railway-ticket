# Domain Business Rules

**Status:** Draft v0.2 — domain specification. Applies the proposed product baseline D1–D8, which is not yet approved (see `docs/product/SCOPE_AND_RISKS.md`). Rules that depend on proposed defaults D9–D17 are marked where relevant; those decisions also require approval.

**Change note (v0.2):** the v0.1 seat-hold model is removed. A `PENDING_PAYMENT` booking is now a **checkout record** that reserves nothing; seats are allocated only inside a successful payment transaction. See D16 and D17 in §12.

**Scope:** one-way synthetic railway demo; seat-level inventory; one travel class per booking; one to six seats; no seat hold in v1; simulated payment; no real railway data or money.

## 1. Domain Model

| Concept | Rule |
| --- | --- |
| Station | A synthetic boarding or alighting point. Real stations are never required. |
| Route | A synthetic origin–destination pair with exactly one bookable segment. |
| Train | A synthetic service identity. It is displayed but is not a search criterion. |
| Schedule | A dated departure of one train on one route. It has departure and arrival timestamps, an `ACTIVE` or `ARCHIVED` status, and one or more schedule classes. |
| Schedule class | A synthetic travel class belonging to a schedule. It owns a fare and a seat inventory. |
| Seat | A labelled, sellable position in a schedule class. Seat labels are unique within the schedule class. |
| Booking | The passenger's purchase record. It belongs to one owner, one schedule, one class, and one to six seats. |
| Checkout | The `PENDING_PAYMENT` phase of a booking. It holds a requested seat selection and a fixed total, and it allocates nothing. |
| Seat allocation | The link between a confirmed booking and a seat. Only an active allocation (`BOOKED`) occupies inventory. |
| Passenger | The traveller named on a seat. The MVP stores only name and age. |
| Payment attempt | A separate record of one simulated payment action. It has its own outcome and idempotency identity. |
| Ticket | An immutable snapshot issued when a booking is confirmed. A booking has at most one ticket. |
| Refund | A simulated record created when a confirmed booking is cancelled. No real money moves. |

**There is no hold in v1.** A `PENDING_PAYMENT` booking records *intent to buy*: the requested seats, the passenger count, the fare snapshot, and the total. It reserves no inventory, so another passenger may book the same seats first. A hold is deferred to a later iteration (D16); when it returns it will be an additional allocation state, not a redesign.

The authoritative source of occupancy is the set of active seat allocations. A seat is unavailable when it is inactive or actively allocated; availability is derived from those facts, not from a separate editable “available” flag and not from pending checkouts.

## 2. Search and Journey Segments

1. Search is one-way and requires an exact origin, an exact destination, and a travel date.
2. Origin and destination must be different, and the date must be today or later in the `Asia/Dhaka` business calendar.
3. A journey segment is the **entire route of the schedule**. There are no intermediate stops, partial journeys, through-tickets, or segment-based seat inventory in the MVP.
4. Only schedules that are `ACTIVE`, match both endpoints, and depart on the requested local date are eligible. A schedule whose departure has already passed is not bookable.
5. Eligible schedules appear even when one or more classes are sold out. Sold-out classes are visibly unavailable and cannot be selected.
6. Results are ordered by departure time. Each result shows the current fare and remaining-seat count per class.
7. Search availability is a read-only snapshot. It reserves nothing, and no seat is reserved by a client before payment.
8. The fare shown in search is indicative. The total is fixed when the checkout is created; availability and departure are revalidated inside the payment transaction.
9. All times are stored in UTC and displayed in `Asia/Dhaka`. The travel date is the local departure date; overnight arrival handling is proposed in `EDGE_CASES.md` §12.
10. Search never exposes another passenger's identity or booking details.

## 3. Seat Inventory and Allocation

1. Seat inventory belongs to one schedule class. A seat label cannot repeat within that class.
2. A booking contains one to six seats, all from the same schedule and class. Mixed-class, mixed-schedule, zero-seat, and over-six-seat requests are rejected.
3. Seat allocation is all-or-nothing and occurs only on payment success. If any requested seat is unavailable at that moment, nothing is allocated, no money is captured, and no partial confirmation occurs.
4. For a given schedule and seat, at most one active allocation may exist across all confirmed bookings.
5. A confirmed booking occupies its seats until cancellation. Cancellation releases them.
6. An administrator may deactivate an available seat; an allocated seat cannot be deactivated. Inactive seats are not selectable and do not count as available.
7. Seat-map views distinguish available, booked, and inactive seats without revealing passenger identity.
8. Adjacent seating is not guaranteed. Passengers select specific seats, but the domain does not promise that they are together.
9. Seat changes after confirmation are not supported. A passenger must cancel and rebook, subject to availability and the cancellation rules.
10. Before payment, a passenger may change the selection. Because nothing is allocated, a changed selection simply updates the checkout and recomputes the fixed total.

## 4. Checkout and Abandonment

1. A checkout is created only for an authenticated passenger, an `ACTIVE` schedule departing in the future, a valid class, and one to six seat labels that exist in that class, are active, and are currently unallocated. This is a fail-fast check, not a reservation; the authoritative check is repeated inside the payment transaction.
2. Creating a checkout does not reserve any seat. Availability is confirmed only inside the payment transaction.
3. A checkout fixes the seat selection, fare snapshot, passenger count, and total at its creation. A fare change afterwards does not alter that total.
4. A checkout is abandoned when it has not completed a successful payment within **30 minutes of its creation**. Abandonment moves the booking to `EXPIRED` with reason `ABANDONED_TIMEOUT`. It has no inventory effect.
5. Abandonment is evaluated by server time and may be applied lazily by any operation that touches the booking. No scheduled job is required for correctness.
6. A passenger may explicitly abandon a checkout. The booking becomes `EXPIRED` with reason `ABANDONED`. This is not a cancellation and produces no refund.
7. Abandonment is final. An abandoned checkout cannot be paid; the passenger starts a new checkout.
8. An exact replay of the same checkout command returns the existing checkout. There is no cap on concurrent open checkouts in v1, because none of them reserve inventory; checkout and payment endpoints are rate-limited instead. *(Proposed default D10, revised.)*
9. A payment attempt after abandonment or after departure is rejected before capture. No money moves. *(Proposed default D9.)*
10. A checkout that has been abandoned by time and not yet persisted is still treated as abandoned by every authoritative operation.

## 5. Booking Lifecycle and Payment

1. Booking states are exactly `PENDING_PAYMENT`, `CONFIRMED`, `CANCELLED`, and `EXPIRED`. `PENDING_PAYMENT` means “checkout started, nothing allocated”. The MVP has no `COMPLETED` state. *(Proposed default D14.)*
2. A booking is created in `PENDING_PAYMENT` when the checkout starts. It has no seat allocation, no capture, and no ticket reference.
3. Passenger details must be complete and valid before payment. The number of passenger records must equal the number of requested seats.
4. The booking total is calculated by the server from the stored seat fares for the current selection and is fixed for that selection. Client-supplied prices are ignored. While the booking is pending, changing the selection re-fixes the total.
5. A payment attempt is separate from the booking. Its statuses are `INITIATED`, `SUCCEEDED`, and `FAILED`. There is no `VOIDED` state, because capture never occurs without a successful allocation. *(Proposed default D9.)*
6. A failed payment is terminal for that attempt only. The booking stays `PENDING_PAYMENT`, nothing is captured, and the passenger may retry or change the selection. *(Proposed default D9.)*
7. A successful payment confirms the booking atomically: seat allocation, booking status, reference issuance, payment capture, and ticket issuance commit together. *(Proposed default D17.)*
8. A payment result that cannot allocate — seat taken, seat inactive, departure passed, checkout abandoned, or total mismatch — is recorded as `FAILED` with a reason and is never captured. The booking stays `PENDING_PAYMENT` unless it has been abandoned or the departure has passed, in which case it becomes `EXPIRED`. *(Proposed default D17.)*
9. A booking cannot be confirmed without a successful payment, and a ticket cannot exist without a confirmed booking.
10. A confirmed booking cannot be paid again. Repeated payment requests return the existing confirmation or are rejected without creating another success.
11. The booking reference is issued only on confirmation. It is unique and is not a sequential database identifier. Pending bookings have an internal identifier but no ticket reference.
12. After departure, a confirmed booking remains `CONFIRMED`; the UI may derive a “departed” label, but no state transition occurs. *(Proposed default D14.)*
13. A booking cannot change its owner, schedule, class, seats, or passenger details after confirmation. Cancellation and rebooking is the only supported change.

## 6. Ticket Issuance

1. Exactly one ticket is issued when a booking becomes `CONFIRMED`.
2. The ticket is an immutable snapshot of the booking reference, schedule, route, class, seats, passenger names and ages, total, issue time, and demo disclosure.
3. The ticket status is `ISSUED` or `VOIDED`. Cancellation voids it; failed payment and abandonment never create one.
4. A ticket is a printable web view. PDF generation, QR codes, and mobile wallets are outside the MVP.
5. Only the booking owner and an administrator may view the ticket. The public seat map never exposes ticket data.
6. An archived schedule does not void existing tickets.

## 7. Cancellation and Refunds

1. Only the booking owner may cancel through the passenger flow. Administrators may inspect but cannot issue a manual refund in the MVP.
2. Cancellation is allowed only for a `CONFIRMED` booking and only while `now < departure`.
3. Cancellation covers the entire booking. Partial seat cancellation is not supported.
4. Cancellation is atomic: the booking becomes `CANCELLED`, every seat is released, the ticket becomes `VOIDED`, and one simulated refund record is created.
5. The simulated refund equals the stored booking total. The MVP applies no cancellation fee. *(Proposed default D11.)*
6. Repeating a cancellation returns the existing cancellation/refund result; it never creates a second refund.
7. A pending checkout cannot be cancelled; it can be abandoned or left to time out. Neither produces a refund, because nothing was captured.
8. Cancellation remains available before departure even if the schedule has been archived.
9. A failed payment attempt is not a refund. Only a captured payment that is reversed by cancellation produces a refund record.
10. No real money is moved. All refunds are demo records.

## 8. Schedule Changes and Archive

1. A schedule is `ACTIVE` or `ARCHIVED`. There is no separate draft or completed schedule state in the MVP.
2. Material fields are route, train, departure time, arrival time, and seat labels. Non-material fields are fare and the addition of new available seats.
3. Once a schedule has any pending or confirmed booking, material fields are locked. The schedule cannot be rescheduled, rerouted, re-trained, or have allocated seat labels changed. *(Proposed default D12.)* Checkouts auto-abandon after 30 minutes, so the lock cannot be held open indefinitely.
4. A fare change is allowed after bookings exist, but it affects only new checkouts. Existing checkouts and confirmed bookings retain their fixed totals. *(Proposed default D12.)*
5. New seats may be added. An available seat may be deactivated. An allocated seat cannot be removed or deactivated.
6. Archiving prevents new checkouts and removes the schedule from search, but confirmed bookings and tickets remain valid, and a checkout created before the archive may still complete within its checkout window. *(Proposed default D15.)*
7. An archived future schedule may be reactivated if reactivation would not violate the material-change rules.
8. A schedule referenced by any booking is never hard-deleted. Unreferenced schedules may be deleted.
9. Schedule cancellation with confirmed bookings is not supported in the MVP. Administrators archive instead; mass cancellation and rebooking would require a separate approved policy. *(Proposed default D13.)*
10. No email, SMS, or push notification exists. Passengers see schedule changes and status through the application, not through outbound messages.
11. Existing tickets remain valid when a schedule is archived. A material change to a schedule with confirmed bookings is prohibited, so a ticket's schedule snapshot cannot silently diverge.

## 9. Concurrency and Duplicate Requests

1. Seat allocation, payment confirmation, abandonment, cancellation, and admin seat/schedule changes are atomic domain operations.
2. A uniqueness constraint enforces at most one active allocation for a schedule seat. A losing request receives a conflict and no partial allocation.
3. Two payments for disjoint seats may both allocate. Two payments for an overlapping seat cannot both allocate; the loser fails without capture.
4. Two concurrent payments for the same booking cannot both confirm. Confirmation is a compare-and-set on the pending state; the loser returns the winner's result.
5. Checkout creation is idempotent for the same command. A repeated request returns the original checkout rather than creating a second booking.
6. Payment is idempotent per payment attempt. Duplicate submissions or callbacks return the original outcome and never create a second capture or confirmation.
7. Cancellation is idempotent. Concurrent or repeated cancellation requests produce one `CANCELLED` transition and one refund.
8. If an administrator deactivates a seat while a payment is allocating it, one operation wins. If the deactivation wins, the payment fails without capture; no seat is both inactive and allocated.
9. Archiving stops new checkouts. A checkout created before the archive may complete within its window. *(Proposed default D15.)*
10. Booking-reference generation must retry on collision and expose only the unique reference.
11. Search results may become stale between read and payment. Availability and the total are revalidated inside the payment transaction; a stale result is never a guarantee.
12. Duplicate registration is prevented by a unique email identity. Duplicate checkout, payment, and cancellation commands must be safe to retry.

## 10. Money, Time, and Privacy

1. Money is BDT, stored in integer minor units. The booking total is the sum of seat fares for the selection, with no additional fees in the MVP.
2. Refunds equal the stored booking total, not the current fare.
3. All timestamps are stored in UTC. Business dates, display times, and the 30-minute checkout window are evaluated against server time and displayed in `Asia/Dhaka`.
4. Boundary rules: a checkout is abandoned at `now >= createdAt + 30 minutes`; payment is rejected at `now >= departure`; cancellation is rejected at `now >= departure`.
5. Passenger data is limited to name and age for each seat. National IDs, passports, card numbers, and bank details are never collected.
6. Logs and errors must not expose passwords, tokens, full booking data, or another passenger's information.
7. Every relevant screen carries the demo disclosure. No real operator branding or operational claim is permitted.

## 11. Core Invariants

1. A seat has at most one active allocation for a schedule.
2. Every booking has one owner, one schedule, one class, and one to six seats from that class.
3. A `PENDING_PAYMENT` booking has no active seat allocation, no capture, and no ticket.
4. `CONFIRMED` bookings have booked seats, at least one successful payment, and exactly one issued ticket.
5. `EXPIRED` and `CANCELLED` bookings have no active seat allocations.
6. No ticket exists without a confirmed booking.
7. No confirmed booking total changes after confirmation.
8. No payment captures money without allocating the seats in the same transaction.
9. No cancellation is accepted at or after departure.
10. No cancellation creates more than one refund.
11. A material schedule change is impossible while pending or confirmed bookings reference the schedule.
12. A passenger cannot access another passenger's booking or ticket.
13. No real railway data, real payment, or unverified integration is represented as real.

## 12. Proposed Domain Decisions (Approval Required)

These defaults are used throughout the domain documents. They are not approved until the project owner records approval. D1–D8 remain governed by `docs/product/SCOPE_AND_RISKS.md`.

| ID | Decision | Proposed default | Why it matters |
| --- | --- | --- | --- |
| D9 | Payment and allocation outcome | Allocation happens only inside the successful payment transaction. A payment that cannot allocate (seat taken, seat inactive, departure passed, checkout abandoned, total mismatch) is recorded as `FAILED` with a reason and is never captured. A success that cannot allocate is a failed attempt, not a refund. | Defines the conflict path and removes the late-payment void machinery. |
| D10 | Concurrent checkouts | No cap on open checkouts per passenger, because an open checkout reserves nothing. Checkout and payment endpoints are rate-limited. Exact replay of a checkout command returns the existing checkout. | Replaces the hold-limit rule, which no longer applies. |
| D11 | Refund amount | The refund equals the stored booking total. There is no cancellation fee. The refund is a simulated record only. | Defines refund calculation and UI copy. |
| D12 | Schedule edit lock | Material fields are route, train, departure, arrival, and seat labels. They lock once any pending or confirmed booking exists. Fare changes affect only new checkouts. New seats may be added; allocated seats cannot be deactivated. | Protects ticket snapshots and existing bookings. |
| D13 | Schedule cancellation | No administrator mass cancellation in the MVP. Administrators archive instead. Confirmed bookings remain valid. | Avoids an undefined rebooking and refund policy. |
| D14 | Post-departure state | Four booking states only; no `COMPLETED`. `PENDING_PAYMENT` means a checkout with nothing allocated. A confirmed booking remains `CONFIRMED` after departure, with “departed” as a derived label. | Keeps the state machine small and history accessible. |
| D15 | Archive semantics | Archive removes a schedule from search and blocks new checkouts. A checkout created earlier may complete within its window. Confirmed bookings and tickets remain valid. A future archived schedule may be reactivated if material-change rules allow. | Defines behaviour for an in-flight checkout. |
| D16 | Checkout without a hold | v1 has no seat hold. A `PENDING_PAYMENT` booking reserves no inventory and is abandoned 30 minutes after creation. Holds are deferred to a later iteration and will be additive: an extra allocation state plus an expiry, not a new model. | Removes one state, one expiry rule, one race, and the background job, at the cost of seat availability being confirmed only at payment. |
| D17 | Seat-conflict behaviour | When the payment transaction cannot allocate, nothing is captured. The passenger returns to a refreshed seat map with passenger details retained, may choose other seats or retry, or abandons the checkout. | Defines the passenger-visible outcome of losing a race; no refund path exists in the checkout. |

Additional points requiring confirmation before coding are listed in `EDGE_CASES.md` §12. Until D1–D17 and those points are approved, no application code should be created.
