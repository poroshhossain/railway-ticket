# Page Specifications

**Status:** Proposal v0.1 — not approved. Design only; see `README.md`.

States are named here and defined in `STATES.md`. Tokens and components are in `DESIGN_SYSTEM.md`.

## 1. Search — `/`

| | |
| --- | --- |
| Access | Public |
| Purpose | Start a one-way search |
| Primary action | Search services |
| Data | `GET /stations` on mount |

Layout: a single card on a tinted background. Title, one-line description ("Fictional demo schedules. No real railway data."), then a three-field row (From, To, Date) that becomes three stacked fields below 768 px. Swap control between From and To. Recent searches appear only if the user has any (stored locally, never sent).

Validation: inline on submit and on blur; the submit button stays enabled so errors are discoverable, but the form does not navigate until valid. Identical stations produce a field error on To, not a page error.

States: station list loading (disabled comboboxes with a skeleton), station load failure (retry inline, search disabled), validation errors.

Copy: "Where from?", "Where to?", "Travel date", "Search services".

## 2. Results — `/search`

| | |
| --- | --- |
| Access | Public |
| Purpose | Compare schedules and fares |
| Primary action | Open a schedule |
| Data | `GET /search?from&to&date[&classCode]` |

Layout: a compact search summary bar at the top (editable, with "Change search"), then a result list. Each row: departure and arrival with station names, duration, train name and code, class chips with fare and seats left, and an "Open" affordance that makes the whole row a link.

Sorting: departure ascending, server order. No client-side sort control in v1.

Sold-out schedules remain visible but are visually muted, labelled "Sold out", and not linked. Departed schedules are excluded by the API and never shown.

Filters: a class filter chip row appears only when more than one class exists; it re-queries with `classCode`.

States: loading skeleton of three rows, empty (`No services on this date`), error with retry, partial availability ("3 seats left" in warning tone below 5).

## 3. Schedule detail and seat selection — `/schedules/[id]`

| | |
| --- | --- |
| Access | Public to view; checkout requires sign-in |
| Purpose | Understand the journey, choose class and seats |
| Primary action | Continue (creates checkout) |
| Data | `GET /schedules/{id}`, `GET /schedules/{id}/availability?fromSeq&toSeq&classCode` |

Layout, desktop: two columns. Left (≈62%) journey header, class tabs, seat map. Right (≈38%) sticky summary card: class, fare per seat, selected seats, total, "Continue". Below 1024 px the summary becomes a bottom bar; below 768 px the seat map may scroll horizontally inside a labelled region rather than shrinking targets.

Segment handling: the page passes the `fromSeq`/`toSeq` returned by search into the availability request and the checkout. The MVP routes have two stops, so these are `0` and `1` and no intermediate-stop picker is shown; if the segment proposal (D18) is approved, the same two fields carry the chosen pair and the page layout does not change.

Journey header: origin → destination, date, departure and arrival, duration, train, and the line "Availability is confirmed only when payment completes. No seat is held during checkout."

Class tabs: one tab per class with fare and remaining seats. Changing class while seats are selected opens a confirmation ("Change class? Your 2 selected seats will be cleared."). The API is re-queried for that class.

Seat map:

| Seat state | Visual | Interactive |
| --- | --- | --- |
| Available | Outlined, label visible | Yes, toggles selection |
| Selected | Filled primary, check mark, label inverted | Yes, deselects |
| Booked | Muted fill, diagonal hatch, label visible | No, `aria-disabled` |
| Inactive | Dashed outline, muted, "Unavailable" in legend | No |

- Layout is 2+2 with a centre aisle, grouped by coach, coach code shown as a sticky subheading.
- Each seat is a `<button aria-pressed>` with an accessible name that includes coach, label, position, and state, e.g. "Coach C1, seat 12A, window, available".
- Counter: "2 of 6 seats selected". A seventh attempt is refused with a polite live announcement and a visible message; already-selected seats remain selected.
- Legend below the map, always visible, never colour-only: each swatch pairs a pattern with a text label.
- The total updates from the client-side fare × seats for preview only and is replaced by the server total at checkout.

States: seat map loading (grid skeleton, summary disabled), availability error (retry; Continue disabled), class sold out (map replaced by "No seats left in this class" plus other classes), schedule archived or departed (notice replaces Continue), zero selected (Continue disabled with hint "Select at least one seat").

## 4. Sign in and register — `/login`, `/register`

| | |
| --- | --- |
| Access | Public |
| Purpose | Authenticate or create a passenger account |
| Primary action | Sign in / Create account |

Layout: centred card, no passenger navigation. `returnTo` is preserved through the form and validated to a same-origin path before redirect.

