# Back-Safe Gym Plan: working rules

A personal phone web app for one person's 84-day gym program. Live at https://spartaadi.github.io/backsafe-gym/ (GitHub Pages serves `docs/` from `main`).

## Files
- `app/app.html`: the whole app (styles, markup, script) in one file
- `node app/build.mjs`: writes the installable site (manifest, offline service worker, icons) to `docs/`
- `DESIGN.md`: tokens, type, components, motion. Read it before any UI change and update it when the design system changes.
- `PRODUCT.md`: screens, flows and product rules. Update it when behaviour changes.

## How we work
1. **Logic first, polish second.** Get state, flows and real interactions right and verified (v1). Then do a separate visual pass (v2).
2. **Reference-first for UI.** Before redesigning a screen, study references: the user's screenshots or screen recordings, Mobbin (if the MCP is connected) or known patterns from strong workout loggers. Extract structure, spacing and pacing. Never copy brand, art or copy.
3. **Ask before big changes.** When a request changes structure or conflicts with an earlier decision, ask 2–4 short questions, each with a recommended default, then build.
4. **Plan gate for large work.** For a redesign or anything touching most screens, write `docs/plans/<date>-plan.md`. Tag each screen or component `EXISTS` / `WEAKER` / `NEW` and wait for approval. Small fixes don't need a plan.
5. **Handoffs for long phases.** When a phase gets long, write `docs/handoffs/<date>-<topic>/README.md` with Task, ordered steps, context and definition of done, so a fresh session can continue.
6. **Visual self-QA on every UI change.** Run the app locally (`.claude/launch.json` → `backsafe`). Check phone width (375 px) in light and dark, plus large text. Look for overlaps, clipping, contrast and hierarchy problems. Fix them, re-check, then report.
7. **Motion lives in code.** Use CSS transitions and keyframes, respect `prefers-reduced-motion`, and keep everything fast on a mid-range phone. No heavy media.
8. **Deploy only after verification.** Build, test at phone size, then commit and push. Never put personal health data (InBody numbers, name, location) in the repo; it's public.

## Product rules the user has set (don't undo without asking)
- Lean: exercise name + sets × reps + weight only. No how-to text, machine names, pain checks, guide tab, intake or habits, waist or seat fields.
- Single linear view per day; nothing important hidden in tabs.
- Morning is capped at 2 hours: yoga + meditation (20 min) and warm-up + physio stretches + push-ups (15 min) at home, then 10 min to the gym, then weights → core → stretches (5 min), then a 7-min walk home. No morning treadmill. Evening: 45-min treadmill.
- Rest is 90 s on the big lifts and 60 s on the rest, which keeps the morning under 2 h in every week (estimate shown in the app).
- 2 sets in weeks 1–2, then the program's sets. Short / Normal / Long session picker in the Gym block (see PRODUCT.md); Felt easy → next weight one step up.
- Sick or travel days are paused: they don't count and the end date moves out.
