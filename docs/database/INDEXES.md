# Indexes

Every index below is part of the design, not an optimisation afterthought. The first one is the correctness guarantee for duplicate prevention.

## 1. The critical index

```js
db.seatSegments.createIndex(
  { scheduleId: 1, inventoryId: 1, segmentIndex: 1 },
  {
    name: "uq_active_seat_segment",
    unique: true,
    partialFilterExpression: { active: true }
  }
)
```

**What it guarantees:** for one schedule and one physical seat, a given segment can be active at most once. Two bookings whose ranges overlap share at least one `segmentIndex`, so the second `insertMany` fails with `E11000`. Adjacent, non-overlapping journeys use disjoint `segmentIndex` values and both succeed.

**Why partial:** released rows must remain for history and audit. Setting `active: false` removes the row from the index, freeing the slot without deleting evidence.

**Why `scheduleId` is included:** `inventoryId` already belongs to one schedule, but carrying `scheduleId` lets availability queries and conflict checks be served by the index prefix.

## 2. Unique constraints

| Collection | Index | Options | Enforces |
| --- | --- | --- | --- |
| `seatSegments` | `{scheduleId:1, inventoryId:1, segmentIndex:1}` | unique, partial `{active:true}` | I1: one active allocation per seat-segment |
| `inventory` | `{scheduleId:1, seatId:1}` | unique | One seat instance per schedule |
| `holds` | `{bookingId:1}` | unique, partial `{status:"ACTIVE"}` | One active hold per booking |
| `bookings` | `{reference:1}` | unique, partial `{reference:{$type:"string"}}` | References unique; pending bookings have none |
| `bookings` | `{idempotencyKey:1}` | unique, partial `{idempotencyKey:{$type:"string"}}` | Replayed checkout returns the original |
| `payments` | `{idempotencyKey:1}` | unique | No duplicate capture |
| `refunds` | `{bookingId:1}` | unique, partial `{status:"SIMULATED_COMPLETED"}` | I7: one refund per booking |
| `tickets` | `{bookingId:1}` | unique | One ticket per booking |
| `tickets` | `{reference:1}` | unique | Ticket reference is unique |
| `passengers` | `{bookingId:1, inventoryId:1}` | unique | One passenger per seat per booking |
| `fares` | `{scheduleId:1, classCode:1, fromSeq:1, toSeq:1}` | unique | No ambiguous OD price |
| `routeStops` | `{routeId:1, seq:1}` | unique | Ordered stops are unambiguous |
| `routeStops` | `{routeId:1, stationId:1}` | unique | A station appears once per route |
| `schedules` | `{trainId:1, serviceDate:1}` | unique | One run per train per business date |
| `coaches` | `{trainId:1, position:1}` | unique | Consist order is fixed |
| `seats` | `{coachId:1, label:1}` | unique | Seat labels unique inside a coach |
| `stations` | `{code:1}` | unique | Station codes |
| `trains` | `{code:1}` | unique | Train codes |
| `routes` | `{code:1}` | unique | Route codes |
| `user` | `{email:1}` | unique (Better Auth) | One account per email |

## 3. Query indexes

| Collection | Index | Serves |
| --- | --- | --- |
| `schedules` | `{routeId:1, serviceDate:1, status:1}` | Search by OD and date |
| `schedules` | `{originDepartureAt:1}` | Departure sweeps and “departed” labels |
| `routeStops` | `{routeId:1, seq:1}` | Stop sequence lookup |
| `inventory` | `{scheduleId:1, classCode:1, active:1}` | Seat map by class |
| `seatSegments` | `{scheduleId:1, segmentIndex:1, active:1}` | Availability for a segment range |
| `seatSegments` | `{bookingId:1, active:1}` | Release on cancel or expiry |
| `seatSegments` | `{holdId:1}` | Release by hold |
| `seatSegments` | `{status:1, expiresAt:1}` partial `{status:"HELD"}` | Hold-expiry sweep |
| `bookings` | `{userId:1, createdAt:-1}` | Passenger history |
| `bookings` | `{scheduleId:1, status:1}` | Material-edit lock check |
| `bookings` | `{status:1, expiresAt:1}` partial `{status:"PENDING_PAYMENT"}` | Abandoned-checkout cleanup |
| `passengers` | `{bookingId:1, seq:1}` | Ticket rendering |
| `payments` | `{bookingId:1, createdAt:-1}` | Payment history on a booking |
| `auditRecords` | `{entityType:1, entityId:1, at:-1}` | Entity timeline |
| `auditRecords` | `{bookingId:1, at:-1}` | Booking timeline |
| `auditRecords` | `{at:-1}` | Operator review |

## 4. Availability query shape

Remaining seats for one class on `[fromSeq, toSeq)`:

```js
const seatIds = db.inventory.distinct("_id", {
  scheduleId: scheduleId, classCode: classCode, active: true
});

const busy = db.seatSegments.distinct("inventoryId", {
  scheduleId: scheduleId,
  inventoryId: { $in: seatIds },
  segmentIndex: { $gte: fromSeq, $lt: toSeq },
  active: true
});

const available = seatIds.filter(id => !busy.includes(id));
```

For a seat map, project `seatSegments` for the requested range and mark each seat. This is a read; it is allowed to be stale by milliseconds, and the payment transaction revalidates.

## 5. Index anti-patterns

| Anti-pattern | Why it is wrong here |
| --- | --- |
| TTL index on `holds` or `seatSegments` | TTL deletes documents. Deleting a hold or unit does not run release logic, and TTL runs roughly once per minute, so it cannot enforce exact expiry. Use an explicit sweep plus lazy checks. |
| TTL index on `bookings` | Destroys history and audit evidence. |
| Unique index including `active` as a key field | `{active:1}` in the key does not prevent two `true` rows; the flag must be in `partialFilterExpression`. |
| Indexing `status` alone on `seatSegments` | Low selectivity; the partial `HELD` index covers the sweep. |
| Indexing every field | Write amplification on the hottest collection. |

## 6. Build and rollout notes

- Create unique and partial indexes **before** seeding or accepting traffic; a failed build on duplicate data is the intended signal.
- Use `createIndexes` with a consistent name so environments can be compared.
- Index creation is not part of this document; it will be a migration step once implementation is authorised.
- Verify index existence and uniqueness in integration tests against a real replica set, not a mock.
