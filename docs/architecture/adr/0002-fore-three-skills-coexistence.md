# ADR 0002: fore 三技能（tdd / code-review / retro）与原生链独立并存

Date: 2026-12-18 · Status: accepted

## Context

全闭包移植（#9）把 fore:tdd、fore:code-review、fore:retro 逐字抄入 skills/，它们与权威源（makeshift-development-system-v0.2.md）的 implement ledger 纪律、verify 三态门禁/双轨证据、steer 收口验收存在疑似语义冲突（#4）。仲裁分析（#4 issuecomment-7828762928）逐条给出三选一建议，grill 会话（2026-12-18）定案。

## Decision

三技能均**独立并存**，不并入对应原生技能、不弃用；均为 user-invoked parallel entry，不进 steer 循环，不新增 steer scene 枚举（关联 #2）。

- **tdd**：唯一存在真实链内冲突（接缝来源）。链内条款：seams 从 shape 定稿的 `verification_seams` 读取，不再与用户确认；契约没有的接缝按权威源 §4.10.2 承重冲突协议上报，不私自立约。用户直接调用时保持原文（L22 与用户确认接缝）。implement SKILL.md（V1.2 落地时编写）声明 tdd 为 test-first 批次的执行技术，TDD 按 §4.10.1 条件启用（纯重构/性能/spike/文档批次不强制）。
- **code-review**：与 verify 语义正交（反 rerank 双轴发现 vs 三态门禁收敛判定；缺 Validation 轨；粒度为 diff-since-fixed-point vs 工作项批次），本体零修改。verify V1.3 落地时可选加一行消费接口（#36）：两轴报告可作 Verification 轨补充证据，不替代门禁判定。
- **retro**：与 steer 是假冲突（对象正交：跨会话 agent 环境改进 vs 当前工作项验收门），不接入 steer 循环；充当权威源 §4.4 阶段 6「复盘」槽位的用户显式触发工具（`disable-model-invocation: true`）。

## Consequences

- 保真度 B：仅 tdd 增一条链内条款（随 V1.2 落地），code-review、retro 原文一字不动。
- 悬空引用随目标形态 A（自包含）修复：移植 fore:codebase-design（#37）、fore:writing-for-agents（#38），tdd/retro 原文不动。
- baseline steer 行「Forbidden dependencies: implement, verify, diagnose」与权威源 §5.4.1 主干的阶段化偏差**显式保留**至 V1.2/V1.3 落地时刻，由落地会话按 fence-walker 纪律在 baseline curated 侧逐次消除；权威源不改。
- code-review 不强制纳入 PR 流程：implement-spec 的 step 7 已在 integration branch 上自动运行 code-review；手工路径保持用户显式调用。
- V1.3 落地备忘：verify 的权威出处应为第六编 **E6**（局部 Bug 复现/根因/原始场景复验）+ §6.3.2 压力测试 3；占位 README 的「E5/E6」系误引（E5 属 grill/访谈侧），随 V1.3 重写消化，不单独打补丁。
