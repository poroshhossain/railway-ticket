# Design System

**Status:** Proposal v0.1 — not approved. Design only; see `README.md`.

Foundations and components for the passenger and admin surfaces. Values are decisions, not code; the implementation is expected to map them to Tailwind theme tokens and shadcn/ui primitives.

## 1. Character

Calm, utilitarian, and clearly synthetic. It should feel like a well-run public service, not a startup landing page and not a real railway operator. No photographic imagery, no gradients, no mascots, no operator logos. The only decoration is structural: rules, spacing, and a single accent colour.

## 2. Colour tokens

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#F8FAFC` | Page background |
| `--surface` | `#FFFFFF` | Cards, sheets |
| `--surface-muted` | `#F1F5F9` | Secondary panels, table stripes |
| `--ink` | `#0F172A` | Body and headings |
| `--ink-muted` | `#475569` | Secondary text, labels |
| `--ink-subtle` | `#64748B` | Hints, timestamps |
| `--border` | `#CBD5E1` | Decorative dividers only |
| `--border-strong` | `#64748B` | Input, button, and seat boundaries |
| `--primary` | `#0F6E5C` | Primary actions, selected seats, links |
| `--primary-hover` | `#0B5A4B` | Hover and active |
| `--primary-soft` | `#E6F3EF` | Selected rows, info panels |
| `--success` | `#067647` | Confirmed |
| `--warning` | `#92400E` | Pending, low availability |
| `--warning-soft` | `#FFFBEB` | Warning panel background |
| `--danger` | `#B42318` | Errors, destructive actions |
| `--danger-soft` | `#FEF3F2` | Error panel background |
| `--focus` | `#0F6E5C` | Focus ring |

Rules:

- Text on `--primary` is white and passes 4.5:1. Text on soft panels uses the matching dark tone, never the mid tone.
- `--border-strong` exists because a 3:1 boundary is required for controls (WCAG 1.4.11). `--border` is for dividers that carry no meaning. Do not use `--border` on inputs or seats.
- Status is never colour-only: every badge, seat, and panel carries a label, icon, or pattern.
- No dark mode in v1. Tokens are named semantically so a theme could be added later without renaming.

## 3. Typography

| Role | Size / line height | Weight |
| --- | --- | --- |
| Display (confirmation) | 36 / 40 | 600 |
| H1 | 28 / 34 | 600 |
| H2 | 22 / 28 | 600 |
| H3 | 18 / 24 | 600 |
| Body | 16 / 24 | 400 |
| Body small | 14 / 20 | 400 |
| Label | 14 / 20 | 500 |
| Caption | 12 / 16 | 500 |

- Family: Inter via `next/font`, `system-ui` fallback. No webfont blocking: fallback metrics are acceptable.
- Monospace: references, seat labels, amounts in tables (`RT-7K2M9Q`, `C1-12A`).
- Amounts use tabular figures so columns align.
- Maximum body measure is 68 characters. Long disclaimer text is capped at 80.
- Headings are sentence case. No all-caps labels except the small `ADMIN` context chip.

## 4. Spacing, radius, elevation

| Scale | Value |
| --- | --- |
| 1 | 4 px |
| 2 | 8 px |
| 3 | 12 px |
| 4 | 16 px |
| 6 | 24 px |
| 8 | 32 px |
| 12 | 48 px |
| 16 | 64 px |

Radius: `6` inputs and badges, `10` cards and buttons, `14` page panels, `999` pills.
Elevation: `sm` 0 1px 2px rgb(15 23 42 / .06); `md` 0 4px 12px rgb(15 23 42 / .08); `lg` 0 12px 32px rgb(15 23 42 / .10). Cards use `sm`; sticky summary uses `md`; dialogs use `lg`. No shadow on inputs.

## 5. Focus and motion

- Focus ring: 2 px solid `--focus`, 2 px offset, never removed. On a dark or filled surface, add a 2 px white inner ring so the outline stays visible.
- Motion: 120 ms for state changes, 180 ms for panels, 240 ms for dialogs. Ease-out only. No bouncing, no auto-playing carousels, no animated counters.
- `prefers-reduced-motion: reduce` removes transforms and shortens fades to 0 ms. Progress indicators become static text.

## 6. Components

