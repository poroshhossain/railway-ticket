# ADR-0003: PostgreSQL Inventory and Concurrency Model

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A3, `MODULES.md` §6

## Context

Seat allocation must be correct under concurrent holds, payment confirmation, expiry, cancellation, seat deactivation, and admin schedule edits. The domain requires one active allocation per schedule seat and all-or-nothing seat selection.

## Decision

Use PostgreSQL as the system of record and enforce correctness with:

- One transaction per write command.
- A schedule-row `SELECT ... FOR UPDATE` lock at the start of every inventory mutation for that schedule.
- Booking and seat row locks in the fixed order described in `MODULES.md` §6.
- A partial unique index on active seat allocations as a database backstop.
- The default PostgreSQL isolation level plus explicit row locks; do not rely on `SERIALIZABLE` retries as the primary strategy.
- Database clock time for critical expiry and departure comparisons.
- Availability derived from active allocations; no editable “available” flag.
- No Redis or in-memory distributed lock.

## Consequences

**Positive**

- The per-schedule lock serialises holds, confirmation, cancellation, expiry, and admin edits for one schedule.
- Correctness is easy to reason about and to test.
- The unique index catches allocation bugs even if application logic regresses.
- No extra locking infrastructure is required.

**Negative**

- All bookings for one schedule contend on one row.
- Throughput is lower than seat-level or optimistic allocation.
- Long-running transactions can block a schedule.
- The design should be revisited if load testing shows a real bottleneck.

## Alternatives Considered

- **Seat-level locks only:** higher concurrency, more deadlock and ordering complexity.
- **Optimistic concurrency:** good for low contention, but conflict handling complicates the checkout flow.
- **PostgreSQL advisory locks:** workable but operationally less obvious than row locks.
- **Redis locks:** rejected; adds infrastructure and a second source of truth.
- **Serializable isolation only:** rejected; retry handling would complicate every command.

## Approval

Pending. The exact index and lock statements belong to implementation, not this decision record.
