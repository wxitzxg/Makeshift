---
name: framing
display_name: 取景
display_name_en: Framing
description: "取景定框：选机位＋划框，产出独立资产「框快照」；新事实推翻旧机位则重拍并附差异。用户说'帮我看看这件事的范围边界''重构影响面多大''这个问题从哪下手'时触发；不访谈、不编码、不拍板。"
description_zh: "取景定框：选机位＋划框，产出独立资产「框快照」；新事实推翻旧机位则重拍并附差异。用户说'帮我看看这件事的范围边界''重构影响面多大''这个问题从哪下手'时触发；不访谈、不编码、不拍板。"
description_en: "Framing: pick a scene lens and draw the frame, producing a standalone frame snapshot; re-shoot with a mandatory diff when new facts overturn the lens; triggered by scope, blast-radius or entry-point questions; no interviewing, no coding, no decisions."
version: 1.0.0
author: zhangxinguang
allowed-tools: Read
category: coding
disable-model-invocation: true
---

# framing · 取景

**取景不是给问题归类，是决定这轮把什么框进来、把什么留在框外且不许动。** 一次拍一张框快照；不对，就带旧快照和新事实重拍一张。

## 吃什么 → 交什么

| 项 | 内容 |
|---|---|
| 吃 | `景`（原始请求）＋`facts[]`（会改变定性的事实，带来源）；重拍另加`旧快照`＋`新事实` |
| 交 | **框快照**（独立资产，格式见下）；交调用方写入工作项的 `scene`／`locked`／`显式排除` 槽 |
| 事实不足 | 返回"需补光"并说明缺哪类事实，不自己猜、不问用户 |
| 续接 | 带 `issue #<N>` 时先读已有槽位与旧快照，从当前版本接着拍，不从头来 |

## 框快照（产物格式，一次一张）

```
框快照 v<N>　<初拍／重拍>
机位：scene=<requirement|increment|solution|structure|defect|direct>
框内：分歧｜goal｜scope｜命中哪条｜景深
不变量：约束｜来源｜不得改动
显式排除：事项｜理由｜后续归属
差异（重拍必填）：前→后机位｜触发事实＋来源｜已决项存废
```

验三件事：① 三栏覆盖整个景、两两不重叠（孤儿或重叠→重判）；② 机位有指南命中①段核对（direct 除外）；③ 重拍的差异三要素齐全——空着＝静默换框，禁止。

## 工作流：照序做

1. 核输入：`facts` 足以定性？不足→返回"需补光"。重拍→先验旧快照三栏齐全。
2. 读 `references/scene.md` 定机位，读命中指南①段核对（direct 跳过）。
3. 读 `references/frame-rules.md` 逐项判，产出三栏框表并验完备。
4. 初拍→标 `v1`；重拍→读 `references/reframing.md` 验触发条件、填差异三要素，版本号 +1。
5. 交出框快照。

## 边界

不问用户（事实不足返回补光）、不访谈（那归 grill）、不拍板（承重的交调用方守护门）、不编码。锁定项不因重拍自动解锁——是否解锁属治理，交调用方，不在这里判。

## 停止

产物是框快照，不是访谈议程。机位／三栏／差异（重拍时）齐全才交；事实不足返回需补光、不硬凑。
