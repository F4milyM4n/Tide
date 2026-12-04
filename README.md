# Tide

A dependency-free progressive web app for Delta 20 wave training: squat, bench press, deadlift and kettlebell clean & press, each trained twice a week, plus short density blocks and conditioning. Data lives in the browser's localStorage; the service worker caches everything for offline use.

## The week

Four sessions per wave week. Days 1–2 are the heavy days (intensity for squat and deadlift), days 3–4 the volume days. Each day pairs one lower-body and one upper-body lift, one in a volume session and one in an intensity session; squat and deadlift alternate, as do clean & press and bench.

| # | Main lifts | Between volume sets | Density base (resilience) | Density add-on (extra muscle) | Conditioning |
|---|---|---|---|---|---|
| 1 | Deadlift intensity + bench volume | Ring rows | Neck bridge progression + band walks | Pull-ups + hanging knee raises | Zone 2 |
| 2 | Squat intensity + clean & press volume | Band pull-aparts | Split squats + suitcase carries (one bell) | Ring rows + ring fallouts | Zone 2 (SkiErg intervals in a split week) |
| 3 | Deadlift volume + bench intensity | Turkish get-ups | Crawling + side plank | Band face pulls + band roll-ups | Zone 2 |
| 4 | Squat volume + clean & press intensity | Pull-ups, 3–5 easy reps | Band Pallof press + band dead bugs | Barbell curls → upright rows → skull crushers (one bar, one weight) | Kettlebell intervals |

**Why this order:** heavy work comes after the longest rest (ideally two rest days before day 1 and one between days 2 and 3); volume at 75% tolerates the fatigue later in the week. Nothing grip-, biceps- or low-back-heavy is added the day before deadlift intensity, leg work sits on day 2 (usually before a rest day), and arms are trained once a week on day 4. Any order still works: if deadlift or squat intensity comes within two days of lower-body volume or kettlebell intervals, the session shows a short-gap note: do the first 75% set and switch to Reduced if it feels slow.

**Density** is the pulling between volume sets (balancing the two pressing lifts) plus a 6-minute resilience superset. The **density add-on** is a second 6-minute superset for extra muscle. Each superset alternates its exercises for 6 minutes, 2–3 reps short of failure, and keeps its own baseline: reach 120% of it, then progress (more load, a harder version, or a longer hold). Neck bridges build up over weeks, from hand-resisted holds to bridges with the hands taking most of the weight.

**Warm-up** for each barbell lift: 5 reps at 50%, 3 at 60%, 2 at 70%.

## The block: two goals

Volume follows the ratios 15 / 22 / 28 / 35% across each 4-week wave (rank 1 = lightest). Every step is at least 20% from the week before (including into the next block), and no wave rises more than three weeks in a row.

**Test-prep** (bus bench: you have a test date). Volume grows each cycle, then tapers so you test fresh; pick the length that ends on the test. The last week carries a 90% test.

| Length | Week order (by rank) | Multipliers |
|---|---|---|
| 4 weeks | 3, 4, 2, 1 | ×1.0 |
| 8 weeks | Intro 2, 4, 1, 3 · Load 4, 3, 2, 1 | ×1.0, ×1.2 |
| 12 weeks | Intro 1, 2, 4, 3 · Load 1, 2, 4, 3 · Peak 3, 4, 2, 1 | ×1.0, ×1.2, ×1.44 |

**Steady** (park bench: show up, no test coming). One 4-week wave, 1, 3, 2, 4, repeated with no growth. Volume comes only from the volume setting, which is how you find what you recover from: move it a notch between waves. The max check comes every 4 weeks, in the wave's heaviest week. Good for a calorie deficit, busy stretches, or when recovery is the limit.

Where a light week can't get small enough (its smallest workable session, especially the last week with its 90% test), the planner raises the weeks around it just enough to keep every step 20%+ apart.

## Volume

One setting: **main-lift working reps (75% and up) per Intro month**, 315 / 350 / 380 / 420 / 465 (default 380). Accessories, warm-ups and conditioning aren't counted.

- Lower body splits squat 55% / deadlift 45%; pressing splits clean & press 59% / bench 41%. At 380: squat 99, deadlift 81, clean & press 119, bench 81 reps per Intro month (clean & press 20% above squat).
- Each lift's week splits about 56% volume session, 44% intensity session; the two are at least 20% apart.
- Weekly totals change at least 20% week to week, move with the wave, keep each cycle's order, and are at least 20% above the same-ranked week of the previous cycle.

Between blocks, move the setting one notch: up if lifts got easier or faster and sleep is good; down if sleep suffers, the first 75% rep is slow, or bar speed drops off early.

## Within a session

- Barbell sets: 3–6 reps at 75%, 2–3 at 85%. The volume session is about 20% of reps at 85%; the intensity session about 40% at 85/90%, still mostly 75%.
- 90% work only on intensity days, never above 90%: singles in Intro and Load, doubles in Peak; one in each cycle's rank-3 week, two in its rank-4 week, one in the block's last week (any block length). About 4–5% of barbell reps across a block.
- Every session leads with a 75% set; 90% work comes after at least one 85% set; no two sets in a row use the same load; back-to-back sets at one weight differ by at least 20%.
- Kettlebell: double 53s (4–8 reps) alternate with single 70 lb sets (2–3 per arm).
- Rest (one set every): volume sets 3:30 deadlift, 3:00 squat, 2:00 bench, 1:30 clean & press; intensity sets 2:30 squat and deadlift, 1:30 bench and clean & press; 3:00 after a 90% squat or deadlift set, 2:30 after a 90% bench set.
- Loads round to 5 lb from the max you enter (100%).

