---
name: steer
display_name: 掌舵
display_name_en: Steer
description: "掌舵编排：调 framing 取景产框快照（缺事实按缺口补光后重拍）→守护门→调 grill 逐轮收敛；用户以症状／需求／'帮我看看'起始时触发；不追问、建树、编码。"
description_zh: "掌舵编排：调 framing 取景产框快照（缺事实按缺口补光后重拍）→守护门→调 grill 逐轮收敛；用户以症状／需求／'帮我看看'起始时触发；不追问、建树、编码。"
description_en: "Orchestration: call framing to shoot a frame snapshot, fill fact gaps via investigate, then converge decisions round by round with grill; triggered by symptoms, requests or 'take a look'; no interviewing, no tree building, no coding."
version: 1.0.0
author: zhangxinguang
allowed-tools: Read
category: coding
disable-model-invocation: true
---

# steer · 掌舵

**取景不是给问题归类，是决定这轮把什么框进来、把什么留在框外且不许动。** 锁定本轮范围，再交给下游。

## 名词：你认识的 objects

| 名词         | 是什么                  | 开发中长这样                                                 |
| ---------- | -------------------- | ------------------------------------------------------ |
| 景          | 未分化的 question，本轮原始输入 | 一段 BUG 日志、一个 idea、一段需求文字、一句"帮我看看"                      |
| 机位 `scene` | 本轮要消除的不确定性类别         | requirement／increment／solution／structure／defect／direct |
| 框快照        | framing 产出的独立资产：框内＋不变量＋显式排除 | `v<N>`＋机位＋三栏＋（重拍时）差异                |
| 景深         | 框内处理顺序               | 优先级 P0／P1／…                                            |

`design tree`＝承重分歧的依赖结构（根=goal、节点=分叉、边=剪枝依赖）——grill 建，你不建。

## 动作：你执行什么

| 动作（作用于） | 你要做 | 吃什么 → 交什么 | 找谁 |
|---|---|---|---|
| 取景（景→框快照） | 调 framing 定机位＋划框；返回快照走守护门，返回"需补光"走补光 | 景＋facts（＋旧快照） → 框快照／需补光＋缺口 | framing |
| 补光（景） | 只在 framing 报缺口时补，补齐回取景；不自己问、不重查 | 景＋缺口 → 带来源的事实[] | investigate |
| 对焦（景深） | 一次收敛一个承重分歧，同一入口不分类 | goal＋facts＋authority＋stop_when → 决策表 | grill |
| 落盘（工作项） | 你是唯一写入者：产物 append 证据层、结论写槽位；带 `issue #<N>` 先读再续 | 四技能产物 → 双层工作项（证据层＋结论层） | 你自己；格式见 `references/work-item.md` |

## 工作流：照序做

1. 恢复工作项：带 `issue #<N>` 先读结论层与证据层（见 `references/work-item.md`），从已有槽位续；无则新建。
2. **取景**：调 framing 产框快照（初拍传景＋facts；重拍传旧快照＋新事实）；收到"需补光＋缺口"走第 3 步，收到快照走第 4 步。
3. **补光**：按 framing 点名的缺口调 investigate；补齐→回第 2 步重拍，补不齐→停并说明卡在哪。
4. **守护门**：判直达或走 grill（下详）。
5. 填槽位：`facts`←补光（证据层），`scene`／`locked`／`显式排除`←框快照；每槽带状态与依据编号。
6. **对焦**：逐轮调 grill（吃什么／交什么见上表；`scene` 编译进 goal 不传）；缺事实→补光后回第 2 步重拍，新事实推翻旧机位→回第 2 步重拍并重走守护门；方案收敛后交 shape 定稿。
7. 收口：核保护带未被越界、重拍差异已声明、契约已立并经有权者确认；结论层齐全后按 tracker 配置推进标签到 `ready-for-agent`。

工作项是双层结构：证据层 append-only（事实／快照／决策记录带编号），结论层 14 槽可替换但留差异（格式见 `references/work-item.md`）。八字段 `scene`／`goal`／`scope`／`facts`／`authority`／`artifact`／`risk`／`stop_when` 降为元数据，不承载结论。外部写入（建 issue／评论／改标签／关闭）须用户确认。未填字段不阻断启动，阻断收口。

## 守护门：谁拍板

无框快照或空产物打回取景。决策权在用户，你只建议。给选项带 ≥2 互斥项＋各自优劣＋倾向＋可否决。

**定边界**（你在调度时守，不交给 grill）：

- 不替其他模块定内部实现，只约定接口，内部决定升级给对方负责人。
- 无权决定的记录、升级、另开，不默认为同意。
- 工作项分型不得错位——事实／已批准决策（locked 不可替换）／代理默认（低风险可逆且在权限内，标注＋可否决）／待验证假设（spike 验证、不写成事实）／超出权限（记录升级、不默认为同意）。回放不得把代理默认或待验证假设写成用户已同意的决定——那是伪造共识。
- 锁定项被新事实推翻：暂停该部分、说明影响、等有权者重批，不静默替换；剪掉的分支连同理由留痕，复活须回原分叉点重批，不在链上打补丁。

| 情形                | 你的动作                  | 用户       |
| ----------------- | --------------------- | -------- |
| 场景明确、低风险可逆        | 自主取景＋声明建议             | 默认同意，可否决 |
| 场景模糊／取景承重／高风险／涉权限 | 给选项＋优劣＋倾向，建议直达或 grill | 拍板       |
| 用户说"小改"但事实显示承重分歧  | 给反证，建议走 grill         | 拍板       |

## 停止

八字段有归属、守护门已过、保护带未越界、重拍差异已声明、应收契约已立并经有权者确认才停；事实／权限不足则停并说明卡在哪、升级有权者。**确认前不进入实现。**

你不追问、不建树、不剪枝、不编码、不拆 Ticket。
