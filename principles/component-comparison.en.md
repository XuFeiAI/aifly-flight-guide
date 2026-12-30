# A component swap is not a single physical variable

[中文](component-comparison.md) · [AIfly overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/aifly/)

In the [AIfly workshop](https://www.xufeiai.com/en/aifly/), an A → B → A reversal can test the effect of a build change. Establish whether the whole change matters before attributing it to a particular physical factor.

## Why restore A?

Reload and reset before each trial. The second baseline is also a check for carryover.

| Pattern | Interpretation | Next check |
| --- | --- | --- |
| B differs and A returns | The response changed with the build and recovered | Reverse the order |
| A fails to return | Attribution is unresolved | Battery state, residual state or learning |
| All three look alike | The measure did not resolve a difference | Precision, sensitivity and window length |

Specify tolerances before observing results. For pilots, define attempts, valid outcomes and how to handle failures. Five identical executions are not five pilots.

## What would isolate a cause?

A battery change can alter mass and electrical behavior. A smaller rise with B and recovery with A support a build-level effect. They do not attribute it entirely to mass.

A stronger design would compare packs at similar overall mass but different electrical characteristics, then vary mass under similar electrical conditions. If the available builds cannot support those contrasts, stop at the whole-build conclusion. This is an experimental design, not a claim that the software exposes arbitrary physical controls.

## Pilots add practice effects

Fixed command sequences do not measure ease of handling. With pilots, alternate which build comes first and match practice time. Report valid completions before time distributions. A quick best lap can mask frequent resets.

[Software evidence](../evidence/README.en.md) · [Valid laps](timing.en.md)

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
