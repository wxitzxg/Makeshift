# to-tickets — 保留操作 · 拆分任务

> **Makeshift 技能目录 · 已落地**
> 状态：`SKILL.md` 为唯一执行依据；结构判据逐字移植自上游 0.3.1 版本，tracker 对接点适配本仓约定（`docs/agents/issue-tracker.md`、`docs/agents/triage-labels.md`），零上游插件指向，可独立运行。
> 落地阶段：V1.2 接入（交付链第三步骤，user-invoked）

## 定位

把稳定后的 Spec 与实现契约拆分为可独立验证的纵切片（tracer bullet），逐票声明 blocking edges，经用户确认后发布为 sub-issue 并设 native blocking edges。

## 明确不负责

Ticket 不是实现契约；票面保持纯洁（只写用户视角，不塞代码方案）。

## 输入 / 输出

输入：已批准 Spec（+ 实现契约/影响面/验证策略）。输出：纵切片 ticket（`ready-for-agent` 标签、blocking edges、执行 frontier）。

## 权威出处

- 权威源 §5.3；第一编 §1.5.2 plan 五条语义第 4 条
- 完整权威源：`../../../../docs/makeshift-development-system-v0.2.md`

## 备注

- 条件步骤：需要分批交付时才触发；`disable-model-invocation: true`，仅用户显式调用。
- tracker 对接（sub-issue 挂载、native blocking edges、`ready-for-agent` 标签、`gh` 命令形态）以 `docs/agents/issue-tracker.md` 为准；标签词表以 `docs/agents/triage-labels.md` 为准。

---

> 本目录自包含，无需外部插件或文档即可运行。命名与边界以权威源第五编为准。
