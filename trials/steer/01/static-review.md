# static review — steer / 01

> 日期：2026-12-22
> 核查对象：`skills/engineering/discover/steer/SKILL.md` + `references/work-item.md`
> 核查者：fresh-context 独立子代理，按 `coach/references/static-review-checklist.md` 四族逐条核查

## 第一轮（修订前）

### 族1 leading word

- 1.1 fail：Baseline gate 缺「加粗词 + 冒号 + 定义 + 失败对照」形式；Nouns 中 7 个术语未用加粗冒号定义；`load-bearing fork`、`in-frame`、`vetoable`、`locked`、`Fill light`、`Focus`、`guard gate`、`work item`、`evidence layer`、`slots`、`tracker`、`Matt tracker` 缺首次定义；指针未带节号。
- 1.2 pass。
- 1.3 fail：`load-bearing fork`、`in-frame`、`converged`、`vetoable` 缺可观察判据。
- 1.4 fail：同义词漂移 `re-frame` vs `re-shoot`、`snapshot` / `frame snapshot`；词义冲突 `scene`（原始问题 vs 机位槽位）缺改道句；无判据精确词同 1.3。

### 族2 启发式完整性

- 2.1 fail：Fill light、Other modules' internals、No authority、Locked overturned、Guard bands touched、labels mapping、local storage、controlled writes、restore/save、8-field backfill、authority confirmation 缺 why。
- 2.2 pass。
- 2.3 fail：SKILL.md:14 旧基调句为 no-op。
- 2.4 pass。

### 族3 判断归属

- 3.1 fail：Baseline gate、工作项两层/14 slots/8 fields、Matt tracker/comment/labels/`.scratch`/controlled writes、workflow step 1/6/8 shape/ready-for-agent、external write confirmation 缺 J/R 归属；`spec 01` 引用现行 SKILL 不是用户判断条目。
- 3.2 fail：通用先验（other modules internals、baseline 读取流程、role names/tracker config、tickets/issue status）与具体无来源项（comment header 串/Matt triage、label 串、`.scratch` 路径/header、chain-workflow 事实、shape 12-slot 契约）。
- 3.3 pass（软肋栏为空）。

### 族4 机制完备

- 4.1 fail：restore/save、Fill light、Fill slots/8 fields、authority confirmation、external writes、other modules internals、no authority、locked overturned、guard bands、comment header、label mapping、controlled writes、no-issue auto-create 缺失败机制/why。
- 4.2 pass。
- 4.3 fail：C-3 Fill light 机制丢失、C-4 静默收窄机制/目标态缺失、C-5 跳过访谈机制缺失；C-1/C-2/C-6 pass。

## 修订动作（第一轮后）

- SKILL.md：Nouns 改为加粗冒号定义，补全判据（in-frame/load-bearing fork/converged/vetoable）与 `scene` 改道句；Actions 指针带节；`re-frame` 统一为 `re-shoot`；各步骤/守护门补 why 与失败对照；新增 Scope belongs to user、entry split、Baseline gate 定义式；Stop 行补 why。
- references/work-item.md：新增 `## Definitions`（Work item / Evidence layer / Slot / Tracker / Matt tracker）；tracker/本地/受控写入/恢复规则补 why。
- specs/steer/extraction.md：新增 1.1 沿用既有设计判断 J-B01～J-B08，登记既有规则来源（v0.2 §4.6/§4.10.4/§4.13/§5.2/§5.4.1、architecture/issue-tracker/triage-labels、shape SKILL、#47）。
- specs/steer/01.md：来源补 J-B01～J-B08。

## 第二轮（修订后）

- 全过：否。
- 族1：1.1 fail — `Guard bands`/`Record`/`Baseline gate`/`Tracker`/`Matt tracker` 缺失败对照；`design tree`/`proxy default`/`conclusion layer` 缺引入；`Record` 指针指向非定义节；跨文件指针缺节号；1.3 fail — `high-impact`/`low-risk`/`ambiguous`/`deep discussion`/`serious forks` 无判据；1.4 fail — 类5 同义词漂移（`serious forks` vs `load-bearing fork`；proxy default vs autonomous 状态无映射）、类7 同阈值词。
- 族2：2.1 fail — Baseline gate、options ≥2、Guard bands、8 fields metadata、missing facts/authority stop、Never 项缺 why；2.2/2.3/2.4 pass。
- 族3：3.1/3.2 fail（核查者未获 extraction/spec，只按文本可见来源判；需回溯源互查）；3.3 无法判定。
- 族4：4.1 fail — L26/L32/L51/L56/L71/L91/L93/work-item L8/L54 缺失败机制；4.2 pass；4.3 无法判定（未获 spec）。

## 修订动作（第二轮后）

- SKILL.md：补 High-impact / low-risk / Ambiguous / Deep discussion / Proxy default 定义与判据；`Guard bands`/`Record`/`Design tree` 四件套补齐；Baseline gate 补 why 与 baseline 节号；options ≥2、8 fields metadata、Stop、Never 补 why；`serious forks` 统一为 `load-bearing forks`。
- work-item.md：新增 Conclusion layer 定义；Tracker/Matt tracker 补对照与来源节号；状态枚举补代理默认映射；shape/chain-workflow 指针带节号；轻量建档补 why。
- 回溯源互查：下一轮向独立核查者提供 `specs/steer/extraction.md` + `specs/steer/01.md`。

## 第三轮（回溯源互查）

- 族2/族4 全 pass（2.1–2.4、4.1–4.3）；族1 仅 L14 引入前提及 `lens`；族3 剩 6 项：
  - 3.1/3.2：`when unsure, treat it as high-impact` 无来源；`Options: ≥2` 及单选项/长菜单机制无来源；work-item「label cannot verify the work」无来源；work-item「Creation is lightweight... no full pipeline」无来源。
- 3.3 pass（软肋栏为空）。

### 修订（第三轮后）

- SKILL L14 改为 `The gate owns confirmed intent and scope; grill owns the questions.`；删除「when unsure, treat it as high-impact」。
- extraction.md 增 J-B09（Guard gate 推荐形态 ≥2 选项）、J-B10（issue 状态/标签不替代验证验收）、J-B11（轻量建 issue 不重跑全流程）；spec 来源范围同步到 J-B11。

## 第四轮（全量确认）

- 全过：**是**；fail 条目清单：无。
- 族1 1.1–1.4 全 pass（28 个术语四件套齐；`scene` 改道；同义词/判据齐）。
- 族2 2.1–2.4 全 pass（启发式三件套、Workflow 顺序链合法性、no-op、否定配正向）。
- 族3 3.1–3.3 全 pass（协议点均映射到 J-01-* / J-B01–B11 / C-01；无通用填充；软肋栏为空）。
- 族4 4.1–4.3 全 pass（每条规则带机制；目标态可观察；C-1..C-6 机制在文本中存活）。