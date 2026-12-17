# discover/ — 场景入口层

场景入口技能（薄入口）：每个入口只做一件事——以对应 `scene` 调用 `navigate/steer`，编排全部归 steer（唯一主编排）。

- 首个入口候选：需求讨论（scene=需求）
- 设计待办：GitHub issue #2（入口技能命名、SKILL.md 结构、scene 枚举）

当前技能：`grill-with-docs`（交付链第一步，user-invoked 并列入口，见 `docs/agents/chain-workflow.md`）、`domain-modeling`（词汇表与 ADR）。均为自包含技能，不属于场景入口层。
