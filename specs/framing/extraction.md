# 萃取活文档：framing

> 当前段：翻译段已完成（`specs/framing/01.md`）；萃取终局确认 2026-12-22（用户选 A）
> 最近更新：2026-12-22
> 终局确认：2026-12-22 用户确认最终决策表（选 A）；P-09 / R-01-14 保持 parked，翻译段写入范围边界

## 0. 开场盘点

| 项 | 内容 |
|---|---|
| 手上材料 | 1) dayu 实跑 transcript `~/.claude/projects/-home-zxg-workspace-dayu/375f8d32-1895-40cc-9c00-b2a30477e3af.jsonl`（2026-12-21，`/makeshift:steer` 大禹迁移，framing 以 Bash `cat` 内联执行）<br>2) coach 排查 transcript `~/.claude/projects/-home-zxg-workspace-wxitzxg-Makeshift/7b7cc407-e0d1-4d49-b78f-d71106e8dd41.jsonl` + 续 `48af22d6-398c-4477-9868-5518aafa420e.jsonl`（2026-12-21/22，用户报「取景的技能感觉也不太不行」并生成 issue #48）<br>3) steer 萃取 transcript `~/.claude/projects/-home-zxg-workspace-wxitzxg-Makeshift/e8c1e588-c8b6-4544-9b33-3bb9f3a2f51e.jsonl`（用户说明 steer/framing 原始意图）<br>4) issue #48（open，needs-triage）<br>5) 权威源 `docs/makeshift-development-system-v0.2.md` §4.12.1 / §4.12.2 / §4.13 / §4.13.1 / §5.8<br>6) 现行 `skills/engineering/discover/framing/`（SKILL.md + references/ + README.md）<br>7) `specs/steer/extraction.md`、`specs/steer/01.md`、commit `9ab9c28`（steer 新定位：Intent gate、scope/in-frame 变化重拍、framing 去 `disable-model-invocation`） |
| 参照目标 | 已盘问：grill-with-docs（用户原话 T-11：长期使用、整体好但偏需求访谈，故新增 steer 与 framing；与 `specs/steer/extraction.md` 参照目标一致）；fore 映射已记 issue #48 comment（无 steering/framing/investigate 精确对应；局部相近做法已吸收 J-01-14..17）<br>记待确认：P-09/R-01-14 挂起（用户先思考 steer / framing / investigate 定位及 fore 参照物） |
| 不认同流派 | 已盘问：首要反模式「任务归类 / 分类器」式取景（按对象类型归档套模板，而非按初始不确定性选机位、定死框内外）；「许愿池 / 全都要」为次要边界说明（J-01-04，R-01-02 已确认） |

### 0.1 材料挖矿登记（判断痕迹 / 纠偏记录）

| # | 位置 | 用户原话 / 事实 | 指向的定位问题 |
|---|---|---|---|
| T-01 | 7b7cc407 [417]（同 48af22d6 [8]） | 用户：「感觉有些技能不太行，尤其是 steer，取景的技能感觉也不太不行，还有 grill 访谈的感觉也不够彻底……最近我有使用过 steer 感觉效果很差」 | 起点症状：framing 与 steer 效果都差；用户视角里取景是独立痛点 |
| T-02 | e8c1e588 [270] | 用户：「感觉都有一点，因为第一次使用效果很差，我现在不确定是不是因为 framing、investigate 技能也存效果不好」 | 归因未定：framing 第一次使用即差，但当时没有独立调用证据 |
| T-03 | e8c1e588 [320] | 用户：「当初定义 steer 以及 framing 等手段就是希望 agent 能更加智能的识别任务工作范围，才会有取景、景深这些概念，agent 首先得知道任务的最终意图然后才能展开更深层次的讨论」 | framing 的原始意图：先识别最终意图与任务工作范围，再深谈 |
| T-04 | dayu [143] | agent 用 `cat` 读旧缓存 framing SKILL 内联执行，未发生 Skill 调用（旧缓存 `disable-model-invocation: true` 挡住） | framing 未被当作独立技能调用，独立资产边界被静默取消 |
| T-05 | dayu [267] | `Frame snapshot v1` 是「区域｜内容」折叠表，缺 `rule hit` / `source` / `later home` / 逐项 `goal`、`scope`、`depth` | 快照格式契约无约束力；取景退化成分类表 |
| T-06 | dayu [267] → [308] / [326] | 核心业务事实未知（是否上线、部署形态）仍出快照并把「存量数据迁移」写进框内；用户 [326] 纠正「当前是全新的平台研发，还没上线」 | need-light 只在「能否分类」触发，划框所需业务事实缺失时不报缺口 |
| T-07 | dayu [308] | 用户：「按照 udip 的架构，bpmn 级别的都支持单独部署也支持嵌入式部署」 | 事实前提错、选项空间不完整；framing 未点名此缺口 |
| T-08 | dayu [368] / [375] | 用户：「这个为什么不在技术要求范围？」「我想要的是“大禹整体替换为 UDIP”的统一技术规范」 | 用户改交付范围，旧框作废 |
| T-09 | dayu [393] / [402] / [405] | 范围扩大后直接出最终决策表与文档；用户 [402]「怎么感觉又是没有访谈就出结果了？」；agent [405] 自认未重新进入 grill、直接默认出文档 | in-frame / scope 变化未触发重拍（重拍触发只认 lens 变化） |
| T-10 | dayu [271] | 用户：「steer 技能没有访谈过程吗？」 | steer 跳过访谈与守护门；framing 快照未约束住下游 |
| T-11 | e8c1e588 [385] | 用户：「我使用 grill-with-docs 有很长一段时间了，整体感觉很好，但是总觉得 grill-with-docs 更多的是在对需求进行访谈。所以才新增了 steer 以及 framing 等 skill」 | 分工边界：framing 补的是先取景/范围识别，不是需求访谈 |
| T-12 | issue #48（2026-12-21） | 6 条未处置问题：need-light 门槛、机位路由 first-table-hit、重拍触发、快照格式、调用入口冲突、allowed-tools 偏窄 | 待逐条盘问/回归；第 5 条已随 `9ab9c28` 修掉（改后引用行号偏 1） |
| T-13 | `9ab9c28` / `specs/steer/01.md` | steer 新契约：Intent gate（step 4）、scope / in-frame 集合变化强制重拍（`steer/SKILL.md:26,56`）、framing 去掉 `disable-model-invocation` | 影响 framing 的调用入口与重拍触发判据，需对齐 |

