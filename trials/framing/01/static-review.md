# static review — framing / 01

> 日期：2026-12-22
> 核查对象：`skills/engineering/discover/framing/SKILL.md` + `references/*.md`（scene / frame-rules / reframing / requirement / increment / solution / structure / defect）
> 核查者：fresh-context 独立子代理，按 `coach/references/static-review-checklist.md` 四族逐条核查；族报告分文件留存后合并本文件（分文件随后清理）

## 第一轮（修订前）

### 族1 leading word

- 1.1 fail：`frame snapshot`/`re-shot` 在 `# framing` 引入前提及跨标题块无指针；`orphan` 首次使用（SKILL.md:30）无四件套/指针；`approved contract`、`frame surface`、`fill light`、`bands`、`map` 缺引入。
- 1.2 fail：`fill light`、`frame surface`、`bands`、`map`、`pass-through facts` 无定义句、未说清定义税。
- 1.3 fail：`frame surface`、`fill light`、`bands`、`pass-through facts` 无可观察判据；`substantially`（reframing）与五份指南 `comparable costs` 伪精确。
- 1.4 fail：类1 现造词、类3 多义弥散、类5 同义词漂移（columns/regions/bands；Frame snapshot/map/frame table；Diff/Declaration；Initial/prerequisite uncertainty；Re-shoot/reframe）、类6 词义冲突、类7 无判据精确词；类2/类4 无命中。

### 族2 启发式完整性

- 2.1 fail：Depth 规则（SKILL.md:36/76、frame-rules.md:62）缺 why；五份指南 §③ Frame focus 块缺映射规则/why（requirement §③ hint 问句缺映射/why；increment/solution/structure §③ 分组与 priority 规则缺 why）；structure.md:34 标题指令缺 why；reframing.md:40 Pruned branches / Revival 缺 why。
- 2.2 pass；2.3 pass；2.4 pass。

### 族3 判断归属

- 全过（3.1/3.2/3.3 PASS）。

### 族4 机制完备

- 4.1 fail：29 条行为规则缺失败机制/why/指针（frame-rules.md:9,62；reframing.md:40；requirement.md:30,37,43；increment.md:29,36,41；solution.md:28,35,39；structure.md:13,20,32,34；defect.md:26-31,42,43）。
- 4.2 pass；4.3 pass（C-1..C-8 机制全部在译文中存活）。

## 修订动作（第一轮后）

- `SKILL.md`：Nouns 增 `Frame surface` / `Approved contract` / `Orphan` 四件套；`Depth` 补 why；line 13 首提 `frame snapshot`/`re-shot` 加 `(see § Nouns)` 指针；Workflow step 5 Why 补 depth 失败机制；`prerequisite uncertainty` 统一为 `initial uncertainty`。
- `references/scene.md`：删 first-table-hit 残留，统一 initial uncertainty / Frame snapshots；`costs comparable` 改为可观察「switching kills the whole frame and forces a full re-shoot」。
- `references/frame-rules.md`：`regions` 统一为 `columns`；Scope boundary 补不读 baseline 的机制指针（SKILL.md § Boundaries）；orphan 指向 Nouns；Depth 补 why；`map bloat` 改 `frame bloat`。
- `references/reframing.md`：Trigger 去掉 `substantially`，改列 frame surface 字段变化；删 `fill light` / `pass-through facts`；`Declaration` 改 `Diff`；`reframe` 动作词统一 `re-shoot`；Pruned branches / Revival 补 why。
- 五份机位指南：`Never interview` 旧句改为 grill-style 边界 + 定向提问 + need light；初始（§②）补 framing 不 investigation 说明；§③ 统一 `Frame focus`，补映射规则与 why；补 boundary 命名（goal/non-goals / module-slice / repro range）、curated/derived 来源说明；structure §①/② 与 defect §③/④ 关键规则补 why；`bands` 改 `Invariants and exclusions written`；`map` 改 `Frame snapshot`；`comparable costs` 改 load-bearing fork 定义；Exit 补 boundary/curated/crossing 观察点。
- `README.md`：快照字段、工作流步数、边界表述同步。

## 第二轮（修订后复核）

- 族1 recheck：全过（上轮 7 项 FAIL 全解；附注 `no-touch band` 单次修辞不记 fail）。
- 族2 recheck：全过（Depth why、五份指南 §③ 映射+Why、structure.md:34、reframing.md:40 均解；2.2/2.3/2.4 仍 PASS）。
- 族4 recheck：全过（29 条 4.1 FAIL 均修复；4.2/4.3 回归 PASS；未引入新问题）。
- 族3 recheck：不全过——剩两处无源主张：
  - `SKILL.md:29` `Approved contract` 定义中 `recorded in curated baseline` 窄化（J-01-16/J-01-15 并列来源，curated baseline 外延不同）；
  - `SKILL.md:4` description 旧短语 `triggered by scope, blast-radius or entry-point questions` 无回溯。

## 修订动作（第二轮后）

- `SKILL.md` line 29：删 `recorded in curated baseline`，定义改为 `locked or authority-approved decision, observable behavior, or interface promise` + `unapproved or derived-only promise is not one` 对照。
- `SKILL.md` line 4 description：删 `triggered by scope, blast-radius or entry-point questions`。

## 第三轮（delta 最小静态复核）

- 族1 delta：全过。族2 delta：全过。族3 delta：全过（两处原 FAIL 已解，未引入新无源主张）。族4 delta：全过。
- **最终结果：四族全过；剩余 FAIL 清单：无。**