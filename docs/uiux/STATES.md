# Loading, Empty, and Error States

**Status:** Proposal v0.1 — not approved. Design only; see `README.md`.

Every surface has four states: loading, ready, empty, and failed. A spinner alone is never a state. Copy below is final unless noted.

## 1. Loading rules

- Skeletons mirror the final geometry (same heights, same column widths) so nothing shifts when data arrives.
- Skeletons are `aria-hidden`; a single polite live region says "Loading services" once, not per element.
- Page-level loading uses the route's own skeleton. Spinners are reserved for actions inside a page (save, pay).
- An action that mutates shows progress **inside** the button and keeps its label width: "Paying BDT 2,900…".
- Skeletons longer than 10 seconds add a line: "Still loading. This demo may be starting up." No timeout error before 30 seconds.
- Data already on screen is never replaced by a skeleton during a refresh; use a subtle top progress bar instead.

## 2. Surface matrix

| Surface | Loading | Empty | Failed |
| --- | --- | --- | --- |
| Station comboboxes | Disabled field, "Loading stations…" | "No stations match" | "Stations didn't load." Retry inline; search disabled |
| Results | 3 row skeletons | "No services on this date." Suggestions: next day, nearby date, all classes | "Search didn't load." Retry; keep query |
| Schedule detail | Header skeleton + map skeleton | Sold out: "No seats left in this class." Show other classes | "This schedule didn't load." Retry, back to results |
| Seat map | Grid skeleton, summary disabled | "No seats available in this class." Other class buttons | "Seat map didn't load." Retry; Continue disabled |
| Sign in / register | Button pending | — | Field or form error, values kept |
| Passengers | Form skeleton | — | Save error banner; expired / not-pending panels |
| Payment | Review skeleton | — | Declined, conflict, expired, network, total changed |
| Confirmation | Receipt skeleton | — | Not confirmed: redirect to booking detail with notice |
| Bookings | 3 card skeletons | "No bookings yet." + Search services | "Bookings didn't load." Retry |
| Booking detail | Section skeletons | — | "Booking not found." Search, My bookings |
| Ticket | Ticket skeleton | — | "Ticket didn't load." Retry; no print action |
| Admin lists | Table skeleton | "No schedules match these filters." Clear filters | "Couldn't load schedules." Retry |
| Admin editor | Form skeleton | — | Load failure, locked notice, save errors |
| Admin dashboard | Card skeletons | "No activity yet." | Per-card error, page still usable |

## 3. Empty states

Empty is not an error: no warning colour, no retry button, no sad icon. Each empty state has a title, one sentence, and one action.

| Case | Title | Body | Action |
| --- | --- | --- | --- |
| No results | No services on this date | Try another date or a different station pair. | Change search |
| Filtered empty | No confirmed bookings | You have bookings in other states. | Show all |
| Sold-out class | No seats left in this class | Other classes may still have seats. | View Shovon |
| No bookings | No bookings yet | Your demo bookings will appear here. | Search services |
| Admin: no schedules | No schedules match | Adjust the filters or create a schedule. | Clear filters / New schedule |
| Admin: no bookings | No bookings match | Try a different status or date. | Clear filters |
| No audit entries | No recorded events | This booking has no transitions yet. | — |

## 4. Error catalogue

| API code | HTTP | Where | UI message | Action |
| --- | --- | --- | --- | --- |
| `VALIDATION_FAILED` | 400 | Any form | Field-level messages + summary | Fix fields |
| `UNKNOWN_FIELD` | 400 | Any form | "The form sent something the server didn't expect." | Reload (bug signal) |
| `UNAUTHENTICATED` | 401 | Protected | "Your session expired. Sign in to continue." | Sign in with `returnTo` |
| `FORBIDDEN` | 403 | Admin | "You don't have access to this area." | Go to search |
| `NOT_FOUND` | 404 | Booking, schedule | "We couldn't find that booking." | My bookings |
| `SEAT_UNAVAILABLE` | 409 | Checkout, payment | "Seat C1-12B was booked before your payment completed. Nothing was charged." | Choose different seats |
| `SCHEDULE_UNAVAILABLE` | 409 | Detail, checkout | "This service is no longer bookable." | Back to results |
| `BOOKING_NOT_PENDING` | 409 | Passengers, payment | "This checkout is already complete or closed." | View booking |
| `BOOKING_NOT_CANCELLABLE` | 409 | Cancel | "This booking can't be cancelled." Reason from state | View booking |
| `CHECKOUT_EXPIRED` | 409 | Payment | "This checkout expired. No seats were held and nothing was charged." | Start again |
| `SCHEDULE_LOCKED` | 409 | Admin editor | "This schedule can't change while active bookings exist." | Archive instead |
| `SCHEDULE_DUPLICATE` | 409 | Admin create | "A schedule already exists for this train and date." | Change date |
| `SEAT_OCCUPIED` | 409 | Admin seat toggle | "That seat is allocated to booking RT-…" | Leave active |
| `IDEMPOTENCY_CONFLICT` | 409 | Checkout, payment | "This request was already used with different details." | Reload and retry |
| `IDEMPOTENCY_IN_PROGRESS` | 409 | Checkout, payment | "That request is still processing." | Auto-retry once, then Retry |
| `RATE_LIMITED` | 429 | Any write | "Too many attempts. Try again in 30 seconds." | Disabled button with countdown |
| `INTERNAL_ERROR` | 500 | Any | "Something went wrong. Nothing was charged." + request ID | Try again |
| `SERVICE_UNAVAILABLE` | 503 | Any | "The demo is briefly unavailable." | Try again |
| Network failure | — | Any | "You appear to be offline." | Retry when back online |

