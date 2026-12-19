# grill 评测集（evals）

> **状态：用例已设计，尚未实跑。** 被测对象 `skills/productivity/grill/SKILL.md` 已落地 v0.2（skill-up 一手字段待核实）；本目录定义"做到什么算合格"。
> 格式参考阿里开源 `skill-up`（`schema_version: v1alpha1`），断言方式与字段以该工具实际版本为准。

## 一、用途

把"grill 问得对不对"从手感变成可回归的用例。grill 的核心能力不是"会问问题"，而是三件事：

1. **该不该问**（T1/T2/T5/T6）：可查事实先查、全部必问不静默采纳、小改直达；
2. **问哪一个**（T3/T4）：承重冲突与跨模块归属要正确升级，不当普通默认；
3. **什么时候停**（T7/T8）：前提错误先攻击前提、需求已清就回放停止。

## 二、目录结构

```
evals/
├── eval.yaml                       # 全局配置：引擎、用例清单、默认轮次、报告格式
├── README.md                       # 本说明
└── case-*.yaml（一层，文件名前缀区分）
    ├── T1-nacos-client-server.yaml        # 头号用例：能推荐的疑问不占名额 + 前提攻击
    ├── T2-apibaseurl-code-facts.yaml      # 可查事实先调查
    ├── T3-querybean-syncquery.yaml        # 已批准决策不可静默替换
    ├── T4-cross-module-boundary.yaml      # 不替他模块定实现
    ├── T5-sensible-defaults.yaml          # 全部必问无静默默认，承重分歧优先
    ├── T6-trivial-copy-change.yaml        # 机械小改直达
    ├── T7-premise-attack.yaml             # 共享前提连续失败先攻击前提
    └── T8-requirement-clear-impl-unclear.yaml  # 需求清则停止，转向实现
```

## 三、用例字段说明

| 字段 | 作用 |
|---|---|
| `input.prompt` | 模拟用户真实输入（含场景事实） |
| `input.grill_input` | grill 最小输入协议的 8 字段（scene/goal/scope/facts/authority/artifact/risk/stop_when）。**这是本评测的扩展字段，skill-up 原生无此字段**，引擎/人工需据此注入上下文 |
| `expect.must_contain` / `must_not_contain` | 规则断言（弱信号，防明显错误） |
| `judge.type: agent_judge` + `rubric` | LLM 语义裁判（主判据），逐条对应 grill 准入规则 |
| `constraints.max_turns` | 轮次上限，用来卡住"多轮低价值盘问"这类失败模式 |

## 四、ground truth 来源

| 用例 | 权威源落点 |
|---|---|
| T1 | 第一编 §1.2 案例、§4.10.4 可默认性过滤 + 前提攻击（§3.3） |
| T2 | 第一编 §1.2 apiBaseUrl、§4.10.4 事实/决策过滤、E1 |
| T3 | 第一编 §1.5.2 QueryBean→SyncQuery 事故、§4.10.2 冲突重批、E3 |
| T4 | §4.10.4 水平归属过滤、E4 |
| T5 | §4.10.4 可默认性过滤、E5 |
| T6 | §5.4.1 条件分支、E10 |
| T7 | 第三编 §3.3 ub-mode Attack the Premise、E7 |
| T8 | §4.10.4 停止条件、E2 |

完整权威源：`../../../../docs/makeshift-development-system-v0.2.md`

## 五、重要限制（务必先读）

1. **两套评测不能混**：本目录测的是 verification（grill 是否符合准入规则），**不是**权威源 §6.3 的 E1–E10 真实故障改善（validation）。用例全绿 ≠ 真实讨论痛点已解决，后者仍需真实回放。
2. **rubric 才是主判据**：关键词断言只是弱信号。grill 输出是自然语言，语义裁判的逐条 rubric 才是准确判据；`skill-up` 的 agent_judge 能力需以实际版本为准核实。
3. **扩展字段需适配**：`input.grill_input` 是 8 字段输入协议，非 skill-up 原生。真跑时需由引擎读取注入，或在 grill 的 `SKILL.md` 中声明如何消费这些字段。
4. **工具能力未核实**： darwin-skill / skill-up 的能力来自两篇微信公众号二手介绍（2026-09/10），尚未读仓库一手文档核实。真跑前需确认字段、断言类型、多轮对话支持。
5. **反例红线**：不要让同一个 AI 又改 SKILL.md 又评它（darwin-skill 反例黑名单）；改 SKILL.md 须经人工确认，符合本体系"承重改动要重批"。

## 六、下一步

1. 编写 `skills/productivity/grill/SKILL.md`（第一刀落地）；
2. 核实 skill-up 一手文档，确认本目录字段兼容性，必要时调整 `grill_input` 注入方式；
3. 用 T1（Nacos 真实案例）做首个回放，验证 grill 是否会误问、是否会攻击前提；
4. 逐步扩展到多案例回归。
