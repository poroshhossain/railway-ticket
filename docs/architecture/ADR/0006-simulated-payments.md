# ADR-0006: Simulated Payments and No External Integrations

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A6, D3

## Context

The product requires a payment step that can demonstrate success and failure without collecting card data or moving money. The demo must not imply a real payment provider or railway integration.

## Decision

- Define a small in-process `PaymentGateway` boundary.
- Implement only `SimulatedPaymentGateway`, with explicit success and failure outcomes.
- Record every attempt as `INITIATED`, `SUCCEEDED`, `FAILED`, or `VOIDED`.
- Never collect card, bank, or wallet details.
- Never call a real payment provider.
- Void and reverse a simulated success that arrives at or after hold expiry or departure.
- Keep the adapter boundary ready for a future approved integration, but do not build one.
- Do not add email, SMS, railway data, analytics, or external identity integrations in the MVP.

## Consequences

**Positive**

- The demo is safe, deterministic, and testable.
- Failure, delay, duplicate, and late-success paths can be exercised without a provider.
- No financial compliance or secret management burden.
- The product’s demo disclosure remains truthful.

**Negative**

- The project does not demonstrate a real provider integration.
- A future real adapter would require a new approved decision, webhook handling, and reconciliation.
- The simulated adapter must be clearly labelled in every UI path.

## Alternatives Considered

- **Stripe test mode or another sandbox:** rejected; adds an external dependency and still does not move real money.
- **Local mock HTTP server:** rejected; simulates network complexity without adding domain value.
- **No failure path:** rejected; the product requires demonstrable failure and retry behaviour.

## Approval

Pending. The exact adapter interface and UI controls belong to implementation.
