# API Design

**Status:** Proposal v0.1 — not approved. No implementation.

**Basis:** the owner's selected stack (Next.js client, Express API, MongoDB, Better Auth, REST) and `docs/database/` (proposal). It is **not** based on `docs/architecture/ARCHITECTURE.md`, which still describes Django + PostgreSQL + HTMX and has not been rewritten.

**Holds:** endpoints and fields exist as specified. Whether the server creates holds is policy-controlled by D19. With D16 retained (no hold), `POST /bookings` allocates nothing and `POST /bookings/{id}/payments` allocates and captures in one transaction. With D19 approved, `POST /bookings` allocates `HELD` units and sets `hold.expiresAt`.

## 1. Base URLs and versioning

| Environment | Base |
| --- | --- |
| Production | `https://api.example.com` |
| Local | `http://localhost:4000` |

- Application routes: `/api/v1/...`
- Auth routes: `/api/auth/...` (Better Auth, library-owned)
- JSON only: requests and responses use `application/json`; errors use `application/problem+json`.
- Breaking changes create `/api/v2`. Additive fields are allowed inside v1; clients must ignore unknown fields in responses.
- Deprecation uses `Deprecation` and `Sunset` response headers.
- JSON examples in `ENDPOINTS.md` are abridged: nested objects such as `booking` may show only the fields a call changes. `openapi.yaml` is authoritative for required fields.

## 2. Authentication

Better Auth is mounted in Express at `/api/auth`. It owns registration, login, logout, session storage, password hashing, and rate limiting.

| Route (library-owned) | Purpose |
| --- | --- |
| `POST /api/auth/sign-up/email` | Register a passenger |
| `POST /api/auth/sign-in/email` | Sign in; sets the session cookie |
| `POST /api/auth/sign-out` | Sign out |
| `GET /api/auth/get-session` | Current session or `null` |

Exact request and response shapes belong to the pinned Better Auth version. The stable application contract is `GET /api/v1/me`.

**Session transport**

- Cookie: `better-auth.session_token`, `HttpOnly`, `Secure` in production, `SameSite=Lax`, `Path=/`.
- In production the client and API share a registrable domain (`app.example.com`, `api.example.com`) and the cookie uses `Domain=.example.com`.
- The browser client must use `credentials: "include"`.
- CORS: explicit allowlist, `Access-Control-Allow-Credentials: true`, never `*`. Allowed methods `GET, POST, PATCH, DELETE, OPTIONS`; allowed headers include `Content-Type`, `Idempotency-Key`, `X-Request-Id`.
- Unsafe methods require a valid `Origin` header; the server rejects mismatches with `403`.
- `*.vercel.app` preview deployments are a different site: `SameSite=Lax` cookies are not sent. Auth on previews requires a stable preview domain or an API proxy; otherwise previews are unauthenticated. This is a known limitation, not a bug.

**Roles**

| Role | Source | Capabilities |
| --- | --- | --- |
| `PASSENGER` | Assigned on registration | Own bookings, payments, tickets, cancellation |
| `ADMIN` | Seeded only | All schedules, fares, seats, all bookings |

`role` is never accepted from a client. Registration always creates `PASSENGER`.

## 3. Authorization rules

| Rule | Behaviour |
| --- | --- |
| Missing or invalid session | `401 UNAUTHENTICATED` |
| Authenticated but wrong role | `403 FORBIDDEN` |
| Resource exists but is not owned by the caller | `404 NOT_FOUND` (no existence leak) |
| Public catalogue endpoints | No authentication required |
| Admin routes | `ADMIN` only, enforced server-side |

Resource ownership is checked in the query, not after loading: `findOne({ _id, userId })`.

## 4. Errors

RFC 9457 Problem Details with two extensions: a stable `code` and a `requestId`.

```json
{
  "type": "https://api.example.com/problems/seat-unavailable",
  "title": "Seat unavailable",
  "status": 409,
  "detail": "One or more selected seats were booked by another passenger.",
  "instance": "/api/v1/bookings/665f.../payments",
  "code": "SEAT_UNAVAILABLE",
  "requestId": "req_01J...",
  "errors": [
    { "path": "inventoryIds[1]", "code": "SEAT_TAKEN", "message": "Seat C1-12B is no longer available." }
  ]
}
```