**Stops:** bench and squat 75% sets stop after any set whose fastest rep is more than 15% slower than that lift's first 75% set (adjustable); any heavy set above RPE 8 ends that lift.

**Readiness tiers:** Full; Reduced (one fewer volume set, no 90% work, 4-min density, 15 min Zone 2 instead of intervals); Minimum (volume lift only: one 75% and one heavy set). All count toward the wave.

## Add-ons

The barbell sessions are the base: barbell only, nothing between sets. Density (between-set work plus the resilience superset), the density add-on, intervals and Zone 2 are add-ons, each switched on or off in Setup to fit the block's goal (all on by default). A change applies from the next session; the barbell plan doesn't change, and logs and density baselines are kept while an add-on is off. Suggestions: fat loss, density + Zone 2; building muscle, density, add-on + Zone 2; peaking strength, density + Zone 2; fitness, density, intervals + Zone 2. Density and Zone 2 are a good long-term minimum. The Today list shows each session's estimated time with the add-ons you have on.

## Conditioning

- Intervals: 10 swings (or 5 snatches per side) per set, one set every 30 s (45 or 60 s optional) at a talk-test pace. Swings and snatches alternate weekly by default, so snatches come in smaller, more frequent doses (or swings only, snatches only, or snatches only in each cycle's lightest lifting week).
- Volume is one setting, interval sets per 4 weeks: 50 / 59 / 74 / 94 (default 50). Each week gets 35 / 28 / 22 / 15% of it, mirrored to the lifting, so the lightest lifting week gets the most. A week uses the fewest sessions of 8–20 sets (4–10 min at 30 s), two sessions at least 20% apart: the larger with the kettlebell on day 4, the smaller on the SkiErg (5 pulls per set, editable) on day 2, so hinge-heavy intervals never come the day before a heavy deadlift or squat session. On the SkiErg, stop if peak watts drop below 90% of the day's best.

| Setting | Weeks with a second session | Hard : easy days per 4 weeks |
|---|---|---|
| 50 | 0 | 4 : 12 |
| 59 | 1 | 5 : 11 |
| 74 | 2 | 6 : 10 |
| 94 | 3 | 7 : 9 |

- Every other day is Zone 2 (SkiErg, ruck or brisk walk), sized to bring the session to about an hour: 60 minutes minus the estimated barbell and density time, 20 minutes minimum, in 5-minute steps. Lighter lifting weeks get more Zone 2, heavier weeks less.

## Progression

At the end of a block (every 4 weeks in Steady), any 85% or 90% set in the last week at RPE ≤ 8 raises that lift's max by 0.2% per week of the block: 0.8% for 4 weeks, 1.6% for 8, 2.4% for 12 (squat 390 → +3.1, +6.2 or +9.4 lb). That caps progress near 10% a year at any length, and the RPE check means it only happens when earned. The max is kept exact; loads still round to 5 lb, so small increases add up. If every 70 lb set in the last week was RPE ≤ 7, its max reps goes up by one. Density supersets progress when a full 6-minute total reaches 120% of baseline.

**Week advancement:** the wave advances once all four sessions are counted; "Skip to next week" forces it.

**Set timer:** after you press Start, a short prep countdown (10 s by default; 5–20 s or off in Setup) lets you get in position before the first set. Each set shows its plates per side, and the next-set line shows the next plates and what to add or take off. With Density on, volume sets also show the movement to do between sets (get-ups drop off for the last few deadlift sets). Load levels are colour-coded: 75% green, 85% amber, 90% red.

**Upgrading:** v3.7 raises clean & press volume 20% (the volume notches move with it: 360 becomes 380), lengthens lower-body rests and darkens the timer colours. v3.6 adds the Goal setting (Test-prep by default, so current blocks continue) and percentage max increases. v3.5 adds the timer prep countdown and plate lines. v3.4 reorders the block weeks (the Intro peaks in week 3; 4-week blocks run 2, 4, 3, 1) and splits density into a resilience superset and an add-on superset (both on); new supersets start new baselines, and the pull-up and split squat pairs keep theirs. v3.3 adds the add-on switches (all on, so nothing changes until you switch one off) and sizes Zone 2 to fill about an hour. v3.2 maps the old interval settings notch for notch (64→50, 77→59, 88→74, 112→94) and switches the default snatch pattern to alternating weeks. v3.1 reorders the days; density baselines stay with their exercise pairs. From v2: maxes, kettlebell settings, interval settings, body log and session logs carry over. Density baselines restart (blocks are now 6 minutes).

## Deploy

Push to GitHub and enable Pages (Settings → Pages → deploy from branch, root). Bump `VERSION` in `sw.js` with every release so installed copies update.
