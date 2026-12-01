# Accessibility

**Status:** Proposal v0.1 — not approved. Design only; see `README.md`.

**Target:** WCAG 2.1 AA (NFR-04), with the WCAG 2.2 AA additions that are cheap to satisfy adopted deliberately. Where a requirement conflicts with a domain rule, the conflict is stated rather than hidden (§9).

## 1. Structure and landmarks

| Requirement | Implementation |
| --- | --- |
| One `<h1>` per page | Every route in `PAGES.md` names its heading |
| Landmarks | `header`, `nav`, `main`, `footer`; the seat map and order summary are labelled `region`s |
| Skip link | First focusable element: "Skip to main content" |
| Page title | `Page — RailDemo`, unique per route; checkout titles include the route |
| Language | `<html lang="en">`; Bangla text, if ever added, carries `lang="bn"` |
| Reading order | Matches visual order at every breakpoint; no CSS reordering that changes meaning |

## 2. Keyboard model

| Context | Keys |
| --- | --- |
| Global | Tab/Shift+Tab through controls, Enter activates, Space toggles |
| Header menu | Enter/Space opens, arrows move, Escape closes and returns focus |
| Station combobox | Typing filters, Down/Up move, Enter selects, Escape closes without clearing |
| Class tabs | Left/Right move between tabs, Home/End jump, selection follows focus |
| Seat map | Arrows move by row/column, Home/End to row start/end, Space/Enter toggles, Tab exits the map |
| Dialog | Focus trapped, Escape closes, focus returns to the trigger |
| Bottom sheet (mobile) | Same as dialog; the page behind is inert |
| Stepper | Not interactive; it is a list with `aria-current="step"` |

No control is reachable only by pointer. There are no drag, swipe, or hover-only interactions.

## 3. Focus management

| Event | Focus moves to |
| --- | --- |
| Route change | The `<h1>` (`tabindex="-1"`) |
| Validation failure on submit | Error summary, first invalid field linked |
| Payment declined | The alert panel heading |
| Seat conflict | The conflict panel heading, then the seat map on request |
| Dialog open/close | First focusable element / the trigger |
| Filter applied | The result count, announced politely, focus stays on the filter |
| Seat selection change | Stays on the seat; the count is announced |

Focused elements are never obscured by sticky headers or bottom bars: scroll margin equals the sticky offset.

## 4. Forms

- Every input has a visible `<label>`. Placeholders are hints, never labels.
- Hints and errors are wired with `aria-describedby`; invalid fields set `aria-invalid="true"`.
- Errors are specific and adjacent: "Enter an age between 0 and 120", not "Invalid input".
- Required fields are marked in the label; optional fields say "optional". The passenger form is entirely required.
- `autocomplete`: `email`, `current-password`, `new-password`, `name`. Age has no autocomplete.
- Password managers and paste are allowed; there is no cognitive puzzle, no CAPTCHA, no forced password composition rules beyond a minimum length (WCAG 3.3.8).
- The user never re-enters data already supplied: passenger details survive a seat conflict, and the checkout URL survives sign-in (WCAG 3.3.7).

## 5. Seat map

This is the highest-risk control, so it is specified twice: here and in `DESIGN_SYSTEM.md` §7.

- Each seat is a `<button>` with `aria-pressed` and an accessible name: `Coach C1, seat 12A, window, available`. Booked and unavailable seats use `aria-disabled="true"` and stay focusable, so a keyboard user can discover why a seat cannot be chosen.
- Roving tabindex: exactly one seat is in the tab order; arrows move within the grid; Tab leaves for the legend or summary.
- The legend is real text, adjacent to the map, not a colour key alone. Every state has a glyph and a pattern.
- The aisle is decorative (`aria-hidden`), so it is not announced as a gap in the sequence.
- Selection count is announced in a polite live region: "2 of 6 seats selected. Seat C1-12B, aisle." A refused seventh selection is announced once, assertively, with the reason.
- The total is announced when it changes, but never on every keystroke.
- Seat labels are not the only identifier: coach and position are included, because `12A` repeats across coaches.

