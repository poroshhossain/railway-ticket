# Schemas

Conventions: `_id` is `ObjectId`; all times are BSON `date` in UTC; money is `long` minor units (`145000` = BDT 1,450.00); business dates are `"YYYY-MM-DD"` strings in `Asia/Dhaka`; enums are exact.

## 1. Identity

Better Auth owns `user`, `session`, `account`, and `verification`. The app adds one field to `user` and never writes credentials itself.

| Collection | Key fields | Notes |
| --- | --- | --- |
| `user` | `_id`, `name`, `email`, `emailVerified`, `image`, `role`, `disabled`, `createdAt`, `updatedAt` | `role ∈ {PASSENGER, ADMIN}`; admins are seeded. Unique email is created by Better Auth. |
| `session` | `_id`, `userId`, `token`, `expiresAt`, `ipAddress`, `userAgent` | Library-owned; TTL cleanup is acceptable here. |
| `account` | `_id`, `userId`, `providerId`, `accountId`, `password` | Credential hash lives here, never on `user`. |
| `verification` | `_id`, `identifier`, `value`, `expiresAt` | Unused in v1 (no email verification). |

**Risk to verify before coding:** the Better Auth MongoDB adapter's `_id` type (ObjectId vs string). Every `userId` below must use the same type. Do not mix.

## 2. Catalogue

| Collection | Shape | Rules |
| --- | --- | --- |
| `stations` | `{_id, code, name, nameBn?, active, createdAt}` | `code` uppercase, unique. Synthetic names only. |
| `trains` | `{_id, code, name, active, createdAt}` | `code` unique. No real operator branding. |
| `coaches` | `{_id, trainId, position, code, classCode, seatCount, active}` | `(trainId, position)` unique; `classCode ∈ {SHOVON, SNEHA, SNIGDHA, AC_BERTH}` (synthetic set). |
| `seats` | `{_id, coachId, label, row, column, active}` | `(coachId, label)` unique. Label format `12A`. |

```jsonc
// routes
{ "_id": ObjectId, "code": "R-DHK-CTG", "name": "Demo Corridor A",
  "originStationId": ObjectId, "destinationStationId": ObjectId,
  "stopCount": 4, "segmentCount": 3, "active": true, "version": 1 }

// routeStops — ordered, contiguous, 0-based
{ "_id": ObjectId, "routeId": ObjectId, "stationId": ObjectId, "seq": 0,
  "arrivalOffsetMin": 0, "departureOffsetMin": 0, "distanceKm": 0 }
// seq 0: arrival = departure (origin). Last stop: no departure. Intermediate: dwell = departure - arrival.
```

```jsonc
// schedules
{ "_id": ObjectId, "trainId": ObjectId, "routeId": ObjectId,
  "serviceDate": "2026-12-05",          // Asia/Dhaka business date
  "originDepartureAt": ISODate("2026-12-05T04:30:00Z"),
  "segmentCount": 3,                     // copied from route; immutable
  "status": "ACTIVE",                    // ACTIVE | ARCHIVED
  "version": 7,                          // CAS serialisation point
  "createdAt": ISODate(), "updatedAt": ISODate() }

// fares — one row per OD pair and class
{ "_id": ObjectId, "scheduleId": ObjectId, "classCode": "SNIGDHA",
  "fromSeq": 0, "toSeq": 2, "amountMinor": Long("145000"), "currency": "BDT" }
```

Stop times are derived: `stop[k].departureAt = originDepartureAt + routeStops[k].departureOffsetMin`. No duplicated timestamps on the schedule.

## 3. Inventory

```jsonc
// inventory — one sellable seat on one schedule
{ "_id": ObjectId,
  "scheduleId": ObjectId,
  "seatId": ObjectId,        // seats._id (physical template)
  "coachId": ObjectId, "classCode": "SNIGDHA",
  "label": "C1-12A", "position": { "row": 3, "column": 2 },
  "active": true,            // admin deactivation only; never a booking flag
  "version": 4,              // CAS serialisation point vs allocation/deactivation
  "createdAt": ISODate() }
```

