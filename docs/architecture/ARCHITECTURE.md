# Architecture

**Status:** Proposed v0.1 — pending approval. The inputs are the product and domain drafts; D1–D15 and architecture decisions A1–A10 are not approved. No implementation is authorized.

**Scope:** A Bangladesh-focused, synthetic railway booking demo with one-way search, one travel class, one to six seats, a ten-minute hold capped at departure, simulated payment, ticketing, cancellation, and a backoffice.

## 1. Context and Constraints

- The product is a portfolio demo, not a railway operator or booking agent.
- All railway data is fictional seed data. Payments and refunds are simulated.
- Correctness under concurrency matters more than horizontal scale.
- The MVP is small enough for one deployable, one database, and a small team.
- No real railway, payment, email, SMS, analytics, or identity integrations.
- The architecture must keep the demo disclosure and minimal-data rules visible.
- Related documents: `../product/`, `../domain/`, `TECH_STACK.md`, `MODULES.md`, and `ADR/`.

## 2. Architectural Style

**Modular monolith.**

- One Django application, one PostgreSQL database, and one deployable web process.
- Modules are Django apps with explicit public services and read selectors.
- Calls between modules are in-process function calls, not network calls.
- A single database transaction covers each write command.
- There are no microservices, message brokers, event sourcing, or distributed sagas.
- The passenger UI is server-rendered. There is no separate SPA or public REST API in the MVP.

This style keeps the hard parts — seat allocation, hold expiry, payment confirmation, and cancellation — atomic and testable without adding distributed-systems failure modes.

## 3. System Context

```mermaid
flowchart LR
    Guest[Guest / Passenger] -->|HTTPS| Web[Django modular monolith]
    Admin[Administrator] -->|HTTPS / Django admin| Web
    Web -->|SQL / transactions| DB[(PostgreSQL)]
    Cron[Platform scheduler] -->|expiry command| Web
    Web -.->|in-process only| Pay[Simulated payment adapter]
    Web -->|seed / reset command| Seed[Fictional fixtures]
```

The only external runtime dependency is the managed PostgreSQL service and the platform scheduler. There is no real payment, railway, email, or messaging integration.

## 4. Modules

| Module | Responsibility | Owns | Depends on |
| --- | --- | --- | --- |
| `accounts` | Accounts, sessions, roles, access checks | User | `shared` |
| `catalogue` | Stations, routes, trains, schedules, classes, fares | Catalogue records | `accounts`, `shared` |
| `inventory` | Seats, active allocations, availability | Seat, SeatAllocation | `bookings`, `catalogue`, `shared` |
| `bookings` | Booking lifecycle, passengers, status audit | Booking, Passenger, transition log | `accounts`, `catalogue`, `shared` |
| `payments` | Payment attempts, simulated outcomes, refunds | PaymentAttempt, Refund | `bookings`, `shared` |
| `ticketing` | Immutable ticket snapshots and references | Ticket | `bookings`, `inventory`, `catalogue`, `shared` |
| `checkout` | Write orchestration and idempotency | IdempotencyRecord | `bookings`, `inventory`, `payments`, `ticketing`, `catalogue`, `shared` |
| `discovery` | Read-only search and schedule detail composition | None | `catalogue`, `inventory`, `shared` |
| `backoffice` | Admin use cases and Django admin customisation | None | `catalogue`, `inventory`, `bookings`, `payments`, `ticketing`, `accounts`, `shared` |
| `shared` | Money, time, identifiers, errors, logging | None | None |

`checkout` is the only passenger write path that spans bookings, inventory, payments, and ticketing. `backoffice` is the only admin write path that spans catalogue, inventory, and bookings. See `MODULES.md` for the full boundary rules and dependency graph.

## 5. Data Flow

### Search

1. The browser requests a search by origin, destination, and local date.
2. `discovery` reads eligible schedules from `catalogue`.
3. `inventory` supplies current availability for each schedule class.
4. The server-rendered result lists schedules by departure and shows class fares and remaining seats.

### Hold

1. The passenger selects one to six seats in one class and submits a hold.
2. `checkout` validates the schedule, class, and departure time through `catalogue`, and seat availability through `inventory`.
3. It locks the schedule row, creates a `PENDING_PAYMENT` booking through `bookings`, and allocates the seats through `inventory`.
4. The transaction commits only if the booking and every seat allocation succeed.
5. A second active pending hold for the same passenger and schedule is rejected, or an exact replay returns the existing hold.
6. The hold expires at the earlier of ten minutes and departure.

### Payment and confirmation