其余近期 session（如 `14238025`、`d249df06`）只把 framing 当目录/命名节点提及，无新增 framing 判断。

## 1. 用户判断栏

| 编号 | 判断（一句话） | 失败机制 | 目标状态 | 来源 |
|---|---|---|---|---|
| J-01-01 | framing 与 steer 的原始意图：先识别任务的最终意图与工作范围（取景、景深由此而来），再展开深层讨论 | 未先识别最终意图与工作范围就展开深层讨论，会沿错误机位/错误范围问全套问题，产出看似完整但不对准真意图的 artifact（dayu [267]/[375]） | 深层讨论前先完成意图与范围识别 | e8c1e588 [320] 用户原话；沿用 `specs/steer/extraction.md` J-01-04（R-01-02 已确认） |
| J-01-02 | framing 不为需求访谈而生：grill-with-docs 长期用着好但偏需求访谈，所以新增 steer 与 framing 补「先取景/机位」 | 只从需求视角切入，会在方案分叉、结构改造、缺陷定位等任务上问偏 | 先判机位与范围，再按缺口进入 grill 深层访谈 | e8c1e588 [385] 用户原话；沿用 `specs/steer/extraction.md` J-01-07 |
| J-01-03 | framing 核心职责维持「取景定框原语」：选机位（scene）+ 划框三栏（in-frame / invariants / exclusions）+ 景深，产出独立框快照，重拍带差异三要素；不做访谈、取证、拍板、编码 | 若取消机位选择（B）会作废机位路由与六机位指南、把「先判消除哪类不确定性」还回调用方；若并入 steer（C）会作废独立框快照、重拍 diff 与可单独调用/比对的契约；在 A 定位下失守表现为快照退化（dayu [267] 两栏分类表）、缺栏、need-light 门槛过窄 | framing 按独立取景定框原语执行，快照与重拍契约成立 | 用户确认 R-01-01（本轮「OK」） |
| J-01-04 | framing 的首要反模式是「任务归类 / 分类器」式取景：按对象类型归档套模板，而非按初始不确定性选机位、把框内外定死；「许愿池 / 全都要」为次要边界说明 | 归类化把机位当对象类别、隐含其他维度关掉，输出退化成分类表（dayu [267]）；路由 first-table-hit 在迁移等重叠场景抢答（#48-2） | 机位按本轮初始不确定性选、框内外逐项划线，接机位指南与三准入判据而非模板 | 用户确认 R-01-02（本轮「嗯，挺好」） |
| J-01-05 | need-light 门槛绑「完成本轮划框所需的事实」：选机位依据、准入判据依赖的约束/来源、框内每项 goal/scope 所需事实缺失 → 返回 need light 并命名缺口类别；分类拿不准同样 need light | 门槛只绑分类时，业务事实未知仍出快照，错误前提（存量数据迁移）被当成有效框带进下游（dayu [267]/[326]） | 框内每项有事实支撑；事实不足时 framing 拒拍并回报缺口类别，由调用方补光 | 用户确认 R-01-03（本轮「OK」） |
| J-01-06 | 机位路由取消 first-table-hit：按本轮初始不确定性判主类，表只作索引；信号重叠时读机位指南 §1 逐项核，仍并列则选「不先消除它、其余讨论就建在错前提上」的先决不确定性（行为不变→structure，行为要改→increment） | first-table-hit 会按表行序在迁移等重叠信号上抢答，把机位退化成归类（#48-2、J-01-04）；未预见重叠时无裁决依据 | 单机位 + 初始不确定性判据 + 指南 §1 信号核对，重叠有可判规则 | 用户确认 R-01-04（本轮「OK」） |
| J-01-07 | 重拍触发按「框面改变」判：新有源事实（补光或调用方/用户带来）使 lens 失效，或 scope / in-frame 集合、invariants、exclusions 发生实质变化 → 出 v<N+1> 并填差异三要素；来源不限于补光但必须是有源事实；纯主观换角度不算 | 只认补光+ lens 变化会漏掉范围变更（dayu [375]/[393]/[402]）；与 steer 新契约（`STEER:26,56` in-frame 变化=scope change 强制重拍）矛盾；改框不重拍即静默换框 | 框面任一实质变化都产生带差异三要素的新快照版本并交调用方守护门 | 用户确认 R-01-05（本轮「OK」） |
| J-01-08 | 快照格式硬契约：SKILL.md 写死每栏字段必填（in-frame 每项 fork/goal/scope/rule hit/depth；invariants 每项 constraint/source/untouchable；exclusions 每项 item/reason/later home；重拍 diff 三要素），主文件放完备性自检；缺任一项即拒拍，重判或 return need light | 格式约束停在模板与 references 时，折成两栏分类表的快照仍被产出（dayu [267] 缺 rule hit/source/later home）；「读没读判据」不可观察 | 快照缺栏/缺来源/缺字段一律不交，拒拍并重判或报缺口 | 用户确认 R-01-06（本轮「OK」） |
| J-01-09 | 调用接口用共享薄契约、调用方供料：入参 `scene + facts[]`（每条 `fact｜source`；重拍加 old snapshot + 新事实），出参 `Frame snapshot v<N>` 或 `need light: gaps[]`（每项 `gap class｜missing fact｜why it blocks framing`，缺口类别接机位指南 §2）；与 steer Actions 及 investigate `gaps[]` 对齐；allowed-tools 保持 `Read`，不读 issue、不写工作项，保留可主动调用 | 接口未定形时 facts/gaps 三处措辞不一致、investigate 全程未被调用（#50-3）；framing 读 tracker 会打破只读薄资产与 steer 唯一写者边界（J-B02） | 三条技能共用同一 facts/gaps 形状，framing 只吃调用方内联供料并只读自身 references | 用户确认 R-01-07（本轮「OK」） |
| J-01-10 | 任何 agent 最重要的原则之一：多和用户进行碰撞，做亦师亦友的伙伴；取景有疑问也可先和用户碰撞再决定取景；取景之前 agent 需要知道取景的目标、深刻理解用户意图（例：取景若只是为了定要不要做数据迁移，至少要先深刻理解用户最终意图） | 把 agent 当接命令的执行者 → 不会主动碰撞/调查，信息缺口处被动等待或机械照流程，拿不到真实最终意图（dayu [368]/[375] 错范围；J-01-12 同段话） | 伙伴式协作：不清楚就访谈，需要就调查，取景有疑问先碰撞再定（J-01-12） | 用户原话（本轮；失败机制/目标态取自 J-01-12） |
| J-01-11 | 「取景目标」分两层串联：先确认任务最终意图（交付物与范围，调用方/用户碰撞确认后作为 framing 入参），再据此写本轮取景目的（这一轮取景要回答的问题，选机位前显式写出，拿不准或与用户意图有出入时与用户碰撞确认），然后定 lens 与划框 | 不知任务最终意图（如全新平台替换而非存量迁移）就写不出正确取景目的，会以错误前提选机位/划框（dayu [267]/[326]）；本轮取景目的不显式时易凭惯性选机位 | 取景前先有最终意图，再有显式的本轮取景目的，缺任一层或拿不准与用户碰撞后再定 | 用户确认 R-01-10（本轮「OK」） |
| J-01-12 | 不设 steer 前的独立意图访谈；理解最终意图不排固定先后（先调查后访谈 / 先访谈后调查都陷鸡和蛋），按需边调查边访谈——需要就调查、不清楚就访谈（类似 grill 的来回）；agent 始终是伙伴，不是接受命令的低级员工 | 固定先后会卡在鸡和蛋：调查要先知道意图才问得准，访谈要先有事实才问得准；把 agent 当接命令的执行者会让它在信息缺口处被动等待或机械照流程，拿不到真实最终意图（dayu [368]/[375] 错范围实例） | 在意图/范围澄清中按当前缺口交替调查与访谈，边查边问直到说得清最终意图与范围；agent 主动查、主动问，不把自己降为执行命令者 | 用户原话（本轮） |
| J-01-13 | 「边调查边访谈」落到 framing 边界：framing 取景时遇不清楚（最终意图/取景目的/机位框面拿不准）可直接向用户提问；事实缺口仍返回 `need light` 交调用方 investigate 补光后重拍——调查半场走 need light → investigate 回环，framing 仍守薄契约与 `allowed-tools: Read` | 禁止 framing 直接问用户时，取景拿不准只能报缺口或猜，拿不到用户现场纠偏机会（dayu [308]/[326]/[402]）；若让 framing 自行调 investigate 取证，职责变厚并打破 J-01-09 薄契约/Read，滑向通用 discovery | 取景意图/机位/框面拿不准时 framing 直接向用户提具体问题；事实缺口走 need light + gaps 交调用方补光后重拍 | 用户确认 R-01-13（本轮「OK」） |
| J-01-14 | 吸收 fore 三处做法的机制（同源）：framing 缺取景前「先定边界再逐项判」——不先定本轮 scope boundary 与不变量来源（curated baseline vs derived 现状），大范围/老代码会把跨模块事项与理论 refactor 吞进框，导致框膨胀、grill 发散、跨边界改动混入 | 无前置边界与基线来源时，取景会把 derived 现状当红线、把别的模块改动和理论 refactor 塞进框内（对照 grill-with-docs crossing sort、fence-walker curated/derived、code-deepen scope before scan） | 取景前先定 scope boundary 与 invariant 来源；按 YAGNI 只收边界内候选；边界外/跨边界项走 exclusions（reason + later home）或交 caller | 用户确认 R-01-15（本轮「OK」） |
| J-01-15 | scope boundary 与 baseline 事实进 framing 走 caller 供料薄契约：scope boundary 线索 + baseline curated 条目（职责/不负责/依赖/接缝/红线；derived 只作现状事实）走 `facts[]` 进入；framing 据此命名 boundary、只收边界内候选、invariants 只认 curated；缺边界依据/缺 curated 来源 → `need light + gaps[]`；保持 `allowed-tools: Read` 与 caller 供料，steer 侧 J-B01 baseline gate 继续负责读 baseline | framing 自读 baseline 会绑仓库布局并与 steer baseline gate 重复（J-B08）；caller 不供边界/curated 事实则 J-01-14 的失败照旧（现状当红线、框膨胀） | caller 以 facts[] 供 boundary + curated baseline；framing 据此定边界、invariants 只认 curated；缺则 need light，不自行读 baseline | 用户确认 R-01-16（本轮「A」） |
| J-01-16 | 快照硬契约承接 scope boundary 与 curated/derived 区分：快照头新增 `boundary: <module/slice | goal/non-goals | repro range>｜<source>`（按 lens 选形态，direct 用最小范围或 direct 标记）；完备性自检加两条：in-frame 每项须落在 boundary 内，跨边界/边界外项只进 exclusions（reason + later home）或交 caller；invariants 的 source 须标 curated baseline / approved contract，derived 现状不能作 invariant 来源；缺 boundary 依据或缺 curated 来源 → `need light + gaps[]` | boundary 只停在 workflow/reference 则不可观察：越界、缺边界、derived 现状冒充红线在产物上看不见（J-B07「读没读判据＝产物在不在」）；derived 当不变量会锁死当前实现、阻挡必要改动 | 快照显式带 boundary 与 curated 来源约束；自检不过拒拍或报缺口；下游与重拍 diff 可见本轮边界 | 用户确认 R-01-17（本轮「OK」） |
| J-01-17 | 取景流程按 scope-before-scan（YAGNI）+ 跨边界分流：定 lens 后、逐项过三准入判据前先命名 boundary；候选只从 caller facts 与边界内取，不先全量扫描、不列理论 refactor / 顺带改进；跨边界项分流——缺事实 → `need light + gaps[]`；边界/接缝归属决定 → 入 in-frame（填 rule hit）或承重分歧交 caller；其他模块改动 / 边界外 → exclusions（reason + later home）或交 caller；永不并入 in-frame；SKILL Workflow 加 Boundary first 步与判据，frame-rules.md 放 crossing table 细则 | 无前置 boundary 与候选门时先扫全量/列理论 refactor 会把边界外事项和顺带改进吞进 in-frame（J-01-14）；跨边界项无分流判据会被直接并入 in-frame 或静默丢弃（J-B03 孤儿） | 扫描/列候选前已有 boundary；跨边界项有固定去向（缺事实报缺口 / 归属决定入框或交 caller / 其他模块排除或交 caller） | 用户确认 R-01-18（本轮「OK」） |

