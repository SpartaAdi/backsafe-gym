# Product

**Who:** one beginner lifter with a sensitive lower back, training at FITCLASS on mornings plus an evening walk. Phone only.
**Job:** know exactly what to do today, tick it off fast, and see progress over 84 counted days.

## Program
- 84 counted days from day 1 (currently 11 Dec 2026). Paused days don't count.
- 12 weeks map to plan weeks 1–9, 9, 9, 10 (deload last).
- Split: Mon/Thu Leg, Tue/Fri Push, Wed/Sat Pull, Sun Rest. Exercises, reps and target weights come from `program.json` (revised Dec), plus a seated shoulder press on push day.
- Sets: 2 in weeks 1–2, then the program's sets (3, or 4 on the big lifts in weeks 7–9).

## Screens
| Screen | Contents |
|---|---|
| Today | Hero (date, week, day x/84, progress, streak) → Morning · home (warm-up list, push-ups) → Gym (exercise rows, core rows, 10-min walk, stretches) → Evening (45-min treadmill) → Skip / Mark done |
| Plan | 12-week strip → week card (phase, sets × reps, evening setting, Plan week, Restart week) → 7 day rows |
| Progress | % of 84 + status bar → streak, best, walk hours → strength per body part → body weight → 84-day grid |
| Sheets | Check-in (gym / home / skipped / pause), Pause (sick / travel / other), Plan week (gym / home / pause per day), Target edit, Settings (restart week, reset journey, backup) |

## Rules
- **Re-balancing:** within each 7-day block, skipped, home or paused days make the remaining gym days cover Leg, Push and Pull. Never two sessions in a day, and never the same session two days running when it can be avoided.
- **Partly done:** derived from ticks. A day marked done with some parts unticked shows as Partly, and the next day shows one line of advice. A day with no ticks counts as fully done.
- **Restart week:** pauses the days already passed in the current week, so today becomes its day 1.
- **Reset journey:** new day 1. Clears all logs and keeps body weight.
- **Targets:** your plank, side plank, dead bug and push-up numbers override the plan.
- **Data:** localStorage only (`backsafe.v2`). Backup and restore by copy-paste.
