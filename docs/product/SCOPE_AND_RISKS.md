# Scope, Assumptions, Risks, and Decisions

**Status:** Draft v0.2 — awaiting approval. No implementation should begin until the blocking decisions below are resolved.

**Change note (v0.2):** the ten-minute seat hold is deferred (D16). The MVP allocates seats at payment and treats a lost race as a failed attempt with no capture (D17).

## 1. MVP Scope

### In scope

- Bangladesh-focused demo framing with BDT, `Asia/Dhaka`, and synthetic railway data.
- One-way search by origin, destination, and date.
- Search results with schedules, class fares, and remaining seats.
- Schedule detail with a class-level seat map.
- Passenger registration, login, logout, and role-based access.
- Seat selection at checkout, with allocation only on successful payment; no temporary hold in v1.
- Seat-conflict handling that captures nothing and leaves no partial allocation.
- Passenger details for one to six seats in one class.
- Simulated payment success and failure.
- Confirmation, unique reference, and printable ticket view.
- Passenger booking history and cancellation before departure.
- Simulated refund records for cancellations only.
- Admin schedule, fare, and seat-inventory management for seeded routes and trains.
- Admin booking list, filters, and detail view.
- Seeded fictional fixtures and a documented reset path.
- Unit, integration, concurrency, and end-to-end tests for critical flows.
- Demo disclosure across relevant screens and documentation.

### Out of scope

- Real railway operator integration, data feeds, schedules, fares, availability, or quotas.
- Real payment processing, card storage, settlement, chargebacks, or financial reconciliation.
- Real refunds and manual financial overrides.
- Email or SMS verification, notifications, password reset by email, and marketing messages.
- Round trips, multi-city itineraries, intermediate stops, and segment-based inventory.
- Waiting lists, RAC, quota categories, group bookings above six, and seat-preference guarantees.
- QR codes, PDF tickets, native mobile apps, offline mode, and PWA installation.
- Bangla localisation, multi-currency support, and additional timezones.
- Loyalty, coupons, referrals, analytics, advertising, and recommendations.
- Admin CRUD for stations, trains, and routes; those are seeded in the MVP.
- Production high availability, autoscaling, regulatory compliance, multi-tenancy, and 24/7 operations.
- Microservices, message queues, event sourcing, and real-time push infrastructure.

## 2. MVP Acceptance Gate

The MVP is demonstrable when:

1. A guest can search fictional services and inspect seats and fares.
2. A passenger can register, sign in, select seats, enter details, complete a simulated payment, and receive a ticket.
3. A failed payment and a seat lost to another passenger behave according to the defined state rules, with nothing captured.
4. A passenger can view only their own bookings and cancel an eligible confirmed booking.
5. An administrator can manage a demo schedule's fares and seats and review bookings.
6. Concurrent attempts cannot confirm the same seat.
7. Automated tests cover the critical booking, seat-conflict, concurrency, and cancellation rules.
8. Demo disclosure is present and no real railway data or integration claim exists.

## 3. Assumptions

- The product is an independent portfolio demo, not a real operator or booking agent.
- All railway domain data is seeded and fictional; no real stations, train numbers, schedules, fares, or availability are required.
- The primary locale is English, with BDT currency and `Asia/Dhaka` display time.
- Journeys are one-way, with one class and one to six seats per booking.
- Intermediate stops and multi-leg inventory are not needed for the MVP.
- Checkout completes without a seat hold; seats are allocated only when the simulated payment succeeds. Holds are deferred to a later iteration.
- Payment is simulated; no provider account, card data, or financial compliance is required.
- Email verification and password reset are excluded because no email integration is in scope.
- Administrators are seeded; public registration creates passengers only.
- A modular monolith is appropriate for the backend; the client and API are separately deployed, but the backend is not split into services.
- The demo runs in a modern browser and is hosted as two components (client and API) plus a managed database. The exact stack is pending architecture approval (D8).
- Seed data volume is large enough to make search and concurrency meaningful but small enough for local development.
- Users are warned not to enter real sensitive personal data.

