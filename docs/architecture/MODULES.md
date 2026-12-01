# Modules and Boundaries

**Status:** Proposed v0.1 — pending approval as A1 and A5. This document defines module ownership, public interfaces, and the dependency direction for the modular monolith.

## 1. Module Map

| Module | Type | Owns | Public interface | Depends on |
| --- | --- | --- | --- | --- |
| `shared` | Primitives | None | Money, UTC/Asia-Dhaka time helpers, identifiers, domain errors, request context, logging | None |
| `accounts` | Domain | User | Register passenger, authenticate, require role, load user | `shared` |
| `catalogue` | Domain | Station, Route, Train, Schedule, ScheduleClass, Fare | Station/route/train lookup, schedule/class lookup, schedule validation, schedule create/update/archive/reactivate, schedule lock | `accounts`, `shared` |
| `inventory` | Domain | Seat, SeatAllocation | Availability, allocate hold, assert held, confirm booked, release, deactivate/reactivate seat, booking seat lookup | `bookings`, `catalogue`, `shared` |
| `bookings` | Domain | Booking, Passenger, BookingStatusTransition | Create pending booking, update passengers, confirm/cancel/expire state, booking lookup, passenger history, booking lock | `accounts`, `catalogue`, `shared` |
| `payments` | Domain | PaymentAttempt, Refund | Initiate attempt, record outcome, record refund, attempt lookup | `bookings`, `shared` |
| `ticketing` | Domain | Ticket | Issue ticket and reference, void ticket, ticket lookup | `bookings`, `inventory`, `catalogue`, `shared` |
| `checkout` | Application | IdempotencyRecord | Create hold, save passengers, pay, release hold, cancel booking, expire due bookings, checkout read model | `bookings`, `inventory`, `payments`, `ticketing`, `catalogue`, `shared` |
| `discovery` | Read model | None | Search journeys, schedule detail with availability | `catalogue`, `inventory`, `shared` |
| `backoffice` | Application / admin | None | Admin schedule/seat commands, booking oversight queries, Django admin adapters | `catalogue`, `inventory`, `bookings`, `payments`, `ticketing`, `accounts`, `shared` |
| Web / UI | Adapter | None | Django URLs, views, forms, templates, HTMX fragments | `checkout`, `discovery`, `backoffice`, `accounts`, `shared` |

`checkout` and `backoffice` are application modules, not domain aggregates. They coordinate domain modules but do not become owners of booking, seat, payment, or ticket state.

## 2. Dependency Direction

```mermaid
flowchart TD
    Web[Web / UI] --> Checkout
    Web --> Discovery
    Web --> Backoffice
    Web --> Accounts

    Checkout --> Bookings
    Checkout --> Inventory
    Checkout --> Payments
    Checkout --> Ticketing
    Checkout --> Catalogue

    Discovery --> Catalogue
    Discovery --> Inventory

    Backoffice --> Catalogue
    Backoffice --> Inventory
    Backoffice --> Bookings
    Backoffice --> Payments
    Backoffice --> Ticketing

    Ticketing --> Inventory
    Ticketing --> Bookings
    Inventory --> Bookings
    Inventory --> Catalogue
    Payments --> Bookings
    Bookings --> Catalogue
    Bookings --> Accounts
    Catalogue --> Accounts
    Accounts --> Shared
```

The graph is acyclic. `shared` is a leaf. No module imports `checkout`, `discovery`, or `backoffice` from below; those are top-level composition modules.

## 3. Boundary Rules

1. **Table ownership.** Each module owns its tables, migrations, and write model. Cross-module code does not write another module’s tables directly.
2. **Public services for writes.** Cross-module writes go through named service functions that validate their inputs and enforce module rules.
3. **Selectors for reads.** Cross-module reads go through public selector functions. `discovery` and `backoffice` may compose read-only data from several modules; they never write through those reads.
4. **No ORM leakage.** Public interfaces accept and return identifiers or small DTOs. Do not pass a module’s queryset or model instance across a boundary.
5. **Transaction ownership.** `checkout` and `backoffice` own transaction boundaries. Domain services assume an active transaction and never commit independently.
6. **No domain events.** The MVP uses explicit in-process calls. There is no event bus, outbox, or saga.
7. **No circular dependencies.** The dependency graph above is enforced by review and import checks.
8. **Shared is small.** `shared` contains only cross-cutting primitives. It is not a dumping ground for helpers that belong to a module.
9. **Admin is an adapter.** Django admin classes call `backoffice` services or module services; they do not bypass validation or write models directly.
10. **Tests follow boundaries.** Each module tests its own rules; cross-module integration and concurrency tests live at the application boundary.

