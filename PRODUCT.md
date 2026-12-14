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
| Today | Hero (date, week, day x/84, morning time estimate, progress, streak) → Morning · home (yoga + meditation, warm-up + physio list, push-ups) → Gym (estimated minutes, exercise rows, core rows, stretches) → Evening (45-min treadmill) → Skip / Mark done |
| Plan | 12-week strip → week card (phase, sets × reps, evening setting, Plan week, Restart week) → 7 day rows |
| Progress | % of 84 + status bar → streak, best, walk hours → strength per body part → body weight → 84-day grid |
| Sheets | Check-in (gym / home / skipped / pause), Pause (sick / travel / other), Plan week (gym / home / pause per day), Target edit, Settings (restart week, reset journey, backup) |

## Time budget
Morning ≤ 2 h = 20 (yoga + meditation) + 15 (warm-up, push-ups) + 10 (to the gym) + gym + 5 (stretches) + 7 (walk home). Gym estimate = Σ sets × (2.5 min big lift / 1.75 min other) + 1 min per exercise + 6 min core. Range: about 1 h 32 min (week 1) to 1 h 52 min (week 7 push).

## Session length (Gym block)
- **Short** (~26 min): 4 key lifts, 2 sets. Leg: squat, leg extension, leg curl, hip abductor. Push: chest press, shoulder press, face pull, triceps pushdown. Pull: pulldown, row, rear delt fly, biceps curl.
- **Normal**: the plan.
- **Long** (+4–6 min): the plan plus hip adductor (leg), assisted dip (push) or assisted chin-up (pull). Assisted machines log assist kg; less assist is harder.
- The choice is remembered and pinned to a day once training on it starts.
- **Felt easy:** after the last set, one tap. Next session the weight starts one step up (+2.5 kg upper body, +5 kg legs; for assist, one step less assist).

## Rules
- **Re-balancing:** within each 7-day block, skipped, home or paused days make the remaining gym days cover Leg, Push and Pull. Never two sessions in a day, and never the same session two days running when it can be avoided.
- **Partly done:** derived from ticks. A day marked done with some parts unticked shows as Partly, and the next day shows one line of advice. A day with no ticks counts as fully done.
- **Restart week:** pauses the days already passed in the current week, so today becomes its day 1.
- **Reset journey:** new day 1. Clears all logs and keeps body weight.
- **Targets:** your plank, side plank, dead bug and push-up numbers override the plan.
- **Data:** localStorage only (`backsafe.v2`). Backup and restore by copy-paste.
