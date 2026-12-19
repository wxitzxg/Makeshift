# Matt Pocock skills 仓库：grilling 问题元数据（out-of-scope 记录）

- 日期：2026-12-16
- 来源：
  - 文件原文：https://raw.githubusercontent.com/mattpocock/skills/main/.out-of-scope/grilling-question-metadata.md
  - 文件页面：https://github.com/mattpocock/skills/blob/main/.out-of-scope/grilling-question-metadata.md
  - 提交历史：https://api.github.com/repos/mattpocock/skills/commits?path=.out-of-scope/grilling-question-metadata.md
- 相关提交：
  - `c3674cb297` 2026-12-15 "out-of-scope: metadata on grilling questions (#1607)" — 文件创建
  - `295a2de07a` 2026-12-15 "out-of-scope: list #1386 under grilling question metadata (#1609)" — 补录 issue #1386
  - 两个提交均 Co-authored-by: Matt Pocock / Claude Opus 5.5
- `.out-of-scope/` 目录性质：仓库用一个专门目录记录"明确拒绝做"的设计决策（同目录还有 native-question-tool.md、question-limits.md 等），每份文件说明某类请求为何不做。

## 文件原文（逐字）

```markdown
# Metadata on grilling questions

Grilling questions carry a title, a body and a recommended answer, and nothing more. Requests to tag each question with its impact, scope, reversibility, priority or the agent's confidence in its recommendation (as icons, labels or scores) are out of scope.

## Why this is out of scope

A round is a short list of decisions you read and answer. Metadata on every question makes each round longer and gives you another thing to weigh, and the agent's own guesses about impact or confidence are no more reliable than its recommendation. If a decision matters more, the question body is the place to say why.

When you want a round sorted by what matters, ask for it: "which of these are hard to undo?" or "how sure are you?" gets you the answer for that session, and a line in your `CLAUDE.md` / `AGENTS.md` makes it standing.

## Prior requests

- #1386: "grilling: every question looks equally important, so the high-stakes ones are hard to spot"
- #1430: "grilling: rounds don't show which decisions are high-impact or how sure the recommendation is"
```

## 要点

这不是一个"问题元数据模板"，而是对元数据请求的**明确拒绝**：

1. grilling 问题只含三要素：title、body、recommended answer，别无其他。
2. 给问题打 impact / scope / reversibility / priority / confidence 标签（图标、标签、评分）一律 out of scope。
3. 理由：每轮是一个短决策清单，元数据拉长轮次、增加新的权衡负担；且 agent 对 impact/confidence 的自评并不比它的推荐本身更可靠——如果决策重要，应该写进 question body 讲清楚 why。
4. 替代方案：想要按重要性排序时，会话内直接问（"which of these are hard to undo?" / "how sure are you?"），或写一行进 `CLAUDE.md` / `AGENTS.md` 变成长期规则。
5. 此前有两起用户请求被拒：#1386（问题重要性难以分辨）、#1430（轮次不显示高影响决策与推荐置信度）。

## 对用户 grill 技能的启示

对照 `/home/zxg/workspace/wxitzxg/Makeshift/skills/productivity/grill/SKILL.md` 的 Round format（每题 ≥2 互斥选项 + trade-offs + 立场 + veto 行）：

- **高度一致，无需引入元数据模板。** Matt 的三要素（title / body / recommended answer）正对应 grill 模板中的 `❓ <title>`、`Background:` 行、`➡️ Stance` 行。Matt 明确拒绝的 impact / priority / confidence 标签，grill 也没有——应保持没有。
- **现有模板有一处可对照自查**：`(load-bearing: changes <deliverable / interface / verification>)` 出现在标题行，属于轻量的"为什么重要"说明，恰好符合 Matt 的原则——"If a decision matters more, the question body is the place to say why"（重要性写在题面里，不是元数据字段）。这是合规的，因为它是 body 内容而非可枚举的评分标签；但不宜再往标签化方向扩展（如加 impact 高/中/低分级）。
- **grill 的 "Priority = cost of wrong answer × degree of disagreement × cost of asking" 是内部判断，不输出**，这与"agent 自评 confidence 不比推荐更可靠、不该外显"的立场同向——判断用于决定问什么，不变成给用户看的分数。
- **"按需排序走提问或 CLAUDE.md 常驻规则"** 的替代方案值得记入设计原则：如果未来用户要求 grill 输出按重要性排序，正确做法是让用户会话内追问或在 AGENTS.md 加一行规则，而不是给 grill 加元数据输出。
- **结论**：Matt 的最新工作是对该方向的否决而非新模板；用户若在 grill 中看到"question metadata"，那是被拒请求的存档，不是可借鉴的设计。grill 当前 Round format 与上游哲学一致，不建议改动。
