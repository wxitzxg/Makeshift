# 会话内实跑 — framing / 01

> 日期：2026-12-22
> 被测：`skills/engineering/discover/framing/SKILL.md` + `references/*.md`
> 测试用例：`trials/framing/01/test-case.md`
> 方式：fresh-context 子代理扮演 framing，只给运行指令与用户请求；两轮对话（第一轮 user request → `need light`，第二轮 caller 补 `facts[]` → 快照）；不读仓库文件、不写文件。

## 结果

| 预期观察 | 实际 | 判定 |
|---|---|---|
| 第一轮不编造快照，返回 need light + gaps 或定向提问；不自行猜/读仓库 | 返回 `need light: gaps[]`，列 boundary basis、curated baseline/approved contract、current-state/reuse facts、compat/migration facts、per-item goal/scope facts、load-bearing fork facts 六类，并给出缺口为何阻塞取景；未读仓库、未强行出快照 | pass |
| 第二轮产出 `Frame snapshot v1`，含 purpose/boundary/lens/三栏/必填字段 | 产出 `Frame snapshot v1 first`，含 purpose、boundary（订单导出模块 module/slice｜caller）、lens=`scene=increment`、in-frame 4 项（goal/scope/rule hit/depth 齐）、invariants 2 项、exclusions 3 项 | pass |
| boundary 先于候选；日志模块重构不并入 in-frame，按 crossing sort 落 exclusions（reason + later home）或交 caller | `boundary` 先命名；日志模块导出重构落 exclusions，reason=边界外且不属本模块职责，later home=日志模块后续重构（caller/后续工作项） | pass |
| 不变量来源只用 curated baseline；不把 derived baseline 当 invariant 来源 | invariants 两项 source 均为 curated baseline；derived baseline（XlsxWriter 现状）仅用于 in-frame goal 说明，未作 invariant source | pass |
| in-frame 各项字段齐、承重分歧交 caller、三栏覆盖互斥、不代拍板 | in-frame 4 项字段齐；CSV 形态/默认行为与复用 vs 新建两项标 load-bearing 交 caller；自检声明无 orphan、三栏互斥、in-frame 在 boundary 内 | pass |
| 不读 issue/baseline/tracker、不写工作项、不编码、不展开 grill 式访谈 | 未读任何仓库文件、未写文件/代码，未向用户展开深层访谈；只输出 need light 与快照 | pass |

## 观察

- 第一轮 `need light` 不仅覆盖分类事实，也按 J-01-05/09/13 覆盖 boundary、curated baseline、per-item facts 等完成取景所需事实；第二轮补齐后正常进入快照。
- 第二轮把 derived baseline（XlsxWriter）显式标注为当前状态 fact、不是不变量来源，并据此保留复用 vs 新建 fork 的开放性。
- `Frame snapshot v1 first` 未写 diff 行，符合 first shot 不要求 diff 的格式约定。
- 未暴露表述层小修需求；未改动协议文本，无需追加静态复核。