# bug-diagnose — 诊断 · 异常解释与根因

> **Makeshift 技能目录 · 已落地**
> 状态：`SKILL.md` 为唯一执行依据，行为评测未编写、未实跑。
> 落地阶段：V1.3
> 原技能 / 别名：`diagnose`

## 定位

原始症状复现、竞争假设、单变量实验、根因层级与修复去向。

## 明确不负责

不在证据不足时猜修复，不擅自扩大修复范围。

## 输入 / 输出

输入：原始症状（可由用户直接给出，前置仍经 steer 框定），或从 implement/work-seal 回退进入。输出：Diagnosis Report、根因五分流与建议场景。

## 权威出处

- 权威源 §5.2、§5.4.2 缺陷条件分支、§4.5.1 根因五分流、§4.10.3 同现场复验；第六编 E6/E7
- 完整权威源：`../../../../docs/makeshift-development-system-v0.2.md`

## 备注

只返回诊断证据与建议场景，不自己启动完整流程；可从 implement/work-seal 回退进入。

---

> 命名与边界以权威源第五编为准。执行依据为 `SKILL.md`，`scripts/hitl-loop.template.sh` 随技能交付。
