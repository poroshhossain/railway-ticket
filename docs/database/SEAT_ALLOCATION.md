# Seat Allocation Across Segments

This is the core of the design. Everything else supports it.

## 1. Route, stops, segments

A route is an ordered list of stops. A **segment** is the interval between two consecutive stops. Segment `k` connects stop `k` to stop `k+1`.

```mermaid
flowchart LR
    S0((0 Demo Central)) ---|segment 0| S1((1 Demo Junction))
    S1 ---|segment 1| S2((2 Demo Bridge))
    S2 ---|segment 2| S3((3 Demo Port))
```

A journey is a half-open stop range `[fromSeq, toSeq)`. It occupies segments `fromSeq … toSeq-1`. A booking never stores a single "route" flag; it stores the range.

| Journey | Range | Occupies |
| --- | --- | --- |
| 0 → 3 | `[0, 3)` | 0, 1, 2 |
| 0 → 2 | `[0, 2)` | 0, 1 |
| 2 → 3 | `[2, 3)` | 2 |
| 1 → 2 | `[1, 2)` | 1 |

## 2. Why per-segment inventory

Allocating the whole seat for the whole route would waste capacity: a passenger travelling only the first leg would block the seat for the rest of the day. Per-segment allocation lets one physical seat serve several passengers on disjoint legs, which is the realistic railway behaviour.

The cost is that availability is no longer a seat property; it is a property of `(seat, segment)`.

## 3. The unit of allocation

```
seatSegments = { scheduleId, inventoryId, segmentIndex, status, active, bookingId, holdId, ... }
```

The partial unique index `{scheduleId, inventoryId, segmentIndex} where active:true` makes duplicate allocation impossible at the storage layer.

## 4. Overlap examples on one seat

Seat `C1-12A`, schedule `S1`, three segments:

```mermaid
flowchart LR
    A["segment 0<br/>B1"] --> B["segment 1<br/>B1"] --> C["segment 2<br/>B2"]
```

| Case | B1 range | B2 range | Overlap? | Result |
| --- | --- | --- | --- | --- |
| Adjacent legs | `[0,2)` | `[2,3)` | no | Both succeed; seat is reused |
| Nested | `[0,3)` | `[1,2)` | yes (1) | Second rejected |
| Partial | `[0,2)` | `[1,3)` | yes (1) | Second rejected |
| Identical | `[0,2)` | `[0,2)` | yes | Second rejected |
| Disjoint seats | `[0,2)` | `[0,2)` on another seat | no | Both succeed |
| Different schedule | any | same seat, other date | no | Both succeed |

Overlap test: `a.from < b.to && b.from < a.to`.

## 5. Claim algorithm

Runs inside one transaction. `inventoryIds` is 1–6 seats; `status` is `BOOKED` (no-hold policy) or `HELD`.

```text
claim(bookingId, scheduleId, inventoryIds, from, to, status):
  schedule = schedules.findOne({_id: scheduleId})
  require schedule.status == ACTIVE
  require 0 <= from < to <= schedule.segmentCount

  # 1. lock the booking state (compare-and-set)
  updated = bookings.findOneAndUpdate(
    { _id: bookingId, status: "PENDING_PAYMENT" },
    { $set: { status: "CONFIRMED", reference, confirmedAt: now } })
  require updated != null

  # 2. serialise against seat deactivation, one seat at a time
  for inv in sort(inventoryIds):
    row = inventory.findOne({ _id: inv })
    require row.active == true and row.scheduleId == scheduleId
    res = inventory.updateOne(
      { _id: inv, active: true, version: row.version },
      { $set: { version: row.version + 1 } })
    require res.matchedCount == 1        # otherwise retry

  # 3. insert one unit per seat per segment
  rows = [ { scheduleId, inventoryId: inv, segmentIndex: k,
             status, active: true, bookingId, holdId,
             allocatedAt: now } for inv in inventoryIds for k in from..to-1 ]

  insertMany(rows, { ordered: false })   # E11000 => conflict
  commit()
```

Failure handling:

