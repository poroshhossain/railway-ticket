# Passenger and Admin UX

**Status:** Proposal v0.1 — not approved. Design only; see `README.md`.

**Basis:** the owner's selected stack (Next.js App Router, shadcn/ui, Tailwind, Better Auth) and the API proposal in `docs/api/`. The product, domain, and API documents are still drafts: the approval record in `docs/product/SCOPE_AND_RISKS.md` is empty, and `docs/architecture/ARCHITECTURE.md` still describes Django/PostgreSQL/HTMX. Nothing here overrides those documents.

## 1. What this covers

| Requested | Where |
| --- | --- |
| Sitemap, navigation | this file, §2–§3 |
| User flows | `FLOWS.md` |
| Page specifications | `PAGES.md` |
| Wireframes | `WIREFRAMES.md` |
| Design system | `DESIGN_SYSTEM.md` |
| Responsive behaviour | `RESPONSIVE.md` |
| Accessibility | `ACCESSIBILITY.md` |
| Loading, empty, error states | `STATES.md` |

## 2. Sitemap

```mermaid
flowchart TD
    Root["/ Search"] --> Results["/search Results"]
    Results --> Detail["/schedules/[id] Detail + seat map"]

    Detail -->|guest continues| Login["/login"]
    Detail -->|guest registers| Register["/register"]
    Login --> Passenger["/checkout/[id] Passengers"]
    Register --> Passenger
    Detail -->|signed in| Passenger

    Passenger --> Payment["/checkout/[id]/payment Review and pay"]
    Payment -->|success| Confirmation["/checkout/[id]/confirmation"]
    Payment -->|declined or conflict| Payment
    Confirmation --> Ticket["/bookings/[id]/ticket"]
    Confirmation --> Bookings["/bookings"]

    Bookings --> BookingDetail["/bookings/[id]"]
    BookingDetail --> Ticket
    BookingDetail -->|cancel| Bookings

    Admin["/admin Dashboard"] --> AdminSchedules["/admin/schedules"]
    Admin --> AdminBookings["/admin/bookings"]
    AdminSchedules --> ScheduleNew["/admin/schedules/new"]
    AdminSchedules --> ScheduleEdit["/admin/schedules/[id]"]
    AdminBookings --> AdminBookingDetail["/admin/bookings/[id]"]

    System["/forbidden · not-found · /error"]:::system
    classDef system fill:#eee,stroke:#999,stroke-dasharray:4 3
```

Public routes are indexable in the demo; booking, checkout, and admin routes are `noindex`.

## 3. Route map

| Route | Access | Renders |
| --- | --- | --- |
| `/` | Public | Search form, demo notice, sample stations |
| `/search` | Public | Results for `from`, `to`, `date` |
| `/schedules/[scheduleId]` | Public | Schedule detail, class tabs, seat map, fare summary |
| `/login`, `/register` | Public | Auth forms (Better Auth) |
| `/checkout/[bookingId]` | Owner | Passenger details for each selected seat |
| `/checkout/[bookingId]/payment` | Owner | Review, demo outcome, pay |
| `/checkout/[bookingId]/confirmation` | Owner | Success record, reference, next actions |
| `/bookings` | Passenger | Own booking list |
| `/bookings/[bookingId]` | Owner | Booking detail, ticket, cancel |
| `/bookings/[bookingId]/ticket` | Owner | Printable ticket |
| `/admin` | Admin | Operational summary and links |
| `/admin/schedules` | Admin | Schedule list and filters |
| `/admin/schedules/new` | Admin | Create schedule |
| `/admin/schedules/[scheduleId]` | Admin | Edit fares, times, seat inventory |
| `/admin/bookings` | Admin | All bookings, filtered |
| `/admin/bookings/[bookingId]` | Admin | Booking, payments, refunds, audit |

Ownership failures render `not-found`, not `forbidden`, matching the API's 404 rule so booking IDs do not leak.

## 4. Navigation model

- **Public header:** wordmark, "Search", "My bookings" (hidden when signed out), "Sign in" / account menu. No mega-menu, no footer sitemap.
- **Passenger header:** same, with account menu (bookings, sign out) and no "Admin" link unless the role is `ADMIN`.
- **Admin shell:** separate visual context — left sidebar (Schedules, Bookings), top bar with "Exit admin", and a persistent `ADMIN` chip. The passenger header is not reused, so an operator never confuses the two modes.
- **Checkout:** deliberately minimal — wordmark, demo banner, step indicator, "Need help?" link. No search box, so a stray click cannot destroy the checkout.
- **Back behaviour:** browser back from payment returns to passengers with state intact; back from confirmation returns to the ticket, not the payment form.

