# ADR-0009: Identity, Roles, and Sessions

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A9, D7

## Context

Passengers register and sign in. Administrators are seeded and must not be self-assigned. The MVP excludes email verification, password reset by email, and external identity providers.

## Decision

- Use Django authentication with a custom user model from the start.
- Use email as the login identity, with a unique constraint.
- Store a `role` of `PASSENGER` or `ADMIN`.
- Seed administrators through a documented command; public registration creates passengers only. Seeded administrators also receive Django’s `is_staff` flag for admin access; the application role remains `ADMIN`.
- Use database-backed sessions and CSRF protection.
- Use secure cookies, HTTPS, production security headers, and Django’s password hashing.
- Use `django-axes` for login throttling.
- Deny access server-side on every protected route.
- Do not add email verification, self-service password reset, social login, or an external identity provider in the MVP.

## Consequences

**Positive**

- Secure, well-understood defaults.
- No external identity dependency or token management.
- Roles are simple to test and audit.
- The admin seed path is explicit.

**Negative**

- No account recovery without a maintainer reset.
- Database sessions add database reads.
- A custom user model must be established before the first migration.
- `django-axes` is an additional security dependency.

## Alternatives Considered

- **Auth0 or another identity provider:** rejected; external dependency and data flow not needed.
- **JWT/custom auth:** rejected; more security surface than session auth for a server-rendered app.
- **Django groups only:** viable, but a small explicit role field is simpler for two roles.

## Approval

Pending. The account recovery policy and admin seeding command require confirmation.
