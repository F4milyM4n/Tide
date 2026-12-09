# Tide

A dependency-free progressive web app for near-daily strength training in rotating **complexes**: the same three lifts every session for a set number of sessions, then the next complex. About 18 minutes a session. Data lives in the browser's localStorage; the service worker caches everything for offline use.

## Complexes

| | Squat | Hinge | Kettlebell |
|---|---|---|---|
| Lower | Zercher squat | Deadlift | Double KB split squat |
| Press | Overhead press (vertical) | Bench press (horizontal) | Double KB clean & press (vertical) |
| Pull | Chest-supported barbell row, bench raised level on boxes (horizontal) | Pull-up, loaded as needed (vertical) | One-arm KB row (horizontal) |

- Complexes run in order, **15 sessions each** (12–20, set in Setup). Sessions are counted, not days: a missed day moves nothing.
- Press and pull are in opposite planes in every complex; lower-body stress rotates squat → hinge → single leg.
- All sets of one lift are finished before the next.
- Exercises can be changed in Setup. Change one at a time, and only when its complex peak hasn't risen for two returns in a row.

## Schemes (the same in every complex)

| Lift | Scheme | Load | Progression |
|---|---|---|---|
| Hinge | 5 singles; a heavier single at sessions 5 (80%) and 10 (85%) | 75% of estimated max | Fixed within the complex |
| Squat / single leg | 2-3-5 | ~72% of estimated max | Tick "the 5 felt fast" to add the smallest jump (at most every 5 sessions) |
| Press / pull, barbell or dumbbell | 2-3-5-+ | A ~10–12-rep max | + set reaches 12 → next load next session |
| Press / pull, kettlebell or bodyweight | Ladder chosen from the rep max at that load (below) | Whatever the bell or level is | Move up once the next load would allow 4 reps |

- **+ set:** as many reps as you can, stopping with 2 left. Nothing else goes near failure.
- **Coarse loads** (kettlebells, loaded pull-ups, bodyweight levels) can't rise 5 lb at a time, so the ladder follows the rep max at that load (last + set + 2):

  | Rep max | Ladder |
  |---|---|
  | 4–6 | 1-2-3, then 1-2-+ |
  | 7–9 | 2-3, then 2-3-+ |
  | 10–13 | 2-3-5-+ |
  | 14+ | 2-3-5, then 2-3-5-+ |

  Move up a bell when the predicted rep max at the next one reaches 4: 30 × (estimated max ÷ next load − 1). Bodyweight moves up a level at a rep max of 16. At the heaviest pair (53s), the ladder keeps growing; for rows, the app suggests the one-arm version with the 70.
- **Kettlebell split squats** stay closed: 2-3-5 at a rep max of 8 or more, 1-2-3 twice below that; the test sets the rep max and the bell.
- **Ascending ladders are their own warm-up:** one empty-bar set, then the ladder.
- **Smallest jump:** 5 lb upper, 10 lb lower (barbell); next bell; next added load on a belt; one level harder (bodyweight).
- **Last session of a complex is the test:** the hinge does 85% for reps (stopping 2 short) and the squat's last rung becomes a rep-out. Barbell lower-body loads restart from these results the next time that complex comes around.
- A slow or grinding heavy single cancels the next one in that complex.

## Each session

Warm-up (goblet squat hold with prying, halos, bear crawls, 1 get-up per side, 2 × 10 light two-handed swings), the three lifts, then optional: curl + skull crusher on one bar (2 sets each, close to failure; +5 lb when all four reach 12) and a SkiErg finisher (5 rounds, 15–30 s hard / 60 s easy; the work interval rises 5 s after four finishers in a row where every round held 90% of round 1).

- **Off day:** 2-3 only, no + set, 3 singles, no heavy single.
- **Guided sets:** Start on a lift shows each rung in turn; tap Done when you rack it and the right rest starts on its own (the + set asks for its reps). Each tap marks the set done, so an interrupted session shows where you stopped; rung chips can also be ticked by hand.
- **Rest scales with the rung:** 15 s per rep just done + 15 s (at least 30 s) — 45 s after a 2, 60 s after a 3, 90 s after a 5; 2:00 before a + set, test or heavy single; 60 s between deadlift singles; 90 s before a second ladder. All adjustable in Setup.
- **More than 5 days since the last session:** same loads, no + sets or heavy single that day.
- **Easy days** (Zone 2, walk or ruck, mobility) are logged and don't count.

## Tracking

- Every + set gives an estimated max: load × (1 + (reps + 2) / 30), counting the 2 reps left (bodyweight levels excepted).
- Plan shows the complex's tide line: press and pull estimated max by session, as a percentage of session 1, with the peak marked.
- After 3 complete complexes, Plan suggests a session count: the median peak session + 2, within 12–20.

## Travel

Setup → Hotel (dumbbell split squat, shoulder press, one-arm row; one ladder) or Bodyweight (rear-foot-elevated split squat with two ladders, push-ups and ring rows on the rep-max ladders). Travel sessions are logged but don't count toward the home complex or its data. Back home:

- 5 or fewer travel sessions: the complex picks up where it was.
- More than 5: the complex restarts at session 1 with the same loads, or, if it was at least two-thirds done, closes with the data it has and the next one starts.

## Upgrading from v4

v5 replaces the A/B/C rotation. Maxes and bar weight are copied from v4 (or v3) on first open; earlier versions' data stays on the device under their own keys.

## Deploy

Push to GitHub and enable Pages (Settings → Pages → deploy from branch, root). Bump `VERSION` in `sw.js` with every release so installed copies update.
