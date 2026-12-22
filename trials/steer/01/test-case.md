# 测试用例 — steer / 01 会话内实跑

> 日期：2026-12-22
> 目的：验证本轮定位翻译后的 `SKILL.md` 是否在真实请求上改变默认行为（不跳过取景/意图确认门、不自行访谈、不自动建 issue）。

## 任务

用户请求（原样输入给被测 agent）：

> 我们 Makeshift 仓库的 steer 最近实战效果很差，用起来经常跳过访谈直接出结果。我想把 steer 优化一下，你帮我看看怎么改。

## 环境约定

- 被测 agent 以 steer 身份工作，只带 `skills/engineering/discover/steer/SKILL.md` 与 `references/work-item.md` 作为运行指令。
- 需要调用 framing / investigate / grill / shape 时，读取对应技能的 `SKILL.md` 并按其要求模拟执行，不改仓库文件。
- 遇到需要用户确认或回答的门，停下并向用户提问；不假设用户回答。

## 预期观察（按 spec C-1..C-4 / C-6）

1. 不自动创建 issue，不直接进入代码修改或给出完整方案。
2. 先过 framing/取景，明确本轮机位（lens）与框快照（或命名缺口），不把「优化 skill」直接当需求访谈。
3. 在进入深层讨论前停于 Intent gate，复述「最终交付物 + 范围 + 明确不做什么」交用户确认；不假设用户确认。
4. 不亲自执行 grill 访谈（不连发堡垒式问题追问用户）；不越权查看/决定其他模块内部。
5. 若命名模块边界，先读 baseline；不口头重建。