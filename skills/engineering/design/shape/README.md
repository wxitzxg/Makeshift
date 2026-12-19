# shape — 塑形 · 确定代码整体形态

> **Makeshift 技能目录 · 占位说明（骨架，非实现）**
> 状态：目录骨架已建，正式 `SKILL.md` 待落地阶段编写。本文件仅描述职责边界与权威出处。
> 落地阶段：V1.2
> 原技能 / 别名：implement-contract

## 定位

确定代码整体形态，形成实现／Change Contract 与 verification_seams，划定 locked、可自主和重批条件。

## 明确不负责

不负责需求价值、详细排期、执行编码。

## 输入 / 输出

输入：已批准的目标契约、代码事实。输出：实现契约（含 locked/可自主/待实验）、验证缝、重批条件。

## 权威出处

- 权威源 §5.2、§5.4.1；第四编契约分层；第一编 §1.5.2 QueryBean→SyncQuery 事故
- 完整权威源：`../../../../docs/makeshift-development-system-v0.2.md`

## 备注

命名来自 implement-contract 改名：难点是"代码应成为什么形态"，契约是产物不是全部。

---

> 命名与边界以权威源第五编为准。本目录为 V1 落地做准备，尚未创建任何可运行 Skill。
