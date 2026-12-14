# Design system

**Feel:** calm, minimal, gym-placard clarity. Navy and yellow brand. One thumb, one glance per row.

## Tokens (defined on `:root` in `app/app.html`, light + dark)
| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | #F5F5F5 | #061A2E | page |
| `--surface` | #FFFFFF | #0C2A47 | blocks |
| `--surface-2` | #E8EDF2 | #173C60 | chips, idle controls |
| `--ink` | #0A2540 | #FFFFFF | titles, values |
| `--muted` | #566576 | #A0B3C6 | secondary text |
| `--brand` | #0A2540 | #123A60 | hero |
| `--accent` | #F9C642 | #F9C642 | primary action, active tab, progress |
| `--ok` / `--warn` / `--bad` | green / amber / red | lighter versions | status only, never decoration |

## Type
- Display: Barlow Condensed 700. Used for screen titles, block headers (uppercase, 20px) and big numbers.
- Body: Inter. Row name 16/600, sub-line 13/400 muted. Use tabular numbers wherever digits line up.

## Layout
- Single column, max 560px, 16px side gutter, 12–14px between blocks.
- **Block** = one rounded card (18px radius, 1px line, no shadow) with an uppercase header (`MORNING · HOME`, `GYM`, `EVENING`) and a time hint on the right.
- **Row** = one item: name (+ sub-line) on the left, controls on the right. Rows are separated by hairlines; no cards inside cards.
- Weighted exercise rows use two lines: name / sets × reps, then a weight stepper on the left and set dots on the right.
- Lists such as warm-up drills and stretches are vertical, with name left and reps right, behind a Show/Hide toggle.
- Fixed action bar (Skip / Mark done) sits above a 3-tab nav: Today, Plan, Progress.

## Components
- Set dot: 40px circle, number → ✓ (green) when done; tapping one starts a 90 s rest timer.
- Tick: 44px target, 28px circle.
- Stepper: −  value kg  +, in 2.5 kg steps.
- Pills: status only (Done, Partly, Home, Skipped, Paused, Today).
- Length picker: 3 equal buttons (label + minutes) under the Gym header; the selected one has an accent border.
- Sheets: bottom sheets for check-in, pause, plan week, targets and settings.

## Motion
- 180ms fade-up on view change; 150ms state transitions on controls; scale .92 on press.
- The rest-timer pill floats above the action bar.
- Everything is disabled under `prefers-reduced-motion`.

## Rules
- Values beat labels: numbers are bold and labels are muted.
- One accent per screen area. Use status colours with words, never colour alone.
- Keep copy short and plain.
