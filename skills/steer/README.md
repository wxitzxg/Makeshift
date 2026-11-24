# steer — 掌舵 · 唯一主编排

> **Makeshift 技能目录 · 分歧地图版（供审阅）**
> 状态：`SKILL.md` 为核心执行依据，按 `references/<scene>.md` 加载定性指南。行为评测尚未编写、未实跑。
> 落地阶段：V1.1（steer-lite 起步）
> 原技能 / 别名：work-discussion

## 定位

唯一主编排：以 scene 取景，拆出需求／方案／根因等承重分歧及其优先级；通过同一 grill 入口逐轮收敛，由 investigate 补事实，必要时交 shape 定稿。steer 持有工作项状态，不替下游访谈或编码。user-invoked orchestrator（`disable-model-invocation: true`）。

## 明确不负责

不亲自追问、调查细节、编码、拆 Ticket；不复制 tracker 操作细节。

## 输入 / 输出

输入：用户请求或既有工作项。输出：scene、有序承重分歧地图（每项含 goal／scope）、八字段工作项状态、路由决策、守护门结论、收口验收。

## 关于本技能

本技能是**独立交付物**：`SKILL.md` 是完整执行依据，Claude Code 只需本目录即可运行，不依赖任何外部文档。设计阶段的方案文档不随技能交付。

- `SKILL.md` 把哲学（"先定性再动手"）编译成决策点判据，不写口号；正文无任何方案溯源或设计引用。
- 行为评测用例（待编）是开发期验证工具，不参与运行时。

## 文件结构

| 文件 | 作用 |
|---|---|
| `SKILL.md` | 核心规则：取景拆图、7 步工作流、守护门、grill 薄输入、shape 定稿与停止条件 |
| `references/requirement.md` | 需求探索：识别信号、事实缺口、拆图方向、定型出口 |
| `references/increment.md` | 增量演进：需求与方案分歧同图共存，含 apiBaseUrl 实例 |
| `references/solution.md` | 方案设计：路径、边界、迁移分歧，不重开已批准需求 |
| `references/defect.md` | 缺陷诊断：根因分歧与证据边界，不预设修复方案 |

## 备注

- 与 grill 的分工：steer 取景拆图、持状态与调度；grill 是无状态决策收敛原语，每轮只收 `goal + facts + authority + stop_when`。需求与方案分歧共用同一入口，不设两棵树的串行访谈。
- 与 shape 的分工：方案分歧收敛且代码形态需要定稿时才进入 shape；shape 固化实现契约，不是第二个访谈入口。
- 与 wayfinder 的边界：同为 user-invoked 编排器，**并列入口、非调用关系**——用户按请求规模自选（大而模糊／跨会话 → wayfinder 画地图；小而清晰／单问题 → steer 定性）。用户选入口本身即"用户决策"，故守护门**不设"转 wayfinder"情形**。两者共享 grill 原语与 Matt issue tracker；steer 不含此逻辑、V1 排期不含 wayfinder。
- 守护门决策权在用户、agent 只建议；"声明＋可否决"层已按方案 §4.13 待审点落地，若要求入口判断一律强制确认，改第一行即可。

## 对应方案章节

`§4.10.4`（职责边界 / 八字段）· `§4.11`（四阶段不变量）· `§4.12`（原子能力架构 / 复用契约）· `§4.13`（steer 设计基准）· `§5.2`（技能表）· `§5.4.1`（主干图）

---

> 本目录自包含。哲学落地法见方案 §4.12（开发期文档，不随技能交付）。
