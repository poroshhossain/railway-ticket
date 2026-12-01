# Responsive Behaviour

**Status:** Proposal v0.1 — not approved. Design only; see `README.md`.

The design width is **360 px**. Desktop is the enhancement, not the reference.

## 1. Breakpoints

| Name | Width | Layout shift |
| --- | --- | --- |
| `xs` | 360–479 | Baseline: single column, bottom action bars |
| `sm` | 480–767 | Two fields per row where sensible; cards widen |
| `md` | 768–1023 | Header becomes full; booking cards become two-column; admin tables appear |
| `lg` | 1024–1279 | Detail and checkout become form + sticky summary |
| `xl` | 1280–1535 | Content capped at 1200 px, centred |
| `2xl` | ≥1536 | Same as `xl`; no extra columns |

Content max width is 1200 px for app pages, 720 px for auth and confirmation, and 640 px for the ticket. Margins are 16 px at `xs`, 24 px at `md`, 32 px at `lg`.

## 2. Per-page rules

| Page | 360–767 | 768–1023 | ≥1024 |
| --- | --- | --- | --- |
| Search | Stacked fields, full-width button | Fields in one row, button inline | Same, card centred at 720 px |
| Results | One card per row; class chips wrap | Two columns of fare chips inside card | Full-width rows, fixed fare columns |
| Detail | Journey, class tabs, map, then selection bar; summary is a bottom sheet | Two columns: map and summary | Map 62% / sticky summary 38% |
| Passengers | One fieldset per card, stacked | Two fields per fieldset inline | Form + sticky summary |
| Payment | Review collapses to a disclosure, expanded | Review above payment panel | Review + payment panel, summary right |
| Confirmation | Stacked receipt; actions full width | Receipt card at 640 px | Same |
| Ticket | Full width, 16 px margins | Centred 560 px | Centred 640 px |
| Bookings | Cards | Two-column card grid | Three-column card grid |
| Booking detail | Stacked sections | Two columns: journey, then meta | Two columns with narrow meta rail |
| Admin list | Card list with filter sheet | Filters inline, table appears | Table with sticky header |
| Admin editor | Single column, sections stacked | Two-column field grid | Two-column form, preview rail |

## 3. Seat map

- 2+2 seats at 44 px plus a 32 px aisle is about 220 px, so a coach fits at 360 px without scrolling. Wider coaches scroll **inside** a labelled region (`role="region"`, `aria-label="Seat map for coach C1"`, `tabindex="0"`), never the page.
- The coach heading is sticky within the scroller. A fade at the right edge signals more content.
- Below 360 px (320 px at 400% zoom) the map keeps 40 px seats and scrolls; targets are never shrunk below 24 px.
- The legend wraps to two lines; it is never hidden behind a toggle.

## 4. Navigation

- Under `md`, the header collapses to wordmark + menu button. The menu is a full-height sheet with focus trap and Escape.
- Checkout pages have no menu: only wordmark, demo banner, and "Sign out". This prevents accidental navigation mid-payment.
- Admin uses a sidebar at `lg` and a top bar with a menu sheet below.

## 5. Sticky and fixed elements

- The order summary is `position: sticky` at `lg` and a fixed bottom bar below it.
- Bottom bars sit above `env(safe-area-inset-bottom)` and never cover the last form field; the page reserves matching padding.
- Only one sticky element per viewport. The demo banner scrolls with the page on mobile and sticks on desktop, so it never consumes 360 px height.
- Dialogs are centred modals at `md` and full-width sheets anchored to the bottom below it.

## 6. Tables

Admin tables have six or more columns and cannot reflow. Below `md` they become a card list: each row is a block with a title (reference or schedule), two metadata lines, and a status badge. No horizontal page scroll, no truncated cells with hidden meaning.

## 7. Text and zoom

- All layouts must remain usable at 400% browser zoom, which is a 320 CSS px viewport (WCAG 1.4.10 Reflow). No two-dimensional scrolling except the seat map.
- No fixed heights on text containers; content grows with text size (WCAG 1.4.4).
- Text spacing overrides (1.5 line height, 0.12 em letter spacing, 2 em paragraph spacing) must not clip labels or overlap controls (WCAG 1.4.12).
- Long station names truncate with an ellipsis only where a full value is available on focus or in the detail view; they never push an action off screen.

## 8. Touch and pointer

- Minimum target 44 × 44 px; 8 px minimum spacing between adjacent targets.
- Seat buttons are 44 px with 4 px gaps; the gap is not a target.
- Swipe gestures are never required. No drag-to-select seats.
- Hover-only information is duplicated in visible text or on focus.

## 9. Images and icons

There are no content images. Icons are inline SVG and scale with text. Nothing depends on a background image, so there is no art-direction work and no layout shift from media.

## 10. Performance budget on mobile

| Metric | Target |
| --- | --- |
| First contentful paint (demo data, local) | < 1.5 s |
| Route change to interactive | < 400 ms |
| Layout shift | < 0.05 CLS |
| Seat map render, 120 seats | < 100 ms |

Skeletons match final geometry so the map and summary do not jump. Availability is fetched once per class change, not per seat.

## 11. Print

Only the ticket route prints. The print stylesheet hides navigation, the demo banner (replaced by an inline disclosure inside the ticket), actions, and footers; forces black on white; sets 12 mm margins; and avoids breaking the ticket across pages. Booking detail is not printable in v1.

## 12. Testing widths

Minimum manual matrix: 360×640, 390×844, 768×1024, 1024×768, 1280×800, 1440×900, plus 320 px at 400% zoom. Each core flow is walked at 360 px and 1280 px before review.
