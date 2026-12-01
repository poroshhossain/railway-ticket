# Endpoint Catalogue

All paths are prefixed with `/api/v1`. Full schemas are in `openapi.yaml`. Conventions, errors, pagination, and idempotency are in `README.md`.

## 1. Public catalogue

### `GET /health`

`200` → `{ "status": "ok", "version": "1.0.0", "time": "2026-12-05T04:30:00Z" }`

### `GET /stations`

Query: `q` (optional, 1–80 chars, prefix match on code or name), `limit` (default 100, max 200).

`200` → `{ "data": [ { "id", "code", "name", "active" } ] }`, sorted by `name`.

### `GET /stations/{stationId}`

`200` → station. `404 NOT_FOUND` if missing or inactive.

## 2. Search and availability

### `GET /search`

| Query | Required | Rules |
| --- | --- | --- |
| `fromStationId` | yes | Valid station, `≠ toStationId` |
| `toStationId` | yes | Valid station |
| `date` | yes | `YYYY-MM-DD`, today or later in `Asia/Dhaka` |
| `classCode` | no | Filters the returned classes |

A schedule matches only if both stations appear on its route with `fromSeq < toSeq`. Results are ordered by departure.

```json
{
  "query": { "fromStationId": "6510...", "toStationId": "6511...", "date": "2026-12-05" },
  "results": [
    {
      "scheduleId": "665f...",
      "serviceDate": "2026-12-05",
      "fromSeq": 0,
      "toSeq": 2,
      "originDepartureAt": "2026-12-05T04:30:00Z",
      "arrivalAt": "2026-12-05T08:10:00Z",
      "durationMinutes": 220,
      "train": { "code": "T-104", "name": "Demo Intercity 1" },
      "route": { "id": "6512...", "code": "R-DHK-CTG" },
      "classes": [
        { "classCode": "SNIGDHA", "fareMinor": 145000, "currency": "BDT", "seatsAvailable": 42 }
      ]
    }
  ]
}
```

`200` with an empty `results` array is valid. `400 VALIDATION_FAILED` for a bad station, equal endpoints, or a past date.

`seatsAvailable` is the minimum free-seat count across the whole range, not per segment.

### `GET /schedules/{scheduleId}`

`200` → schedule with ordered stops and class inventory summary.

```json
{
  "id": "665f...", "serviceDate": "2026-12-05", "status": "ACTIVE",
  "originDepartureAt": "2026-12-05T04:30:00Z",
  "train": { "id": "6513...", "code": "T-104", "name": "Demo Intercity 1" },
  "route": {
    "id": "6512...", "code": "R-DHK-CTG", "segmentCount": 3,
    "stops": [
      { "seq": 0, "station": { "id", "code", "name" }, "arrivalAt": null, "departureAt": "...", "distanceKm": 0 }
    ]
  },
  "classes": [ { "classCode": "SNIGDHA", "coachCount": 2, "seatCount": 120 } ]
}
```

`404 NOT_FOUND` if the schedule does not exist. Archived schedules remain readable but are not bookable.

### `GET /schedules/{scheduleId}/availability`

| Query | Required | Rules |
| --- | --- | --- |
| `fromSeq` | yes | `0 ≤ fromSeq < toSeq` |
| `toSeq` | yes | `≤ segmentCount` |
| `classCode` | yes | One class |

```json
{
  "scheduleId": "665f...", "fromSeq": 0, "toSeq": 2, "classCode": "SNIGDHA",
  "fareMinor": 145000, "currency": "BDT",
  "totalSeats": 120, "availableSeats": 42,
  "seats": [ { "inventoryId": "666a...", "label": "C1-12A", "coachCode": "C1", "available": true } ]
}
```

This is the authoritative pre-payment snapshot. It can still change before payment; the payment transaction revalidates. `400` for an invalid range; `404` for an unknown schedule.

## 3. Account

### `GET /me`

`200` → `{ "id", "name", "email", "role" }`. `401` when unauthenticated.

## 4. Bookings and holds

### Hold lifecycle

A hold is a **sub-resource of a pending checkout**, not a standalone bookable object. There is deliberately no `POST /holds` and no `GET /holds` collection:

