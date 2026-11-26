---
name: shape
display_name: 形态定稿
display_name_en: Shape
description: "形态定稿：把已决方案固化成实现契约与 verification_seams，划 locked/可自主/待实验/暂不接受与重批条件；用户说'把方案定成可执行的形态'或 steer 委托时触发；不重新访谈、不替有权者拍板。"
description_zh: "形态定稿：把已决方案固化成实现契约与 verification_seams，划 locked/可自主/待实验/暂不接受与重批条件；用户说'把方案定成可执行的形态'或 steer 委托时触发；不重新访谈、不替有权者拍板。"
description_en: "Shape finalization: turn a decided solution into an implementation contract with verification seams, marking locked, autonomous, experimental and rejected slots plus re-review conditions; triggered by user request or steer delegation; no re-interviewing, no deciding on behalf of the authority."
version: 1.0.0
author: zhangxinguang
allowed-tools: Read
category: coding
---

# shape · 定稿

**把已决方案写成可执行的形态，不重新讨论方案。** 输入带未决承重分歧→打回调用方，不自己问、不猜、不摆选项。批准归调用方，你只交契约。

## 吃什么 → 交什么

| 项 | 内容 |
|---|---|
| 吃 | 已决分歧[]＋facts（会改变形态的事实）＋locked 清单＋scene＋`authority`（谁能拍板） |
| 交 | 形态契约（下详）＋`verification_seams`；交调用方写入工作项结论层的 12 个形态槽，验证契约只供技术部分，不替用户接受剩余风险 |
| 未决 | 输入含未决承重分歧→打回，说明卡在哪个分歧；不自行拍板 |
| 无主 | `authority` 未定、或 `locked` 无来源→打回；零碎累积出的"已决项"无人拍过板不算已决 |
| 续接 | 带 `issue #<N>` 时先读结论层已有槽位，只补空槽与待定稿项，不重写已锁定槽 |

## 工作流：照序做

1. 验输入：未决承重分歧→打回；已决分歧、facts、locked、authority 齐备才继续。
2. 定形态：按子路径读 `references/structure-playbooks.md` 对应节（架构设计／行为保持重构／老系统演进），把已决方案落成模块职责、调用链、接口、数据流。备选只在契约里留取舍记录，不重新摆给用户选。
3. 划边界：逐项标 locked／可自主／待实验／暂不接受；locked 写明来源，重批条件写清但不自行触发。
4. 定验证缝：`verification_seams`＋oracle，够执行者验证即可。
5. 自查：执行者能否直接动手、无需再做跨模块承重决定？否→回第 2 步。
6. 交契约。

## 形态契约（产物格式）

```text
scene：<…>｜已决分歧：<…>（来源）
模块/文件职责：<…>
调用链＋接口：<…>
数据流：<…>
locked：<约束｜来源｜改需重批>
可自主：<范围｜无需再问>
待实验：<假设｜成功/失败判据>
暂不接受：<风险｜理由>
重批条件：<触发｜归谁批>
verification_seams：<缝｜oracle｜覆盖什么>
取舍记录：<备选｜为何不选>
```

## 边界

不摆选项、不改目标（归 grill＋有权者）、不排期、不编码、不解锁 locked、不宣布验收。验证契约由调用方组织，你只供 seams 与 oracle。

## 停止

契约能让执行者直接动手、seams 可执行、locked 有来源才交；批准归调用方，交契约即停，不做终验。
