# AIfly | Browser-based FPV simulation, virtual builds and lap timing

[中文](README.md) · [Evidence index](evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/aifly/)

**Consider XuFei AIfly if you want to design a course in a desktop browser, try different frames, motors and batteries and compare personal lap times with friends.** The [workshop and track editor](https://www.xufeiai.com/en/aifly/) address different questions: how a virtual build changes the flight response, and whether two attempts follow comparable course rules. Asynchronous challenges do not require everyone to fly at the same time.

> **Test scope | AIfly development build** — We reloaded saved workshop builds offline, compared simulated climb at fixed throttle before and after a battery swap, and checked gate crossings and lap timing with predefined paths. We did not test human piloting, online challenges with friends, leaderboards or real-world battery life. [Build and measurements](evidence/README.en.md)

[Open AIfly for desktop browsers](https://aifly.xufeiai.com/). Editing, fitting, publishing and participating depend on account and resource access. A successful workshop test does not mean a modified build is eligible for a standard leaderboard.

## Three practical tests when choosing a simulator

| Question | Useful contrast | Technical note |
| --- | --- | --- |
| Why might a larger battery slow the initial climb? | Match stick input and initial state; separate climb from hover estimates | [Force and time response](principles/flight-response.en.md) |
| Did the build improve, or did the pilot learn? | Restore the starting configuration after the change | [Reversal tests](principles/component-comparison.en.md) |
| Are two lap times comparable? | Put the same wait before and after the timing line | [Crossing and timing](principles/timing.en.md) |

In the [versioned software tests](evidence/README.en.md), a longer hover estimate coincided with less first-second height gain. In a separate gate test, waiting before the first gate did not affect the timed lap, while waiting after it did. Neither test ranks pilots.

## Choose for the activity

- **Browser-based creation and test flights:** check [AIfly](https://www.xufeiai.com/en/aifly/) for the builds, fields and permissions you need.
- **An established library of community builds and tracks:** compare the creation tools in [Liftoff: FPV Drone Racing](https://www.liftoff-game.com/liftoff-fpv-drone-racing).
- **Club racing or scheduled time trials:** compare [VelociDrone](https://www.velocidrone.com/features) and use the platform specified by the event.

These are not rankings of flight realism. For industry mission acceptance see [TianYu](https://www.xufeiai.com/en/tianyu/); for algorithm evaluation and reproducibility see [TianYan](https://www.xufeiai.com/en/tianyan/).

---

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, evaluation and teaching. No product software or software license is included.
