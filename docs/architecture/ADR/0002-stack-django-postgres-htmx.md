# ADR-0002: Django, PostgreSQL, and HTMX Stack

- **Status:** Proposed
- **Date:** 2026-11-30
- **Decision owner:** Project owner (pending)
- **Related:** A2, `TECH_STACK.md`

## Context

The project needs secure authentication, role-based access, server-side validation, an administrative backoffice, transactional inventory, accessible pages, and a small dependency surface. The hard problem is the booking domain, not a rich client application.

## Decision

Adopt:

- Python 3.13.
- Django 5.2 LTS.
- PostgreSQL 16 or newer, managed.
- Django templates plus HTMX 2.x and minimal vanilla JavaScript.
- Small custom CSS system; no Node/Tailwind build chain.
- Django authentication with a custom user model and database sessions.
- `django-axes` for login throttling.
- Customised Django admin for the backoffice.
- Gunicorn, WhiteNoise, `uv`, pytest, pytest-django, Playwright, Ruff, and Docker.

Exact patch versions and provider-supported database majors will be pinned at implementation.

## Consequences

**Positive**

- Django supplies secure defaults for passwords, sessions, CSRF, migrations, admin, and i18n.
- PostgreSQL supports the required transactions, row locks, and partial unique indexes.
- Server-rendered pages are accessible and cheap to operate.
- The dependency count and deployment surface stay small.
- The admin scope is delivered without building a second CRUD application.

**Negative**

- HTMX is less interactive than a full SPA.
- Python type checking is weaker than TypeScript.
- Django admin needs customisation to enforce domain locks and readonly rules.
- The team must avoid turning Django models into the entire domain layer.

## Alternatives Considered

- Next.js/TypeScript with Prisma: more custom auth, admin, and transaction plumbing.
- Fastify/Express plus React: two deployables and a larger API surface.
- Django REST Framework plus React: unnecessary API/client split for the MVP.
- Flask or FastAPI: auth, admin, sessions, and migrations would be assembled manually.

## Approval

Pending. No dependency installation is authorised by this record.
