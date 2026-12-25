# ADR 0004: fence 技能保留，默认不进入技能链

Date: 2026-12-24 · Status: accepted

## Context

`fence-wright`（baseline 派生区扫描/探索）与 `fence-walker`（curated 区 sidecar 写手）此前以五处守护钩子进入 Makeshift 的默认链：自动 sidecar（`grill-with-docs` / `implement` / `implement-spec` 开头调用 `fence-walker`）、baseline 硬门禁（`grill-with-docs` / `implement` / `implement-spec` / `mr-review` 缺 `docs/architecture/baseline.md` 拒跑）、`steer` 的 Baseline gate、`framing` 的 curated baseline 来源前置、`mr-review` 的 baseline slice 检查。

实际使用中 fence 在链内没有显出作用：本仓 baseline 的 derived 区是空表（技能包无 build manifest），`fence-walker` 在 baseline 里没有 module 条目，消费者读 curated 的机会很少；ADR 0003 也已留下「thin-baseline 仓 baseline 硬门禁收益暂未显现」的保留意见。grill 会话（2026-12-24）定案。

## Considered Options

1. **删掉两个技能及两区结构**：baseline 收成单一 curated 文档或连文件一起去掉。彻底，但丢掉已写好的扫描/探索与记录能力。
2. **保留全套守护（现状）**：维护成本与门禁摩擦持续，而收益未被验证。
3. **只摘部分钩子**：保留技能与部分门禁（如仅停自动 sidecar）。守护还在、写手已走，baseline 会边禁边腐化。
4. **技能保留、默认全关（selected）**：五处钩子全摘，fence 退化为用户显式调用的工具。

## Decision

- 五处守护钩子全部摘掉：消费者技能不再自动加载 `fence-walker`、不再因缺 baseline 拒跑、不再强制读 baseline 或写 curated。
- 消费者技能删除全部 fence/baseline 提及；「开」= 用户显式斜杠调用 `/fence-walker` 或 `/fence-wright`，无配置开关、无按需提示。
- `fence-walker` 加 `disable-model-invocation: true`，开头「sidecar 在会话开始加载」改为用户显式调用时才生效；`fence-wright` 保持原样（已是 user-invoked）。
- 边界机制：`steer` 的 Baseline gate 与 `grill-with-docs` 的 Hold the scope boundary 整段删除；`framing` 去掉 boundary 前置与 Scope boundary 小节，删掉 curated/derived baseline 概念，invariant 来源收成仅 approved contract。
- `framing` 连带调整：框快照删掉 `boundary:` 行（三栏＝in-frame／invariants／exclusions）；`scope before scan` 与 `crossing sort` 不再以 baseline 边界为判据，改以调用方事实与模块归属（glossary／ADR／目录结构）为判据，跨框项交调用方处置；旧快照残留的 `boundary:` 行在下次重拍时按「已决项存废」记入差异，不许静默消失。
- `grill-with-docs` 删边界段后，pending precondition 的归属改写为「留在设计假设里、不进 grill 的 out-of-scope list，收尾时一并复述」，避免随边界段一起失去落点。
- `mr-review` / `implement` / `implement-spec` / `bug-diagnose` 去掉 baseline 门禁、slice、`inferred` 与 gaps 刷新引用；`mr-review` 仍读 glossary、ADRs、conventions。
- `setup` 仍生成架构文档，但 `docs/agents/architecture.md` 瘦身为「布局 + glossary/ADR 读取约定」，删掉 baseline 读取顺序、硬门禁、维护规则；`docs/agents/baseline-format.md` 与 baseline 骨架保留，归 fence 工具自用，不再称 consumer contract；`docs/agents/chain-workflow.md` 同步改写。
- `docs/architecture/baseline.md` 的两区结构与 schema 保留，作为 fence 工具的数据格式。

## Consequences

- 默认技能链对 fence/baseline 零依赖；baseline 只在用户显式启用 fence 时被读写，curated 不再随会话自动更新。
- 推翻 ADR 0003 中 `mr-review`「baseline 硬门禁」的裁决；ADR 0002（manifest-less exploration gate）与 ADR 0001 不变——`fence-wright` 的探索阶段属于保留的技能本体。
- `framing` 失去源自 curated baseline 的模块级长期 no-touch 约束，invariants 只能来自已批准契约。
- 回退成本是恢复五处钩子以及散落在消费者技能、模板与 `docs/agents/` 的引用。
