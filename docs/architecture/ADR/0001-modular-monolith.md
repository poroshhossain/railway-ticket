# ADR-0001: Modular Monolith

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A1, `ARCHITECTURE.md`, `MODULES.md`

## Context

The booking domain requires atomic coordination between bookings, seats, payments, and tickets. The MVP is a portfolio demo with a small expected load, one team, and no independent scaling requirement. Adding network boundaries would turn local transaction failures into distributed-systems problems.

## Decision

Use a modular monolith:

- One Django deployable, one PostgreSQL database, one web process.
- Modules are Django apps with public services and read selectors.
- Cross-module calls are in-process function calls.
- One database transaction covers each write command.
- No microservices, message broker, event sourcing, or distributed saga.
- Module boundaries are enforced by ownership, import direction, and tests, not by network calls.

## Consequences

**Positive**

- Seat allocation, confirmation, expiry, and cancellation can commit atomically.
- One deployment, one migration path, and one set of logs.
- Integration and concurrency tests run against a realistic single database.
- Refactoring module boundaries is cheaper than extracting services prematurely.

**Negative**

- Modules can drift into a tangled monolith without discipline.
- The whole application scales together.
- A module cannot be deployed independently.
- The schedule-level lock and single instance limit throughput.

## Alternatives Considered

- **Microservices:** rejected; too much operational and consistency overhead for this scope.
- **Serverless functions:** rejected; transaction and connection management add complexity without a demonstrated need.
- **Unstructured monolith:** rejected; explicit module ownership is needed to keep the domain understandable.

## Approval

Pending. Implementation must not begin until A1 and the product/domain decisions are approved.