1. The passenger submits details and chooses the simulated success or failure outcome.
2. `checkout` locks the schedule and booking, verifies that the seats are still held by this booking, and records the payment attempt through `payments`.
3. On success, `bookings` moves the booking to `CONFIRMED`, `inventory` marks the seats `BOOKED`, and `ticketing` issues the reference and immutable ticket in the same transaction.
4. On failure, the booking remains pending and the seats remain held until expiry. A late success after expiry is voided and reversed.

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Checkout
    participant DB as PostgreSQL
    participant I as Inventory
    participant P as Payments
    participant T as Ticketing

    B->>C: Submit hold
    C->>DB: BEGIN; lock schedule
    C->>I: Allocate seats
    C->>DB: Create PENDING_PAYMENT booking
    C->>DB: COMMIT
    C-->>B: Hold created

    B->>C: Pay (simulated)
    C->>DB: BEGIN; lock schedule and booking
    C->>I: Assert seats still held
    C->>P: Record payment success
    C->>I: Mark seats BOOKED
    C->>T: Issue reference and ticket
    C->>DB: COMMIT
    C-->>B: Confirmed ticket
```

### Cancellation

1. The owner confirms cancellation before departure.
2. `checkout` locks the schedule and booking, then asks `bookings` to cancel.
3. `inventory` releases every seat, `ticketing` voids the ticket, and `payments` records one simulated refund.
4. All effects commit atomically. Repeats return the existing result.

### Expiry

1. Every authoritative read or write treats a hold as expired at `now >= expiresAt`.
2. A scheduled management command also expires due bookings in small batches.
3. `bookings` moves the booking to `EXPIRED`; `inventory` releases the seats.
4. Expiry is idempotent. A late payment success is voided, never confirmed.

### Administration

1. Administrators use a customised Django admin backed by `backoffice` services.
2. Schedule, fare, and seat edits are validated server-side.
3. Material schedule fields and held or booked seats are locked while active bookings exist.
4. Archive is the only way to stop a schedule; there is no administrator mass cancellation.
5. Archived schedules block new holds, but existing pending holds may complete until expiry, and confirmed bookings and tickets remain valid.
6. Booking oversight is read-only for payment and refund outcomes.

## 6. Consistency and Concurrency

- One database transaction per write command. Module services never commit on their own.
- `checkout` and `backoffice` own transaction boundaries.
- Inventory mutations lock the schedule row first, then the booking, then seat rows in ascending identifier order.
- A unique partial index on active seat allocations is the database backstop against double allocation.
- The default PostgreSQL isolation level plus explicit row locks is preferred over relying on `SERIALIZABLE` retries.
- Critical expiry and departure comparisons use the database clock inside the transaction.
- Hold, payment, cancellation, and release commands use an idempotency record scoped to the passenger and operation.
- Availability is derived from active allocations. There is no editable “available” flag.
- Booking states are exactly `PENDING_PAYMENT`, `CONFIRMED`, `CANCELLED`, and `EXPIRED`; “departed” is derived, not stored.
- There is no eventual consistency in the core booking flow. Search may be a stale snapshot, but every hold revalidates.

The schedule-level lock deliberately serialises inventory mutations for one schedule. This is simple and correct for the demo scale; it can be revisited if throughput becomes a real constraint.

## 7. Security and Privacy

- Django session authentication with database-backed sessions.
- Custom user model with `PASSENGER` and `ADMIN` roles; administrators are seeded, never self-registered.
- CSRF protection, secure cookies, password hashing, allowed hosts, and production security headers.
- `django-axes` for login throttling; platform-level limits for abusive traffic.
- Server-side authorisation on every passenger and admin route.
- Passengers can access only their own bookings and tickets; administrators can access demo records.
- Minimal passenger data: name and age only. No card, bank, national ID, or passport fields.
- Logs and errors exclude passwords, tokens, full booking payloads, and unnecessary PII.
- The demo disclosure appears on search, results, checkout, ticket, and admin screens.

## 8. External Integrations

The MVP has **no external integrations**.

- The simulated payment adapter runs in-process and never contacts a provider.
- No railway data feed, operator API, email provider, SMS provider, analytics service, or external identity provider is used.
- The adapter boundary exists so a future real integration could be added behind an approved decision, but none is built or claimed.
- Seed data is fictional and versioned.

## 9. Deployment Architecture

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| P[Platform proxy / TLS]
    P --> W[Gunicorn + Django container]
    W -->|SQL| DB[(Managed PostgreSQL)]
    W --> S[Static files via WhiteNoise]
    C[Platform cron] -->|expire_holds| W
    O[Logs / health check] --> W
```

