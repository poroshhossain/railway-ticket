# Transactions and Atomic Operations

## 1. Runtime prerequisites

| Requirement | Detail |
| --- | --- |
| Replica set | Multi-document transactions are unavailable on a standalone server. Atlas clusters (including the free tier) are replica sets. |
| Driver sessions | Every command uses `client.withSession()` and `session.withTransaction()`. |
| Write concern | `{ w: "majority" }` for committed state. |
| Read concern | `{ level: "snapshot" }` inside transactions for a consistent view. |
| Time budget | MongoDB aborts transactions after 60 seconds. Keep commands small; no network calls inside. |
| External I/O | The simulated payment is in-process. Never call an external provider inside a transaction. |

## 2. Transaction boundaries

| Command | Reads | Writes | Serialised by |
| --- | --- | --- | --- |
| Create checkout | `schedules`, `inventory` | `bookings`, `auditRecords` | `schedules.version` |
| Pay and confirm (no hold) | `bookings`, `inventory` | `bookings`, `inventory`, `seatSegments`, `payments`, `tickets`, `auditRecords` | `bookings.status`, `inventory.version` |
| Create hold (D19 only) | `schedules`, `inventory` | `bookings`, `holds`, `seatSegments`, `auditRecords` | `schedules.version`, `inventory.version` |
| Confirm from hold | `holds`, `bookings`, `seatSegments` | `holds`, `bookings`, `seatSegments`, `payments`, `tickets`, `auditRecords` | `holds.status`, `bookings.status` |
| Cancel booking | `bookings`, `tickets` | `bookings`, `seatSegments`, `tickets`, `refunds`, `auditRecords` | `bookings.status` |
| Expire hold | `holds`, `bookings` | `holds`, `bookings`, `seatSegments`, `auditRecords` | `holds.status` |
| Deactivate seat | `inventory`, `seatSegments` | `inventory`, `auditRecords` | `inventory.version` |
| Material schedule edit | `schedules`, `bookings` | `schedules`, `auditRecords` | `schedules.version` |
| Archive schedule | `schedules` | `schedules`, `auditRecords` | `schedules.version` |

Every row is one transaction. Nothing spans two transactions, and no command uses a compensating write.

## 3. Pay and confirm (no-hold policy)

```text
withTransaction:
  1. booking = bookings.findOne({ _id, status: "PENDING_PAYMENT" })
  2. guard: now < departure(fromSeq); totalMinor matches; passengers complete
  3. bookings.findOneAndUpdate({ _id, status: "PENDING_PAYMENT" },
       { $set: { status: "CONFIRMED", reference, confirmedAt: now } })
  4. for each inventoryId (sorted): CAS inventory.version, require active
  5. insertMany(seatSegments)            # E11000 aborts
  6. insert payment SUCCEEDED
  7. insert ticket ISSUED
  8. insert audit BOOKING_CONFIRMED
commit
```

Steps 3–8 commit or vanish together. If step 5 fails, the booking is still `PENDING_PAYMENT` after the abort, no money was captured, and no ticket exists. This is invariant I10.

## 4. Cancel

```text
withTransaction:
  1. updateOne({ _id, status: "CONFIRMED", departureAt: { $gt: now } },
       { $set: { status: "CANCELLED", cancelledAt: now } })
     require matchedCount == 1
  2. seatSegments.updateMany({ bookingId, active: true },
       { $set: { active: false, releasedAt: now, releaseReason: "CANCELLED" } })
  3. tickets.updateOne({ bookingId, status: "ISSUED" },
       { $set: { status: "VOIDED", voidedAt: now } })
  4. refunds.insertOne({ bookingId, amountMinor: totalMinor, reason: "CANCELLATION", ... })
  5. audit
```

A repeated cancel finds `matchedCount == 0` and returns the existing cancellation without a second refund. The unique partial index on `refunds` is the backstop.

## 5. Serialisation points

Two races cannot be solved by the seat index alone: seat deactivation vs allocation, and material schedule edit vs new booking. Both are check-then-write, so both need a shared document that every contender writes.