- A hold exists only because a `PENDING_PAYMENT` booking asked for seats, so it inherits the booking's owner, schedule, class, and segment range. A separate resource could describe a hold with no booking, which the domain forbids.
- Creating one is part of `POST /bookings`; there is no second creation path to keep consistent.
- Ending one is `POST /bookings/{id}/abandon` (explicit) or server-side expiry (implicit). No `DELETE` is offered, because releasing a hold while keeping the checkout alive would let the same user pay for seats they no longer own.

| Hold status | Entered by | Booking status | Payable |
| --- | --- | --- | --- |
| `ACTIVE` | Checkout (D19 policy) | `PENDING_PAYMENT` | yes, before `expiresAt` |
| `CONSUMED` | Successful payment | `CONFIRMED` | no |
| `RELEASED` | `abandon`, or seat change via `PATCH` | `PENDING_PAYMENT` or `EXPIRED` | only if a new hold is active |
| `EXPIRED` | Sweep at `now >= expiresAt` | `EXPIRED` | no |

Expiry is lazy plus swept: the API never relies on a client to expire anything. A response may still say `ACTIVE` moments before the sweep; the payment transaction re-checks `expiresAt` and departure and returns `409 CHECKOUT_EXPIRED`. Clients must treat the server's answer as authoritative, not their own clock.

Under D16 (no hold) the sub-resource never exists: `hold` is `null`, `GET .../hold` returns `404`, and the checkout window is tracked only by `bookings.expiresAt` / `checkoutExpiresAt`.

### `POST /bookings`

Auth: passenger. Header: `Idempotency-Key` required.

```json
{
  "scheduleId": "665f...",
  "fromSeq": 0,
  "toSeq": 2,
  "classCode": "SNIGDHA",
  "inventoryIds": ["666a...", "666b..."],
  "passengers": [
    { "inventoryId": "666a...", "name": "Demo Passenger A", "age": 34 },
    { "inventoryId": "666b...", "name": "Demo Passenger B", "age": 29 }
  ]
}
```

`passengers` is optional at creation; if present, its length must equal `inventoryIds`.

**`201 Created`** → booking. `Location: /api/v1/bookings/{id}`.

```json
{
  "id": "6670...", "reference": null, "status": "PENDING_PAYMENT",
  "schedule": { "id": "665f...", "serviceDate": "2026-12-05", "originDepartureAt": "..." },
  "journey": {
    "fromSeq": 0, "toSeq": 2,
    "origin": { "id", "code", "name" }, "destination": { "id", "code", "name" },
    "departureAt": "...", "arrivalAt": "..."
  },
  "classCode": "SNIGDHA",
  "seats": [ { "inventoryId": "666a...", "label": "C1-12A", "coachCode": "C1" } ],
  "passengers": [],
  "totalMinor": 290000, "currency": "BDT",
  "hold": { "id": "6681...", "status": "ACTIVE", "expiresAt": "2026-12-05T04:40:00Z" },
  "checkoutExpiresAt": "2026-12-05T04:40:00Z",
  "ticket": null,
  "createdAt": "...", "updatedAt": "..."
}
```

Behaviour depends on policy:

| Policy | Seats at creation | `hold` | Failure mode |
| --- | --- | --- | --- |
| D16 (no hold) | Nothing allocated; fail-fast check only | `null` | `409 SEAT_UNAVAILABLE` if a seat is already taken |
| D19 (hold) | `HELD` units allocated atomically | Object with `expiresAt` | `409 SEAT_UNAVAILABLE` on duplicate key |

Errors: `400` validation, `401`, `404` schedule, `409 SEAT_UNAVAILABLE`, `409 SCHEDULE_UNAVAILABLE`, `409 IDEMPOTENCY_*`.

Replay: same `Idempotency-Key` and body → `200` with the existing booking and `Idempotency-Replayed: true`.

### `GET /bookings`

Auth: passenger. Own bookings only. Cursor pagination, ordered by `createdAt desc`.

Query: `status`, `cursor`, `limit`.

`200` → `{ "data": [BookingListItem], "page": {...} }`.

### `GET /bookings/{bookingId}`