Rules: never show raw codes; never show a stack trace; always include the request ID on 5xx in small mono type; never claim success when the outcome is unknown.

## 5. Payment states

The payment panel is a single region with mutually exclusive modes. It never stacks two alerts.

| Mode | Heading | Body | Primary | Secondary |
| --- | --- | --- | --- | --- |
| Idle | — | Simulated payment notice, amount, outcome buttons | Pay BDT 2,900 | Simulate a decline |
| Submitting | Processing | "Processing simulated payment…" | disabled | — |
| Declined | Simulated payment failed | "Nothing was charged and your seats are not booked." | Try again | Change seats |
| Conflict | Seats no longer available | "Seat C1-12B was booked before your payment completed. Nothing was charged. Your passenger details are saved." | Choose different seats | Abandon checkout |
| Expired | Checkout expired | "No seats were held and nothing was charged." | Search again | My bookings |
| Total changed | Total updated | "The fare changed since you started. Review the new total." | Pay BDT 3,050 | Back to seats |
| Network | Couldn't reach the server | "Your payment was not completed. Check your bookings before retrying." | Check booking | Retry |

The network case is deliberately conservative: an unknown result must be checked, not assumed failed.

## 6. Booking state presentation

| State | List treatment | Detail treatment |
| --- | --- | --- |
| `PENDING_PAYMENT`, open | Amber badge, "Expires in 12:40", Resume | Resume, Abandon, expiry countdown |
| `PENDING_PAYMENT`, expired | Neutral badge, "Expired" | Explanation, no actions, link to search |
| `CONFIRMED`, before departure | Green badge, View ticket | Ticket, print, cancel |
| `CONFIRMED`, after departure | Green badge + "Departed" chip, View ticket | Read-only ticket, no cancel |
| `CANCELLED` | Slate badge, refund line | Voided ticket, refund record |
| `EXPIRED` | Neutral badge, reason | Reason, no actions |

The client never derives a status transition on its own; expiry is shown because the server returned `EXPIRED` or the timestamp has passed **and** the next fetch confirms it.

## 7. Retry and recovery

- Read failures offer Retry, which re-issues the same request. Nothing is lost.
- Write failures never auto-retry a payment. The user chooses; the idempotency key makes a retry safe.
- The only automatic retry is `IDEMPOTENCY_IN_PROGRESS`, once, after one second.
- After a 5xx the page keeps all input and shows the request ID so the failure can be reported.
- A failed seat-map refresh keeps the previous map visible, marked "Availability may be out of date", and disables Continue.

## 8. Session and role changes

- Signing out while on a protected page redirects to `/login?returnTo=…` with "You signed out."
- A 401 during a write shows the session-expired panel; after sign-in the user returns to the same URL and the write is not replayed automatically.
- An admin losing the role mid-session gets `403`, never a partial admin view.
- Switching accounts clears all cached booking and checkout data.

## 9. Accessibility of states

- Loading, empty, and error regions are announced once via a polite live region; errors that block progress use `role="alert"`.
- The error summary receives focus on submit failure.
- Skeletons do not trap focus and are excluded from the accessibility tree.
- Countdown updates are announced at 5 minutes and 1 minute only, never every second.
- The conflict panel is announced assertively, because it interrupts an in-progress payment.

## 10. Copy rules

- Name the consequence: "Nothing was charged." / "No seats were held." / "Your details are saved."
- Never blame the user.
- One sentence per idea, maximum three sentences per panel.
- No exclamation marks, no "Oops", no "Uh oh".
- Every panel ends with the next action.
