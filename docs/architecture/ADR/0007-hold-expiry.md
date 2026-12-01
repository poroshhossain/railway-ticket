# ADR-0007: Lazy Expiry Plus Scheduled Cleanup

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A7, D9, D15

## Context

Holds must expire at the earlier of ten minutes and departure. Expiry must remain correct if a background job fails, restarts, or runs late. The MVP should avoid a queue and worker fleet.

## Decision

- Treat a hold as expired whenever `now >= expiresAt`, including when cleanup has not yet persisted the change.
- Revalidate expiry on every authoritative operation that touches the booking, seats, payment, or cancellation.
- Run a platform-scheduled management command every minute to expire due bookings in small batches.
- Make expiry idempotent.
- Use the database clock for critical comparisons inside the transaction.
- Do not add Celery, Redis, or a separate worker service for expiry.

## Consequences

**Positive**

- Correctness does not depend on the scheduler.
- No queue or worker infrastructure.
- Restarts and missed cron runs do not create bookable seats.
- The cleanup command is simple to test and operate.

**Negative**

- Stale pending rows may remain until the next cleanup.
- The cron job must be monitored.
- Lazy checks add work to read/write paths.
- The scheduler is a deployment dependency, even though it is not the source of correctness.

## Alternatives Considered

- **Cron only:** rejected; a missed job would leave seats unavailable and holds usable past expiry.
- **Database-native scheduler:** viable but adds provider-specific operations.
- **Celery/Redis:** rejected; excessive infrastructure for the MVP.
- **Redis TTL only:** rejected; the database remains the source of truth and Redis would add a second state store.

## Approval

Pending. Batch size, command name, and schedule cadence are implementation details.
