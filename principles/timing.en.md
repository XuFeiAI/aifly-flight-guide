# Fair timing on a custom FPV course: from crossings to valid laps

[中文](timing.md) · [AIfly overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/aifly/)

For browser-based course design and asynchronous challenges, consider the [AIfly track editor](https://www.xufeiai.com/en/aifly/). Before comparing lap times, separate **whether the aircraft crossed a gate, whether that crossing counts and when the clock starts**.

## Passing a gate is not the same as approaching it

A track is often a sequence of timestamped positions. Two points can be far from a gate with a crossing between them. A close pass can skim the face of the gate without crossing it. The time of closest approach cannot distinguish these cases.

A general geometric test models a gate as an oriented plane. Check that the path switches sides in the required direction and that the intersection lies inside the opening. With signed distances of −1 and +3, linear motion at constant speed puts the intersection one quarter of the way through the interval. Crossing outside the frame still does not count. This example explains sampling error, not a particular implementation.

Endpoints cannot reveal a turn or reversal between samples. Landing a sample exactly on the plane should not count a single crossing twice. To test sampling sensitivity, subdivide each segment while preserving the timed polyline.

## A lap is an ordered sequence of events

Suppose a lap requires forward crossings of A → B → C → A. Gate A is both start and finish.

| Record | Time available? | Reason |
| --- | --- | --- |
| A → B → C | No | The lap is open. |
| A → reverse B → C → A | No | The required forward B is missing. |
| A → reverse B → forward B → C → A | Depends on correction rules | If correction is allowed, the detour remains on the clock. |

A count alone loses these distinctions. **An unfinished lap is an outcome, not a time of zero. Keep it in the denominator when evaluating consistency.**

## Two timing checks that need no stopwatch

For a single lap timed from the first gate, subtract the start event time from the finish event time. Waiting before the start shifts both events equally. Waiting after the start shifts only the finish. A race timed from a starting signal need not have the first property.

The [AIfly checks](../evidence/README.en.md) separate final time, next target and intermediate prompts. Even if two pilots report the same time, verify the course revision, sequence, timing origin, correction policy and aircraft restrictions. To measure practice progress, pair the median valid lap time with valid and attempted lap counts rather than using a single fastest lap.

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
