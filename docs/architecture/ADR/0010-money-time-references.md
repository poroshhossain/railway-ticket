# ADR-0010: Money, Time, and Reference Conventions

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A10, D6, D11, D14

## Context

The domain uses BDT, server-calculated fares, UTC storage, `Asia/Dhaka` display, strict expiry and departure boundaries, fixed booking totals, and non-sequential booking references.

## Decision

### Money

- Store money as integer BDT minor units.
- Never store or calculate money with floating point.
- Calculate the booking total on the server from the fare snapshot at hold creation.
- Do not accept a client-supplied price.
- Keep refunds equal to the stored booking total, with no cancellation fee.

### Time

- Store timestamps in UTC.
- Display business dates and times in `Asia/Dhaka`.
- Use the database clock for critical expiry and departure comparisons inside transactions.
- Apply `now >= expiresAt` for expiry and `now < departure` for cancellation.
- Represent “departed” as a derived label, not a new booking state.

### References

- Issue the booking reference only on confirmation.
- Use a random, non-sequential, human-readable reference with a database uniqueness constraint and retry on collision.
- Never expose an internal sequential database identifier as the booking reference.
- Keep ticket snapshots immutable after issuance.

## Consequences

**Positive**

- Exact money arithmetic and deterministic totals.
- Clear timezone and boundary behavior.
- No enumeration of bookings through sequential references.
- Ticket and refund values remain stable after fare changes.

**Negative**

- Formatting code must convert minor units for display.
- Random reference generation needs collision handling.
- Database-clock calls are less convenient than application-clock calls.
- The chosen reference alphabet and length must be documented at implementation.

## Alternatives Considered

- **Decimal money:** workable, but integer minor units are simpler and exact.
- **Floating-point money:** rejected; rounding errors.
- **UUID as the customer reference:** unique but unfriendly to read or print.
- **Sequential reference:** rejected; exposes volume and enables enumeration.
- **Application-clock-only boundaries:** rejected; database time is a stronger authority for transactional checks.

## Approval

Pending. The exact reference format and display formatter require confirmation.
