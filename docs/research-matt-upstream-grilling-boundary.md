# 调研：mattpocock/skills 上游 grilling 技能的 vertical / horizontal scope boundary 机制

日期：2026-12-16

## 结论

**上游从未存在 vertical / horizontal scope boundary 机制**（horizontal 模块边界 + architecture baseline gate、vertical 管理决策 / pending precondition）。固定提交版与 main 最新版都没有，全部 17 个提交的历史中也查不到引入又删除的痕迹。

## 证据

### 1. 固定提交 5863806dd4e15c63174bee4e7515a4256792ecfa 版

- URL: https://raw.githubusercontent.com/mattpocock/skills/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/productivity/grilling/SKILL.md
- grep `vertical|horizontal|baseline|module boundary|management decision|pending precondition`：0 命中
- 内容：design tree / frontier / rounds / 问题格式（❓ Q1 ➡️ 推荐）/ "yes 接受推荐答案" / 事实派 sub-agent / 确认收口。与本地译文 `/home/zxg/workspace/wxitzxg/Makeshift/skills/grill/reference/matt-grilling-原版中文翻译.md` 一致。

### 2. main 最新版（2026-12-16 抓取）

- URL: https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/grilling/SKILL.md
- 同样 0 命中上述关键词。

### 3. 两版 diff（仅两处，均与 boundary 无关）

- 固定提交版有 "Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now."——main 版已删除（对应提交 #1553 反向：main 停止在 sub-agent 探索期间继续提问）。
- main 版结尾句多了 "every fact looked up"（提交 #1574）。

### 4. 完整提交历史（共 17 个提交，2026-05-31 至 2026-12-09）

- URL: https://api.github.com/repos/mattpocock/skills/commits?path=skills/productivity/grilling/SKILL.md
- 提交信息全部为格式化（emoji/加粗/HR）、措辞（yes wording）、sub-agent（fresh context window、stop asking while exploring）、收口（confirmation gate、every fact looked up）类改动。**无任何提交涉及 vertical / horizontal / baseline / module boundary / management decision / pending precondition**，不存在"引入又删除"。

## 备注

- raw.githubusercontent.com 对 WebFetch 不可达，改用 `curl` 抓取，内容完整。
- vertical / horizontal scope boundary 是 Makeshift 本地 `grill` 技能的自行设计，不是上游原版特性。