## 5. Journey framing

The seat selection screen is the pivot. Before it, everything is anonymous and reversible. After it, the user is inside a 30-minute checkout.

```mermaid
flowchart LR
    A[Explore<br/>public, no side effects] --> B[Commit<br/>checkout starts, 30 min]
    B --> C[Purchase<br/>atomic, irreversible without cancellation]
    C --> D[Manage<br/>view, print, cancel]
```

The UI must make that boundary visible: a step indicator appears only after a checkout exists, and the demo disclosure never disappears.

## 6. Principles

1. **Say what is true.** "No seat is reserved until payment succeeds" appears on the seat map, not in a FAQ.
2. **One primary action per screen.** Seat selection → Continue; passengers → Continue to payment; payment → Pay.
3. **Server truth wins.** Availability, totals, and state are re-read after every mutation. The UI never computes a price.
4. **Failures are recoverable, not punitive.** A lost seat race keeps passenger details and returns to the same checkout.
5. **Mobile is the primary viewport.** 360 px is the design width, not a degraded case.
6. **Fictional data is labelled, not disguised.** The demo notice is part of the layout, not a dismissible toast.
7. **No dead ends.** Every empty or error state names the next action.

## 7. Decisions this design requires

| ID | Decision | Recommendation | Status |
| --- | --- | --- | --- |
| U1 | Checkout shape | Seats on the schedule page, then **two** post-selection steps (passengers, then review+pay). Avoids a four-step wizard for two fields per seat. | Proposed |
| U2 | Guest seat selection | Guests may select seats locally; "Continue" opens sign-in and returns to the same selection. Checkout is only created after authentication. | Proposed |
| U3 | Payment control | Two explicitly labelled buttons: "Pay BDT X (demo success)" and "Simulate a decline". The demo is never disguised as a real gateway. | Proposed |
| U4 | Seat map form | 2+2 coach grid with an aisle, buttons with `aria-pressed`, roving tabindex. Not a canvas, not a true `role="grid"`. | Proposed |
| U5 | Countdown | Show a quiet "Expires in 27:31" from the server value; never block input on the client clock. | Proposed |
| U6 | Status language | Internal states map to human labels; `PENDING_PAYMENT` is "Awaiting payment", never "Pending". | Proposed |
| U7 | Class change | Changing class clears the selection after a confirmation, and the total is recomputed server-side. | Proposed |
| U8 | Admin scope | Schedules and bookings only. Stations, trains, and routes are seeded and have no admin UI. | Proposed |
| U9 | Demo notice | A persistent top banner plus an inline note on search, results, checkout, ticket, and admin. Not dismissible. | Proposed |
| U10 | Ticket output | Screen and print stylesheet only. No PDF, QR, email, or download in v1. | Proposed |
| U11 | Checkout time limit | 30-minute expiry conflicts with WCAG 2.2.1. Recommend a 5-minute warning plus one 10-minute extension, which needs a domain decision. | Open |

Open questions are listed in `PAGES.md` §12.

## 8. Vocabulary in the interface

| System term | UI label | Notes |
| --- | --- | --- |
| `PENDING_PAYMENT` | Awaiting payment | Plus "Expires in mm:ss" |
| `CONFIRMED` | Confirmed | Derived chip "Departed" after departure |
| `CANCELLED` | Cancelled | Shows refund line |
| `EXPIRED` | Expired | Reason: abandoned, timed out, departed |
| Seat `BOOKED` | Booked | Never shows who |
| Seat `INACTIVE` | Unavailable | Distinct from booked |
| Checkout | Checkout | Not "reservation", not "hold" |
| Fare | Fare | "Total" only for the sum |
| Reference | Booking reference | Format `RT-7K2M9Q` |

## 9. Non-goals

No Bangla localisation, dark mode, PWA, offline booking, QR/PDF, notifications, waiting lists, multi-leg UI, seat preferences, or admin station CRUD. These are product-scope exclusions, not design omissions.

## 10. Traceability

| Screen | Requirements |
| --- | --- |
| Search, results | FR-02, FR-03, US-01 |
| Schedule detail, seat map | FR-04, US-02 |
| Auth | FR-05, US-03 |
| Seats and checkout | FR-06, US-04 |
| Passenger details | FR-07, US-05 |
| Payment | FR-08, US-06, US-07 |
| Confirmation, ticket | FR-09, US-06 |
| Booking history | FR-10, US-08 |
| Cancellation | FR-11, US-09 |
| Admin schedules | FR-12, US-10 |
| Admin bookings | FR-13, US-11 |
| Demo disclosure | FR-01, BR-02, US-12 |