Owner or admin. `404` if not visible to the caller. Returns the full booking including `hold`, `ticket`, and `refund`.

### `PATCH /bookings/{bookingId}`

Owner. Only while `PENDING_PAYMENT`. At least one field required.

```json
{ "inventoryIds": ["666c..."], "passengers": [ { "inventoryId": "666c...", "name": "...", "age": 40 } ] }
```

- Replaces the selection and/or passenger list.
- Recomputes `totalMinor` from server fares. A client-supplied total is rejected as `UNKNOWN_FIELD`.
- With holds enabled, old units are released and new units claimed in one transaction.
- `409 BOOKING_NOT_PENDING` after confirmation, cancellation, or expiry.
- `409 SEAT_UNAVAILABLE` if a new seat is taken.

### `GET /bookings/{bookingId}/hold`

Owner. `200` → hold `{ id, status, expiresAt, createdAt, releasedAt }`. `404` when the booking has no hold (no-hold policy or hold already closed).

### `POST /bookings/{bookingId}/abandon`

Owner. No body. Releases the hold if present and moves the booking to `EXPIRED` with reason `ABANDONED`.

`204` on success, including when already expired (idempotent). `409 BOOKING_NOT_PENDING` if confirmed or cancelled.

## 5. Payments

### `POST /bookings/{bookingId}/payments`

Owner. Header: `Idempotency-Key` required.

```json
{ "outcome": "SUCCESS" }
```

`outcome ∈ {SUCCESS, FAILURE}` is the demo control for the simulated adapter. No card fields exist in the contract.

**`200` — simulated success**

```json
{
  "payment": { "id": "6690...", "status": "SUCCEEDED", "amountMinor": 290000, "currency": "BDT", "completedAt": "..." },
  "booking": { "id": "6670...", "status": "CONFIRMED", "reference": "RT-7K2M9Q" },
  "ticket": { "id": "66a1...", "reference": "RT-7K2M9Q", "status": "ISSUED", "issuedAt": "..." }
}
```

**`200` — simulated decline**

Same shape with `payment.status = "FAILED"`, `failureReason = "SIMULATED_FAILURE"`, `booking.status = "PENDING_PAYMENT"`, `ticket = null`. This is a successful API call, not an error.

**`409 SEAT_UNAVAILABLE`** — the transaction could not allocate every seat. Nothing was captured, nothing was allocated, and a failed attempt is recorded.

```json
{
  "type": "https://api.example.com/problems/seat-unavailable",
  "code": "SEAT_UNAVAILABLE", "status": 409,
  "detail": "One or more selected seats were booked before payment completed.",
  "conflicts": [ { "inventoryId": "666b...", "label": "C1-12B" } ]
}
```

**`409 CHECKOUT_EXPIRED`** — hold or checkout window closed, or departure passed.

Replay with the same key returns the original result and `Idempotency-Replayed: true`.

### `GET /bookings/{bookingId}/payments`

Owner or admin. `200` → `{ "data": [Payment] }`, newest first. Bounded; no cursor.

## 6. Ticket

### `GET /bookings/{bookingId}/ticket`

Owner or admin. `200` → immutable snapshot with `status` (`ISSUED` or `VOIDED`). A voided ticket remains readable by its owner. `404` when no ticket was issued.

The printable page is a Next.js route that consumes this JSON; the API does not render or PDF it.

## 7. Cancellation and refunds

### `POST /bookings/{bookingId}/cancel`

Owner. No body required.

**`200`**

```json
{
  "booking": { "id": "6670...", "status": "CANCELLED", "cancelledAt": "..." },
  "ticket": { "status": "VOIDED", "voidedAt": "..." },
  "refund": { "id": "66b2...", "amountMinor": 290000, "currency": "BDT", "status": "SIMULATED_COMPLETED", "createdAt": "..." }
}
```

- Allowed only for `CONFIRMED` and `now < departure`.
- Atomic: booking, seat release, ticket voiding, refund.
- Repeated cancellation returns the existing result. No second refund.
- `409 BOOKING_NOT_CANCELLABLE` for pending, expired, already-cancelled, or departed bookings.

### `GET /bookings/{bookingId}/refunds`