Fields: email, password. Register adds name and password confirmation. `autocomplete="email"`, `autocomplete="current-password"`, `autocomplete="new-password"`. Show/hide password is a toggle button with an accessible name that changes with state.

Errors: invalid credentials use one non-enumerating message ("Email or password is incorrect"). Duplicate registration uses a safe message with a sign-in link. Field errors appear above the field and in a summary at the top after submit.

No "forgot password" link, because reset is out of scope. The card says so in one line rather than hiding the feature silently.

## 5. Passenger details — `/checkout/[id]`

| | |
| --- | --- |
| Access | Owner, `PENDING_PAYMENT` |
| Purpose | Attach one passenger to each seat |
| Primary action | Continue to payment |
| Data | `GET /bookings/{id}`; `PATCH /bookings/{id}` on continue |

Layout: step indicator (1 Seats · 2 Passengers · 3 Payment), left column of passenger fieldsets, right sticky order summary. Each fieldset is a card titled "Seat C1-12A" with a subtle seat-position line ("Window, Coach C1") and two fields: full name, age.

- Prefills the signed-in user's name for the first seat only; never guesses the rest.
- Age is a number input with `inputmode="numeric"`, min 0, max 120, and a hint that it is used only on the demo ticket.
- "Continue to payment" validates all fields, saves, then navigates. A save failure keeps the page and shows a retry banner.
- "Back to seats" returns to the schedule with the current booking's selection preloaded; changing seats recomputes the total.
- Expiry countdown in the summary: "Checkout expires in 27:31".

States: loading, save-in-progress (button pending), expired (panel replaces the form), not-pending (redirect to booking detail with a notice), server field errors.

## 6. Payment — `/checkout/[id]/payment`

| | |
| --- | --- |
| Access | Owner, `PENDING_PAYMENT` |
| Purpose | Review and complete the simulated payment |
| Primary action | Pay BDT 1,450 |
| Data | `GET /bookings/{id}`; `POST /bookings/{id}/payments` |

Layout: step indicator on step 3, a review panel (journey, seats, passengers, total), a demo payment panel, and the same sticky summary. On mobile the review collapses to a summary disclosure that is expanded by default.

Payment panel content:

- "This is a simulated payment. No card is requested and no money moves."
- Amount, read-only, large.
- Primary button "Pay BDT 1,450".
- Secondary button "Simulate a decline" with a helper line: "Demonstrates the failed-payment path."
- Checkbox is **not** used for confirmation; the button label carries the intent.

After a decline: an inline alert above the buttons, "The simulated payment failed. Nothing was charged and your seats are not booked." Retry stays available, and the attempt is listed with its time.

After a conflict: a conflict panel replaces the payment panel (see `FLOWS.md` §5) with the exact seats that were taken.

States: loading, submitting (buttons disabled, progress text "Processing simulated payment…"), declined, conflict, expired, total-changed (server total differs; show new total and require a fresh confirm), network failure (retry with the same idempotency key).

## 7. Confirmation — `/checkout/[id]/confirmation`

| | |
| --- | --- |
| Access | Owner, `CONFIRMED` |
| Purpose | Confirm the purchase and hand over the reference |
| Primary action | View ticket |
| Data | `GET /bookings/{id}` |

Layout: a success header with a check icon and "Booking confirmed", then a receipt card: reference in large mono type with a copy button, route, date, departure, class, seat list, passenger names, total, and "Paid with simulated payment".

Actions: "View ticket" (primary), "My bookings" (secondary), "Print ticket" (tertiary). A line explains cancellation policy in one sentence with a link to the booking.

Guard: if the booking is not `CONFIRMED`, redirect to `/bookings/[id]` with a neutral notice. The page never renders a success header from client state alone.

## 8. Bookings — `/bookings`

| | |
| --- | --- |
| Access | Passenger |
| Purpose | Find and manage own bookings |
| Primary action | Open a booking |
| Data | `GET /bookings?status&cursor` |

Layout: page title, filter chips (All, Awaiting payment, Confirmed, Cancelled, Expired), and a list of booking cards. Each card: status badge, route, service date and departure, reference (or "No reference yet"), seat count, total, and a context action ("View ticket" when confirmed, "Resume checkout" when pending and unexpired).

Pagination: "Load more" button, not infinite scroll, so keyboard and screen-reader users keep control. Cursor is kept in component state and the URL is not required to change.

States: loading skeleton cards, empty (with "Search services" action), filter empty ("No confirmed bookings"), error with retry.

## 9. Booking detail — `/bookings/[id]`

| | |
| --- | --- |
| Access | Owner; others get `not-found` |
| Purpose | Inspect, print, or cancel |
| Primary action | Contextual: View ticket, Resume checkout, or Cancel booking |
| Data | `GET /bookings/{id}` |

