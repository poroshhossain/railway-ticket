# Product Requirements

**Status:** Draft v0.2 — awaiting approval. Implementation is not authorized until the blocking decisions in `SCOPE_AND_RISKS.md` are resolved.

**Change note (v0.2):** FR-06, FR-09, FR-16, §3.2, §3.4, BR-04, BR-05, BR-09, NFR-02, and NFR-07 now describe checkout-without-hold and allocation at payment.

## 1. Actors

- **Guest:** unauthenticated visitor.
- **Passenger:** registered user with the `PASSENGER` role.
- **Administrator:** seeded user with the `ADMIN` role.
- **System:** the application process that enforces checkout, allocation, pricing, and state transitions.

## 2. Functional Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Display a clear demo disclosure stating that railway data and payments are fictional. | Must |
| FR-02 | Allow a guest to search one-way demo services by origin, destination, and travel date. | Must |
| FR-03 | Show matching schedules with departure, arrival, duration, class fares, and remaining seats, ordered by departure. | Must |
| FR-04 | Show a schedule detail view with route summary, class options, fares, and a server-derived seat map. | Must |
| FR-05 | Support passenger registration, login, logout, and role-based access; administrators are seeded, not self-registered. | Must |
| FR-06 | Allow an authenticated passenger to select one to six seats in one class and start a checkout. The checkout reserves no seat. | Must |
| FR-07 | Collect a name and age for each selected seat, with validation and no national-ID or passport fields. | Must |
| FR-08 | Provide a simulated payment step that can produce success or failure without collecting real card data. | Must |
| FR-09 | On successful payment, allocate all selected seats, confirm the booking, assign a unique reference, and provide a printable ticket view in one atomic operation. | Must |
| FR-10 | Show a passenger their own booking history and booking details, protected from other users. | Must |
| FR-11 | Allow a passenger to cancel a confirmed booking before departure and record a simulated refund. | Must |
| FR-12 | Allow an administrator to create and edit demo schedules, class fares, and seat inventory for pre-seeded routes and trains. | Must |
| FR-13 | Allow an administrator to list, filter, and inspect all demo bookings without changing payment or refund outcomes. | Must |
| FR-14 | Provide a documented seed/reset command that restores fictional fixtures. | Should |
| FR-15 | Record booking status transitions with timestamps for support and verification. | Must |
| FR-16 | When a selected seat is no longer available at payment time, fail the payment without capturing or allocating anything, and return the passenger to refreshed availability with passenger details retained. | Must |

## 3. Functional Detail

### 3.1 Search and discovery

- Search is **one-way only** and uses an exact origin and destination.
- The travel date must be today or a future date in the `Asia/Dhaka` business calendar.
- Origin and destination must be different.
- Results are ordered by departure time.
- A schedule that has already departed is not bookable.
- Intermediate stops and segment-based inventory are outside the MVP.
- An empty result set shows a clear message; it is not treated as an error.

### 3.2 Booking and inventory

- A booking covers exactly one schedule, one travel class, and one to six seats.
- Seat labels and class names are synthetic demo data, not claims about a real operator.
- A checkout records the requested seats but allocates none of them.
- Seats are allocated only inside a successful payment transaction, and allocation is all-or-nothing.
- Seat uniqueness is enforced per schedule and seat for active allocations.
- If two payments compete for the same seat, at most one may allocate; the other fails without capturing money and receives refreshed availability.
- Adjacent-seat placement is not guaranteed.
- A checkout cannot be created for a schedule whose departure has passed.
- A checkout is abandoned 30 minutes after creation if no payment succeeds; abandonment has no inventory effect because nothing was held.
- A passenger may change the seat selection while the booking is pending, which recomputes the fixed total.

### 3.3 Passenger details

- The passenger provides a name and age for every requested seat.
- Only the minimum fields needed for the demo ticket are collected.
- National ID, passport, card, and bank details are never requested.
- Details remain editable until payment is confirmed.
- The server verifies that the number of passenger records matches the number of requested seats.

### 3.4 Payment and ticketing

- The fare total is calculated by the server from the selected seats and stored fares.
- Currency is BDT; money is stored in minor units and displayed with two decimal places.
- There are no additional fees in the MVP.
- The payment step is explicitly labelled as simulated and accepts no card data.
- The demo must support both a successful and a failed outcome so the failure path can be demonstrated and tested.
- A failed payment does not confirm the booking and does not issue a ticket; nothing is captured and the passenger may retry.
- A successful payment allocates the seats and confirms the booking atomically, issuing a unique booking reference and ticket.
- A payment that cannot allocate every seat is treated as a failed attempt: nothing is captured, nothing is allocated, and no ticket is issued.
- Repeated submission of the same payment action must not create duplicate bookings, captures, or confirmations.

### 3.5 Cancellation and refunds

- Only a confirmed booking may be cancelled through the passenger flow.
- Cancellation is allowed until the scheduled departure time.
- Cancellation releases the seats for future bookings.
- A cancellation creates a simulated refund record; no money is moved.
- Repeating a cancellation must be safe and must not create a second refund.
- Pending checkouts are abandoned, not cancelled, and produce no refund because nothing was captured.

### 3.6 Administration