Owner or admin. `200` → `{ "data": [Refund] }`; at most one entry. Refunds exist only for cancellations.

## 8. Admin

All admin routes require `ADMIN`; otherwise `403 FORBIDDEN`.

### `GET /admin/schedules`

Query: `serviceDate`, `routeId`, `trainId`, `status`, `cursor`, `limit`. Ordered by `serviceDate asc, originDepartureAt asc`.

`200` → `{ "data": [AdminScheduleListItem], "page": {...} }`.

### `POST /admin/schedules`

```json
{
  "trainId": "6513...",
  "routeId": "6512...",
  "serviceDate": "2026-12-20",
  "originDepartureAt": "2026-12-20T04:30:00Z",
  "fares": [
    { "classCode": "SNIGDHA", "fromSeq": 0, "toSeq": 1, "amountMinor": 70000 },
    { "classCode": "SNIGDHA", "fromSeq": 0, "toSeq": 2, "amountMinor": 145000 },
    { "classCode": "SNIGDHA", "fromSeq": 1, "toSeq": 2, "amountMinor": 80000 }
  ]
}
```

- `fares` must cover every class of the train and every OD pair on the route, exactly once.
- Departure must be in the future.
- Inventory is materialised from the train's coaches and seats.
- `201` with the schedule and `inventoryCount`.
- `409 SCHEDULE_DUPLICATE` for the same `(trainId, serviceDate)`.

### `GET /admin/schedules/{scheduleId}`

`200` → schedule with stops, classes, fares, and inventory counts. `404` if unknown.

### `PATCH /admin/schedules/{scheduleId}`

Editable: `originDepartureAt` (material), `fares` (non-material).

- `409 SCHEDULE_LOCKED` if a material field changes while any pending or confirmed booking exists.
- Fare edits affect only new bookings; existing bookings keep their snapshot.

### `POST /admin/schedules/{scheduleId}/archive`

`200` → schedule with `status: "ARCHIVED"`. Removes it from search and blocks new checkouts; existing bookings and tickets remain valid.

### `POST /admin/schedules/{scheduleId}/activate`

`200` → `ACTIVE`, if departure is in the future and material rules allow.

### `PATCH /admin/schedules/{scheduleId}/seats/{inventoryId}`

```json
{ "active": false }
```

- Deactivation requires zero active allocations: otherwise `409 SEAT_OCCUPIED`.
- Reactivation requires the seat to still exist in the coach template.

### `GET /admin/bookings`

Query: `status`, `serviceDate`, `reference` (exact), `cursor`, `limit`. Ordered by `createdAt desc`.

`200` → `{ "data": [BookingListItem], "page": {...} }`.

### `GET /admin/bookings/{bookingId}`

`200` → full booking with `payments`, `refunds`, `ticket`, and `hold`. `404` if unknown.

### `GET /admin/bookings/{bookingId}/audit`

Cursor pagination, ordered by `at desc`. `200` → `{ "data": [AuditRecord], "page": {...} }`.

## 9. Reference flows

### Happy path (no hold)

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    C->>A: GET /search
    C->>A: GET /schedules/{id}/availability
    C->>A: POST /bookings (Idempotency-Key)
    A-->>C: 201 PENDING_PAYMENT
    C->>A: PATCH /bookings/{id} (passengers)
    A-->>C: 200
    C->>A: POST /bookings/{id}/payments {outcome:SUCCESS}
    A-->>C: 200 CONFIRMED + ticket
    C->>A: GET /bookings/{id}/ticket
```

### Seat lost between checkout and payment

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    C->>A: POST /bookings/{id}/payments
    A-->>C: 409 SEAT_UNAVAILABLE
    Note over A: nothing captured, failed attempt recorded
    C->>A: GET /schedules/{id}/availability
    C->>A: PATCH /bookings/{id} (new seats)
    C->>A: POST /bookings/{id}/payments
```

### Hold expiry (D19 only)

`POST /bookings` returns `hold.expiresAt`. The client polls `GET /bookings/{id}/hold` or reacts to `409 CHECKOUT_EXPIRED`. Expired holds release their units; the booking becomes `EXPIRED` and cannot be paid.