| HTTP | `code` | Meaning |
| --- | --- | --- |
| 400 | `VALIDATION_FAILED` | Field-level validation failed; see `errors` |
| 400 | `UNKNOWN_FIELD` | Request contained a field not in the contract |
| 401 | `UNAUTHENTICATED` | No valid session |
| 403 | `FORBIDDEN` | Role or origin check failed |
| 404 | `NOT_FOUND` | Resource missing or not visible to the caller |
| 409 | `SEAT_UNAVAILABLE` | A selected seat is taken or inactive |
| 409 | `SCHEDULE_UNAVAILABLE` | Schedule archived, departed, or not sellable |
| 409 | `BOOKING_NOT_PENDING` | Booking is not `PENDING_PAYMENT` |
| 409 | `BOOKING_NOT_CANCELLABLE` | Not confirmed, or departure passed |
| 409 | `CHECKOUT_EXPIRED` | Checkout or hold window closed |
| 409 | `SCHEDULE_LOCKED` | Material edit blocked by active bookings |
| 409 | `SCHEDULE_DUPLICATE` | A schedule already exists for that train and date |
| 409 | `SEAT_OCCUPIED` | Seat deactivation blocked by an active allocation |
| 409 | `IDEMPOTENCY_CONFLICT` | Same key, different request body |
| 409 | `IDEMPOTENCY_IN_PROGRESS` | Same key is still executing; retry shortly |
| 429 | `RATE_LIMITED` | Limit exceeded; see `Retry-After` |
| 500 | `INTERNAL_ERROR` | Unexpected failure |
| 503 | `SERVICE_UNAVAILABLE` | Database or dependency unavailable |

Rules: no stack traces, no internal identifiers, no passenger data in errors. A `4xx` body must be safe to log.

## 5. Pagination

Cursor pagination only; offset pagination is not offered because inserts would shift pages.

| Parameter | Type | Default | Notes |
| --- | --- | --- | --- |
| `limit` | integer | 20 | 1–100 |
| `cursor` | string | none | Opaque base64url; encodes sort key and `_id` |

```json
{ "data": [ /* items */ ], "page": { "nextCursor": "eyJj...", "hasMore": true } }
```

Ordering is stable and documented per endpoint. A malformed cursor returns `400 VALIDATION_FAILED`.

Bounded collections (stations, seats, search results, payments, refunds) return `{ "data": [...] }` without a cursor.

## 6. Idempotency

| Endpoint | Requirement |
| --- | --- |
| `POST /api/v1/bookings` | `Idempotency-Key` required |
| `POST /api/v1/bookings/{id}/payments` | `Idempotency-Key` required |
| `POST /api/v1/bookings/{id}/cancel` | Optional; state check already idempotent |
| `POST /api/v1/bookings/{id}/abandon` | Optional; state check already idempotent |

- Format: 8–128 characters, `[A-Za-z0-9_-]`.
- Scope: `(userId, method + path, key)`.
- Retention: 24 hours.
- Replay: same key and same body returns the original status and body with `Idempotency-Replayed: true`.
- Conflict: same key, different body → `409 IDEMPOTENCY_CONFLICT`.
- Concurrency: a second in-flight request with the same key → `409 IDEMPOTENCY_IN_PROGRESS` with `Retry-After: 1`.

Mapping to storage. The two indexes in `docs/database/INDEXES.md` are global unique indexes on a single field, so the stored value must already be scoped; storing the raw header would let two different users collide on `abc12345`.

- Stored key: `sha256(userId + "|" + method + " " + path + "|" + rawKey)`, hex. Both `bookings.idempotencyKey` and `payments.idempotencyKey` hold this derived value, so the existing unique indexes stay correct.
- Stored fingerprint: `idempotencyRequestHash`, `sha256` of the canonical JSON body (sorted keys, no whitespace). Needed to distinguish replay (`same body → 200`) from `409 IDEMPOTENCY_CONFLICT` (`different body`). Without it the contract cannot be implemented.
- The two fields are a **one-field amendment** to the `bookings` and `payments` documents in `docs/database/SCHEMAS.md`; no index changes and no extra collection.
- The 24-hour retention window applies to completed requests. Because the row is the booking or payment itself, the unique index outlives 24 hours; reuse of the same key after that window is a conflict, which is stricter than required and safe.

## 7. Concurrency and validation