| Failure | Meaning | Action |
| --- | --- | --- |
| `E11000` on `seatSegments` | A segment is already active for that seat | Abort; return `409 SEAT_UNAVAILABLE`; no capture |
| `matchedCount == 0` on `inventory` | Seat deactivated concurrently | Retry once; then conflict |
| `updated == null` on booking | Already confirmed or cancelled | Return existing result or conflict |
| `WriteConflict` / `TransientTransactionError` | Concurrent transaction won | Retry the whole callback, bounded |
| `from/to` out of range | Stale client | Reject with refreshed availability |

Sorting `inventoryIds` by `_id` reduces deadlocks between two multi-seat bookings.

## 6. Confirm after a hold

With D19 (holds enabled), the payment transaction changes the units rather than inserting them:

```js
seatSegments.updateMany(
  { bookingId, holdId, active: true, status: "HELD" },
  { $set: { status: "BOOKED", holdId: null, expiresAt: null } }
)
```

All units must match, and the count must equal `seatCount × segmentCount`; otherwise abort.

## 7. Release

```js
seatSegments.updateMany(
  { bookingId, active: true },
  { $set: { active: false, releasedAt: now, releaseReason: reason } }
)
```

`reason ∈ {CANCELLED, EXPIRED, SEAT_DEACTIVATED, HOLD_RELEASED}`. Rows are retained. Because the index is partial on `active: true`, the slot becomes claimable again in the same atomic step.

## 8. Payment sequence

```mermaid
sequenceDiagram
    autonumber
    participant C as Next.js client
    participant A as Express API
    participant M as MongoDB replica set

    C->>A: POST /api/bookings/:id/pay {outcome, idempotencyKey}
    A->>M: startTransaction()
    A->>M: bookings.findOneAndUpdate({status: PENDING} → CONFIRMED)
    A->>M: inventory CAS version per seat
    A->>M: seatSegments.insertMany(units)
    alt duplicate key
        M-->>A: E11000
        A->>M: abortTransaction()
        A-->>C: 409 SEAT_UNAVAILABLE (nothing captured)
    else success
        A->>M: payments.insertOne(SUCCEEDED)
        A->>M: tickets.insertOne(ISSUED)
        A->>M: auditRecords.insertOne(BOOKING_CONFIRMED)
        A->>M: commitTransaction()
        A-->>C: 201 booking + ticket
    end
```

## 9. Availability

A seat is free for `[from, to)` when it has **zero** active units in that range. Absence of units means free; there is no `AVAILABLE` row to maintain.

```mermaid
flowchart TD
    Q[Request seats for from..to] --> L[Load active inventory for schedule and class]
    L --> B[Find active seatSegments in from..to]
    B --> F[Free = inventory minus busy]
    F --> R[Render seat map]
```

## 10. Holds and expiry (only if D19 is approved)

- A hold inserts units with `status: "HELD"`, `expiresAt = min(createdAt + 10 min, departure)`.
- `holds` has one `ACTIVE` row per booking, enforced by a partial unique index.
- Expiry is a sweep over `{status:"HELD", expiresAt:{ $lte: now }}` plus a lazy check on every read.
- A duplicate-key conflict may be resolved by opportunistically releasing an expired conflicting hold and retrying once.
- **TTL is not used.** TTL deletes documents; it would remove the hold without releasing units, and it runs on a coarse schedule.

This is the machinery D16 removed. Re-enabling holds is a policy decision (D19), not a schema change — but it does restore the expiry sweep and its failure modes.

## 11. Edge cases

| Case | Handling |
| --- | --- |
| Same seat, adjacent legs | Allowed; disjoint segments |
| Same seat, nested or partial overlap | Rejected on the shared segment |
| Two seats, disjoint legs | Each seat allocated independently; all-or-nothing per booking |
| Seat deactivated while held | Rejected while active units exist |
| Segment count changes | Prohibited once inventory exists (material edit lock) |
| Route edited after bookings | Rejected by the material-change lock |
| Round trip | Out of scope; reverse direction is a separate route |
| More than 6 seats | Rejected before the transaction |
| Mixed classes in one booking | Rejected before the transaction |
| Claim partially succeeds | Impossible: the transaction aborts all inserts |
| Crash after commit, client retries | Idempotency key returns the confirmed booking |