## 1.1 沿用既有设计判断（来源为用户维护的权威源 v0.2；本轮重新萃取，待确认/修订）

| 编号 | 判断（一句话） | 失败机制 / 目标态 | 来源 |
|---|---|---|---|
| J-B01 | 取景不是给问题归类，是决定这轮把什么框进来、把什么留在框外且不许动 | 归类隐含「其他类关掉」、漏掉框外仍在只是不入镜；取景是选择 + 克制，两半都要 | v0.2 §4.12.1 |
| J-B02 | 机位（scene=uncertainty class）具有首要性非排他性；同一时刻声明本轮取哪个景、框外保护什么 | 把「首要性」读成「一次只定一棵树」会落入串行阶段坑（先需求后方案，需求全对代码跑偏） | v0.2 §4.12.1 / §4.13 |
| J-B03 | 划框三准入判据（会分叉 / 改契约 / 无默认值）；三栏两两不相交且并集＝景（完备性断言） | 无显式排除栏时 agent 要么塞进框内（图膨胀、grill 发散）要么静默丢弃（孤儿无主） | v0.2 §4.13；`frame-rules.md` |
| J-B04 | 重拍必须声明差异三要素（前后机位 / 触发事实+来源 / 已决项存废），不得静默换框；locked 不自动解锁 | 静默替换让已批准契约失去归属，与「locked 不得静默替换」同源 | v0.2 §4.12.1 / §5.8；`reframing.md` |
| J-B05 | 补光采用 pull：framing 报缺口（need light + 缺口类别），调用方调 investigate 补光后回来重拍；framing 不自己补光、不猜；取景框面/意图拿不准可按 J-01-13 定向碰撞用户 | 补光先于机位因果倒置；framing 自己补光破坏单一职责；猜补事实＝静默先验填充 | v0.2 §5.8；既有 SKILL；J-01-13 修订「不问用户」 |
| J-B06 | framing 独立成 skill：一动作两模式（初拍 / 重拍），框快照是可独立调用、留存、版本比对的资产 | 判据迭代与编排器耦合；产物不可独立复用/比对 | v0.2 §5.8 |
| J-B07 | 判据分层：冻结签名（输入/产物/快照契约）常驻 SKILL.md，可迭代判据外置 references；「读没读判据」由产物在不在保证（快照列要求 rule hit / source / later home） | 全塞 references 漏读一次就凭感觉划框；全塞 SKILL.md 每次改判据都要动内核且膨胀；空表即没读的可见痕迹 | v0.2 §4.12.2 |
| J-B08 | 归属切分：定义「怎么框」的留 framing；定义「谁拍板 / 什么不能碰 / 状态怎么记」的归 steer（治理规则不随行） | 治理混入 framing 会让它不独立；治理留在 steer 才能治理不失守 | v0.2 §5.8 |
| J-B09 | framing 边界：不访谈（grill）、不调查取证（investigate / bug-diagnose）、不拍板治理（steer 守护门）、不编码 | 越界会让 framing 变胖并抢下游职责 | v0.2 §5.8；既有 SKILL |

