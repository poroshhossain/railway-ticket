# Railway Ticket Booking Demo — Product Overview

**Status:** Draft v0.2 — awaiting product approval. This document is planning only and does not authorize implementation.

**Change note (v0.2):** the ten-minute seat hold is deferred. Checkout reserves no seat; seats are allocated when the simulated payment succeeds.

## 1. Problem

Passengers in Bangladesh need a clear way to search for railway services, understand fares and seat availability, book a ticket, retrieve it later, and cancel when plans change. A serious portfolio demo must also show the hard parts of the domain: seat inventory correctness under concurrent requests, explicit booking states, server-authoritative pricing, and role-based access.

The project is a **Bangladesh-focused demonstration product**, not a real ticketing operator. It is not affiliated with, endorsed by, or integrated with any railway operator. All stations, trains, routes, schedules, fares, seat maps, and availability are synthetic demo fixtures.

## 2. Product Summary

A responsive web application that supports a complete one-way booking journey:

1. Search demo services by origin, destination, and date.
2. Compare schedules, classes, fares, and availability.
3. Select seats and start a checkout.
4. Enter passenger details.
5. Complete a clearly labelled simulated payment.
6. Receive a booking reference and demo ticket.
7. View or cancel the booking later.
8. Administrators manage demo schedules, fares, seat inventory, and booking oversight.

The demo deliberately excludes real railway data, real money, and real operator integrations.

## 3. Users and Roles

| Role | Description | Main capabilities |
| --- | --- | --- |
| Guest | Unauthenticated visitor | Search services, view results and schedule details, register or log in |
| Passenger | Registered user | Start a checkout, select seats, enter passenger details, pay in demo mode, view own bookings and tickets, cancel eligible bookings |
| Administrator | Seeded privileged user | Create and edit demo schedules, fares, and seat inventory; view and filter all demo bookings |
| Maintainer (operational, not an app role) | Person running the demo | Seed or reset fictional fixtures using a documented command |

The MVP has no support-agent, conductor, finance, or operations roles. Administrators cannot process real payments or refunds.

## 4. MVP Boundary

The MVP includes:

- A visible, persistent demo-data disclosure.
- Public search for one-way journeys on a single date.
- Registered accounts with passenger and administrator roles.
- Seat-level availability for a demo schedule and class.
- Seat selection at checkout, with seats allocated only when payment succeeds; no temporary hold in v1.
- Passenger details for one to six seats in one travel class.
- A simulated payment adapter with success and failure outcomes.
- Booking confirmation, unique reference, and a printable ticket view.
- Passenger booking history and cancellation before departure.
- A simulated refund record; no real money moves.
- Admin management of demo schedules, fares, and seat inventory for pre-seeded routes and trains.
- Admin booking list and detail view.
- Seeded fictional data and a documented reset path.
- Automated tests for the critical booking, seat-conflict, and cancellation flows.

The MVP is complete only when a passenger can complete search → select seats → pay → ticket → cancel using fictional data, and the critical invariants are covered by tests.

Temporary seat holds are deliberately deferred to a later iteration. They are an additive change: an extra seat-allocation state plus an expiry, not a redesign (see `docs/domain/BUSINESS_RULES.md` §12, D16).

## 5. Out of Scope

- Real railway schedules, routes, trains, stations, fares, quotas, or availability.
- Integration with any railway operator, payment gateway, email provider, or SMS provider.
- Real payments, card storage, refunds, or financial settlement.
- Email verification, password reset by email, and notifications.
- Round trips, multi-city journeys, intermediate-stop inventory, and multi-leg pricing.
- Waiting lists, RAC, quotas, group bookings above six passengers, and seat-preference guarantees.
- QR codes, PDF generation, mobile apps, offline mode, and PWA installation.
- Bangla localisation in the MVP.
- Loyalty, coupons, analytics, advertising, and recommendation features.
- Production high availability, regulatory compliance, and multi-tenant operation.

See `SCOPE_AND_RISKS.md` for the detailed boundary and decision log.

## 6. Domain Vocabulary

| Term | Meaning in this project |
| --- | --- |
| Station | A synthetic boarding or alighting point in the demo catalogue |
| Route | A synthetic origin–destination pair; intermediate stops are outside the MVP |
| Train | A synthetic service identity with a fictional name or code |
| Schedule | A dated departure of a train on a route, with departure and arrival times |
| Travel class | A synthetic booking class with its own fare and seat inventory |
| Seat | A labelled position in a schedule's class inventory |
| Fare | The server-calculated price for one seat, stored in BDT minor units |
| Checkout | A `PENDING_PAYMENT` booking that records a seat selection and a fixed total but reserves nothing |
| Seat allocation | The link between a confirmed booking and a seat; only an active allocation occupies inventory |
| Booking | A passenger's purchase record for one schedule, one class, and one to six seats |
| Ticket | The passenger-facing view of a confirmed booking |
| Simulated payment | A demo-only payment outcome that never contacts a real provider |
| Simulated refund | A demo-only record created when an eligible booking is cancelled |

## 7. Goals and Success Criteria

- A first-time evaluator can complete the core journey without guidance.
- The application never presents synthetic data as real railway information.
- Two concurrent attempts cannot confirm the same seat for the same schedule.
- A payment that loses a seat race captures nothing and leaves no partial allocation.
- Prices are calculated on the server and cannot be changed by the client.
- Passengers can access only their own bookings; administrators have explicit privileges.
- The core flow works on a 360 px viewport and with a keyboard.
- Critical business rules are covered by automated tests.
- The repository contains clear product, architecture, and run instructions.

## 8. Product Principles

- **Demo honesty:** label fictional data and simulated payments everywhere they matter.
- **Server authority:** the server owns availability, pricing, allocation, booking state, and permissions.
- **Transactional correctness:** seat allocation and cancellation must be atomic.
- **Minimal data:** collect only what the demo needs; never request card details or national identifiers.
- **Simple architecture:** a modular monolith is preferred over distributed systems for this scope.
- **Explicit states:** booking transitions are visible and testable.
- **No invented operations:** use neutral, synthetic names and clearly labelled examples.

## 9. Documentation Map

- `docs/product/OVERVIEW.md` — problem, roles, MVP boundary, and principles.
- `docs/product/REQUIREMENTS.md` — functional and non-functional requirements.
- `docs/product/USER_STORIES.md` — user stories and acceptance criteria.
- `docs/product/SCOPE_AND_RISKS.md` — detailed scope, assumptions, risks, and blocking decisions.
