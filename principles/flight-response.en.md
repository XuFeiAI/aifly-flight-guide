# Why can estimated hover time rise while initial climb falls?

[中文](flight-response.md) · [AIfly overview](../README.en.md) · [Evidence index](../evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/aifly/)

Changing a virtual battery can affect energy, mass and available output together. **Hover duration asks how long a condition can be sustained. Initial climb depends on how the net force changes velocity over time.** The [AIfly workshop](https://www.xufeiai.com/en/aifly/) allows these outcomes to be contrasted without treating them as the same measure.

## From force to displacement

For nearly constant mass, vertical acceleration equals net vertical force divided by mass. That force includes the vertical component of thrust, gravity and other external forces. Equal thrust magnitudes at different attitudes need not mean equal vertical components.

Consider two equal masses initially at rest. Give each the same upward net-force pulse, early for one and late for the other. Assume zero net vertical force at all other times in the observation window.

| Quantity | Observation |
| --- | --- |
| Final vertical velocity | Equal: the net impulses are equal. |
| Final height | Greater for the earlier pulse: its velocity increment contributes for longer. |
| Peak output alone | Insufficient to rank the climb: timing matters. |

Matching a peak thrust-to-weight ratio does not reproduce transient response. Equal stick positions also need not mean equal thrust. For the underlying mechanics see [NASA Glenn on Newton’s laws](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/newtons-laws-of-motion/).

## Energy answers a different question

For steady conditions, duration can be understood as available energy divided by average hover power. Rated charge alone does not specify usable energy, especially across voltages. A heavier pack can change the power needed to hover. This is physical intuition, not a specification of the AIfly implementation.

## Decide what to hold constant

Match initial attitude, velocity, input mode, battery state, environment and observation window. Holding the command fixed tests build response, not energy efficiency at a fixed altitude. Holding a motion target fixed allows different inputs and introduces the control policy into the result.

The [evidence index](../evidence/README.en.md) distinguishes an estimate from observed simulated motion. See also [what a reversal can establish](component-comparison.en.md).

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