```jsonc
// seatSegments — THE allocation unit. One row per seat per occupied segment.
{ "_id": ObjectId,
  "scheduleId": ObjectId,
  "inventoryId": ObjectId,   // inventory._id
  "segmentIndex": 1,         // 0-based; segment k links stop k -> k+1
  "status": "BOOKED",        // HELD | BOOKED
  "active": true,            // false after release; drives the partial unique index
  "bookingId": ObjectId,
  "holdId": ObjectId | null,
  "expiresAt": ISODate | null,   // set only while HELD
  "allocatedAt": ISODate,
  "releasedAt": null,
  "releaseReason": null }        // CANCELLED | EXPIRED | SEAT_DEACTIVATED | HOLD_RELEASED
```

A booking of 2 seats over 3 segments inserts 6 rows. Adjacent journeys may reuse the same `inventoryId` on different `segmentIndex` values.

## 4. Checkout, booking, passengers

```jsonc
// holds (policy-gated by D19)
{ "_id": ObjectId, "bookingId": ObjectId, "userId": ObjectId,
  "scheduleId": ObjectId, "fromSeq": 0, "toSeq": 2,
  "inventoryIds": [ObjectId, ObjectId],
  "status": "ACTIVE",               // ACTIVE | CONSUMED | RELEASED | EXPIRED
  "expiresAt": ISODate(),           // min(createdAt + 10 min, departure(fromSeq))
  "createdAt": ISODate(), "closedAt": null, "closeReason": null }
```

```jsonc
// bookings
{ "_id": ObjectId,
  "reference": "RT-7K2M9Q",          // null until CONFIRMED; unique when a string
  "userId": ObjectId,
  "scheduleId": ObjectId, "routeId": ObjectId,
  "fromSeq": 0, "toSeq": 2,
  "classCode": "SNIGDHA",
  "status": "CONFIRMED",             // PENDING_PAYMENT | CONFIRMED | CANCELLED | EXPIRED
  "holdId": ObjectId | null,
  "inventoryIds": [ObjectId, ObjectId],   // 1..6, distinct
  "seatLabels": ["C1-12A", "C1-12B"],     // snapshot for display
  "passengerCount": 2,
  "currency": "BDT", "totalMinor": Long("290000"),
  "snapshot": {                       // immutable once CONFIRMED
    "trainCode": "T-104", "routeCode": "R-DHK-CTG",
    "origin": { "code": "DHK", "name": "Demo Central" },
    "destination": { "code": "CTG", "name": "Demo Port" },
    "departureAt": ISODate(), "arrivalAt": ISODate(),
    "seats": [{ "inventoryId": ObjectId, "label": "C1-12A", "coach": "C1" }] },
  "idempotencyKey": "b0e1...",          // sha256(userId|method path|raw key), not the raw header
  "idempotencyRequestHash": "9f2b...",  // sha256 of canonical request body; replay vs conflict
  "expiresAt": ISODate | null,       // hold or checkout window
  "createdAt": ISODate(), "updatedAt": ISODate(),
  "confirmedAt": ISODate | null, "cancelledAt": null, "expiredAt": null }
```

```jsonc
// passengers
{ "_id": ObjectId, "bookingId": ObjectId, "inventoryId": ObjectId,
  "seq": 1, "name": "Demo Passenger", "age": 34 }
```

## 5. Payment, refund, ticket, audit

```jsonc
// payments — no VOIDED state (D9): capture never happens without allocation
{ "_id": ObjectId, "bookingId": ObjectId, "userId": ObjectId,
  "provider": "SIMULATED", "status": "SUCCEEDED",   // INITIATED | SUCCEEDED | FAILED
  "amountMinor": Long("290000"), "currency": "BDT",
  "outcome": "SUCCESS",              // SUCCESS | FAILURE
  "failureReason": null,             // SEAT_UNAVAILABLE | CHECKOUT_CLOSED | TOTAL_MISMATCH | SIMULATED_FAILURE
  "idempotencyKey": "p-9c2...",        // same namespacing rule as bookings
  "idempotencyRequestHash": "41c7...",
  "createdAt": ISODate(), "completedAt": ISODate() }
```

