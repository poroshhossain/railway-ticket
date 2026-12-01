# State Transitions

**Status:** Draft v0.2 — domain state model. Proposed defaults D9–D17 must be approved before implementation.

**Change note (v0.2):** `HELD` is removed from the seat model and `VOIDED` from the payment model. Seats are allocated only inside a successful payment transaction.

## 1. Booking States

The MVP has four booking states: `PENDING_PAYMENT`, `CONFIRMED`, `CANCELLED`, and `EXPIRED`. `PENDING_PAYMENT` means “checkout started, nothing allocated”. There is no `COMPLETED` state. A confirmed booking whose departure has passed is still `CONFIRMED`; “departed” is a derived label. *(Proposed default D14.)*

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: checkout started, nothing allocated
    PENDING_PAYMENT --> CONFIRMED: payment success, seats allocated
    PENDING_PAYMENT --> EXPIRED: abandoned, timed out, or departure
    CONFIRMED --> CANCELLED: owner cancels before departure
    CANCELLED --> [*]
    EXPIRED --> [*]
```

## 2. Booking Transition Table

| From | Event | Guard | To | Required side effects |
| --- | --- | --- | --- | --- |
| — | Checkout started | Authenticated owner; active schedule; departure in future; 1–6 distinct seat labels in one class; seats exist, are active, and are currently unallocated | `PENDING_PAYMENT` | Create booking with requested seats, fare snapshot, and fixed total; no allocation, no capture, no ticket, no reference |
| `PENDING_PAYMENT` | Payment success | Details complete; `now < createdAt + 30 min`; `now < departure`; every seat still active and unallocated; total matches | `CONFIRMED` | Allocate all seats; set booking status and reference; record captured payment; issue ticket; commit atomically |
| `PENDING_PAYMENT` | Payment success but allocation fails | Any requested seat allocated, inactive, or invalidated | `PENDING_PAYMENT` | No allocation; no capture; attempt recorded as `FAILED` with reason; passenger may retry or change selection |
| `PENDING_PAYMENT` | Selection changed | Booking pending; no successful payment | `PENDING_PAYMENT` | Replace requested seats; recompute and re-fix total; no allocation either way |
| `PENDING_PAYMENT` | Checkout timeout | `now >= createdAt + 30 min` | `EXPIRED` | Reason `ABANDONED_TIMEOUT`; no seats to release; no capture; no ticket |
| `PENDING_PAYMENT` | Owner abandons | Owner; still pending | `EXPIRED` | Reason `ABANDONED`; no capture; no refund |
| `PENDING_PAYMENT` | Departure reached | `now >= departure` | `EXPIRED` | Reason `DEPARTED`; further payment rejected |
| `CONFIRMED` | Owner cancels | Owner; `now < departure` | `CANCELLED` | Void ticket; release all seats; create one full simulated refund |
| `CONFIRMED` | Duplicate payment or confirmation | Already confirmed | `CONFIRMED` | Return existing result; no new capture, reference, or ticket |
| `CANCELLED` | Duplicate cancellation | Already cancelled | `CANCELLED` | Return existing result; no second refund |
| `EXPIRED` | Duplicate abandonment or payment | Already expired | `EXPIRED` | No-op; payment rejected before capture |
| Any terminal state | Invalid transition | Attribute change, re-payment, cancellation, or revival | Rejected | No side effects |

Invalid examples: `PENDING_PAYMENT → CANCELLED` (abandon instead), `CONFIRMED → EXPIRED`, `CANCELLED → CONFIRMED`, `EXPIRED → CONFIRMED`, and any change after departure.

## 3. Payment Attempt States

Payment attempts are separate from booking states. There is no `VOIDED` state because capture never occurs without allocation.

| From | Event | Guard | To | Required side effects |
| --- | --- | --- | --- | --- |
| — | Payment initiated | Booking pending; not abandoned; departure in future; details complete; no existing confirmation | `INITIATED` | Record attempt with its total and idempotency key |
| `INITIATED` | Simulated success, seats available | Booking still pending; `now < createdAt + 30 min`; `now < departure`; all seats allocatable; total matches | `SUCCEEDED` | Allocate seats, confirm booking, issue reference and ticket, in one transaction |
| `INITIATED` | Simulated failure | Booking still pending | `FAILED` | No capture; booking remains pending; retry allowed |
| `INITIATED` | Seat no longer available | Allocation conflicts or seat inactive | `FAILED` | Reason `SEAT_UNAVAILABLE`; no capture; booking remains pending |
| `INITIATED` | Checkout abandoned or departure reached | `now >= createdAt + 30 min` or `now >= departure` | `FAILED` | Reason `CHECKOUT_CLOSED`; no capture; booking `EXPIRED` |
| `INITIATED` | Total mismatch | Submitted or stale total differs from server total | `FAILED` | Reason `TOTAL_MISMATCH`; no capture |
| `FAILED` | New retry | Checkout still open | New `INITIATED` attempt | Prior failure remains terminal for that attempt |
| `SUCCEEDED` | Duplicate callback/request | Attempt already successful | `SUCCEEDED` | Return original result; no duplicate confirmation or capture |

Invariants:

- A `SUCCEEDED` payment attempt exists only with a `CONFIRMED` booking and an active allocation for every requested seat.
- A `CONFIRMED` booking has at least one `SUCCEEDED` attempt and exactly one ticket.
- A `FAILED` attempt never captured money and never produced a ticket.
- No state represents “captured but unallocated”, because capture and allocation commit together.
- Conflicting outcomes from the simulated adapter are not expected. If they occur, the first committed terminal outcome is authoritative and the anomaly is logged.

## 4. Schedule States

| From | Event | Guard | To | Effects |
| --- | --- | --- | --- | --- |
| — | Admin creates schedule | Valid route/train, arrival after departure, valid classes/fares/seats | `ACTIVE` | Schedule becomes searchable if departure is future |
| `ACTIVE` | Admin archives | No restriction for archiving | `ARCHIVED` | Excluded from search; no new checkouts; existing bookings and tickets remain valid |
| `ARCHIVED` | Admin reactivates | Departure in future; material-change rules satisfied | `ACTIVE` | Searchable and open to new checkouts again |
| `ACTIVE` | Departure passes | Clock reaches departure | `ACTIVE` (derived non-bookable) | No state change; excluded from future booking |
| `ACTIVE` / `ARCHIVED` | Admin attempts material edit with active bookings | Any `PENDING_PAYMENT` or `CONFIRMED` booking exists | Rejected | Material fields remain locked |
| `ACTIVE` / `ARCHIVED` | Admin attempts hard delete with any booking | Any booking references the schedule | Rejected | Archive instead |
| `ACTIVE` / `ARCHIVED` | Admin cancels schedule with confirmed bookings | — | Not supported | *(Proposed default D13.)* |

Material fields are route, train, departure, arrival, and seat labels. Fare and new-seat additions are non-material and remain editable under the snapshot rules.

## 5. Seat Allocation States

| From | Event | Guard | To |
| --- | --- | --- | --- |
| `AVAILABLE` | Payment allocates | Booking confirms in the same transaction; seat active | `BOOKED` |
| `BOOKED` | Booking cancelled | Cancellation commits | `AVAILABLE` |
| `AVAILABLE` | Admin deactivates | No active allocation | `INACTIVE` |
| `INACTIVE` | Admin reactivates | Seat label remains unique | `AVAILABLE` |
| `BOOKED` | Admin attempts deactivation | Active allocation exists | Rejected |
| `INACTIVE` | Checkout or payment attempts to use it | Seat not sellable | Rejected |

There is no `HELD` state in v1. Availability is counted from active, non-inactive seats, and a seat is never merely “reserved for checkout”.

## 6. Ticket and Refund States

| Object | From | Event | To | Rules |
| --- | --- | --- | --- | --- |
| Ticket | — | Booking confirms | `ISSUED` | One immutable snapshot per booking |
| Ticket | `ISSUED` | Booking cancels | `VOIDED` | No reissue in the MVP |
| Ticket | — | Failed payment or abandonment | No ticket | Never created |
| Refund | — | Confirmed booking cancels | `SIMULATED_COMPLETED` | Full booking total; one per cancellation |
| Refund | `SIMULATED_COMPLETED` | Duplicate cancellation | `SIMULATED_COMPLETED` | Return existing; no second refund |
| Refund | — | Failed payment attempt | Not a refund | No capture occurred, so there is nothing to reverse |

## 7. Concurrency Rules for Transitions

1. Every transition that changes seats, payment, ticket, refund, or booking state is transactional.
2. Seat allocations are protected by a uniqueness rule: at most one active allocation per schedule seat.
3. **Two payments for one seat:** the allocation insert decides the winner; the loser's transaction aborts and is recorded as `FAILED` with no capture.
4. **Two payments for one booking:** confirmation is a compare-and-set on `PENDING_PAYMENT`; exactly one succeeds, the other returns the confirmed result.
5. **Confirmation vs seat deactivation:** both target the same seat. One wins; if deactivation wins, the payment fails without capture.
6. **Confirmation vs departure:** a payment at or after departure is rejected before any allocation or capture.
7. **Cancellation vs cancellation:** one request transitions to `CANCELLED`; the other returns the existing result and refund.
8. **Cancellation vs payment:** cancellation is invalid while pending. If payment confirms first, the passenger may request cancellation again; if cancellation sees a pending booking, it is rejected.
9. **Archive vs checkout:** archive stops new checkouts. A checkout committed before archive may complete within its window. *(Proposed default D15.)*
10. **Duplicate commands:** checkout, payment, and cancellation commands are idempotent. Repeats return the original result rather than creating a second booking, capture, ticket, or refund.
11. **Reference generation:** a collision retries the transaction; only one unique reference is issued.

## 8. Derived Conditions

These are not stored booking states:

- **Abandoned:** a pending booking with `now >= createdAt + 30 minutes`.
- **Departed:** a confirmed booking with `now >= departure`.
- **Bookable schedule:** `ACTIVE`, departure in the future, at least one available seat.
- **Cancellable booking:** `CONFIRMED` and `now < departure`.
- **Sold-out class:** no available seats.
- **Active schedule:** not archived; a departed active schedule is still not bookable.

## 9. State Invariants

1. A booking is in exactly one of the four states.
2. A pending booking has a requested seat selection, a fixed total, no allocation, no capture, and no ticket.
3. A confirmed booking has an allocation for every seat, one successful payment, and one issued ticket.
4. Cancelled and expired bookings have no active seat allocations.
5. A ticket is never issued for a non-confirmed booking.
6. A refund is never created for a non-cancelled booking.
7. A failed payment is never presented as a refund.
8. No payment captures money without allocating seats in the same transaction.
9. A material schedule edit never occurs while pending or confirmed bookings reference the schedule.
10. A seat is never allocated to two bookings for the same schedule.
11. No transition after departure changes a confirmed booking into another state.