## 2. agent 推荐栏

| 编号 | 推荐（标【agent 推荐，非用户判断】） | 依据 | 备选（≤2） | 状态 |
|---|---|---|---|---|
| R-01-01 | framing 核心职责维持「取景定框原语」：选机位 + 划框三栏 + 景深，产出独立框快照；重拍带差异三要素；不做访谈/取证/拍板 | v0.2 §4.12.1 / §5.8 已裁决；dayu [267] 的失败是执行失守（快照退化、缺栏）而非定位失效；#48 多数问题在此定位内可修 | B：只划框（机位由调用方给定）；C：并入 steer 内部步骤，取消独立技能/独立资产 | 已确认 → J-01-03 |
| R-01-02 | 不认同流派：首要反模式是「任务归类 / 分类器」式取景（把景按对象类型归档套模板，而非按初始不确定性选机位、定死框内外）；「许愿池 / 全都要」为次要边界说明 | v0.2 §4.12.1「取景不是给问题归类」；dayu [267] 快照退化成两栏分类表；#48-2 机位路由 first-table-hit/信号重叠是归类化失守 | B：首要反模式为「许愿池 / 全都要」式取景；C：本轮无明确不认同流派 | 已确认 → J-01-04 |
| R-01-03 | need-light 门槛按「完成本轮划框所需的事实」判：选机位依据、准入判据所依赖的约束/来源、框内每项 goal/scope 所需事实缺失 → 返回 need light 并命名缺口类别；分类拿不准同样 need light | v0.2「事实先于机位」；dayu [267]/[326] 是否上线未知仍出快照并被用户纠正；#48-1 验收 | B：只在无法选机位时 need light，划框缺的事实靠默认/标假设；C：不设 need light，永远出快照并标待补光项 | 已确认 → J-01-05 |
| R-01-04 | 机位路由取消 first-table-hit：按本轮初始不确定性判主类，表只作索引；信号重叠时读机位指南 §1 逐项核，仍并列则选「不先消除它、其余讨论就建在错前提上」的先决不确定性（如行为不变→structure，行为要改→increment） | v0.2 §4.12.1 机位=初始不确定性类别、首要性非排他性；J-01-04 归类套模板是反模式；#48-2 迁移信号同时在 increment.md:18 / structure.md:11 / solution.md:18,26 | B：保留 first-table-hit，给表加显式顺序与互斥注脚；C：允许双机位快照（scene=structure+increment） | 已确认 → J-01-06 |
| R-01-05 | 重拍触发按「框面改变」判：新有源事实（补光或调用方/用户带来）使 lens 失效，或 scope / in-frame 集合、invariants、exclusions 发生实质变化 → 出 v<N+1> 并填差异三要素；新事实来源不限于补光，但必须是有源事实；换角度/主观重分类仍不触发 | steer 新契约 `STEER:26,56`（in-frame 变化=scope change 强制重拍）；dayu [375] 用户改交付范围后 [393] 无重拍、[402] 用户质问；#48-3；J-B04 不得静默换框 | B：只在补光新事实改变 lens 时重拍，scope 变化交调用方不进 framing 重拍；C：任何新事实/新范围/新排除都重拍（v+1），不论框面是否实质改变 | 已确认 → J-01-07 |
| R-01-06 | 快照格式按硬契约：SKILL.md 写死每栏字段必填（in-frame 每项 fork/goal/scope/rule hit/depth；invariants 每项 constraint/source/untouchable；exclusions 每项 item/reason/later home；重拍 diff 三要素），并在主文件放完备性自检（覆盖、两两不交、字段与来源齐全）；缺任一项 → 拒拍，重判或 return need light | v0.2 §4.12.2「读没读判据变成产物在不在」；dayu [267] 折叠两栏表缺 rule hit/source/later home；#48-4 验收（缺栏/缺来源拒拍） | B：主文件只留模板为推荐格式，完备性检查只在 references；C：极简快照（lens + 三栏文本），砍掉 rule hit/source/depth 逐项字段 | 已确认 → J-01-08 |
| R-01-07 | 调用接口用共享薄契约、调用方供料：SKILL.md 写死入参 `scene + facts[]`（每条 `fact｜source`；重拍加 old snapshot + 新事实）与出参 `Frame snapshot v<N>` 或 `need light: gaps[]`（每项 `gap class｜missing fact｜why it blocks framing`，缺口类别接机位指南 §2）；与 steer Actions（`scene + facts (+ old snapshot) → snapshot / need-light + gaps`）和 investigate 的 `gaps[]` 对齐。allowed-tools 保持 `Read`（不读 issue、不写工作项，由 steer 内联传），保留可主动调用 | #48-6、#50-3（三处 gaps 措辞未对齐、investigate 全程未被调用）；J-B02 steer 唯一写者；steer SKILL:43-44 动作表已写该形状；J-01-05 gaps 命名缺口类别 | B：steer 只传 `issue #N`/路径，framing 用 Bash/gh 自读旧快照与证据层（allowed-tools 扩为 Read, Bash）；C：维持现状不定义入参/出参结构，只补一句“facts 由调用方内联”，allowed-tools 仍 Read | 已确认 → J-01-09 |
| R-01-08 | 补光回环用 pull 模型、framing 只报缺口不补光：事实不足 → return need light + gaps[]，不自行调查、不问用户、不调用 investigate；调用方（steer 或独立调用者）按缺口调 investigate 补光后带新事实回 framing 重拍；framing 边界固定为不访谈、不取证、不拍板、不编码 | v0.2 §5.8 pull 模型；J-01-05 need-light 门槛与 J-01-09 gaps 契约；steer SKILL:43-44,51-52 动作表；dayu [267]/[156]-[258] 未补光就出框的失守；framing SKILL Boundaries | B：framing 直接调用 investigate 自动补光并重拍；C：facts 不足时 framing 直接向用户提问或自行搜索补齐 | 已否决（用户反馈「写死的不一定是对的，从实际合理角度思考」；改发 R-01-09） |
| R-01-09 | 补光回环按调用场景务实分层：① 缺口优先不写死取证禁令——framing 遇事实不足必须输出 `need light + gaps[]`，不把无来源猜测写进框；② 补光组织者随调用场景：被 steer 调用时由 steer 按缺口调 investigate 后回 framing 重拍；独立调用（无 steer）时允许 framing 依 gaps 做一次有界补光（读有源材料或调 investigate），补齐后重拍，补不到就停并留 gaps；③ 不写死「framing 永不碰取证」的绝对边界，但仍不问用户、不拍板 | 实际运行中 skill 是同一 agent 的指令、caller 不是独立进程；dayu 失守教训是缺事实仍出框（[267]/[326]）而失守不在「谁去拿事实」；独立调用若一律停住会让首次使用体验差（T-02 第一次使用效果差）；J-01-05/J-01-09 已定缺口与接口 | B：framing 遇缺口一律自己调 investigate 取证再重拍（不需要 caller 中转）；C：严格固定版——framing 永远只报缺口，独立调用也只能停住等补料，不在技能内做任何取证 | 已否决（「不问用户」条款被 J-01-10/13 推翻；独立补光部分并入 R-01-14） |
| R-01-10 | 「取景目标」分两层并串联：先确认任务最终意图（用户最终要拿到的交付物/范围，由调用方/用户碰撞确认后作为 framing 入参），再据此写本轮取景目的（这一轮取景/框表要回答的问题，framing 选机位前显式写出，拿不准或与用户意图有出入时与用户碰撞确认），然后定 lens 与划框 | 用户数据迁移例：不知最终意图（全新平台替换，不是存量迁移）就写不出正确取景目的；J-01-01 原始意图「先识别最终意图与工作范围」指向前置意图层；dayu [267]/[326] 业务前提未明就划框 | A：取景目标只指本轮问题（framing 内部写出，拿不准与用户碰撞）；B：取景目标只指任务最终意图（调用方前置确认传入，framing 不自确认） | 已确认 → J-01-11 |
| R-01-11 | framing 可与用户定向碰撞：在「任务最终意图 / 本轮取景目的 / 机位与框面拿不准 / 只有用户能答的关键事实缺口」时，可直接向用户提出具体问题（带推荐与取舍，一次一两问，不做 grill 式逐叉访谈）；用户答不了的转 need light + investigate | J-01-10 多碰撞原则 + J-01-11 两层取景目标；dayu 用户多次现场纠偏（[308]/[326]/[402]）说明用户在场能改错前提；grill 仍拥有深层分叉访谈 | B：framing 遇任何不确定都可与用户自由对话直到能取景（不区分问题类型）；C：窄碰撞——只就最终意图与本轮取景目的与用户碰撞，机位/框面/事实都不问用户 | 被 R-01-13 吸收（经 R-01-13 收口，边界以 J-01-13 为准） |
| R-01-12 | 在 steer 内、调 framing 之前加一轮轻量意图碰撞（不设独立前置技能）：steer 接手后先做 1–3 轮简单意图确认（最终交付物/范围/明确不做，带推荐），确认后的最终意图作为 framing 入参；framing 后 Intent gate 仍用快照复核范围，再进 grill | J-01-11 已定「最终意图先于取景」；steer J-01-05 定 Intent gate 在深谈前；steer J-01-06 定 steer 接手「意图/范围未框定」入口；dayu [368]/[375] 用户被迫纠正错范围；独立前置会与 steer 入口分工重叠 | A：独立前置轻访谈（进 steer 前由主 agent/独立小技能先聊 1–3 轮）；C：不加访谈，只靠 R-01-11 framing 碰撞 + steer Intent gate 复核 | 已否决（用户「暂时不加吧」：先调查还是先访谈是鸡和蛋，应边调查边访谈；改立 J-01-12） |
| R-01-13 | 「边调查边访谈」落到 framing 边界：framing 取景时遇不清楚（最终意图/取景目的/机位框面拿不准）可直接向用户提问；事实缺口仍返回 `need light` 交调用方 investigate 补光后重拍——「边调查边访谈」的调查半场通过 need light → investigate 回环完成，framing 仍守薄契约与 allowed-tools: Read | J-01-10/11 已确认 framing 可与用户碰撞、取景目标两层；J-01-12 边调查边访谈 + 伙伴原则；J-01-09 已确认薄契约与 allowed-tools Read；dayu 用户现场纠偏（[308]/[326]/[402]）说明直接问用户能改错前提 | A：边调查边访谈只在 steer/grill 层，framing 不直接问用户、缺意图也只能报缺口；C：framing 完全边查边问——事实缺口可自行调 investigate/读有源材料补光后重拍（需放宽 allowed-tools/薄契约，与 J-01-09 冲突） | 已确认 → J-01-13 |
| R-01-14 | 无 steer 的独立调用也沿用统一薄契约：framing 只报 `need light + gaps[]`，由调用方（把 framing 当步骤的 agent/用户）按缺口调 investigate 或补料后回 framing 重拍；framing 不自己调 investigate，保持 `allowed-tools: Read` | J-01-13 已确认事实缺口走 need light → investigate；J-01-09 已确认薄契约 + Read；R-01-09 中「不问用户」条款已被 J-01-10/13 推翻；skill 是同一 agent 的指令，调用方收到 need light 后可继续补光 | B：独立调用时允许 framing 依 gaps 做一次有界自补（读有源材料或调 investigate），补到重拍、补不到停（需放宽 allowed-tools/契约）；C：不分调用场景，framing 一律可自行有界补光后再重拍（去掉 caller 补光） | 挂起（待 P-09；用户先思考定位与 fore 参照物） |
| R-01-15 | 用户提出吸收三处 fore 做法的机制假设：三者共同防「取景缺少先定边界再逐项判」——不先定本轮 scope boundary 与不变量来源（curated baseline vs derived 现状），大范围/老代码会把跨模块事项与理论 refactor 吞进框内，导致框膨胀、grill 发散、跨边界改动混入 | grill-with-docs 的 scope boundary + crossing sort；fence-walker / fence-wright 的 curated/derived 分区；code-deepen 的 scope before scan（YAGNI）；framing 现行已有三准入/完备性/exclusions later home，缺的是边界前置 | B：三者各自防不同失败（boundary 防漂移 / baseline 防现状当红线 / YAGNI 防框膨胀）；C：它们分别是 grill / investigate / steer 的职责，framing 不应吸收 | 已确认 → J-01-14 |
| R-01-16 | scope boundary 与 baseline 事实走 caller 供料（薄契约内）：scope boundary 线索 + baseline curated 条目（职责/不负责/依赖/接缝/红线；derived 只作现状事实）都走 `facts[]` 进入 framing；framing 据此命名 boundary、只收边界内候选、invariants 只认 curated；缺边界依据/缺 curated 来源 → `need light + gaps[]`；保持 `allowed-tools: Read` 与 caller 供料，steer 侧 J-B01 baseline gate 继续负责读 baseline | J-01-14 已定取景前先定 boundary 与 invariant 来源；J-01-09 已确认薄契约 + caller 供料 + Read；J-B08 归属切分与 steer J-B01 baseline gate（治理留在 steer）；framing 不绑仓库布局，独立/非代码 lens 同一套 | B：framing 代码 lens 自读 `docs/architecture/baseline.md`（curated + global red lines），缺则停报缺口；非代码 lens 豁免；C：分层——steer 调用走 A（caller 供料），独立调用走 B（framing 自读 baseline） | 已确认 → J-01-15 |
| R-01-17 | 快照硬契约里落 scope boundary 与 curated/derived 区分：快照头新增 `boundary: <module/slice | goal/non-goals | repro range>｜<source>`（形态按 lens：代码 lens 用模块/切片，requirement 用 goal/non-goals，defect 用复现范围；direct 用最小范围或 `direct` 标记）；完备性自检加两条：① in-frame 每项须落在 boundary 内，跨边界/边界外项只进 exclusions（带 reason + later home）或交 caller；② invariants 的 source 必须标 curated baseline / approved contract，derived 现状不能作 invariant 来源；缺 boundary 依据或缺 curated 来源 → need light + gaps[] | J-01-08 已确认快照逐栏字段必填、缺项拒拍；J-01-14 已确认先定 boundary 与 invariant 来源、边界外走 exclusions；J-01-15 已确认 caller 以 facts[] 供 boundary + curated baseline、invariants 只认 curated；J-B07「读没读判据＝产物在不在」；对照 grill-with-docs crossing sort 与 fence-walker curated/derived 分区 | B：快照不加字段，boundary 只作 workflow/reference 前置要求（schema 不变、兼容；但边界不可审、缺边界/越界混入在产物上看不见，易退回旧行为）；C：boundary 只在输入侧 facts[] 校验使用、不写进快照（不扩 schema；但下游看不到本轮边界、重拍 diff 难说明范围变化，快照不自足） | 已确认 → J-01-16 |
| R-01-18 | 把「scope before scan（YAGNI）」与跨边界分流写成取景流程规则：定 lens 后、逐项过三准入判据前先命名 boundary；候选清单只从 caller facts 与边界内事项里取，不先全量扫描、不列理论 refactor / 顺带改进；跨边界项按表分流——缺事实 → need light + gap；边界/接缝归属决定 → 入 in-frame（填 rule hit）或承重分歧交 caller；其他模块改动 / 边界外 → exclusions（reason + later home）或交 caller；永不并入 in-frame。SKILL Workflow 加「Boundary first」步与一句判据，frame-rules.md 放 crossing table 细则 | J-01-14 已确认缺前置边界与 YAGNI 会框膨胀；J-01-15/16 已确认 boundary 由 caller facts[] 供料并写入快照硬契约；J-01-07 范围变化重拍；对照 grill-with-docs crossing sort 与 code-deepen 的 scope before scan（YAGNI） | B：只写进 frame-rules.md 作为原则，不改 SKILL Workflow（便宜；但主文件不写死步骤，执行仍可能先扫全量/先列候选）；C：不另加规则，只靠 boundary 字段 + 现有 exclusions 三栏约束（最简；但跨边界项如何分流无判据，易并进 in-frame） | 已确认 → J-01-17 |