- Administrators can create and edit schedules by selecting pre-seeded routes and trains.
- Administrators can set departure and arrival times, class fares, and seat inventory for a schedule.
- Administrators can deactivate or archive a schedule with active bookings; they cannot hard-delete it.
- Administrators can list and filter bookings by date, status, or reference, and inspect booking details.
- Administrators cannot alter payment outcomes, issue real refunds, or edit a confirmed passenger's ticket data through the MVP admin screens.
- All admin routes require the `ADMIN` role.

## 4. Business Rules

| ID | Rule |
| --- | --- |
| BR-01 | All railway operational data is fictional, versioned seed data; real operator names, logos, train numbers, and schedules are not used. |
| BR-02 | The demo disclosure is visible on search, results, checkout, ticket, and admin screens. |
| BR-03 | One booking contains one travel class and between one and six seats. |
| BR-04 | A checkout reserves no seat and is abandoned 30 minutes after server-side creation; client clocks are not authoritative. |
| BR-05 | The same seat cannot be actively allocated to two bookings for the same schedule. |
| BR-06 | Prices are server-calculated in BDT minor units; the client cannot submit a price. |
| BR-07 | Booking states are `PENDING_PAYMENT`, `CONFIRMED`, `CANCELLED`, and `EXPIRED`. |
| BR-08 | Allowed transitions: `PENDING_PAYMENT → CONFIRMED`, `PENDING_PAYMENT → EXPIRED`, and `CONFIRMED → CANCELLED`. |
| BR-09 | A failed payment or a lost seat race leaves the booking in `PENDING_PAYMENT`, captures nothing, and issues no ticket. |
| BR-10 | Cancellation is allowed only from `CONFIRMED` and before departure; it moves the booking to `CANCELLED`. |
| BR-11 | Cancellation releases seats; confirmed bookings continue to occupy their seats. |
| BR-12 | Booking references are unique and unpredictable enough for a demo; sequential database IDs are not exposed as the reference. |
| BR-13 | Passengers may access only their own bookings; administrators may access all demo bookings. |
| BR-14 | Times are stored in UTC and displayed in `Asia/Dhaka`. |
| BR-15 | Passenger data is minimal and must not include real financial or national identifiers. |
| BR-16 | Admin edits are validated; destructive deletion of records with active bookings is blocked. |
| BR-17 | No payment captures money without allocating the seats in the same transaction. |

## 5. Non-Functional Requirements

| ID | Area | Requirement | Verification |
| --- | --- | --- | --- |
| NFR-01 | Security | Passwords are hashed with an industry-standard algorithm; sessions are protected; RBAC, CSRF protection, input validation, and authentication rate limiting are applied. | Automated auth/RBAC tests and manual review |
| NFR-02 | Data integrity | Seat allocation, payment capture, confirmation, and cancellation are transactional; database constraints prevent duplicate active seat assignments. | Integration and concurrency tests |
| NFR-03 | Performance | With the demo seed dataset, search responds within 500 ms p95 and a booking action within 1 s p95 on a developer machine. These are targets, not yet verified. | Load timing and query inspection |
| NFR-04 | Accessibility | Core search, booking, payment, ticket, and cancellation flows target WCAG 2.1 AA: keyboard operation, visible focus, labels, contrast, and meaningful errors. | Manual keyboard/screen-reader checks and automated audits |
| NFR-05 | Responsiveness | Core flows work from a 360 px viewport through desktop widths without horizontal scrolling. | Browser checks at target widths |
| NFR-06 | Privacy | Collect minimal passenger data, never request card details, and avoid PII in logs and error messages. | Code review and log inspection |
| NFR-07 | Reliability | Checkouts survive application restarts; abandonment is enforced server-side; a failed transaction leaves no partial seat or ticket state; seed/reset restores a known demo state. | Restart and reset tests |
| NFR-08 | Observability | Structured logs include request identifiers and status outcomes without passwords, tokens, or unnecessary PII; a health endpoint is available. | Log and endpoint checks |
| NFR-09 | Maintainability | Use a modular monolith with clear boundaries, small dependencies, and no speculative abstractions. | Architecture review |
| NFR-10 | Testability | Unit tests cover rules, integration tests cover persistence and concurrency, and an end-to-end test covers the critical passenger journey. | Test suite run |
| NFR-11 | Localisation | English-first UI, BDT currency, and `Asia/Dhaka` display timezone; Bangla localisation is deferred. | UI review |
| NFR-12 | Compatibility | Support current versions of Chromium-based browsers, Firefox, and Edge; legacy browsers are out of scope. | Manual browser checks |
| NFR-13 | Deployability | Configuration is environment-based, secrets are not committed, and local setup is documented and repeatable. | Fresh-clone setup check |

## 6. Data and Integration Constraints

- No external railway, payment, email, SMS, analytics, or identity integrations in the MVP.
- No scraping, importing, or reproducing real railway operational data.
- Seed data is fictional, versioned, and clearly identifiable as demo content.
- The demo must not imply endorsement by or affiliation with a real operator.
- Real card data must never be collected or stored.

## 7. Requirement Acceptance

A requirement is accepted when:

1. Its user-facing behaviour and business rules are implemented.
2. Relevant tests pass.
3. Documentation and seed data are updated.
4. The demo disclosure remains accurate.
5. No real railway data or unverified integration claims are introduced.
