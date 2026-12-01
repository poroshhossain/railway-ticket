# User Flows

**Status:** Proposal v0.1 — not approved. Design only; see `README.md`.

Each flow lists the screen, the user action, and the API call behind it. API detail is in `../api/ENDPOINTS.md`; this file is about what the person sees.

## 1. Search to schedule detail (public)

```mermaid
flowchart LR
    A["/ Search"] -->|submit| B["/search Results"]
    B -->|open schedule| C["/schedules/[id] Detail"]
    C -->|change class| C
    C -->|open seat map| C
```

1. `/` shows origin, destination, date, and a search button. Stations are comboboxes with type-ahead; the date defaults to today in `Asia/Dhaka` and cannot go earlier.
2. Submitting writes `from`, `to`, `date` to the URL, so results are shareable and survive refresh.
3. Results list schedules ordered by departure. Each card shows departure → arrival, duration, class fares, and remaining seats.
4. Opening a card goes to the detail page with the same query context. Back restores the result list without refetching the form state.

Failure handling: invalid date or identical stations show field errors and never navigate. Zero results render an empty state, not an error.

## 2. Seat selection to checkout (the pivot)

```mermaid
flowchart TD
    A[Open seat map] --> B[Pick 1-6 seats]
    B --> C{Signed in?}
    C -- No --> D[Sign in or register<br/>return URL keeps selection]
    D --> E[Create checkout]
    C -- Yes --> E
    E --> F["/checkout/[id] Passengers"]
```

- Guest selection is local UI state. Nothing is sent to the server, so no inventory is affected.
- Clicking "Continue" while signed out opens sign-in with `returnTo=/schedules/[id]?from=…&to=…&class=…&seats=…`. On return, the selection is restored and "Continue" is re-enabled.
- On success, `POST /bookings` creates the `PENDING_PAYMENT` checkout, and the UI navigates to the passenger step.
- If the selection is no longer available at checkout creation, the API returns `409 SEAT_UNAVAILABLE`; the page refreshes the map and marks the conflicting seats.

Selection limits: 1–6 seats, one class. A seventh click is refused with an inline message and an announcement, not a silent no-op.

## 3. Passenger details

| Step | UI | API |
| --- | --- | --- |
| Load | Fetch booking; if not pending, redirect to detail | `GET /bookings/{id}` |
| Edit | One fieldset per seat, labelled with the seat | none |
| Continue | Validate locally, then save | `PATCH /bookings/{id}` |
| Next | Navigate to payment | — |

- Each fieldset is titled with its seat ("Seat C1-12A") so a user never has to count fieldsets.
- Name and age only. There is no ID, passport, phone, or email field.
- Save-on-continue, not autosave: a half-typed name is never persisted.
- Server errors map back to fields; the page keeps every value.

## 4. Review and pay

```mermaid
sequenceDiagram
    autonumber
    participant U as Passenger
    participant W as Checkout page
    participant A as API
    U->>W: Open payment step
    W->>A: GET /bookings/{id}
    A-->>W: total, seats, passenger names, expiry
    U->>W: Choose demo outcome
    U->>W: Pay BDT 1,450
    W->>A: POST /bookings/{id}/payments (Idempotency-Key)
    alt success
        A-->>W: 200 CONFIRMED + reference + ticket
        W->>U: Redirect to confirmation
    else declined
        A-->>W: 200 FAILED (booking still pending)
        W->>U: Inline failure, retry enabled
    else seat lost
        A-->>W: 409 SEAT_UNAVAILABLE
        W->>U: Conflict panel, refresh map
    end
```

- The total is rendered from the server response and marked read-only. There is no editable amount field anywhere.
- The primary button names the amount: "Pay BDT 1,450". The secondary button, "Simulate a decline", is styled as a secondary action and labelled as a demo control.
- During the request the button is disabled, shows progress, and the form is inert. The idempotency key is generated once per attempt and kept for retries of the same attempt.

## 5. Seat conflict recovery

This is the flow the demo exists to show. It must feel calm and preserve work.

```mermaid
flowchart TD
    A[Pay] --> B{All seats still free?}
    B -- Yes --> C[Confirmed]
    B -- No --> D["Conflict panel<br/>Seat C1-12B was just booked"]
    D --> E[Seat map refreshes<br/>conflicting seats marked]
    E --> F{Passenger details kept}
    F --> G[Choose replacement seats]
    G --> H[Total recalculated]
    H --> A
    F --> I[Abandon checkout]
```

Rules the UI must honour:

1. State plainly that **nothing was charged** and no booking was created.
2. Keep every passenger name and age; they are re-associated by position when seats change, with a warning that names stay attached to seat order.
3. Mark the exact conflicting seats on the map, not just "some seats changed".
4. Recompute the total before re-enabling pay.
5. Offer "Choose different seats" as the primary action and "Abandon checkout" as the secondary.

Payment attempt history is visible on the booking detail as failed attempts. It is never described as a refund.

## 6. Checkout expiry and abandonment

- A quiet "Expires in 27:31" appears on passengers and payment. It is derived from `checkoutExpiresAt`, refreshed on load and on every server response.
- At zero, the page does not flip state locally; it re-fetches. The server is authoritative.
- After expiry, passengers and payment are replaced by an expired panel: "This checkout expired. No seats were held and nothing was charged." Actions: search again, view bookings.
- "Abandon checkout" asks for confirmation, calls `POST /bookings/{id}/abandon`, and returns to the schedule detail with the selection cleared.
- Abandoned checkouts appear in booking history as read-only `EXPIRED` records so the user is not confused by a missing record.

## 7. Confirmation to ticket