## 3. 未成型

| 编号 | 环节 | 已压到的牌 | 现状 |
|---|---|---|---|
| U-01 | framing 与用户的交互边界（是否问用户 / 怎么碰撞） | 用户原话：「任何一个 agent 最重要的原则就是要多和用户进行碰撞，亦师亦友的伙伴才是 agent 该用的样子」；补充：「取景有问题也可以和用户进行碰撞后再决定取景」「取景之前 agent 是不是需要知道取景的目标是啥…… agent 至少需要深刻理解用户的意图」（数据迁移例）；已压出 J-01-11（取景目标两层）与 J-01-13（取景遇不清楚可直接向用户提问；事实缺口仍走 need light → investigate） | 已走出 → J-01-13 |
| U-02 | steer 前是否加一轮简单意图访谈 | 用户原话：「我开始有些犹豫 steer 之前要不要进行一轮简单的访谈让 agent 了解用户的最终意图」；后续用户否决：「暂时不加吧……先调查在访谈还是先访谈在调查……最好的就是边调查边访谈，有点像 grilling 的技能一样。需要就调查，不清楚就访谈……agent 是我的伙伴，不是一个接受命令的低级员工」 | 已走出 → J-01-12（R-01-12 已否决） |
| U-03 | framing 吸收 fore 局部相近做法：grill-with-docs 的 scope boundary、code-deepen 扫描前先 scope（YAGNI）、fence-walker / fence-wright 的边界与基线 | 用户原话：「我觉得需要吸收局部相近 grill-with-docs 的 scope boundary、code-deepen 扫描前先 scope（YAGNI）、fence-walker / fence-wright 的边界与基线，这是我的想法，你可以自己思考一下」；相关：J-01-03/04/06/09、J-B01/B08；已分析已有对应（三准入/完备性/exclusions later home/invariants source/lens by uncertainty/steer baseline gate）与待吸部分（取景前 scope boundary、curated vs derived baseline、scope-before-scan YAGNI） | 已走出 → J-01-14/15/16/17（吸收机制与落法均定） |

