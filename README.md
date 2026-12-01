# Tide

A dependency-free progressive web app for Delta 20 wave training: barbell deadlift, bench and squat plus a kettlebell clean & press day, each built from moderate sets with heavy sets placed between them, plus density blocks and SkiErg conditioning. Data lives in the browser's localStorage; the service worker caches everything for offline use.

## The program

Four sessions per wave week, on any days. "Next up" follows this order but skips squat the day after deadlift (and the reverse).

| # | Session |
|---|---|
| 1 | Deadlift → pull-ups + floor push-ups density → SkiErg 20 min easy (conditioning instead in big weeks) |
| 2 | Bench press → skull crushers + curls density → conditioning |
| 3 | Squat → split squats + suitcase carries density → SkiErg 35 min easy (conditioning instead in the biggest weeks) |
| 4 | Kettlebell clean & press → ring rows + curls density → conditioning |

**Between sets of the main lift:** deadlift, a Turkish get-up (1 per side, a bell you could do 5 with; early in the rest or skipped before a heavy single), or push-ups or ab wheel; bench, ring rows; squat, ring rows (the carries load grip that day); clean & press, goblet squats (5, light bell). The upper-body pulls on bench and squat days offset the pressing volume, and none of the fillers load the main lift's muscles.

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
| Conditioning sets per 4 weeks | 100–260 in steps of 20 | 160 |

Each setting is a hold-to-adjust slider with nine notches (Low −, Low, Low +, Medium −, … High +): hold it still for about half a second, then slide, so scrolling past can't change it.

Below about 1.0 a barbell lift's lightest week can't fit a real session (one 75% set plus one 85% set). Between blocks, move one lift a notch or two at a time: up if its singles got easier (or stalled while you felt fine), down if joints complain or you're dragging. The kettlebell heavy share is 15%.

**Within a session:**
- Barbell lifts use two fixed weights: 75% (sets of 3–6) and 85% (sets of 2–3), alternating, polarized across the block: about 45% of reps at 85% in Intro, 41% in Load and 38% in Peak, so heavy reps rise about 10% per cycle while the extra 20% of volume goes mostly to 75%. In Peak, low-volume deadlift and squat sessions can be singles plus 85% sets only.
- Top singles go after the first 75% set: one in each cycle's rank-3 week, two in its rank-4 week, and one in the block's last week. They climb by cycle, 90% in Intro, 92.5% in Load and 95% in Peak. Percentages stay tied to the max you entered for the whole block, so each step should feel about as hard as strength rises. A single only steps up if the last one was RPE 8 or easier; otherwise it holds at that %. There's no max test.
- Kettlebell: double 53s (% from max reps via the NSCA table) with single-arm 70 lb sets between them.
- Barbell sets are 3–6 reps at 75% and 2–3 at 85%, well short of failure; kettlebell sets stay within a third to two-thirds of the reps possible.
- Timers fill the screen so you can read them from the floor (Shrink turns one into a bar at the bottom). Density blocks and conditioning have a round counter: set the reps per round for each exercise, tap **+ Round** after each one (Undo fixes a mis-tap), and the totals fill the session's fields. Reps per round are remembered for next time.
- Back-to-back sets at the same weight differ by at least 20% (for example 6, 4, 6, 4), and each lift's total reps change by at least 20% from week to week, following the wave's direction and keeping each cycle's 1-2-3-4 order. Each week also has at least 20% more reps than the same-ranked week of the previous cycle.
- Loads round half-up to 5 lb from the maxes you enter in Setup; every percentage is of that number (100%), so enter a max you could hit today, not a goal.

**Stops:** bench and squat moderate sets run on a fixed interval (2:00 / 2:30) and stop after any set whose fastest rep is more than 15% slower than set 1's (adjustable). Deadlift and kettlebell sets stop above RPE 8.

**Readiness tiers:** Full; Reduced (about 20% fewer moderate reps, one heavy set, easy SkiErg); Minimum (one heavy set at RPE ≤ 7, nothing else). Full and Reduced count toward the wave; Minimum counts if the heavy set is done.

**Conditioning (density sets):** counted in sets so the tools are equivalent: a set is 5 SkiErg pulls, 10 kettlebell swings (two-hand by default, or one-arm alternating) or 5 snatches on one side (alternating sides); each set size is editable. The kettlebell goes on bench day (by default swings three weeks of four and snatches in each cycle's lightest bench week; or alternating weekly, swings only or snatches only), the SkiErg on every other day, so grip, hinge and overhead work don't pile up on the days that already load them. One set every 30 s by default (45 s, or 60 s for double bells), paced by the talk test: start the next set only if you could say a full sentence, otherwise skip one. The volume is a 4-week set total (slider 100–260 in steps of 20, default 160), spread over the weeks by the 15/22/28/35 ratios mirrored to the lifting wave (the heaviest lifting week gets the least) and the same every cycle and block. Each week splits into 1–4 sessions of 12–28 sets (6–14 minutes at 30 s), consecutive sessions 20%+ apart, using the fewest sessions within about 10% of the week's target: bench first, then clean & press, deadlift and squat; on deadlift and squat days a session replaces that day's Zone 2. A bench or clean & press day without a session gets 20 minutes of easy Zone 2 instead. Weekly totals change 20%+ week to week, move with the wave and keep each cycle's order. On the SkiErg, stop if peak watts drop below 90% of the day's best. Volume does not grow from block to block; progress comes from load. In the block's last week, that week's biggest session opens with a check over its first 20 sets: on the SkiErg, log their average watts (the app shows the last check); with a kettlebell, if the talk test held easily, the app reminds you to go up a bell next block.

**Week advancement:** not tied to the calendar. The wave advances once all four sessions of the current week are counted. "Skip to next week" forces it.

**Progression at the end of a block:** any heavy set or single in the last week at RPE ≤ 8 raises that lift's max by 5 lb (bench) or 10 lb (squat, deadlift). If every 70 lb set in the last week was done at RPE ≤ 7, its max reps rises by one. Density pairs add load when a 10-minute total reaches 120% of baseline.

**Upgrading from v1:** training maxes, velocity stop, bar weight, body log, density baselines and old session logs carry over; the wave starts at block 1, week 1.

## Deploy

Push to GitHub and enable Pages (Settings → Pages → deploy from branch, root). Bump `VERSION` in `sw.js` with every release so installed copies update.