## 6. Colour and contrast

| Requirement | Implementation |
| --- | --- |
| Text contrast | ≥ 4.5:1 normal, ≥ 3:1 for ≥ 24 px or bold ≥ 19 px |
| Non-text contrast | ≥ 3:1 for input borders, seat outlines, focus rings, and status dots |
| Colour independence | Status badges carry text; seats carry a glyph and pattern; links are underlined in body text |
| Focus visibility | 2 px ring, 2 px offset, plus a white inner ring on filled surfaces |
| Forced colours | Layout survives Windows High Contrast Mode; no information is conveyed by background alone |

## 7. Motion, zoom, and text

- `prefers-reduced-motion` removes transforms and non-essential transitions. The loading indicator becomes static text plus a progress bar.
- 400% zoom reflows to a 320 CSS px viewport with no horizontal page scrolling (the seat map is the single exception, as a labelled scroll region).
- Text spacing overrides do not clip or overlap content.
- No auto-playing media, no carousels, no time-based animation that carries meaning.

## 8. Content

- Error messages name the problem, the consequence, and the next step. No API codes in user-facing copy.
- Status is stated in words, not only in colour or icon.
- The demo disclosure is plain text, readable by assistive technology, and present on every page that shows railway data.
- Amounts are read as words where possible: "BDT 2,900.00" with a `aria-label` of "2,900 Bangladeshi taka" on summary totals avoids "two point nine zero zero".

## 9. Time limits — a real conflict

The checkout expires 30 minutes after creation (BR-04), and the UI shows a countdown. WCAG 2.2.1 requires that a time limit be turn-off-able, adjustable, or extendable, or that the limit be essential, with a warning at least 20 seconds before expiry.

Current domain rules allow neither extension nor turning the limit off. In v1 nothing is held, so the limit protects nothing except stale carts — it is a convenience, not an essential constraint. Two options:

| Option | Effect | Cost |
| --- | --- | --- |
| **A. Warn and allow one 10-minute extension** | Satisfies 2.2.1; the extension is a server-side change to `expiresAt` | Needs a domain decision and an API field; contradicts "fixed 30 minutes" |
| **B. Keep 30 minutes and record an accessibility exception** | No schema change | A documented WCAG 2.2.1 failure; must be disclosed |

Recommendation: **A**, but it is a domain decision, not a design one. It is recorded as an open item, not silently implemented. Until decided, the design includes the 5-minute warning and the expiry panel, which is the minimum honest behaviour.

## 10. Screen-reader journeys to verify

1. Search: combobox announces the station list, selection, and validation.
2. Results: each card announces route, time, fare, and seats left as one link, without reading decorative icons.
3. Seat map: arrows traverse seats, state is announced, selection count updates, limit refusal is clear.
4. Payment: total is read once, the simulated-payment notice is reachable before the pay button, and the decline outcome is understandable.
5. Conflict: "nothing was charged" is announced, details are described as retained, and the next action is first in the panel.
6. Ticket: reading order is reference, journey, passengers, total, disclosure.

## 11. Testing

| Layer | Check |
| --- | --- |
| Automated | axe-core on every route and on the payment conflict state; zero serious or critical issues |
| Keyboard | Every flow completed with the keyboard only, including cancellation and admin schedule edit |
| Screen reader | NVDA on Windows with Firefox and Chrome; VoiceOver on macOS Safari for the core journey |
| Zoom | 200% and 400%, plus text-spacing override |
| Contrast | Token pairs checked once, then re-checked after any token change |
| Reduced motion | OS setting enabled, no essential information lost |

Automated checks are necessary but not sufficient; the keyboard and screen-reader passes are the acceptance gate.

## 12. Known limitations

- No Bangla localisation, so language switching is untested.
- No PDF or QR ticket, so no alternative-format ticket requirement exists yet.
- Admin tables depend on native table semantics; the mobile card list must preserve them with `role="table"` equivalents or a definition list.
