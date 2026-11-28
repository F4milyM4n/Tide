# Tide

A dependency-free progressive web app for Delta 20 wave training: barbell deadlift, bench and squat plus a kettlebell clean & press day, each built from moderate sets with heavy sets placed between them, plus density blocks and SkiErg conditioning. Data lives in the browser's localStorage; the service worker caches everything for offline use.

## The program

Four sessions per wave week, on any days. "Next up" follows this order but skips squat the day after deadlift (and the reverse).

| # | Session |
|---|---|
| 1 | Deadlift → pull-ups + floor push-ups density → SkiErg 20 min easy |
| 2 | Bench press → skull crushers + curls density → SkiErg intervals |
| 3 | Squat → SkiErg 35 min easy |
| 4 | Kettlebell clean & press → ring rows + curls density → SkiErg intervals |

**Block:** 4, 8 or 12 weeks, built from 4-week cycles. Weekly volume follows the Soviet ratios 15 / 22 / 28 / 35% across each cycle's four weeks, in these orders:

| Cycle | Weeks | Order (1 = lightest) | Multiplier |
|---|---|---|---|
| Intro | 1–4 | 1, 2, 3, 4 | ×1.0 |
| Load | 5–8 | 1, 3, 4, 2 | ×1.2 |
| Peak | 9–12 | 3, 4, 2, 1 | ×1.44 |

A 4-week block is Intro; 8 weeks adds Load; 12 weeks adds Peak. Total reps rise 20% per cycle; Peak's last two weeks are its two lightest. Volume resets at the end of each block.

**Per-lift volume:** each lift's volume is set by its own peak-week INOL (week 10, the block's biggest week), in Setup (a slider for each lift, limited to the range below). Every other week scales from it with the cycle pattern: the lightest week is about 0.3× the peak and the block averages about 0.6×. Rounding to whole sets and the 20% rules put the realized peak about 5–10% above the setting.

| Lift | Settings (Low → Medium → High) | Default |
|---|---|---|
| Deadlift | 1.00–1.40 in steps of 0.05 | 1.00 |
| Squat | 1.0–1.8 in steps of 0.1 | 1.2 |
| Bench | 1.1–1.9 in steps of 0.1 | 1.5 |
| Clean & press | 1.35–2.15 in steps of 0.1 | 1.75 |
| SkiErg interval peak | 16–32 rounds in steps of 2 | 22 |

Each setting is a hold-to-adjust slider with nine notches (Low −, Low, Low +, Medium −, … High +): hold it still for about half a second, then slide, so scrolling past can't change it.

Below about 1.0 a barbell lift's lightest week can't fit a real session (one 75% set plus one 85% set). Between blocks, move one lift a notch or two at a time: up if its singles got easier (or stalled while you felt fine), down if joints complain or you're dragging. The kettlebell heavy share is 15%.

**Within a session:**
- Barbell lifts use two fixed weights: 75% (sets of 4–6) and 85% (sets of 2–4), alternating, polarized across the block: about 45% of reps at 85% in Intro, 41% in Load and 38% in Peak, so heavy reps rise about 10% per cycle while the extra 20% of volume goes mostly to 75%. In Peak, low-volume deadlift and squat sessions can be singles plus 85% sets only.
- Top singles go after the first 75% set: one in each cycle's rank-3 week, two in its rank-4 week, and one in the block's last week. They climb by cycle, 90% in Intro, 92.5% in Load and 95% in Peak. Percentages stay tied to the max you entered for the whole block, so each step should feel about as hard as strength rises. A single only steps up if the last one was RPE 8 or easier; otherwise it holds at that %. There's no max test.
- Kettlebell: double 53s (% from max reps via the NSCA table) with single-arm 70 lb sets between them.
- Every set is a third to two-thirds of the reps possible at its weight.
- Back-to-back sets at the same weight differ by at least 20% (for example 6, 4, 6, 4), and each lift's total reps change by at least 20% from week to week, following the wave's direction and keeping each cycle's 1-2-3-4 order. Each week also has at least 20% more reps than the same-ranked week of the previous cycle.
- Loads round half-up to 5 lb from the maxes you enter in Setup; every percentage is of that number (100%), so enter a max you could hit today, not a goal.

**Stops:** bench and squat moderate sets run on a fixed interval (2:00 / 2:30) and stop after any set whose fastest rep is more than 15% slower than set 1's (adjustable). Deadlift and kettlebell sets stop above RPE 8.

**Readiness tiers:** Full; Reduced (about 20% fewer moderate reps, one heavy set, easy SkiErg); Minimum (one heavy set at RPE ≤ 7, nothing else). Full and Reduced count toward the wave; Minimum counts if the heavy set is done.

**SkiErg intervals:** 30 s hard / 60 s easy, by feel. Rounds mirror the lifting wave: each week takes the opposite volume rank (heaviest lifting week = fewest rounds, lightest = most), with no +20% per cycle, because the effort is self-regulated and fitness shows up as more watts at the same effort. The week's rounds are split 56% bench day / 44% clean & press day; each day's rounds change at least 20% week to week, and the clean & press day stays at least 20% below the bench day. Default weekly peak 22 rounds: bench day 5–12 rounds, clean & press day 4–10, about 8 minutes of hard work a week on average. Intervals always come after the lifts. Average watts can be logged for each session. The interval peak setting (rounds in the biggest week, split 56/44 between bench and clean & press days) runs 16–32 in steps of 2, default 22: below 16 the light days can't change by 20%.

**Week advancement:** not tied to the calendar. The wave advances once all four sessions of the current week are counted. "Skip to next week" forces it.

**Progression at the end of a block:** any heavy set or single in the last week at RPE ≤ 8 raises that lift's max by 5 lb (bench) or 10 lb (squat, deadlift). If every 70 lb set in the last week was done at RPE ≤ 7, its max reps rises by one. Density pairs add load when a 10-minute total reaches 120% of baseline.

**Upgrading from v1:** training maxes, velocity stop, bar weight, body log, density baselines and old session logs carry over; the wave starts at block 1, week 1.

## Deploy

Push to GitHub and enable Pages (Settings → Pages → deploy from branch, root). Bump `VERSION` in `sw.js` with every release so installed copies update.
