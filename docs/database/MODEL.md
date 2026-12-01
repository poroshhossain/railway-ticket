# Model

## 1. Collection map

| Group | Collection | Purpose | Owner (proposed module) |
| --- | --- | --- | --- |
| Identity | `user` | Better Auth user; app adds `role` | `accounts` |
| Identity | `session`, `account`, `verification` | Better Auth internals | `accounts` (library-owned) |
| Catalogue | `stations` | Synthetic boarding/alighting points | `catalogue` |
| Catalogue | `trains` | Synthetic service identity | `catalogue` |
| Catalogue | `coaches` | Train consist: ordered coaches with a class | `catalogue` |
| Catalogue | `seats` | Physical seat templates inside a coach | `catalogue` |
| Catalogue | `routes` | Ordered stop sequence between two endpoints | `catalogue` |
| Catalogue | `routeStops` | One stop of a route, with sequence and offsets | `catalogue` |
| Catalogue | `schedules` | A dated run of a train on a route | `catalogue` |
| Catalogue | `fares` | OD fare per schedule and class | `catalogue` |
| Inventory | `inventory` | One sellable seat instance per schedule | `inventory` |
| Inventory | `seatSegments` | **One occupancy unit per seat per segment** | `inventory` |
| Checkout | `holds` | Time-boxed reservation of a seat range | `checkout` |
| Booking | `bookings` | Purchase record and lifecycle state | `bookings` |
| Booking | `passengers` | Traveller name and age per seat | `bookings` |
| Payment | `payments` | Simulated payment attempts | `payments` |
| Payment | `refunds` | Simulated refunds (cancellation only) | `payments` |
| Ticketing | `tickets` | Immutable ticket snapshot | `ticketing` |
| Audit | `auditRecords` | Append-only command and transition log | `shared` |

`fares` is not in the requested list, but a booking total cannot be server-authoritative without a price source. It is deliberately small.

## 2. Entity relationships

```mermaid
erDiagram
    USER ||--o{ BOOKING : owns
    USER ||--o{ HOLD : owns
    ACCOUNT }o--|| USER : credential

    STATION ||--o{ ROUTE_STOP : "is stop"
    ROUTE ||--|{ ROUTE_STOP : "ordered stops"
    ROUTE ||--o{ SCHEDULE : "run as"
    TRAIN ||--o{ SCHEDULE : operates
    TRAIN ||--|{ COACH : "consist of"
    COACH ||--|{ SEAT : contains

    SCHEDULE ||--|{ INVENTORY : materialises
    SEAT ||--o{ INVENTORY : "instantiated as"
    INVENTORY ||--o{ SEAT_SEGMENT : "split into"
    SCHEDULE ||--o{ FARE : prices

    SCHEDULE ||--o{ BOOKING : "booked on"
    BOOKING ||--|{ PASSENGER : names
    BOOKING ||--o{ PAYMENT : "paid by"
    BOOKING ||--o| TICKET : issues
    BOOKING ||--o| REFUND : "refunded by"
    BOOKING ||--o| HOLD : "held by"
    BOOKING ||--o{ SEAT_SEGMENT : occupies
    HOLD ||--o{ SEAT_SEGMENT : reserves

    BOOKING ||--o{ AUDIT_RECORD : traces
```

## 3. Three levels of seating

The hierarchy is deliberate. Collapsing it loses a required capability.

| Level | Document | Lifetime | Why it exists |
| --- | --- | --- | --- |
| Physical | `seats` per `coaches` per `trains` | Permanent template | Layout, labels, coach position; reused by every date |
| Schedule | `inventory` per `(schedule, seat)` | Created with the schedule | Per-date sellability (`active`), class and label snapshot, deactivation |
| Segment | `seatSegments` per `(schedule, seat, segment)` | Created and released by commands | The atomic unit of allocation; carries the unique index |

A schedule with 6 coaches × 60 seats has 360 `inventory` documents and, on a route with 8 stops, 2,520 potential `seatSegments` documents. Only occupied units exist; the rest are represented by absence.

**Why `seatSegments` is separate from `inventory`.** The alternative is one document per seat with an embedded array of segment states. That version works, but it moves the uniqueness guarantee from a declarative index into an update predicate, makes release a nested write, and grows a document with every booking. The unit collection keeps each document small and makes I1 a database constraint. The trade-off is more documents and more inserts per booking.

## 4. Relationship rules

1. `routeStops.seq` is 0-based and contiguous. `segmentCount = stopCount - 1`; segment `k` links stop `k` to stop `k+1`.
2. A booking stores `fromSeq < toSeq` and occupies segments `[fromSeq, toSeq)`. It never stores seat labels as truth; it stores a snapshot.
3. All seats of a booking belong to one `schedule` and one `classCode`; `fromSeq`/`toSeq` apply to every seat.
4. `inventory` is materialised when a schedule is created and is immutable in structure afterwards.
5. `seatSegments` rows are insert-only in the active sense: they are created active and later set `active: false`, never hard-deleted.
6. `holds` is optional per deployment policy. When absent, `bookings.status` moves `PENDING_PAYMENT → CONFIRMED` directly and units are inserted as `BOOKED`.
7. `passengers` has exactly one row per `seatIds` entry, keyed by `(bookingId, inventoryId)`.
8. `payments`, `tickets`, `refunds`, and `holds` are reached only through a booking.
9. `auditRecords` never blocks a command; it is written in the same transaction as the change it records.

## 5. Stored versus derived

| Value | Where it lives | Rule |
| --- | --- | --- |
| Seat availability for a segment | Derived from `seatSegments` | Never a stored `available` flag |
| Remaining seats for an OD pair | Derived by aggregation | Cached only in a read model, never authoritative |
| Booking total | Stored on the booking | Snapshot; never recomputed after confirmation |
| Booking status | Stored | Single source of truth |
| “Departed” | Derived from `schedules.originDepartureAt` + offsets | Not a state |
| Hold expiry | Stored as `expiresAt` | Also derived lazily as `now >= expiresAt` |
| Schedule booking lock | Derived from active bookings, serialised by `schedules.version` | Not a stored flag |

## 6. Segment algebra

```
stops:     0 ------ 1 ------ 2 ------ 3
segments:     0        1        2
booking range [fromSeq, toSeq) occupies fromSeq .. toSeq-1
overlap(a, b) = a.from < b.to && b.from < a.to
```

| Booking | Range | Segments | Same seat 12A | Outcome |
| --- | --- | --- | --- | --- |
| B1 | 0 → 2 | 0, 1 | free | allowed |
| B2 | 2 → 3 | 2 | free after B1 | allowed (same seat, different legs) |
| B3 | 1 → 3 | 1, 2 | conflicts with B1 (1) and B2 (2) | rejected |
| B4 | 0 → 3 | 0, 1, 2 | conflicts with B1 | rejected |

Details, algorithms, and diagrams are in `SEAT_ALLOCATION.md`.
