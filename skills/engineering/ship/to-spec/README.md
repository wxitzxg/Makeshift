# to-spec — 保留操作 · 生成规格

> **Makeshift 技能目录 · 已落地**
> 状态：`SKILL.md` 为唯一执行依据；结构判据逐字移植自上游 0.3.1 版本，tracker 对接点适配本仓约定（`docs/agents/issue-tracker.md`、`docs/agents/triage-labels.md`），零上游插件指向，可独立运行。
> 落地阶段：V1.2 接入（交付链第二步骤，user-invoked）

## 定位

把已讨论、已批准内容正式成文为 Spec：不访谈，只综合会话已达成的共识，产 spec issue 并打 `spec` 标签（容器，供 to-tickets 挂载 ticket）。

## 明确不负责

不得重新访谈，不得把未批准方案写成事实；Spec 不是实现契约。

## 输入 / 输出

输入：讨论结果与相应契约（带版本/范围/引用）。输出：GitHub 上的 spec issue（`spec` 标签、权威源模板结构）。

## 权威出处

- 权威源 §5.3；执行关系 §5.4.1 条件分支
- 完整权威源：`../../../../docs/makeshift-development-system-v0.2.md`

## 备注

- 条件步骤：需要正式规格时才触发；`disable-model-invocation: true`，仅用户显式调用。
- tracker 对接（建 issue、`spec` 标签、`gh` 命令形态）以 `docs/agents/issue-tracker.md` 为准；标签词表以 `docs/agents/triage-labels.md` 为准。

---

> 本目录自包含，无需外部插件或文档即可运行。命名与边界以权威源第五编为准。