### 待盘问清单（frontier 挂起）

| 编号 | 挂起内容 | 等待的弹药 | 状态 |
|---|---|---|---|
| P-01 | framing 核心职责（现行 A vs 只划框 B vs 并入 steer C） | 材料已足（v0.2 §4.12.1/§5.8 + dayu [267] + #48） | locked → J-01-03（R-01-01 已确认） |
| P-02 | 参照目标（framing 希望像谁） | 材料回查 + 用户确认 | 已盘问：grill-with-docs（T-11 用户原话，与 steer 萃取一致） |
| P-03 | 不认同流派（是否为「任务归类/分类器」式取景） | 用户确认 | locked → J-01-04（R-01-02 已确认） |
| P-04 | need-light 门槛：只绑分类 vs 绑「能否完成划框」（#48-1） | 等 P-01（已解锁） | locked → J-01-05（R-01-03 已确认） |
| P-05 | 机位路由：first-table-hit 与信号重叠的裁决规则（#48-2） | 等 P-01（已解锁） | locked → J-01-06（R-01-04 已确认） |
| P-06 | 重拍触发：只认 lens 变化 vs scope / in-frame / 保护带变化（#48-3；与 steer 新契约对齐） | 等 P-01（已解锁） | locked → J-01-07（R-01-05 已确认） |
| P-07 | 快照格式约束力：逐栏自检与缺项拒拍（#48-4） | 等 P-01（已解锁） | locked → J-01-08（R-01-06 已确认） |
| P-08 | 调用接口：`facts[]` / `gaps[]` 形状、allowed-tools、model-invocation（#48-5/6、#50-3）；#48-5 已被 9ab9c28 修 | 等 P-01（已解锁）；#50 部分联动 | locked → J-01-09（R-01-07 已确认） |
| P-09 | 技能边界外延：补光回环中 framing 与 investigate/steer 的接口职责 | 等 P-01（已解锁）；U-01 已走出；J-01-13 已定事实缺口走 need light → caller investigate | parked（用户先思考 steer / framing / investigate 定位及与 fore 的对应参照物） |
| P-10 | 是否在 steer 之前加一轮简单意图访谈（A 独立前置 / B 并入 steer 首步、framing 前 / C 不加） | 用户本轮提出犹豫；J-01-11、steer Intent gate 位置、dayu [368]/[375] | locked → J-01-12（R-01-12 已否决；用户定为不设独立前置访谈，边调查边访谈） |
| P-11 | framing 吸收 fore 局部相近做法的机制与落法（scope boundary / scope-before-scan YAGNI / 边界与基线） | 用户提出想法；已对照 fore 正文与现行 framing references；机制已确认 J-01-14 | locked → J-01-14/15/16/17（机制与三处落法均已确认） |

