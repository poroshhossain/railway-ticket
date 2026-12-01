# ADR-0004: Server-Rendered UI and Django Admin Backoffice

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A4, `TECH_STACK.md`

## Context

The passenger journey needs accessible search, a seat map, checkout, a ticket view, and cancellation. The administrator needs schedule, fare, seat, and booking oversight. The MVP does not need a public API or a rich client application.

## Decision

- Render passenger pages with Django templates.
- Use HTMX for partial updates and a small amount of vanilla JavaScript for seat-selection count.
- Use a small custom CSS system with responsive layout, visible focus, and semantic HTML.
- Use a customised Django admin for the backoffice.
- Enforce permissions, readonly fields, archive-instead-of-delete, and material-change locks through admin adapters and `backoffice` services.
- Do not build a React/Vue SPA, a public REST/GraphQL API, or a separate admin frontend in the MVP.

## Consequences

**Positive**

- Pages work without a client-side router or hydration.
- Forms, labels, tables, and error messages are straightforward to make accessible.
- The backoffice is delivered quickly with Django’s permission model.
- One rendering model and one deployment surface.

**Negative**

- The seat map and dynamic summaries need careful HTMX and CSS design.
- Django admin’s UX is generic and may need targeted customisation.
- A future mobile or partner client would require a separate API decision.
- Rich interactions may feel less fluid than an SPA.

## Alternatives Considered

- **React/Vue SPA:** rejected; adds build, API, auth, and state-management complexity.
- **Next.js full-stack:** viable, but duplicates capabilities Django provides and adds serverless transaction concerns.
- **Django admin for the passenger UI:** rejected; unsuitable for the booking journey.
- **Django REST Framework plus separate frontend:** deferred until a real client requirement exists.

## Approval

Pending. This ADR does not approve visual design or copy; those follow the product documentation.
