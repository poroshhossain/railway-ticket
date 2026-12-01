# User Stories and Acceptance Criteria

**Status:** Draft v0.2 — awaiting approval. Stories describe intended behaviour; they are not implementation authorization.

**Change note (v0.2):** US-04, US-06, and US-07 now describe checkout-without-hold and allocation at payment.

## Story Map

| ID | Role | Story | Priority | Requirements |
| --- | --- | --- | --- | --- |
| US-01 | Guest | Search demo services | Must | FR-02, FR-03 |
| US-02 | Guest | Inspect a schedule and seats | Must | FR-04 |
| US-03 | Guest / Passenger | Manage an account | Must | FR-05 |
| US-04 | Passenger | Start a checkout and select seats | Must | FR-06 |
| US-05 | Passenger | Enter passenger details | Must | FR-07 |
| US-06 | Passenger | Complete a successful simulated payment | Must | FR-08, FR-09 |
| US-07 | Passenger | Recover from a failed payment or a lost seat race | Must | FR-08, FR-16 |
| US-08 | Passenger | View bookings and ticket | Must | FR-09, FR-10 |
| US-09 | Passenger | Cancel a booking | Must | FR-11 |
| US-10 | Administrator | Manage demo schedules, fares, and seats | Must | FR-12 |
| US-11 | Administrator | Review demo bookings | Must | FR-13 |
| US-12 | Evaluator | Recognise the demo as fictional | Must | FR-01 |
| US-13 | Maintainer | Reset demo data | Should | FR-14 |

## US-01 — Search demo services (Must)

**As a** guest, **I want** to search by origin, destination, and date **so that** I can find a suitable demo service.

**Acceptance criteria**

- Given distinct demo stations and a date today or later, when I submit the search, then I see matching schedules ordered by departure with departure/arrival times, class fares, and remaining seats.
- Given a missing station, identical origin and destination, or a past date, then I see field-level validation and no search is submitted.
- Given no matching schedules, then I see an empty state with a clear message and the demo disclosure remains visible.
- The result page does not claim that any displayed service is real or currently operating.

## US-02 — Inspect a schedule and seats (Must)

**As a** guest, **I want** to inspect a schedule's classes, fares, and seat availability **so that** I can choose before signing in.

**Acceptance criteria**

- Given a search result, when I open it, then I see the origin–destination summary, departure and arrival times, class options, fares, and a server-derived seat map.
- The seat map distinguishes available, booked, and inactive seats without exposing another passenger's identity.
- Given that a displayed seat becomes unavailable, when I attempt to book it, then I receive a clear conflict message and refreshed availability instead of a successful booking.
- Fares are displayed in BDT and are not editable by the client.
- The seat map states that availability is confirmed only when payment completes.

## US-03 — Manage an account (Must)

**As a** guest, **I want** to register and sign in **so that** I can book and manage tickets.

**Acceptance criteria**

- Given a valid email and password, when I register, then a passenger account is created and I can sign in.
- Given an email already in use, then registration is rejected with a safe, non-enumerating message.
- Given valid credentials, when I sign in, then I can access passenger pages; when I sign out, protected pages are no longer accessible.
- Given an unauthenticated request to a protected page, then I am redirected or denied without exposing booking data.
- The `ADMIN` role cannot be self-assigned during registration.
- Email verification and password reset are outside the MVP.

## US-04 — Start a checkout and select seats (Must)

**As a** passenger, **I want** to select seats and start a checkout **so that** I can buy a ticket without a separate reservation step.

**Acceptance criteria**

- Given I am signed in and select one to six seats in one class, when I continue, then the server creates a `PENDING_PAYMENT` checkout with the requested seats, a fare snapshot, and a fixed total, and allocates no seat.
- Given a seat is already booked or inactive, then it is shown as unavailable and cannot be selected.
- Given another passenger books one of my selected seats after I started checkout, then my checkout is unchanged but my payment will fail without allocation or capture.
- Given two passengers select the same seat, then both may start a checkout; only one can complete payment for that seat.
- Given zero seats, more than six seats, seats from multiple classes, or a departed schedule, then the checkout is rejected.
- Given I change my seat selection before paying, then the checkout updates and the total is recalculated.
- No seat is reserved before payment succeeds.
- Adjacent seating is not guaranteed.

## US-05 — Enter passenger details (Must)

**As a** passenger, **I want** to provide a name and age for each selected seat **so that** the demo ticket identifies each passenger.

**Acceptance criteria**

- Given a valid checkout, when I enter details, then there is exactly one passenger record for each selected seat.
- Given missing or invalid fields, then payment is blocked with field-level errors.
- Given valid details, then I can review and edit them until payment is confirmed.
- The form never requests national ID, passport, card, or bank details.
- The server rejects a passenger count that does not match the selected seat count.

## US-06 — Complete a successful simulated payment (Must)

**As a** passenger, **I want** to complete a clearly labelled demo payment **so that** I receive a confirmed ticket.

**Acceptance criteria**