```mermaid
flowchart LR
    A[Payment success] --> B["/checkout/[id]/confirmation"]
    B --> C["/bookings/[id]/ticket"]
    B --> D["/bookings Bookings"]
    C --> E[Print]
```

- Confirmation is a receipt, not a dead end: reference, route, date, seats, passenger names, total, and two actions ("View ticket", "My bookings").
- Refreshing confirmation re-fetches the booking. If it is not confirmed, redirect to booking detail with a neutral notice, never a fake success.
- The ticket page is print-optimised and repeats the demo disclosure.

## 8. Cancellation

```mermaid
flowchart TD
    A["/bookings/[id]"] --> B{Cancellable?}
    B -- No --> C[Button hidden<br/>reason shown]
    B -- Yes --> D[Confirm dialog<br/>seats released, refund simulated]
    D --> E[POST cancel]
    E --> F[Cancelled panel + refund line]
    E --> G[409 not cancellable]
    G --> H[Refetch; show current state]
```

- The dialog states what will happen: seats released, ticket voided, full simulated refund, cannot be undone.
- The confirmation button is labelled "Cancel booking", not "Yes".
- Departure passed, pending, expired, or already cancelled: no cancel button, with a one-line reason.
- Cancellation is irreversible in the UI. The post-state shows the refund record and a link back to bookings.

## 9. Returning passenger: bookings and ticket

1. `/bookings` lists own bookings, newest first, with status, route, date, reference, and total.
2. Filter chips: All, Awaiting payment, Confirmed, Cancelled, Expired. Filters are URL state.
3. A pending booking older than the window is shown as expired on next fetch; the client never rewrites status.
4. Opening a booking shows detail; confirmed bookings expose the ticket and cancellation; others explain why not.
5. The ticket is reachable directly from the list for confirmed bookings.

## 10. Admin: create a schedule

```mermaid
flowchart TD
    A["/admin/schedules"] --> B["New schedule"]
    B --> C[Pick seeded train and route]
    C --> D[Set date and departure]
    D --> E[Enter fare per class and OD pair]
    E --> F[Preview inventory count]
    F --> G{Valid?}
    G -- No --> H[Field errors, nothing saved]
    G -- Yes --> I[Create + materialise inventory]
    I --> J[Schedule detail]
```

- Train and route are selects over seeded data; there is no free-text station or train creation.
- Fares are required for every class and OD pair; the form shows the expected matrix so "missing fare" is visible before submit.
- The preview states the derived inventory count ("2 coaches · 120 seats") before saving.
- Duplicate `(train, date)` returns `409 SCHEDULE_DUPLICATE` and focuses the date field.

## 11. Admin: edit a schedule and deactivate a seat

- Editable: departure time, fares, seat activation. Material changes (time) are blocked while any pending or confirmed booking exists; the form explains the lock and disables the field rather than failing at submit.
- Fare edits affect new bookings only. The form says so next to the field.
- Deactivating a seat with an active allocation returns `409 SEAT_OCCUPIED`; the row shows "Cannot deactivate — allocated to booking RT-…".
- Archiving is offered instead of deletion. There is no delete control anywhere in the admin UI.

## 12. Admin: review bookings

1. `/admin/bookings` lists all bookings with filters: status, service date, exact reference.
2. Row opens `/admin/bookings/[id]`: journey, seats, passengers, payments, refunds, ticket state, audit timeline.
3. Admin screens are read-only for payment and refund outcomes. There is no "refund" or "confirm" button.
4. Every admin screen carries the admin shell and demo disclosure.

## 13. Screen-to-API map

| Screen | Reads | Writes |
| --- | --- | --- |
| `/` | `GET /stations` | — |
| `/search` | `GET /search` | — |
| `/schedules/[id]` | `GET /schedules/{id}`, `GET /schedules/{id}/availability` | — |
| `/checkout/[id]` | `GET /bookings/{id}` | `PATCH /bookings/{id}` |
| `/checkout/[id]/payment` | `GET /bookings/{id}` | `POST /bookings/{id}/payments` |
| `/checkout/[id]/confirmation` | `GET /bookings/{id}` | — |
| `/bookings` | `GET /bookings` | — |
| `/bookings/[id]` | `GET /bookings/{id}`, `GET /bookings/{id}/ticket` | `POST /bookings/{id}/cancel`, `POST /bookings/{id}/abandon` |
| `/bookings/[id]/ticket` | `GET /bookings/{id}/ticket` | — |
| `/admin/schedules` | `GET /admin/schedules` | — |
| `/admin/schedules/new` | — | `POST /admin/schedules` |
| `/admin/schedules/[id]` | `GET /admin/schedules/{id}` | `PATCH`, archive, activate, seat patch |
| `/admin/bookings` | `GET /admin/bookings` | — |
| `/admin/bookings/[id]` | `GET /admin/bookings/{id}`, `GET …/audit` | — |

## 14. Failure paths at a glance

| Event | Screen stays | User sees | Next |
| --- | --- | --- | --- |
| Search validation | `/` | Field errors | Fix input |
| No results | `/search` | Empty state with date suggestions | Widen date |
| Session expired | current | "Signed out" banner | Sign in, return to same URL |
| Checkout create conflict | detail | Seats marked, selection kept for free seats | Reselect |
| Payment declined | payment | Failure panel, no charge | Retry |
| Payment conflict | payment | Conflict panel, details kept | New seats |
| Checkout expired | payment | Expired panel | Restart |
| Departure passed | booking detail | "Departed" chip, no actions | — |
| Schedule archived | detail | "Not bookable" notice | Back to results |
| Admin lock | editor | Disabled field + explanation | Archive or wait |
