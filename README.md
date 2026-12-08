# Tide

A dependency-free progressive web app for a rolling split: three short full-body sessions done in order, nearly every day, about 12–18 minutes each. Data lives in the browser's localStorage; the service worker caches everything for offline use.

## The rotation

Do the next session whenever you train, always in order. A missed day just pauses the rotation: nothing to catch up, nothing to redistribute.

| Session | Superset (2 rounds) | Then | Finisher |
|---|---|---|---|
| A | Zercher squat + double KB clean & press | Turkish get-ups, 2 × 1–3 per side | SkiErg, 5 rounds |
| B | Bench press + pull-ups | Curl + skull crusher on one bar, 2 rounds | SkiErg, 5 rounds |
| C | Deadlift + ring rows | Double KB split squats, 2 × 8–12 per side | — |

At 6 sessions a week each lift comes up twice: 4 working sets per lift a week (about 3 at 4–5 sessions). Sets per slot can be raised to 3 in Setup, for example once you're out of a calorie deficit. Every lift gets at least 48 hours before it comes up again, and squat and deadlift are never on back-to-back sessions. On a seventh day, log an easy day (Zone 2, a walk or ruck, or mobility) instead; it doesn't move the rotation.

**Supersets** never pair two barbell lifts (curls and skull crushers share one bar at one weight) or two lower-body lifts. If an exercise swap in Setup breaks that rule, the pair runs as straight sets.

## Each session

- **Warm-up** (about 5 minutes): goblet squat hold with prying, halos, banded hip hinges, bear crawls.
- **Ramp-up** for barbell main lifts: 8 reps at 50% and 5 at 75% of the day's working weight, with plates per side.
- **Every set stops with 2–3 reps left.** No grinding.
- **Reduced** (tired or short on time): one fewer set per lift (never below one) and no finisher.
- **Rest timer** per superset: 2:30 when a main lift is in it, 1:30 otherwise (adjustable).

## Progression

- Rep ranges are fixed: main lifts 6–10, accessories 8–12, get-ups 1–3 per side.
- When every set of a lift reaches the top of its range, the next time it comes up it gets the smallest jump: 5 lb upper body, 10 lb lower body, the next kettlebell, or (bodyweight) a harder version.
- Three sessions of a lift with no rep gain marks it stalled. Two stalled lifts call for a **deload**: one rotation (3 sessions) at half the sets and finisher rounds, same weights. A lift still stalled after six sessions drops 10%.
- **Finisher:** 15 s hard / 60 s easy to start. After four finishers in a row where every round held at least 90% of round 1's watts, the work interval rises 5 s, up to 30 s.
- **Starting weights:** barbell lifts start at 72% of the max you enter, rounded down to 5 lb (Zercher and front squat from 85% of the squat max, the RDL from 70% of the deadlift, the overhead press from 65% of the bench).

## Hotel mode

Setup → Hotel swaps every slot to a dumbbell version (each slot's home and hotel exercise can be changed). Each exercise keeps its own weights, so switching back picks up where you left off.

## Upgrading from v3

v4 replaces the wave planner with the rotation. Your maxes and bar weight are copied from v3 on first open; v3's logs stay stored on the device, untouched, under their old key.

## Deploy

Push to GitHub and enable Pages (Settings → Pages → deploy from branch, root). Bump `VERSION` in `sw.js` with every release so installed copies update.
