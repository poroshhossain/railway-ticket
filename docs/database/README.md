# Database Design (MongoDB)

**Status:** Proposal v0.1 — not approved. This directory describes a data model; it contains no migrations and no executable code. Index and validator snippets are declarative illustrations.

## 1. Premise check

The request refers to “approved domain and architecture documents”. As of this writing that is not accurate, and three points conflict directly with the requested model.

| Source | Current state | Conflict with this request |
| --- | --- | --- |
| `docs/product/SCOPE_AND_RISKS.md` §6 | Approval record is empty; D1–D17 pending | Nothing is approved |
| `docs/domain/BUSINESS_RULES.md` §2.3 | A journey is the entire route; no intermediate stops or segment inventory | Request requires stops, segments, overlapping journeys |
| `docs/domain/BUSINESS_RULES.md` §12 | D16: no seat hold in v1; holds deferred | Request requires a `holds` model |
| `docs/architecture/ARCHITECTURE.md` | Django 5.2 + PostgreSQL + HTMX, single container, expiry cron | Request and owner's stack are MongoDB + Better Auth + Next.js/Express |

Nothing here silently overrides those documents. The model is written as an **extension proposal**; the domain and architecture documents are unchanged.

## 2. Decisions this design requires

| ID | Decision | Effect | Status |
| --- | --- | --- | --- |
| D18 | Multi-stop routes with segment-based inventory | Supersedes the “entire route” restriction in BR §2.3. A seat may be sold to different passengers on non-overlapping segments. | Proposed |
| D19 | Hold policy | The schema supports holds. Whether v1 creates them is a policy switch: with D16 retained, bookings go straight to `CONFIRMED` at payment; if D19 is approved, a hold allocates `HELD` units first. | Proposed |
| D20 | Coach-based seating | A travel class is the class of a coach; seats belong to coaches, coaches belong to trains. Extends the “schedule class” concept in BR §1. | Proposed |

Two smaller modelling choices are recorded as open questions in §6: the fare model and deactivation granularity.

## 3. Design principles

1. **The unit of inventory is the seat-segment**, not the seat. A seat is a physical position; its sellability is per segment of the route.
2. **A partial unique index is the final authority.** Even a buggy code path cannot create two active allocations for the same seat and segment.
3. **Multi-document atomicity is explicit.** Every command that spans collections runs in one MongoDB transaction on a replica set.
4. **Money is `long` minor units (BDT paisa).** Never `double`.
5. **Timestamps are BSON dates in UTC.** Business dates are `YYYY-MM-DD` strings in `Asia/Dhaka`.
6. **Snapshots are immutable.** A booking and its ticket copy the facts they need; later catalogue edits cannot rewrite history.
7. **No foreign keys.** Referential integrity is application-enforced and test-enforced; optional consistency checks are described in `TRANSACTIONS.md` §7.

## 4. Reading order

| Document | Contents |
| --- | --- |
| `MODEL.md` | Collection map, ER diagram, relationships, derived values |
| `SCHEMAS.md` | Document shapes, field rules, `$jsonSchema` validators |
| `INDEXES.md` | Every index, the partial unique indexes, rationale |
| `SEAT_ALLOCATION.md` | Segment algebra, overlap rules, claim and release algorithms, diagrams |
| `TRANSACTIONS.md` | Transaction boundaries per command, retry, idempotency, audit, consistency |

## 5. Invariants

| ID | Invariant | Enforced by |
| --- | --- | --- |
| I1 | At most one **active** allocation per `(schedule, seat, segment)` | Unique partial index on `seatSegments` |
| I2 | A booking occupies one contiguous half-open segment range `[fromSeq, toSeq)` | Validator + transaction guard |
| I3 | All seats in a booking share the same schedule, class, and segment range | Transaction guard |
| I4 | `seatIds.length` is 1–6 and equals `passengerCount` | Validator + command validation |
| I5 | A booking is in exactly one of `PENDING_PAYMENT`, `CONFIRMED`, `CANCELLED`, `EXPIRED` | Validator enum |
| I6 | `CONFIRMED` implies one ticket and ≥1 captured payment | Transaction + unique index |
| I7 | At most one refund per booking | Unique partial index on `refunds` |
| I8 | A released unit is never deleted, only deactivated | Repository rule + audit |
| I9 | No material schedule edit while active bookings exist | Transaction + `schedules.version` CAS |
| I10 | No payment is captured without its seats being allocated in the same transaction | Transaction boundary |

## 6. Open questions

1. **Fare model.** This design assumes an explicit OD fare table (`fares`) per `(schedule, class, fromSeq, toSeq)`. The alternative is a per-segment fare summed over the range: fewer documents, but less control over through-fares.
2. **Hold policy (D19).** Keep D16 (no hold) or re-enable holds with `min(createdAt + 10 min, departure)`.
3. **Seat label uniqueness.** Per coach or per class? This design assumes per coach (`coaches` + `seats`), displayed as `C1-12A`.
4. **Deactivation granularity.** Per schedule seat (this design) or per coach.
5. **Maximum stops.** The segment count bounds the number of unit rows per seat; assume ≤ 30 for the demo.

## 7. What remains true from v0.2

- Four booking states, no `COMPLETED`.
- Allocation and capture commit together; a lost race captures nothing.
- Cancellation is the only refund path.
- Availability is derived, never a stored flag.
- Simulated payments only; no card data; demo disclosure.
