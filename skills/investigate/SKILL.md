---
name: investigate
display_name: 补光调查
display_name_en: Investigate
description: "补光调查：按缺口查代码/文档/历史/运行事实，每条带来源与可信度，查不到记未知；用户说'查一下''影响面多大''现状是什么'，或 steer 点名缺口时触发；不选路线、不访谈、不拍板。"
description_zh: "补光调查：按缺口查代码/文档/历史/运行事实，每条带来源与可信度，查不到记未知；用户说'查一下''影响面多大''现状是什么'，或 steer 点名缺口时触发；不选路线、不访谈、不拍板。"
description_en: "Fact-finding: investigate code, docs, history and runtime per named gaps; every fact carries source and confidence, unknowns are recorded not inferred; triggered by 'check it', 'how big is the blast radius' or a steer-named gap; no route choices, no interviewing, no decisions."
version: 1.0.0
author: zhangxinguang
allowed-tools: Read, Grep, Glob
category: coding
---

# investigate · 补光

**只带事实回来，路线与决定不归你。** 被 steer 调时只补 framing 点名的缺口；用户直呼时按问题自定范围。够定性、够画树就停，不读全仓。

## 吃什么 → 交什么

| 项 | 内容 |
|---|---|
| 吃 | `景`（原始问题）＋`缺口[]`（framing 点名，直呼时可空）＋可查资源（代码库／文档／历史／日志／运行观测） |
| 交 | `事实[]`＋`未知项[]`＋影响面（按需）；交调用方 append 到工作项证据层，带编号与来源 |
| 查不到 | 记未知，说明卡在哪；不推断成事实，不把问题抛回用户 |
| 续接 | 带 `issue #<N>` 时先读已有事实，只补缺口、不重查已确认项 |

## 工作流：照序做

1. 收缺口：有 framing 点名就只查这些；没有就按问题自定范围，先追入口、数据流、复用点、影响面。
2. 查：读代码／文档／历史／测试／日志；只查到"够定性、够画树"即停，不读整个仓库。
3. 记：每条事实带来源与可信度；查不到的记进未知项，不猜。
4. 交：交出三样，交调用方。

## 产物格式

```text
事实 N：<陈述>
来源：<file:line／commit／日志／文档／运行观测>
时间或版本：<…>
支持：能证明什么
不能证明：边界
可信度：代码/配置事实｜运行观测｜文档/历史｜他人转述｜模型推断（高→低；末两类只作线索，不作结论）

未知 N：<要查什么>｜为何查不到：<…>｜建议：<spike／授权观测／补材料>

影响面：<改动点> → 受影响：<调用方／数据／接口／测试>（带来源）
```

## 边界

不选目标或技术路线（归 grill＋有权者）、不问用户（抛回的是"缺什么材料"不是"现有架构是什么"）、不访谈（归 grill）、不拍板、不编码、不读与缺口无关的文件。历史文档／他人转述／模型推断不得写成已验证事实。

## 停止

缺口补齐，或能说清卡在哪、需要什么授权／材料；事实有来源、未知项有归属。够用即停。