| Component | Variants | Notes |
| --- | --- | --- |
| `DemoBanner` | banner, inline | Exact text in §8. Banner is sticky at the top on public pages |
| `AppHeader` | public, checkout, admin | Account menu is keyboard reachable; skip link precedes it |
| `SearchForm` | home, compact | Compact variant sits above results and keeps values |
| `StationCombobox` | — | Type-ahead listbox, `aria-expanded`, arrow keys, Escape closes |
| `DateField` | — | Native date input where possible; no custom calendar in v1 |
| `ScheduleCard` | available, sold out, departed | Sold out is muted, not hidden |
| `ClassTabs` | — | Tabs with fare and availability in the label; arrow-key navigation |
| `SeatMap` | — | See §7 |
| `OrderSummary` | sidebar, bottom bar | Sticky on desktop; fixed above safe-area on mobile |
| `PassengerFieldset` | — | Titled by seat, two fields, inline errors |
| `Stepper` | 3 steps | Visual only; not a navigation control |
| `PaymentPanel` | idle, submitting, declined, conflict, expired | Mutually exclusive states |
| `StatusBadge` | pending, confirmed, cancelled, expired, departed | Colour + text + optional dot icon |
| `BookingCard` | pending, confirmed, terminal | Contextual action per state |
| `TicketPanel` | issued, voided | Print-safe |
| `ConfirmDialog` | default, destructive | Focus trap, Escape, labelled by its heading |
| `EmptyState` | neutral, filtered | Icon, title, one sentence, one action |
| `ErrorPanel` | inline, page | Message, request ID, retry |
| `Skeleton` | text, card, table, seat map | Matches final layout to avoid shift |
| `Toast` | success, error | Never the only signal for a failure |
| `AdminTable` | — | Sortable headers only where the API sorts; sticky header, row link |
| `Field` | — | Label, hint, error, required marker |

## 7. Seat component

The seat is the most important control in the product.

| Property | Spec |
| --- | --- |
| Size | 44 × 44 px target, 40 px minimum at 360 px; never below 24 px |
| Label | Seat label always visible (`12A`), never an icon-only square |
| States | `available`, `selected`, `booked`, `inactive` |
| Marking | Selected adds a check glyph; booked adds a diagonal hatch; inactive uses a dashed border |
| Accessible name | `Coach C1, seat 12A, window, available` / `…, selected` / `…, booked` / `…, unavailable` |
| Semantics | `<button aria-pressed>`; booked and inactive use `aria-disabled="true"` and remain focusable so the state is discoverable |
| Grid | 2+2 with a visual aisle; coach code is a heading inside the map |
| Keyboard | Roving tabindex; arrows move by row/column, Home/End to row ends, Space/Enter toggles |
| Announcement | Selection count and limit changes announced politely; refusal announced assertively once |
| Colour | Never the only signal; the legend repeats every state |

Hover shows a tooltip with coach, label, and position. Tooltips never contain the only copy of required information.

## 8. Disclosure

Canonical text: **"Demo only: all railway data and payments are fictional."**

- Banner: full-width, `--warning-soft` background, `--warning` text, 12 px caption, present on every passenger and admin page.
- Inline: used inside search results, seat map, payment panel, ticket, and admin editor.
- Never dismissible, never a toast, never hidden on mobile, never below the fold on first paint.
- A second sentence appears where money is involved: "No card is requested and no money moves."

## 9. Forms

- Label above the field, hint below the label, error below the field. Error text replaces the hint to avoid two competing messages.
- Required fields are marked; optional fields say "optional". Do not mark everything.
- Validate on blur and on submit, never on every keystroke.
- On submit failure, move focus to an error summary above the form; each item links to its field.
- `autocomplete` is set on every identity field. Passenger name uses `name`; there is no autocomplete for age.
- Inputs are 44 px tall, full width on mobile, and never use placeholder text as a label.
- Buttons: primary, secondary, ghost, destructive. One primary per view. Loading replaces the label with a progress label and keeps the width stable.

## 10. Status language

| State | Badge | Supporting line |
| --- | --- | --- |
| Awaiting payment | amber, "Awaiting payment" | "Expires in 27:31" |
| Confirmed | green, "Confirmed" | "Valid until departure" |
| Cancelled | slate, "Cancelled" | "Refund simulated on 04 Dec" |
| Expired | neutral, "Expired" | "Nothing was charged" |
| Departed | outline, "Departed" | "This journey has departed" |

## 11. Iconography

One icon set (Lucide, as shipped with shadcn/ui), 20 px stroke 1.5. Icons never appear alone in a control without an accessible name. Status uses shape + text, not icon colour alone. No decorative illustration and no emoji in product copy.

## 12. Voice

| Instead of | Write |
| --- | --- |
| "Payment failed." | "The simulated payment failed. Nothing was charged." |
| "Seat unavailable." | "Seat C1-12B was booked by another passenger before your payment completed." |
| "Error 409." | "This checkout has expired. No seats were held." |
| "Invalid input." | "Enter an age between 0 and 120." |
| "Are you sure?" | "Cancel this booking? Seats are released and the refund is simulated. This cannot be undone." |

Rules: second person, present tense, sentence case, no exclamation marks, no blame, no jargon from the API (`409`, `PENDING_PAYMENT`, `inventoryId` never appear in UI copy). Every error says what happened, what did not happen, and what to do next.

## 13. Density

Passenger surfaces are comfortable: 16 px body, 24 px card padding, 12 px between fields. Admin surfaces are compact: 14 px body, 16 px cell padding, 8 px between controls. The two densities use the same tokens, not separate themes.

## 14. What not to build

No dark mode, no custom date picker, no seat-map canvas, no drag interactions, no toast-only errors, no skeleton without a matching final layout, no icon-only seat, no colour-only status, no admin delete button, no real payment branding.
