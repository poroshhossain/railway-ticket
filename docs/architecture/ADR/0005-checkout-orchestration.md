# ADR-0005: Checkout Orchestration and Transaction Boundaries

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A5, `MODULES.md`

## Context

A hold, payment confirmation, cancellation, and expiry each affect bookings, seats, payments, and tickets. If each domain module owns its own transaction, the flow cannot be atomic. If one “booking” module imports every other module, boundaries and dependency direction collapse.

## Decision

Introduce a `checkout` application module that:

- Owns the transaction boundary for passenger write commands.
- Coordinates `bookings`, `inventory`, `payments`, `ticketing`, and `catalogue`.
- Stores idempotency records for hold, payment, cancellation, and release commands.
- Exposes the checkout read model used by the passenger UI.

Domain modules remain focused:

- `bookings` owns lifecycle state, passengers, total, and expiry.
- `inventory` owns seats and active allocations.
- `payments` owns payment attempts and refunds.
- `ticketing` owns immutable tickets and references.
- `catalogue` owns schedules, classes, and fares.

`backoffice` owns the transaction boundary for administrator commands. Domain services assume an active transaction and never commit independently.

## Consequences

**Positive**

- The cross-module flow is atomic and explicit.
- No domain module needs a circular dependency on another.
- Idempotency and lock ordering live in one place.
- The checkout orchestration is the primary target for concurrency tests.

**Negative**

- `checkout` is a critical, relatively large application service.
- Its tests must cover all module combinations and failure paths.
- There is no event-driven decoupling; a change in a downstream module can affect checkout.

## Alternatives Considered

- **Fat booking service:** simpler initially, but couples booking state to payments, tickets, and inventory.
- **Domain events/outbox:** rejected; adds infrastructure and eventual consistency for no MVP benefit.
- **One transaction per module:** rejected; cannot satisfy atomic confirmation and cancellation.
- **Saga/compensation:** rejected; unnecessary for a single database.

## Approval

Pending. The exact service signatures and idempotency schema belong to implementation.