## 4. 软肋

| 编号 | 触发位置 | 触发级别 | 翻译段确认状态 |
|---|---|---|---|
| — | — | — | — |

## 5. 矛盾登记

| 编号 | 旧说法 | 新说法 | 改口理由 | 机制支撑 | 旧说法去向 |
|---|---|---|---|---|---|
| C-01 | 现行 SKILL Boundaries「No asking the user (facts short → need light)」；J-B05 的「不问用户」；J-B09（沿用既有设计判断：framing 不访谈、不取证、不拍板） | 用户本轮：「任何一个 agent 最重要的原则就是要多和用户进行碰撞，亦师亦友的伙伴才是 agent 该用的样子」——「framing 不问用户」条款要改；J-01-13 已定：取景意图/机位/框面拿不准可直接问用户，事实缺口仍 need light + gaps，不做 grill 式深层访谈 | 多碰撞原则（J-01-10）＋边调查边访谈（J-01-12）；J-01-13 已确定边界与失败机制 | framing 不问用户时取景拿不准只能猜或报缺口（dayu [308]/[326]/[402]）；允许定向碰撞可现场纠偏，同时事实缺口仍经 need light 走 investigate，不抢 grill 深层访谈 | 保留 J-B09「不访谈（grill 式）、不取证、不拍板、不编码」；`No asking the user` 改为「框面/意图/取景目的拿不准可定向碰撞用户；事实缺口走 need light」；`scope boundary / baseline / YAGNI` 步骤接 J-01-14/15 |

## 6. 盲区画像栏

（暂无）