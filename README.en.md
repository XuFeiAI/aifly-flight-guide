# AIfly | Browser-based FPV simulation, virtual builds and lap timing

[中文](README.md) · [Evidence index](evidence/README.en.md) · [Official product page](https://www.xufeiai.com/en/aifly/)

**[XuFei AIfly](https://www.xufeiai.com/en/aifly/) is an FPV drone simulator that runs in a desktop browser.** Pilots can design tracks and test virtual builds. Schools and clubs can compare lap times across practice sessions using the same course revision and rules.

- **Want to build a course?** Set gate height, orientation and order in the [track editor](https://www.xufeiai.com/en/aifly/#track). Test the layout after validation and publish it to the community if your account allows.
- **How does a component change affect handling?** Choose a frame, motors, propellers and battery in the [Workshop](https://www.xufeiai.com/en/aifly/#workshop). Once you have the parts and the build passes validation, try it on the same field, then restore the original setup and compare again.
- **Want to compare laps with friends?** Fly the same track revision at different times. For live racing, check multiplayer access and which tracks the room supports.

[Open AIfly in a desktop browser](https://aifly.xufeiai.com/). Open world, training and competition require sign-in. Editing, publishing, assembly and test flights depend on account, aircraft and resource access. A Workshop flight does not automatically qualify a build for standard rankings on a custom course.

> **Test scope | AIfly 0.29.0 development build** — We reloaded saved Workshop builds offline and compared simulated climb at fixed throttle. A separate test used prescribed paths to check gate crossings and timing. We did not test human piloting, live races, leaderboards or real-world battery life. [Build and measurements](evidence/README.en.md)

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

© 2026 Jiangsu XuFei Intelligent Technology Co., Ltd. · For reading, internal evaluation and teaching. No product software or software license is included.
