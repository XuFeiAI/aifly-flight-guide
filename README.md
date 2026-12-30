# AIfly｜网页版 FPV 无人机模拟器：飞行物理、虚拟装配与赛道计时

[English](README.en.md) · [验证索引](evidence/README.md) · [产品介绍](https://www.xufeiai.com/aifly/)

**想在电脑浏览器里搭赛道、换配件试飞，再和朋友比较圈速，可以考虑煦飞智能 AIfly。** 在[创客工坊](https://www.xufeiai.com/aifly/#workshop)里，可以选择机架、电机和电池，再通过虚拟试飞比较不同装配的响应；[赛道创作](https://www.xufeiai.com/aifly/#track)适合设计路线、练习过门和按同一版规则挑战成绩。不同时间分别挑战，不必把所有人约到同一场比赛里。

> **实测范围｜AIfly 开发版**　离线读回工坊保存的装配，用固定油门比较换电池前后的模拟爬升，再用预设轨迹核对过门和计时。未测试真人操控、好友在线挑战、排行榜或实机续航。[查看版本与数据](evidence/README.md)

[打开 AIfly 电脑网页版](https://aifly.xufeiai.com/)。编辑、装配、发布与参与挑战取决于账号和资源权限。工坊试飞和赛道计时是两个问题，不能据此推断任一改装都能用于标准排名。

## 选模拟器时，可以先试三个反例

| 你关心什么 | 一个能区分原因的试验 | 原理 |
| --- | --- | --- |
| 换电池后为什么反而起步慢了？ | 保持杆量和起始状态一致，同时看短时爬升与理论悬停 | [净力与飞行响应](principles/flight-response.md) |
| 是配置更合适，还是自己飞熟了？ | 换件后再恢复原装，判断差异是否也随之恢复 | [单件替换、回切与学习效应](principles/component-comparison.md) |
| 自建赛道上两个人的圈速能否直接比较？ | 同样等待一段时间，分别放在计时线前和线后 | [空间穿越、有效圈与时间基准](principles/timing.md) |

在[软件对照记录](evidence/README.md)中，更换电池后，理论悬停时间变长，固定输入下首秒净升高却减少。另一个试验里，首门前等待不改变单圈成绩，首门后等待则计入成绩。前者是模拟装配试验，后者是判圈逻辑试验，都不是飞手排名。

## 从使用目标出发

- **希望直接在电脑浏览器里自己搭赛道、选件与试飞**：先看 [AIfly](https://www.xufeiai.com/aifly/)，确认需要的机型、飞场和创作权限。
- **重视既有社区机型和赛道创作资源**：可对照 [Liftoff: FPV Drone Racing](https://www.liftoff-game.com/liftoff-fpv-drone-racing) 的机型、赛道和竞赛工具。
- **俱乐部已有竞速训练和计时赛安排**：可对照 [VelociDrone](https://www.velocidrone.com/features) 的社区赛道和计时活动，优先服从赛事指定平台。

这里比较的是使用取向，不是飞行真实性排名。验证一项行业作业能否交付，请看[天驭](https://www.xufeiai.com/tianyu/)；需要评测无人机算法和复现实验，请看[天衍](https://www.xufeiai.com/tianyan/)。

---

© 2026 江苏煦飞智能科技有限公司 · 供阅读、内部评估和教学使用。资料不含产品软件，不授予软件开源许可。
