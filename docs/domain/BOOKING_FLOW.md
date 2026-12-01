# Booking Flow

**Status:** Draft v0.2 — domain flow. Uses proposed defaults D9–D17; see `BUSINESS_RULES.md` §12. Those decisions remain unapproved.

**Change note (v0.2):** the ten-minute seat hold is removed. Checkout reserves nothing and seats are allocated inside the payment transaction.

## 1. Actors and Preconditions

- **Guest:** may search and inspect schedules.
- **Passenger:** must be authenticated to start a checkout, pay, view a ticket, or cancel.
- **System:** owns availability, pricing, allocation, state transitions, and authorization.
- **Administrator:** manages schedules and views bookings; not part of the passenger checkout flow.

A checkout cannot be created for an archived schedule, a departed schedule, an inactive seat, a seat label that is not in the class, a seat that is already booked, or more than six seats.

## 2. Happy Path

1. The guest searches by origin, destination, and date.
2. The guest opens a schedule and reviews classes, fares, and the seat map.
3. The passenger signs in or registers.
4. The passenger selects one to six seats in one class and starts a checkout.
5. The system creates a `PENDING_PAYMENT` booking recording the requested seats, the fare snapshot, and the fixed total. **No seat is allocated and nothing is reserved.**
6. The passenger enters a name and age for every seat.
7. The passenger reviews the fixed server-calculated total.
8. The passenger initiates the simulated payment and chooses the successful outcome.
9. The system, in **one transaction**:
   - revalidates that the booking is still pending, not abandoned, and before departure;
   - revalidates that every requested seat is still active and unallocated;
   - allocates the seats;
   - confirms the booking and issues a unique reference;
   - records the captured payment;
   - issues the ticket.
10. The passenger views or prints the ticket.
11. The passenger may later cancel before departure.

If step 9 finds any seat unavailable, the transaction aborts, no money is captured, and the passenger returns to the refreshed seat map.

## 3. Flow Diagram

```mermaid
flowchart TD
    A[Guest searches] --> B[Results and schedule detail]
    B --> C{Authenticated?}
    C -- No --> D[Sign in or register]
    D --> E[Select 1-6 seats in one class]
    C -- Yes --> E
    E --> F[Create PENDING_PAYMENT checkout<br/>nothing allocated]
    F --> G[Enter passenger details]
    G --> H[Review fixed BDT total]
    H --> I[Simulated payment]
    I -- Simulated failure --> J[Attempt FAILED<br/>stay pending, retry or change seats]
    J --> I
    I -- Success, seats available --> K[One transaction:<br/>allocate + confirm + capture + ticket]
    I -- Success, seat taken --> L[Attempt FAILED / SEAT_UNAVAILABLE<br/>no capture]
    L --> M[Refresh seat map, details kept<br/>pick again or abandon]
    M --> I
    K --> N[Ticket view]
    N --> O{Cancel before departure?}
    O -- Yes --> P[CANCELLED + release seats + simulated refund]
    O -- No --> Q[Remain CONFIRMED]
    F -. 30 min without success .-> R[EXPIRED / ABANDONED_TIMEOUT<br/>no inventory effect]
```

## 4. Payment Outcomes

| Outcome | Checkout | Booking result | Ticket | Seats | Money |
| --- | --- | --- | --- | --- | --- |
| Success, all requested seats available | Active | `CONFIRMED` | Issued | Allocated | Simulated capture |
| Success, at least one seat taken or inactive | Active | Remains `PENDING_PAYMENT` | None | None allocated | Not captured; attempt `FAILED` / `SEAT_UNAVAILABLE` |
| Simulated failure | Active | Remains `PENDING_PAYMENT` | None | None allocated | None; retry allowed |
| Success after the 30-minute window | Abandoned | `EXPIRED` | None | None allocated | Not captured |
| Success at or after departure | Invalid | `EXPIRED` | None | None allocated | Not captured |
| Duplicate success | Unchanged | Original confirmed result returned | Original ticket | Already allocated | No second capture |
| Client-supplied total differs from the server total | Active | Rejected; stays pending | None | None allocated | Not captured |