- The server never accepts a client-calculated total. `totalMinor` is read-only; sending it is `UNKNOWN_FIELD`.
- Availability shown by search or the seat map is a snapshot. Payment revalidates inside the transaction.
- State changes are compare-and-set. A losing request receives `409`, never a silent success.
- No `If-Match`/ETag in v1; the server's state guard is authoritative. This avoids clients pinning stale versions.
- Request bodies are strict: unknown fields are rejected with `400 UNKNOWN_FIELD`.

## 8. Money and time

| Value | Format |
| --- | --- |
| Money | integer minor units, `amountMinor`; `currency` is always `"BDT"` |
| Timestamps | RFC 3339 UTC, e.g. `2026-12-05T04:30:00Z` |
| Business date | `YYYY-MM-DD` in `Asia/Dhaka`, field name `serviceDate` |
| Segment range | `fromSeq` (inclusive), `toSeq` (exclusive), 0-based stop indexes |
| Duration | integer minutes |

No floating-point money anywhere in the contract.

## 9. Rate limits

| Scope | Proposed limit |
| --- | --- |
| Public reads per IP | 120 / minute |
| Auth endpoints per IP | 10 / minute (Better Auth) |
| Authenticated writes per user | 20 / minute |
| Payment attempts per user | 10 / minute |

`429` responses include `Retry-After` and `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`.

## 10. Endpoint summary

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| GET | `/api/v1/health` | Public | Liveness |
| GET | `/api/v1/stations` | Public | List stations |
| GET | `/api/v1/stations/{stationId}` | Public | Station detail |
| GET | `/api/v1/search` | Public | Search schedules by OD and date |
| GET | `/api/v1/schedules/{scheduleId}` | Public | Schedule and stops |
| GET | `/api/v1/schedules/{scheduleId}/availability` | Public | Fare and seat map for a range |
| GET | `/api/v1/me` | Passenger | Profile and role |
| GET | `/api/v1/bookings` | Passenger | Own bookings |
| POST | `/api/v1/bookings` | Passenger | Create checkout (and hold if enabled) |
| GET | `/api/v1/bookings/{bookingId}` | Owner/Admin | Booking detail |
| PATCH | `/api/v1/bookings/{bookingId}` | Owner | Edit seats or passengers while pending |
| GET | `/api/v1/bookings/{bookingId}/hold` | Owner | Hold status |
| POST | `/api/v1/bookings/{bookingId}/abandon` | Owner | Abandon checkout, release hold |
| POST | `/api/v1/bookings/{bookingId}/payments` | Owner | Simulated payment |
| GET | `/api/v1/bookings/{bookingId}/payments` | Owner/Admin | Payment attempts |
| GET | `/api/v1/bookings/{bookingId}/ticket` | Owner/Admin | Ticket snapshot |
| POST | `/api/v1/bookings/{bookingId}/cancel` | Owner | Cancel and refund |
| GET | `/api/v1/bookings/{bookingId}/refunds` | Owner/Admin | Refunds |
| GET | `/api/v1/admin/schedules` | Admin | List schedules |
| POST | `/api/v1/admin/schedules` | Admin | Create schedule |
| GET | `/api/v1/admin/schedules/{scheduleId}` | Admin | Schedule detail |
| PATCH | `/api/v1/admin/schedules/{scheduleId}` | Admin | Edit times or fares |
| POST | `/api/v1/admin/schedules/{scheduleId}/archive` | Admin | Archive |
| POST | `/api/v1/admin/schedules/{scheduleId}/activate` | Admin | Reactivate |
| PATCH | `/api/v1/admin/schedules/{scheduleId}/seats/{inventoryId}` | Admin | Activate/deactivate seat |
| GET | `/api/v1/admin/bookings` | Admin | List all bookings |
| GET | `/api/v1/admin/bookings/{bookingId}` | Admin | Booking detail with payments |
| GET | `/api/v1/admin/bookings/{bookingId}/audit` | Admin | Audit trail |

Full request/response detail is in `ENDPOINTS.md`; the machine-readable contract is `openapi.yaml`.

## 11. Out of scope

Real payment provider, webhooks, refund execution, email/SMS, PDF or QR tickets, admin CRUD for stations/trains/routes (seeded), multi-currency, partial cancellation, seat changes after confirmation.
