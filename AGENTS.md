# AGENTS.md

Persistent rules for this repository. `PROJECT_RULES.md` is additional governance; if the two conflict, stop and ask.

## 1. Status gate

- This repository is **documentation only**. There is no source code, `package.json`, build, test, or lint tooling.
- The approval record in `docs/product/SCOPE_AND_RISKS.md` is **empty**. Product decisions D1–D17 and architecture decisions A1–A10 are unapproved proposals; database D18–D20 and UI U11 are proposals too.
- Do not scaffold, install dependencies, create application files, or invent commands until implementation is explicitly approved.
- If a request assumes approval, check the record first and say plainly that it is missing. Never present a proposal as approved.

## 2. Stack

Next.js + TypeScript client · Node.js + Express API · MongoDB replica set · Better Auth · shadcn/ui · Tailwind CSS. Two deployables: client and API. Selected by the owner; not yet an approved decision.

## 3. Source of truth

| Area | Document |
| --- | --- |
| Scope and decisions | `PROJECT_RULES.md`, `docs/product/SCOPE_AND_RISKS.md` |
| Requirements, stories | `docs/product/REQUIREMENTS.md`, `USER_STORIES.md` |
| Business rules, states, flows | `docs/domain/` |
| Architecture | `docs/architecture/` (stale; rewrite before coding) |
| Data model | `docs/database/` |
| API contract | `docs/api/openapi.yaml` + `docs/api/` |
| UI/UX | `docs/uiux/` |

Where documents disagree, stop and ask — do not pick a winner silently.

## 4. Workflow

1. Read the relevant documents and inspect the files you will touch before planning.
2. State the plan and the approved scope it comes from; wait for approval if the scope is unclear.
3. Implement only that scope, in small verifiable stages.
4. Verify with the checks that exist (see §9).
5. Report in the format in §11.

## 5. Architecture

- The client is presentation only. No pricing, availability, allocation, booking-state, or authorization logic in Next.js.
- The API is a modular monolith. Modules own their collections; cross-module work goes through module interfaces or one transaction, never direct writes into another module's data.
- `docs/api/openapi.yaml` is the contract. Contract and implementation change together.
- No new service, queue, worker, or cache without approval.

## 6. Code quality

- TypeScript strict. No `any` without a written justification; no non-null assertions to silence errors.
- Validate at the boundary; use typed domain values inside.
- Money is integer minor units (BDT paisa). No floats, no client-supplied totals.
- Small functions, clear names, no premature abstraction — abstract on the third repeat, not the first.
- No dependency without a stated need; no unrelated refactor, reformat, or rename.
- Follow the structure and conventions already in the codebase.

## 7. Security

- Better Auth owns credentials and sessions. Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax`; explicit CORS allowlist with credentials; reject unsafe requests whose `Origin` is not allowlisted.
- Authorize inside the query (`findOne({ _id, userId })`), not after loading. Admin routes require the `ADMIN` role server-side; a role is never accepted from a client.
- Validate every input at the API boundary; reject unknown fields; never trust client prices, availability, ownership, or state.
- No card data, no real payment provider, no secrets in the client bundle. Rate-limit auth and write endpoints.
- Errors expose no stack traces, tokens, or PII. Log request IDs, not payloads.

## 8. Booking integrity

- Inventory is per schedule seat (per seat-segment only if D18 is approved), and availability is derived from active allocations — never a stored "available" flag. A partial unique index is the final authority.
- Allocate → capture → confirm → issue ticket commit in **one transaction**. A lost seat race captures nothing and allocates nothing.
- Booking states are exactly `PENDING_PAYMENT`, `CONFIRMED`, `CANCELLED`, `EXPIRED`. No `COMPLETED`; "departed" is derived. Cancellation only from `CONFIRMED` before departure.
- The checkout reserves nothing and expires 30 minutes after server-side creation. No holds in v0.2; D19 would add `HELD` units — only if approved.
- Checkout, payment, and cancellation are idempotent: unique keys for checkout and payment, state guards for cancel and abandon, at most one refund per booking.
- One booking = one schedule, one class, 1–6 seats. Timestamps stored in UTC, displayed in `Asia/Dhaka`.
- All railway data is fictional and seeded; payments and refunds are simulated. Keep the demo disclosure on search, results, checkout, ticket, and admin screens. Never invent real operators, fares, or schedules.

## 9. Verification

- Run the existing type check, lint, and relevant tests after every change. If none exist, say "not run — no tooling".
- Tests must cover booking, cancellation, and concurrency invariants when implementation is authorized.
- Concurrency tests need a real replica set and two genuinely racing writers; a standalone MongoDB cannot run the required transactions.
- Never claim a result you did not run. An unrelated passing test is not verification of your change.

## 10. Change control

- **Ask before changing core architecture, business rules, database design, API contracts, or scope.**
- No unrelated modifications, drive-by refactors, dependency upgrades, or mass reformatting.
- No destructive git or data operations (`reset --hard`, force push, dropping collections) without explicit approval.
- One stage at a time. If a change spans stages or decisions, stop and split it.
- If a request conflicts with an approved decision or this file, stop and ask instead of complying silently.

## 11. Documentation and reporting

- `docs/` is the source of truth. Do not duplicate it in new files or long code comments.
- If a change makes a document wrong, update that document in the same change — with approval if it encodes a decision.
- Keep status labels honest: draft, proposed, approved.

Report briefly, in this order:

1. **Changed** — file paths.
2. **Why** — one to three lines.
3. **Checks** — exact command → result, or "not run — no tooling".
4. **Open** — unresolved issues, risks, approvals needed.