```jsonc
// refunds — cancellation only
{ "_id": ObjectId, "bookingId": ObjectId, "paymentId": ObjectId,
  "amountMinor": Long("290000"), "currency": "BDT",
  "reason": "CANCELLATION", "status": "SIMULATED_COMPLETED", "createdAt": ISODate() }

// tickets — one per booking
{ "_id": ObjectId, "bookingId": ObjectId, "reference": "RT-7K2M9Q",
  "status": "ISSUED",                // ISSUED | VOIDED
  "snapshot": { /* copy of bookings.snapshot + passengers + total */ },
  "issuedAt": ISODate(), "voidedAt": null }

// auditRecords — append-only
{ "_id": ObjectId, "at": ISODate(),
  "actor": { "type": "USER", "userId": ObjectId | null },   // USER | ADMIN | SYSTEM
  "action": "BOOKING_CONFIRMED",
  "entityType": "booking", "entityId": ObjectId, "bookingId": ObjectId | null,
  "before": { "status": "PENDING_PAYMENT" }, "after": { "status": "CONFIRMED" },
  "requestId": "req-...", "metadata": { "seatCount": 2, "segmentCount": 2 } }
```

No passwords, tokens, full passenger payloads, or payment identifiers belong in `auditRecords`.

## 6. Validators

Apply `$jsonSchema` with `validationLevel: "strict"`, `validationAction: "error"`.

```js
// seatSegments
{ $jsonSchema: {
    bsonType: "object",
    required: ["scheduleId","inventoryId","segmentIndex","status","active","bookingId","allocatedAt"],
    properties: {
      _id:         { bsonType: "objectId" },
      scheduleId:  { bsonType: "objectId" },
      inventoryId: { bsonType: "objectId" },
      segmentIndex:{ bsonType: "int", minimum: 0 },
      status:      { enum: ["HELD", "BOOKED"] },
      active:      { bsonType: "bool" },
      bookingId:   { bsonType: "objectId" },
      holdId:      { bsonType: ["objectId", "null"] },
      expiresAt:   { bsonType: ["date", "null"] },
      allocatedAt: { bsonType: "date" },
      releasedAt:  { bsonType: ["date", "null"] },
      releaseReason: { bsonType: ["string", "null"] }
    } } }
```

```js
// bookings (abridged)
{ $jsonSchema: {
    bsonType: "object",
    required: ["userId","scheduleId","routeId","fromSeq","toSeq","classCode","status",
               "inventoryIds","passengerCount","totalMinor","currency","createdAt"],
    properties: {
      reference:    { bsonType: ["string","null"], pattern: "^RT-[A-Z0-9]{6}$" },
      fromSeq:      { bsonType: "int", minimum: 0 },
      toSeq:        { bsonType: "int", minimum: 1 },
      inventoryIds: { bsonType: "array", minItems: 1, maxItems: 6,
                      uniqueItems: true, items: { bsonType: "objectId" } },
      passengerCount:{ bsonType: "int", minimum: 1, maximum: 6 },
      totalMinor:   { bsonType: "long", minimum: 0 },
      currency:     { enum: ["BDT"] },
      status:       { enum: ["PENDING_PAYMENT","CONFIRMED","CANCELLED","EXPIRED"] }
    } } }
```

Validators **cannot** enforce: `toSeq > fromSeq`, `inventoryIds.length == passengerCount`, segment count matching the route, one passenger per inventory id, or “confirmed implies ticket”. Those are command-level guards plus tests.

## 7. Field-level rules

| Rule | Handling |
| --- | --- |
| `toSeq > fromSeq` | Reject at command level before insert |
| All `inventoryIds` share `scheduleId` and `classCode` | Transaction guard |
| `segmentIndex ∈ [0, schedule.segmentCount)` | Transaction guard; validator only guarantees ≥ 0 |
| `totalMinor` fixed at confirmation | Never recomputed after `CONFIRMED` |
| `reference` generated once | Retry the transaction on duplicate key |
| Released units retained | Set `active: false`; never delete |
| PII minimisation | Passengers store name and age only |