Layout: status header with badge and one-line explanation, journey card, seats and passengers table, payment summary, and a timeline of events (created, confirmed, cancelled, refunded) derived from timestamps. Failed payment attempts are listed as attempts, explicitly not refunds.

Actions by state:

| State | Actions |
| --- | --- |
| `PENDING_PAYMENT`, unexpired | Resume checkout, Abandon checkout |
| `PENDING_PAYMENT`, expired | none, notice "Checkout expired. Nothing was charged." |
| `CONFIRMED`, before departure | View ticket, Print, Cancel booking |
| `CONFIRMED`, after departure | View ticket (chip "Departed"), no cancel |
| `CANCELLED` | View voided ticket, refund line |
| `EXPIRED` | none, reason shown |

Cancellation opens a dialog with an explicit summary and a destructive-styled confirm labelled "Cancel booking". Focus moves to the dialog, Escape closes it, and the trigger regains focus on close.

## 10. Ticket — `/bookings/[id]/ticket`

| | |
| --- | --- |
| Access | Owner or admin |
| Purpose | Present the ticket for travel or printing |
| Primary action | Print |
| Data | `GET /bookings/{id}/ticket` |

Layout: a ticket-shaped card with a perforation rule, containing reference, route, date, departure and arrival, class, coach and seat per passenger, total, and the demo disclosure. A voided ticket renders with a diagonal "VOID" mark and remains readable.

Print stylesheet: hides navigation and actions, forces black on white, keeps the disclosure, and sets page margins. No PDF generation, no QR code, no download button.

## 11. Admin dashboard — `/admin`

| | |
| --- | --- |
| Access | Admin |
| Purpose | Orientation and quick entry |
| Primary action | Open schedules or bookings |
| Data | `GET /admin/schedules?limit=5`, `GET /admin/bookings?limit=5` |

Layout: two summary cards (schedules today, bookings today by status) and two recent-activity lists. Every number is a link to the pre-filtered list.

This page is deliberately thin. It is a demo, not an operations console, and it must not imply live operational monitoring.

## 12. Admin schedules — `/admin/schedules`, `/new`, `/[id]`

List: table on desktop (date, departure, train, route, status, bookings, actions), card list below 768 px. Filters: date, route, train, status. Primary action "New schedule".

Create: a single-column form. Train and route selects (seeded only), service date, departure time, then a fare matrix with one row per class and OD pair. A live preview states the derived inventory ("2 coaches · 120 seats"). Validation is field-level; missing fares are listed explicitly.

Edit: same form plus a seat inventory panel listing coaches and seats with activation toggles. Material fields (date, time, train, route) are disabled with an inline explanation when active bookings exist, rather than failing at save. Archive and activate are in a secondary actions menu; there is no delete control.

Seat toggle: deactivating an allocated seat is refused with an inline row message and the booking reference. The row returns to its previous state.

## 13. Admin bookings — `/admin/bookings`, `/[id]`

List: table (created, reference, passenger, route, service date, status, total), filters for status, service date, and exact reference. Reference search is exact and case-insensitive; the input says "Exact reference, e.g. RT-7K2M9Q".

Detail: booking header, journey, seats and passenger names, payment attempts with statuses, refunds, ticket state, and an audit timeline with actor type. Read-only: no control changes payment or refund outcomes.

## 14. System pages

| Route | Content | Actions |
| --- | --- | --- |
| `not-found` | "We couldn't find that page or booking." No ID echoed | Search services, My bookings |
| `/forbidden` | "You don't have access to this area." | Go to search |
| `/error` | "Something went wrong." Request ID in small mono type | Try again, Go to search |

## 15. Cross-page rules

- Every page has exactly one `<h1>`.
- The demo disclosure appears on search, results, checkout, ticket, and all admin screens.
- Times are formatted `Asia/Dhaka` with an explicit timezone label on first use per page.
- Money is `BDT 1,450.00`; the amount is never truncated without a tooltip or full value in the summary.
- Status badges always pair colour with text.
- Any destructive or irreversible action uses a dialog, never a single click.

## 16. Open questions

1. Should the confirmation page be a distinct route or a state of the ticket page? This design chooses distinct, so refresh cannot fabricate a success.
2. Should guests see fares without selecting a class first? This design shows all class fares on results and defaults to the cheapest on detail.
3. Should "Resume checkout" appear in the header for an open checkout? Currently only in the bookings list, to avoid nagging.
4. Admin dashboard metrics are intentionally minimal; a real operator would need more, which is outside scope.
5. The 30-minute checkout limit and WCAG 2.2.1 conflict; see `ACCESSIBILITY.md` §9 and decision U11. No extension is designed in until the domain decides.