The simulated adapter is synchronous, so allocation, capture, confirmation, and ticketing commit together. There is no “paid but seatless” state to reconcile.

## 5. Failure, Retry, and Abandonment

- A failed payment creates a failed attempt and leaves the booking pending. Nothing is captured.
- The passenger may retry any number of times within the checkout window. Each retry is a new payment attempt.
- Because nothing is allocated, the passenger may also change seats or passenger details before a successful payment. A changed selection recomputes the fixed total.
- A checkout is abandoned 30 minutes after creation without a successful payment. The booking becomes `EXPIRED` with reason `ABANDONED_TIMEOUT`; no seats are released because none were held.
- The passenger may explicitly abandon a checkout, producing `EXPIRED` with reason `ABANDONED`. This is not a cancellation and creates no refund.
- A failed payment is never presented as a refund. Only a cancellation of a captured, confirmed booking creates a refund.
- Refresh, retry, sign-out, or a closed browser does not extend the checkout window.

## 6. Cancellation Flow

1. The owner opens a `CONFIRMED` booking before departure.
2. The passenger confirms cancellation.
3. The system atomically:
   - moves the booking to `CANCELLED`;
   - releases every seat;
   - voids the ticket;
   - creates one simulated refund for the full booking total.
4. Repeated cancellation returns the existing result and creates no second refund.
5. Cancellation is rejected for pending, expired, already-cancelled, or departed bookings.
6. Partial cancellation, seat-level cancellation, and cancellation after departure are not supported.

## 7. Authoritative Checkpoints

| Step | What the server verifies |
| --- | --- |
| Search | Valid distinct stations, local date not in the past, active schedules, availability snapshot |
| Checkout | Authentication, active schedule, future departure, valid class, 1–6 seat labels in that class, seat labels distinct, idempotency |
| Passenger details | One valid passenger per requested seat; no prohibited fields |
| Payment | Booking pending, not abandoned, departure not passed, details complete, total matches server calculation, no existing confirmation |
| Confirmation | Atomic transaction: seats still active and unallocated, booking still pending; allocation, capture, reference, and ticket commit together |
| Seat conflict | Transaction aborts; attempt recorded as `FAILED`; no capture; booking remains pending |
| Cancellation | Owner, `CONFIRMED`, `now < departure`, no existing refund; atomic release and refund |
| Ticket view | Owner or administrator; ticket is issued and not voided |
| Admin schedule edit | Material-change lock, seat allocation conflicts, fare and time validation |

## 8. Duplicate and Concurrent Requests

- **Duplicate checkout:** return the original checkout; do not create a second booking.
- **Duplicate payment:** return the original payment outcome; do not confirm or capture twice.
- **Duplicate cancellation:** return the original cancellation and refund; do not refund twice.
- **Two payments for the same seat:** exactly one active allocation can win; the loser fails without capture.
- **Two payments for the same booking:** one confirms; the other returns the confirmed result.
- **Payment vs seat deactivation:** one operation wins. If deactivation wins, the payment fails without capture.
- **Payment vs departure:** a payment at or after departure is rejected before capture and the booking expires.
- **Admin deactivation vs checkout:** a checkout may record a seat that is later deactivated; the payment then fails without capture.
- **Archive vs checkout:** archive blocks new checkouts; a checkout created first may complete within its window.
- **Material edit vs checkout:** one wins. A material edit is rejected while any pending or confirmed booking exists.

## 9. Out of Flow

The following are not part of v1: round trips, multi-leg journeys, intermediate stops, group bookings above six, waiting lists, seat preferences, partial cancellation, ticket transfer, real payment, email/SMS notification, QR/PDF tickets, schedule mass-cancellation, and **temporary seat holds** (deferred; see D16).
