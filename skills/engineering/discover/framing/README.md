# framing — 取景定框 · 独立资产产出技能

> **Makeshift 技能目录 · 快照版（供审阅）**
> 状态：`SKILL.md` 为唯一执行依据，行为评测未编写、未实跑。

## 定位

一个动作两模式：**初拍**（景＋facts → 框快照 v1）、**重拍**（旧快照＋新事实 → 框快照 v<N>＋差异）。产物「框快照」是可独立使用的资产，可单独调、可留存、可比对，不依赖 steer 存在。可单独调用，也可被 steer 作为取景步骤调用。

## 输入 / 输出

| 项 | 内容 |
|---|---|
| 吃 | 景＋facts[]（带来源，含边界线索与 curated baseline 条目）；重拍另加旧快照＋新事实 |
| 交 | 框快照：purpose＋boundary＋机位＋三栏（框内／不变量／显式排除）＋景深＋（重拍时）差异三要素 |

## 快照契约（给维护者）

`框快照 v<N>` 的格式在 `SKILL.md` 写死，是 framing 与调用方的唯一接口。格式不变时改判据不必动调用方。重拍差异三要素＝前后机位／触发事实＋来源／已决项存废——它就是两张快照的差分包，因此"不得静默换框"由产物结构保证，不靠 agent 记住一条规则。

## 文件结构

| 文件 | 作用 |
|---|---|
| `SKILL.md` | 给 agent 的执行指令：吃什么→交什么、框快照格式、工作流 6 步、边界、停止 |
| `references/scene.md` | 选机位路由：六机位识别信号索引＋三条约束 |
| `references/frame-rules.md` | 划框判据：Scope boundary／scope before scan／crossing sort、三准入判据全文、apiBaseUrl 判例、完备核对、景深 |
| `references/reframing.md` | 重拍判定：触发条件、差异三要素、不得静默换框 |
| `references/{requirement,increment,solution,structure,defect}.md` | 五份机位指南：识别信号／补光／拆图聚焦／保护带／取景出口 |

## 边界

不展开 grill 式访谈、不调查取证（investigate／bug-diagnose，事实缺口走 need light）、不拍板与治理（steer 守护门：scope／authority／分型／锁定项重批）、不编码；仅就取景意图／目的／机位／框面可向用户定向碰撞。这些归属写在各自技能，不进本技能执行文字。

## 备注

- 从 steer 拆出：取景／划框／换框三动作原散在 steer 的三步与三份 reference；合并为一动作两模式后独立成技能，steer 只留"调 framing 收快照"一行。
- 文件搬家用 `git mv`，判据全文未改；仅把指向 steer 守护门／步骤号的话改为"交调用方"，避免独立后成断链。
- 维护语义（冻结签名、可迭代判据、反事实自检）留在本文件与方案，`SKILL.md` 不写。
