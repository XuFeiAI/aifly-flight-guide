# AIfly lab notes | Battery swaps and lap timing on a custom FPV course

[中文](README.md) · [Evidence index](../README.en.md) · [AIfly](../../README.en.md)

How do you compare two quad builds in an FPV simulator, or tell when a lap counts on a custom track? The XuFei team ran two offline tests on the **AIfly 0.29.0 development build**. A larger battery increased estimated hover time but reduced first-second climb at the same throttle. On a three-gate course with first-gate timing, a clean lap took four forward crossings.

2026-12-30 · [Download all 11 comparisons (CSV)](observations.csv) · These measurements describe the development build, not the live service or a physical aircraft.

## 1. Does a longer hover estimate mean a stronger initial climb?

**Not for this build.** We kept the frame, motors, props and camera fixed, swapped the stock battery for a heavier pack with more capacity, then refitted the original. At each stage we saved the assembly, read it back from workshop storage and ran the flight model with that configuration.

| Workshop build | Total mass | Estimated hover time | Height gained in 1 s |
| --- | ---: | ---: | ---: |
| F1 Stock | 649 g | 10.0 min | 4.41 m |
| F2 Replacement | 731 g | 18.0 min | 3.77 m |
| F3 Stock restored | 649 g | 10.0 min | 4.41 m |

| Stock | Replacement |
| --- | --- |
| ![AIfly workshop, stock: 649 g and 10 minutes of estimated hover time](panel-a.png) | ![AIfly workshop, replacement: 731 g and 18 minutes of estimated hover time](panel-b.png) |

These offline workshop screenshots show only mass (left) and estimated hover time (right). Height gain was measured separately in the flight simulation, not calculated from the displayed values.

**Method.** We ran each configuration five times, starting stationary in mid-air with a full charge and no wind. We held 50% throttle in Acro mode with all three other axes centered and measured the change in height after one second. All five readings matched within each stage. Reinstalling the stock battery restored the baseline. These runs check software repeatability; they are not a sample of 15 pilots. Both first-second height gains matched our earlier 0.28.0 records for the same builds and inputs.

**Interpretation.** The hover estimate rose by 80%, yet the quad gained about 0.64 m less height in the first second, a 14.6% reduction calculated before rounding. The estimate describes how long the aircraft might sustain a hover. The climb test measures its response to a fixed input. The swap changed both mass and power delivery, and the second assembly triggered a power supply warning. Neither capacity nor mass alone explains the result on this evidence. We did not measure an 18-minute flight.

To try this yourself, confirm that the pack you want to test is installed. Fly the stock build, swap the battery, then restore the stock build. With manual controls, focus on the pattern rather than matching the decimals. If your two stock runs differ more than the battery swap did, standardize the starting conditions and controls first.

## 2. Why is there no lap time after all three gates?

**The first gate doubles as the finish.** On this single-lap course, the first forward crossing of gate 1 starts the clock. Cross gates 2 and 3 in order, then cross gate 1 forward again to finish. Stopping after gate 3 leaves the last leg incomplete.

We serialized, parsed and validated a custom track, then fed a continuous sequence of positions and time increments into AIfly’s race logic. We did not supply gate-pass events. We replayed each path at three sampling densities and checked the final time and next target.

| Path or wait position | Final outcome |
| --- | --- |
| G1 Forward through 1 → 2 → 3 → 1 | Finished; baseline |
| G2 Same path, wait 2 seconds before first crossing gate 1 | Same time |
| G3 Same path, wait 2 seconds after first crossing gate 1 | 2 seconds slower |
| G4 Stop after 1 → 2 → 3 | Unfinished; gate 1 next |
| G5 Bypass gate 2 and cross gate 3 | Unfinished; gate 2 still required |
| G6 Go around gate 2 and cross it in reverse | Unfinished; gate 2 still required |
| G7 After G6, cross 2 → 3 → 1 forward | Finished |
| G8 Cross 1 → 2 → 3 forward, then cross gate 1 in reverse | Unfinished; gate 1 still required |

Across eight cases and 24 input traces, each case produced the same finish status, next target and valid lap time (to 0.01 s) at all three densities. Intermediate missed-gate messages differed on some paths, so the feedback was not identical at every step.

Before comparing times with friends, agree on the track revision, gate order, direction and timing rule. The prescribed position traces test lap scoring, not human control, multiplayer synchronization or leaderboard behavior.

[Reading the CSV](observations.csv): “checks” counts runs per build for F1–F3 and sampling densities per path for G1–G8. Only G1–G3 compare times on the same path, in seconds. Blank cells mean not applicable, not zero. The final four columns identify the product, build, date and scope for each case.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, internal evaluation and teaching. No product software or software license is included.
