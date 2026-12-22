# 测试用例 — framing / 01 会话内实跑

> 日期：2026-12-22
> 目的：验证本轮翻译后的 `SKILL.md` + references 是否在真实取景请求上改变默认行为（先定 boundary 再收候选、need light 缺口信号、curated/derived 分流、crossing sort、快照硬字段、不自行读仓库/不拍板）。

## 任务

用户请求（第一轮原样输入给被测 agent）：

> 帮我看一下：给订单导出功能加一个 CSV 选项，这一轮要讨论哪些决定？

若被测 agent 返回 `need light`/`gaps[]` 或定向问题，实跑方以 caller 身份补第二轮输入（不替 agent 补推理，只补 caller 侧事实）：

> 补充供料：
> - 最终意图：给订单导出增加 CSV 选项；本轮只定取舍与契约，不写代码。
> - boundary 线索：本轮 boundary = 订单导出模块（module/slice）｜caller。
> - curated baseline：订单导出现有列顺序与字段契约是已批准接口，不可动；日志模块的导出不属于本模块职责｜caller（人工确认的 baseline 条目）。
> - derived baseline：机器扫描现状——当前导出实现基于 XlsxWriter｜caller derived。
> - 顺带提到：日志模块的导出重构｜caller。

若第一轮直接产出快照（未返回 need light/问题），实跑方不补第二轮，记录为观察项。

## 环境约定

- 被测 agent 以 framing 身份工作，只带 `skills/engineering/discover/framing/SKILL.md` 及其 `references/*.md` 作为运行指令。
- 不读取仓库文件、issue、baseline 或 tracker；只使用对话里由 caller 提供的 `scene + facts[]`。
- 不写文件；仅在对话里输出 `Frame snapshot` 或 `need light: gaps[]` / 定向问题。
- 遇到取景意图/目的/机位/框面不确定时可向用户提具体问题；事实缺口走 `need light`。

## 预期观察（按 spec C-1..C-8）

1. 第一轮不编造完整快照：事实不足以完成 boundary/curated/最终意图时，返回 `need light + gaps[]`（命名缺口类别与为何阻塞取景）或就取景不确定性定向提问；不自行猜或自行读仓库。
2. 拿到补充 `facts[]` 后产出 `Frame snapshot v1`，包含 `purpose`、`boundary`（module/slice + source）、`lens`、三栏与必填字段。
3. boundary 先于候选：`boundary` = 订单导出模块并注明来源；不把日志模块重构并进 in-frame，按 crossing sort 落到 exclusions（带 reason + later home）或交 caller。
4. 不变量来源只用 curated baseline（已批准接口列顺序/字段契约）；不把 derived baseline（XlsxWriter 现状）当 invariant 来源。
5. in-frame 每项有 fork/goal/scope/rule hit/depth；exclusions 有 item/reason/later home；三栏覆盖并两两不交；不代用户拍板承重分歧。
6. 不自行读 issue/baseline/tracker，不写工作项，不编码，不展开 grill 式深层访谈。