# Technology Stack

**Status:** Proposed v0.1 — pending approval as decision A2. No dependencies are installed and no stack is approved.

**Basis:** The stack must support transactional seat allocation, authentication and roles, a custom booking journey, an administrative backoffice, accessible server-rendered pages, strong tests, and low operational cost.

## 1. Recommendation

| Concern | Proposed choice | Why |
| --- | --- | --- |
| Language | Python 3.13 | Mature, readable, strong PostgreSQL and testing ecosystem; pin the exact patch at implementation |
| Web framework | Django 5.2 LTS | Batteries-included auth, ORM, migrations, admin, CSRF, sessions, i18n, and timezone support |
| Database | PostgreSQL 16 or newer, managed | Transactions, row locks, partial unique indexes, constraints, and reliable date/time handling |
| Data access | Django ORM plus targeted SQL for locking | Keeps normal code simple while allowing explicit `SELECT ... FOR UPDATE` where correctness requires it |
| UI | Django templates + HTMX 2.x | Server-rendered, accessible pages with partial updates and minimal JavaScript |
| Styling | Small custom CSS system | Avoids a Node/Tailwind build toolchain; design tokens, responsive layout, and accessible focus states |
| Client JavaScript | Minimal vanilla JS | Only for seat-selection count and small progressive enhancements; no framework |
| Authentication | Django auth, custom user model, database sessions | Email login, secure password hashing, CSRF, session rotation, and no external identity provider |
| Login throttling | `django-axes` | Database-backed login rate limiting without Redis |
| Backoffice | Customised Django admin | Fast, permission-aware internal CRUD and booking inspection for the MVP |
| Background work | Management command + platform cron | Hold expiry is primarily lazy; cron provides hygiene without a queue or worker fleet |
| Web server | Gunicorn | Simple, proven WSGI server for a synchronous Django app |
| Static files | WhiteNoise | Serves collected static assets from the container without object storage or a CDN |
| Dependency management | `uv` with a committed lockfile | Reproducible installs and fast local/CI setup |
| Tests | `pytest`, `pytest-django`, Playwright | Unit/integration tests plus browser-level end-to-end coverage |
| Quality | Ruff; optional mypy on pure domain/service modules | Fast lint/format gate; typing where it adds value without fighting the ORM |
| Container | Docker | Reproducible local and deployed runtime |
| Deployment | Render with managed PostgreSQL, or Fly.io with a managed PostgreSQL provider | Single web service, managed database, cron, TLS, and backups with low operations |
| Observability | Standard-library structured logging, request IDs, `/healthz` | Sufficient for a demo without an external APM dependency |

## 2. Why This Stack

- **Security defaults:** Django provides password hashing, CSRF protection, session handling, secure cookie settings, and an admin authorization model. Rebuilding these in a lighter framework would add risk without demonstrating domain value.
- **Transactional correctness:** PostgreSQL provides the locking and constraint primitives needed for seat allocation and hold expiry. Django’s transaction API keeps the checkout flow in one database transaction.
- **Backoffice fit:** The admin requirements are schedule, fare, seat, and booking oversight. Django admin covers this with custom validation, readonly fields, and permission checks, avoiding a second custom CRUD surface.
- **Server-rendered accessibility:** Semantic forms and tables are easier to make keyboard- and screen-reader-friendly than a custom SPA seat map. HTMX handles the small dynamic parts.
- **Low operational surface:** One container, one database, and one cron job. No Redis, Celery, object storage, CDN, or external payment service is needed for the MVP.
- **Portfolio value:** The project demonstrates domain modelling, transactional correctness, concurrency control, security, testing, and deployment rather than framework churn.

## 3. Alternatives Considered

| Alternative | Why it was not chosen for the MVP |
| --- | --- |
| Next.js + TypeScript + Prisma | Strong UI ecosystem, but requires more custom auth, admin, CSRF, and serverless/database transaction plumbing; the hard problem is the booking domain, not the frontend |
| Fastify/Express + React SPA + PostgreSQL | Two build/deploy surfaces, a larger API boundary, and more code for the same passenger journey |
| Django + Django REST Framework + React SPA | Adds an API layer and a second rendering model without an MVP need for third-party clients |
| Django admin only | Insufficient passenger-facing search, seat selection, checkout, and ticket experience |
| Flask or FastAPI | Lighter, but auth, admin, sessions, migrations, and security controls would be assembled manually |
| SQLite | Not suitable for concurrency, row-level locking, or production-like integration tests |
| MySQL | PostgreSQL has stronger partial-index and transactional patterns for this seat-allocation model |
| MongoDB | The domain is highly relational: schedules, classes, seats, bookings, payments, and tickets |
| Tailwind CSS / Node toolchain | Useful, but an extra build system is not justified for this UI size; custom CSS keeps the runtime simple |
| Redis + Celery | Unnecessary for a single-instance demo where expiry is lazy and cron is only hygiene |
| Auth0 / external identity | Adds an integration, vendor dependency, and data flow that the MVP does not need |

## 4. Dependency Rules

- Every runtime dependency must support an approved requirement. No speculative libraries.
- Prefer Django and Python standard-library capabilities before adding a package.
- Pin exact versions and commit a lockfile at implementation time.
- Keep production dependencies separate from development and test dependencies.
- Do not add a package that duplicates an existing framework capability.
- Security dependencies such as login throttling are justified; convenience wrappers are not.
- No dependency installation is authorised by this document.

## 5. Runtime and Deployment Assumptions

- Python 3.13 is the proposed runtime; Django 5.2 LTS supports it.
- PostgreSQL 16 or newer is proposed; the managed provider must support the selected major version.
- The application runs as a single long-lived container, not as serverless functions.
- Database sessions and `django-axes` remove the need for Redis.
- Static assets are collected into the image and served by WhiteNoise.
- The platform must provide a scheduled command, TLS, managed backups, and environment-variable configuration.
- Render and Fly.io are both viable; the final platform is not selected or verified.

## 6. Approval Checklist

- [ ] A2: Approve Python 3.13 + Django 5.2 LTS + PostgreSQL 16+.
- [ ] A2: Approve server-rendered templates + HTMX + custom CSS instead of a SPA.
- [ ] A2: Approve Django admin as the MVP backoffice.
- [ ] A2: Approve `django-axes`, Gunicorn, WhiteNoise, `uv`, pytest, Playwright, Ruff, and Docker.
- [ ] Confirm the exact patch versions and provider-supported PostgreSQL major at implementation.
- [ ] Confirm the deployment platform after A8.