| Race | Shared document | Pattern |
| --- | --- | --- |
| Allocation vs seat deactivation | `inventory.version` | Both read the version and update with `{ _id, version: v }`; one wins, the other retries and then sees the new state |
| Booking creation vs material edit | `schedules.version` | Booking creation bumps the version; the edit CASes it and re-checks active bookings |
| Two payments for one booking | `bookings.status` | `findOneAndUpdate` on `{ status: "PENDING_PAYMENT" }` |
| Cancel vs confirm | `bookings.status` | Same compare-and-set |
| Expiry vs confirm (D19) | `holds.status` | `findOneAndUpdate` on `{ status: "ACTIVE" }` |

Without the `inventory.version` write, this sequence would double-book: deactivation counts zero active units, allocation inserts units in an uncommitted transaction, both commit. The version CAS forces a conflict.

## 6. Retry policy

| Error | Retry? | Handling |
| --- | --- | --- |
| `TransientTransactionError` (WriteConflict, lock timeout) | Yes | Re-run the whole callback, max 3 attempts, jittered backoff |
| `UnknownTransactionCommitResult` | Yes | Retry `commitTransaction` only |
| `E11000` duplicate key on `seatSegments` | No | Conflict; return `409 SEAT_UNAVAILABLE` |
| `E11000` on `bookings.idempotencyKey` | No | Return the existing booking |
| Validation or guard failure | No | `4xx` with a domain reason |
| Transaction exceeds 60 s | No | Abort; treat as a bug, not a conflict |

The callback must be safe to re-run: all reads happen inside it, and no external side effects occur before commit.

## 7. Idempotency

| Command | Mechanism |
| --- | --- |
| Create checkout | Unique partial index on `bookings.idempotencyKey`; replay returns the existing booking |
| Pay | Unique index on `payments.idempotencyKey`; a replay returns the existing outcome |
| Confirm | `bookings.status` compare-and-set; a second attempt returns the confirmed booking |
| Cancel | State check plus unique refund index |
| Expire | `holds.status` compare-and-set; a second sweep is a no-op |

A client retry after a timeout is safe in both directions: if the first attempt committed, the keys collide and the original result is returned; if it did not, the retry performs the work once.

## 8. Audit

- One `auditRecords` document per state change, written **inside** the same transaction.
- Record `action`, `entityType`, `entityId`, `bookingId`, `before`, `after`, `actor`, `requestId`.
- Keep `before`/`after` to state fields, not full documents; never passenger names, tokens, or payment identifiers.
- Append-only: no update or delete path exists in the application.
- Read-only access (search, seat map, ticket view) is not audited in the MVP; authentication events are the auth library's concern.

## 9. Reads are not transactional

Search, seat maps, booking lists, and ticket views are plain reads. They may be milliseconds stale. Every write revalidates the facts it depends on inside its transaction:

- availability is re-derived from active `seatSegments`;
- the schedule is re-read for status and departure;
- the total is re-checked against stored fares;
- the booking state is compare-and-set.

## 10. Cross-document integrity

Validators cannot enforce these. They are command guards plus tests, with an optional consistency check for operators.

| Invariant | Guard | Backstop |
| --- | --- | --- |
| `inventoryIds.length == passengerCount` | Booking command | Integration test |
| One passenger per inventory id | Unique `(bookingId, inventoryId)` | Index |
| Confirmed implies ticket | Same transaction | Unique `tickets.bookingId`; consistency query |
| One refund per booking | Same transaction | Unique partial index |
| Segment range within `segmentCount` | Guard against `schedules.segmentCount` | Consistency query |
| No orphan units | Release is an update, never a delete | Consistency query |

Suggested consistency query (scheduled, read-only):

```js
// confirmed bookings without an issued ticket
db.bookings.aggregate([
  { $match: { status: "CONFIRMED" } },
  { $lookup: { from: "tickets", localField: "_id", foreignField: "bookingId", as: "t" } },
  { $match: { "t.status": { $ne: "ISSUED" } } }
])
```

## 11. Operational notes

- Holds (D19) require a sweep every minute plus lazy expiry; without it, expired units keep the unique slot occupied. This is exactly the cost D16 removed.
- Inventory materialisation writes ~360 documents per schedule for a six-coach train. Do it at schedule creation, in one `insertMany`, not lazily per request.
- Never build `seatSegments` eagerly for all segments of all seats. Only occupied units exist.
- Monitor duplicate-key rate: a healthy system only produces them under genuine contention.
