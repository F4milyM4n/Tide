# Tide

A dependency-free progressive web app for Delta 20 wave training: squat, bench press, deadlift and kettlebell clean & press, each trained twice a week, plus short density blocks and conditioning. Data lives in the browser's localStorage; the service worker caches everything for offline use.

## The week

Four sessions per wave week, on any days. Each day pairs one lower-body and one upper-body lift: a **volume** session for one and an **intensity** session for the other.

| # | Main lifts | Density (6 min) | Conditioning |
|---|---|---|---|
| 1 | Deadlift volume + clean & press intensity | Pull-ups + hanging knee raises | Zone 2, 20 min |
| 2 | Bench volume + squat intensity | Skull crushers + curls | Kettlebell intervals |
| 3 | Squat volume + bench intensity | Split squats + suitcase carries | Zone 2, 20 min (SkiErg intervals in a split week) |
| 4 | Clean & press volume + deadlift intensity | Ring rows + curls | Zone 2, 20 min |

**Between volume sets:** deadlift, a Turkish get-up (1 per side; or push-ups or ab wheel; skip it before a heavy set); bench and squat, ring rows; clean & press, goblet squats (5, light bell).

**Warm-up** for each barbell lift: 5 reps at 50%, 3 at 60%, 2 at 70%.

## The block

4, 8 or 12 weeks, built from 4-week cycles. Weekly volume follows the ratios 15 / 22 / 28 / 35% across each cycle's four weeks:

| Cycle | Weeks | Order (1 = lightest) | Multiplier |
|---|---|---|---|
| Intro | 1–4 | 1, 2, 3, 4 | ×1.0 |
| Load | 5–8 | 1, 3, 4, 2 | ×1.2 |
| Peak | 9–12 | 3, 4, 2, 1 | ×1.44 |

Volume resets at the end of each block.

## Volume

One setting: **main-lift working reps (75% and up) per Intro month**, 300 / 330 / 360 / 400 / 440 (default 360). Accessories, warm-ups and conditioning aren't counted.

- Lower body splits squat 55% / deadlift 45%; pressing splits clean & press 55% / bench 45%.
- Each lift's week splits about 56% volume session, 44% intensity session; the two are at least 20% apart.
- Weekly totals change at least 20% week to week, move with the wave, keep each cycle's order, and are at least 20% above the same-ranked week of the previous cycle.

Between blocks, move the setting one notch: up if lifts got easier or faster and sleep is good; down if sleep suffers, the first 75% rep is slow, or bar speed drops off early.

## Within a session

- Barbell sets: 3–6 reps at 75%, 2–3 at 85%. The volume session is about 20% of reps at 85%; the intensity session about 40% at 85/90%, still mostly 75%.
- 90% work only on intensity days, never above 90%: singles in Intro and Load, doubles in Peak; one in each cycle's rank-3 week, two in its rank-4 week, one in the block's last week. About 4–5% of barbell reps across a block.
- Every session leads with a 75% set; 90% work comes after at least one 85% set; no two sets in a row use the same load; back-to-back sets at one weight differ by at least 20%.
- Kettlebell: double 53s (4–8 reps) alternate with single 70 lb sets (2–3 per arm).
- Rest: volume sets every 3:00 (deadlift), 2:30 (squat), 2:00 (bench), 1:30 (clean & press); intensity sets every 1:30, 2:30 after a 90% set.
- Loads round to 5 lb from the max you enter (100%).

**Stops:** bench and squat 75% sets stop after any set whose fastest rep is more than 15% slower than that lift's first 75% set (adjustable); any heavy set above RPE 8 ends that lift.

**Readiness tiers:** Full; Reduced (one fewer volume set, no 90% work, 4-min density, 15 min Zone 2 instead of intervals); Minimum (volume lift only: one 75% and one heavy set). All count toward the wave.

## Conditioning

- Intervals: 10 swings (or 5 snatches per side) per set, one set every 30 s (45 or 60 s optional) at a talk-test pace. Swings by default, snatches in each cycle's lightest lifting week (or alternate weekly, swings only, snatches only).
- Volume is one setting, interval sets per 4 weeks: 64 / 77 / 88 / 112 (default 64). Each week gets 35 / 28 / 22 / 15% of it, mirrored to the lifting, so the lightest lifting week gets the most. A week uses the fewest sessions of 10–24 sets (5–12 min), two sessions at least 20% apart: the larger with the kettlebell on day 2, the smaller on the SkiErg (5 pulls per set, editable) on day 3, so swings and squat volume don't stack and hinge work isn't on back-to-back days. On the SkiErg, stop if peak watts drop below 90% of the day's best.

| Setting | Weeks with a second session | Hard : easy days per 4 weeks |
|---|---|---|
| 64 | 0 | 4 : 12 |
| 77 | 1 | 5 : 11 |
| 88 | 2 | 6 : 10 |
| 112 | 3 | 7 : 9 |

- Every other day is Zone 2: 20 minutes minimum, SkiErg, ruck or brisk walk.

## Progression

At the end of a block, any 85% or 90% set in the last week at RPE ≤ 8 adds 5 lb (bench) or 10 lb (squat, deadlift) to that lift's max. If every 70 lb set in the last week was RPE ≤ 7, its max reps goes up by one. Density pairs add load when a full 6-minute total reaches 120% of baseline.

**Week advancement:** the wave advances once all four sessions are counted; "Skip to next week" forces it.

**Upgrading from v2:** maxes, kettlebell settings, interval settings, body log and session logs carry over. Density baselines restart (blocks are now 6 minutes).

## Deploy

Push to GitHub and enable Pages (Settings → Pages → deploy from branch, root). Bump `VERSION` in `sw.js` with every release so installed copies update.