- One Docker image containing Django, Gunicorn, templates, and static assets.
- One managed PostgreSQL database.
- One platform cron job for hold-expiry hygiene.
- Database-backed sessions and login throttling; no Redis in the MVP.
- No Celery, message broker, object storage, or CDN.
- Configuration through environment variables; secrets are never committed.
- Migrations run as a release step before the new web process starts.
- A `/healthz` endpoint checks database connectivity.
- Structured logs include request identifiers and outcomes without sensitive data.
- Single-instance deployment is intentional. It is not highly available.
- Proposed platform: Render with managed PostgreSQL, or Fly.io with a managed PostgreSQL provider. The choice is not verified and remains an approval item.

### Continuous integration and release

1. Lint and format with Ruff.
2. Run unit and integration tests against a disposable PostgreSQL service.
3. Run the browser end-to-end suite.
4. Build the container image.
5. On an approved release, run migrations, start the new web process, then verify `/healthz`.
6. Roll back by redeploying the previous image; migrations must remain forward-compatible for the demo window.

No CI workflow is created by this document.

## 10. Testing and Verification

- Unit tests for money, time boundaries, state transitions, and validation.
- Integration tests against PostgreSQL for holds, confirmation, cancellation, expiry, and admin locks.
- Concurrency tests for overlapping holds, confirmation versus expiry, and duplicate cancellation.
- End-to-end tests for search → hold → pay → ticket → cancel and for the admin backoffice.
- Accessibility checks for keyboard operation, focus, labels, and a 360 px viewport.
- PostgreSQL is required for critical tests; SQLite is not an acceptable substitute.
- No tests exist yet. This document does not claim any behaviour is verified.

## 11. Risks and Trade-offs

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Schedule-level locking limits booking throughput | Medium | Accept for demo scale; measure; move to seat-level locking only if needed |
| Django admin is generic and easy to over-expose | Medium | Customise permissions, readonly fields, validation, and archive instead of delete |
| Server-rendered UI is less interactive than an SPA | Low | Use HTMX for partial updates and semantic HTML for the seat map; no SPA in MVP |
| Single instance is not highly available | Medium | Document as demo-only; managed restarts and backups; no HA claim |
| Cron failure leaves stale pending rows | Low | Lazy expiry remains authoritative; monitor the cleanup job |
| Python type safety is weaker than TypeScript | Medium | Type hints, focused service boundaries, and strong integration/concurrency tests |
| Clock or timezone mistakes | High | UTC storage, `Asia/Dhaka` display, database clock for critical checks |
| Seat-map queries become slow | Medium | Index schedule/class/seat lookups; measure p95; avoid N+1 queries |
| Framework coupling to Django | Low | Keep domain logic in services and selectors; no premature abstraction |
| Scope creep into real integrations | High | Enforce out-of-scope list and demo disclosure |

## 12. Decisions for Approval

| ID | Decision | ADR | Status |
| --- | --- | --- | --- |
| A1 | Modular monolith with explicit module boundaries | `ADR/0001-modular-monolith.md` | Proposed |
| A2 | Django, PostgreSQL, HTMX stack | `ADR/0002-stack-django-postgres-htmx.md` | Proposed |
| A3 | PostgreSQL inventory and concurrency model | `ADR/0003-postgres-inventory-concurrency.md` | Proposed |
| A4 | Server-rendered UI and Django admin backoffice | `ADR/0004-server-rendered-ui-admin.md` | Proposed |
| A5 | Checkout orchestration and transaction boundaries | `ADR/0005-checkout-orchestration.md` | Proposed |
| A6 | Simulated payments and no external integrations | `ADR/0006-simulated-payments.md` | Proposed |
| A7 | Lazy expiry plus scheduled cleanup | `ADR/0007-hold-expiry.md` | Proposed |
| A8 | Single-container deployment with managed PostgreSQL | `ADR/0008-deployment.md` | Proposed |
| A9 | Identity, roles, and sessions | `ADR/0009-identity-and-access.md` | Proposed |
| A10 | Money, time, and reference conventions | `ADR/0010-money-time-references.md` | Proposed |

Approval of A1–A10 does not approve D1–D15. All remain pending until recorded by the project owner.

Secondary decisions to confirm during implementation:

- Exact platform, region, and instance size.
- Exact patch versions for Python, Django, PostgreSQL, HTMX, and security dependencies.
- Booking-reference alphabet and length.
- Idempotency-key transport and lifetime.
- Session lifetime and password policy.
- Depth of Django admin branding and customisation.
- Backup retention and demo reset timing.
- Seed dataset size and fixture version.

## 13. Out of Scope

- Microservices, service mesh, Kubernetes, and multi-region deployment.
- Message queues, event sourcing, CQRS infrastructure, and distributed sagas.
- Redis, Celery, and separate worker fleets.
- A public REST/GraphQL API, SPA, mobile app, or offline mode.
- Real payment, railway, email, SMS, analytics, or identity integrations.
- Object storage, CDN, PDF/QR ticketing, and real-time notifications.
- High availability, autoscaling, and production regulatory compliance.