## 4. Data Ownership

| Data | Owner | Notes |
| --- | --- | --- |
| User, role, password hash, session | `accounts` | Email is the login identity; administrators are seeded |
| Station, route, train | `catalogue` | Synthetic seed data; no operator claims |
| Schedule, class, fare | `catalogue` | Departure/arrival, active/archived state, fare in minor units |
| Seat label and active state | `inventory` | Seat labels are unique within a schedule class |
| Seat allocation | `inventory` | Active allocation is `HELD` or `BOOKED`; unique per schedule seat |
| Booking, passenger | `bookings` | Booking stores seat count, fare snapshot, total, status, and expiry |
| Booking status transition | `bookings` | Audit trail with timestamps |
| Payment attempt, refund | `payments` | Simulated outcomes only; no real money |
| Ticket and booking reference | `ticketing` | Immutable snapshot; one ticket per confirmed booking |
| Idempotency record | `checkout` | Scoped by passenger, operation, and client key |

`bookings` stores the seat count and the fixed fare total, but not the seat list. Seat labels and allocations belong to `inventory`. `ticketing` reads the booking and inventory snapshot at issuance and stores its own immutable copy.

## 5. Key Write Flows

### Create hold

1. `checkout` validates the schedule and class through `catalogue`.
2. It locks the schedule row.
3. It rejects a second active pending hold for the same passenger and schedule; an exact replay returns the existing hold.
4. It asks `bookings` to create a `PENDING_PAYMENT` booking with the fixed total and expiry.
5. It asks `inventory` to allocate the requested seats to that booking.
6. If any seat is unavailable, the transaction rolls back and no booking exists.

### Confirm payment

1. `checkout` locks the schedule and booking.
2. It asks `inventory` to assert that every seat is still held by this booking.
3. It asks `payments` to record the simulated success.
4. It asks `bookings` to move to `CONFIRMED`.
5. It asks `inventory` to mark the seats `BOOKED`.
6. It asks `ticketing` to issue the reference and ticket.
7. All steps commit together. A late success after expiry is voided instead.

### Cancel booking

1. `checkout` locks the schedule and booking.
2. It asks `bookings` to move to `CANCELLED` after checking owner and departure.
3. It asks `inventory` to release all seats.
4. It asks `ticketing` to void the ticket.
5. It asks `payments` to record one simulated refund.
6. Repeats return the existing result and never create a second refund.

### Expire hold

1. Lazy checks and the scheduled command call `checkout`.
2. It locks the schedule and booking.
3. It asks `bookings` to move to `EXPIRED` and `inventory` to release the seats.
4. A later payment success is recorded as voided, not confirmed.

### Admin schedule or seat change

1. `backoffice` locks the schedule.
2. It checks for active pending or confirmed bookings.
3. Material changes are rejected while active bookings exist.
4. Seat deactivation rejects held or booked seats.
5. Archive blocks new holds but preserves existing holds, bookings, and tickets; there is no administrator mass cancellation.
6. `catalogue` or `inventory` applies the validated change in the same transaction.

## 6. Lock Order

All write paths use the same order to avoid deadlocks:

1. Schedule row.
2. Booking row.
3. Seat rows in ascending identifier order.
4. Payment attempt.
5. Ticket.

The schedule-level lock serialises inventory mutations for one schedule. This is a deliberate simplicity and correctness trade-off for the demo. The unique partial index on active allocations remains a database backstop.

## 7. Module Interaction Rules

- `bookings` does not know about payments, tickets, or seat labels. It owns lifecycle state, passengers, total, and expiry.
- `inventory` references bookings for allocation integrity but does not own booking state.
- `payments` records attempts and refunds; it never decides whether a booking is confirmed.
- `ticketing` never creates a ticket unless `checkout` has confirmed the booking in the same transaction.
- `discovery` is read-only and never reserves a seat.
- `backoffice` cannot change payment outcomes, create manual refunds, or edit confirmed ticket data.
- Web views and forms are thin adapters; business decisions live in application or domain services.

## 8. What Is Deliberately Not Split

- No separate inventory service or payment service.
- No event bus between booking and ticketing.
- No read database or CQRS projection store.
- No shared “common” models across modules.
- No generic repository layer over the Django ORM.
- No plugin system or abstract base classes for future providers.

These would add abstraction without solving an MVP problem. If a real integration or scale requirement appears, it can be introduced behind an approved ADR.
