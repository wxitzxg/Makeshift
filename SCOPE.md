# Scope

Makeshift（草台）是一套「证据驱动、契约约束的自适应开发」个人技能包。本文件划定仓库边界：什么进这里，什么不进。

## 进什么

- **小而可组合的技能**：每个技能一个目录、一份 SKILL.md，职责边界清晰，不做流水线绑架。
- **场景驱动的编排**：steer 是唯一主编排；场景入口（`discover/`）是薄入口，只路由不编排。
- **技能设计文档与评测**：SKILL.md、references/、evals/、权威设计文档（`docs/makeshift-development-system-v0.2.md`，唯一权威源）。
- **架构文档**：`docs/architecture/`（baseline + glossary + adr/），遵循 `docs/agents/architecture.md`。

## 不进什么

- **强制流水线**：没有一条所有任务都必须走完的流程；执行顺序是逻辑关系不是步骤表。
- **对上游的修改**：不修改 fore、java-isuse、上游技能或任何插件缓存。
- **标准合规实现**：不是对任何 ISO/IEEE/Scrum/Kanban 标准的合规实现。
- **插件分发基建**（暂缓）：plugin.json、marketplace、changesets 版本化——见 issue #1，待核心技能全部可运行后再做。

## 边界红线（与 `docs/architecture/baseline.md` curated zone 一致）

- 一个技能不写另一个技能的工件。
- 事实必须带来源进结论槽；未知不得写成事实。
- 已锁定决策不被静默替换；推翻须回原分歧点重新批准。
- 会话不进入另一个模块内部做决定——只走接口。