## 4. Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation |
| --- | --- | --- | --- |
| The demo is mistaken for a real railway service | High | Medium | Persistent demo disclosure, synthetic names, no operator logos, README warning |
| Double booking under concurrent requests | High | Medium | Database uniqueness constraint, transactional allocation, concurrency tests |
| A selected seat is booked by another passenger before payment | Medium | High | Allocation and capture commit together; a lost race captures nothing; clear conflict and retry path |
| Passengers expect seats to be reserved during checkout | Medium | Medium | Seat map states that availability is confirmed at payment; explicit conflict messaging; holds deferred to the next iteration |
| Simulated payment is mistaken for a real payment | High | Medium | Explicit labels, no card fields, no provider claims, success/failure demo controls |
| Scope creep delays a coherent MVP | High | High | Enforce the in/out lists; deliver in small verifiable stages |
| PII leakage through logs or errors | High | Medium | Minimal fields, redacted logs, safe error responses, privacy review |
| Authentication or authorization weakness | High | Medium | Standard password hashing, secure sessions, RBAC tests, rate limiting |
| Admin edits corrupt demo data | Medium | Medium | Validation, archive instead of destructive delete, reset path |
| Timezone or date-boundary bugs | Medium | Medium | Store UTC, display `Asia/Dhaka`, test around midnight and departure boundaries |
| Accessibility gaps in the seat map and checkout | Medium | Medium | Keyboard-first tests, labels, focus management, contrast checks |
| Demo reset erases evidence during evaluation | Medium | Low | Confirmation guard, documented timing, local-only reset |
| Performance degrades with seat-map queries | Medium | Low | Index schedule/seat lookups, avoid N+1 queries, measure p95 |
| Simulated data is judged as poor domain realism | Medium | Medium | State clearly that accuracy is not claimed; focus on workflow and correctness |
| Unnecessary dependencies or abstractions | Medium | Medium | Justify each dependency; prefer framework-native and modular-monolith patterns |
| No real email means account recovery is unavailable | Low | Medium | Document the limitation; use seeded demo accounts and reset |

## 5. Blocking Decisions

These decisions affect data modelling, security, or the user journey and must be approved before implementation.

| ID | Decision | Proposed default | Why it blocks |
| --- | --- | --- | --- |
| D1 | Data and integration policy | Fictional seeded data only; no real operator integration; persistent demo disclosure | Defines the legal/ethical boundary, fixtures, and UI copy |
| D2 | Inventory and checkout model | Seat-level inventory; one class per booking; one to six seats; no seat hold in v1; seats allocated at payment; database-enforced uniqueness | Determines schema, concurrency design, and checkout UX |
| D3 | Payment model | Simulated adapter only; no card fields; demo success and failure outcomes; allocation and capture commit together | Determines checkout flow, state transitions, and test strategy |
| D4 | Cancellation and refunds | Include in MVP; confirmed bookings only; before departure; release seats; simulated refund record | Determines booking lifecycle, refund model, and admin boundaries |
| D5 | Admin scope | Manage schedules, fares, and seat inventory for seeded routes/trains; view bookings; no manual refunds | Determines admin schema, permissions, and MVP size |
| D6 | Locale | English-first UI; BDT; `Asia/Dhaka`; Bangla deferred | Determines content, formatting, and date/time handling |
| D7 | Authentication scope | Email/password; no email verification; no self-service password reset; seeded admin | Determines account flows, dependencies, and recovery limitations |
| D8 | Technology stack and deployment | Proposed in `docs/architecture/`; pending approval. The project owner has selected MongoDB, Better Auth, Next.js, shadcn/ui, TypeScript, Node/Express, and Vercel with separate client and server deployments. Those documents have not yet been updated. | Determines project structure, libraries, database, and test tooling |

Domain proposals D9–D17 (payment and allocation outcome, concurrent checkouts, refunds, schedule locks, cancellation, post-departure state, archive semantics, the no-hold checkout, and seat-conflict behaviour) are specified in `docs/domain/BUSINESS_RULES.md` §12 and also await approval.

## 6. Approval Request

Please approve or amend D1–D7. D8 remains pending until the architecture documents are rewritten for the selected stack. D9–D17 require separate domain approval. Until approval is recorded, no application code should be created.

### Approval record

| Date | Approved by | Decisions approved | Notes |
| --- | --- | --- | --- |
| — | — | — | Awaiting approval |