- Given a valid checkout and passenger details, when I reach payment, then I see the server-calculated total in BDT and a notice that payment is simulated.
- Given I choose the successful demo outcome and every selected seat is still available, then in one transaction the seats are allocated, the booking becomes `CONFIRMED`, a unique reference is issued, and a ticket is created.
- Given success, then I can open a printable ticket containing the reference, schedule, class, seats, passenger names, total, and demo disclosure.
- Given a repeated submission for the same payment action, then no duplicate allocation, capture, booking, or confirmation is created.
- No real card fields are displayed or accepted.

## US-07 — Recover from a failed payment or a lost seat race (Must)

**As a** passenger, **I want** a failed payment or a seat conflict to leave my checkout recoverable and cost me nothing **so that** I can try again.

**Acceptance criteria**

- Given a failed simulated payment, then the booking remains `PENDING_PAYMENT`, nothing is captured, no ticket is issued, and the failure is explained clearly.
- Given a selected seat was booked by someone else before my payment completed, then nothing is captured, no seats are allocated, and I see a clear conflict with refreshed availability.
- Given my passenger details were entered, then they are retained after the conflict so I do not retype them.
- Given the checkout is still open, then I can retry, choose different seats, or abandon the checkout.
- Given I choose different seats, then the total is recalculated before I pay again.
- Given my payment failed or lost a race, then it is shown as a failed attempt, never as a refund.
- The failure and conflict paths move no real money and are visibly labelled as simulated.

## US-08 — View bookings and ticket (Must)

**As a** passenger, **I want** to view my bookings and ticket **so that** I can travel with or manage my reservation.

**Acceptance criteria**

- Given I am signed in, when I open my bookings, then I see only my bookings with status, route, date, reference, and total.
- Given I open one of my bookings, then I see its details and, if confirmed, its printable ticket.
- Given I abandoned a checkout, then it appears read-only and clearly incomplete, with no ticket and no refund.
- Given I request another passenger's booking, then access is denied without revealing its contents.
- The ticket view carries the demo disclosure and is usable on a mobile viewport.

## US-09 — Cancel a booking (Must)

**As a** passenger, **I want** to cancel an eligible confirmed booking **so that** I can release the seats and record a demo refund.

**Acceptance criteria**

- Given a `CONFIRMED` booking before departure, when I confirm cancellation, then the booking becomes `CANCELLED`, its seats are released, and a simulated refund record is created.
- Given the scheduled departure has passed, then cancellation is rejected.
- Given a booking that is already cancelled or expired, then no second refund is created.
- Given a pending checkout, then cancellation is not offered; I can abandon it instead and no refund is created.
- Given cancellation succeeds, then the booking history shows the status and the simulated refund clearly.

## US-10 — Manage demo schedules, fares, and seats (Must)

**As an** administrator, **I want** to create and edit demo schedules **so that** the demo catalogue stays coherent.

**Acceptance criteria**

- Given a seeded route and train, when I create a schedule, then I can set the date, departure and arrival times, class fares, and seat inventory.
- Given invalid times, negative fares, duplicate seat labels, or conflicting inventory, then the save is rejected with clear validation.
- Given a valid edit, then the change is reflected in passenger search and availability without altering existing confirmed bookings.
- Given a schedule with active bookings, then I can deactivate or archive it but cannot hard-delete it.
- Given a non-administrator, then admin schedule routes are inaccessible.

## US-11 — Review demo bookings (Must)

**As an** administrator, **I want** to inspect and filter bookings **so that** I can understand demo activity.

**Acceptance criteria**

- Given I am an administrator, when I open the booking list, then I can filter by date, status, or reference and open a booking detail view.
- The detail view shows the booking state, schedule, seats, passenger names, total, and simulated payment/refund records.
- Given I am not an administrator, then the booking list and detail routes are inaccessible.
- The MVP does not let an administrator change payment outcomes or issue a refund manually.

## US-12 — Recognise the demo as fictional (Must)

**As an** evaluator, **I want** clear disclosure **so that** I never mistake the demo for a real railway service.

**Acceptance criteria**

- The notice “Demo only: all railway data and payments are fictional” (or equivalent) appears on search, results, checkout, ticket, and admin screens.
- No real operator logo, trademark, train number, or claimed operational status is displayed.
- The README and product documentation repeat the demo-only limitation.

## US-13 — Reset demo data (Should)

**As a** maintainer, **I want** a documented reset command **so that** I can restore a known fictional dataset before a demonstration.

**Acceptance criteria**

- The command requires explicit confirmation or an environment guard before deleting demo data.
- After reset, the seeded stations, routes, trains, schedules, fares, seats, and demo accounts are restored.
- The command is documented and is not exposed as a public application endpoint.

## Cross-Story Acceptance Criteria

- Core flows are keyboard operable and usable at a 360 px viewport.
- Errors do not expose stack traces, passwords, tokens, or another passenger's data.
- Empty, loading, and failure states are explicit.
- All critical booking invariants have automated test coverage.
