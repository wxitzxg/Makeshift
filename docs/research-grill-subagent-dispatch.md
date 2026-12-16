# 调研：技能（SKILL.md，插件分发）在执行中派 subagent 调用另一技能的平台支持

日期：2026-12-16。来源：官方文档（code.claude.com）+ fore 仓库源码实证。查不到的如实标注「未查到」。

## 1. `allowed-tools` 的取值与 subagent 派发工具名

**结论：派发 subagent 的工具当前叫 `Agent`（2.1.63 起由 `Task` 改名，`Task(...)` 仍作为别名兼容）。`allowed-tools` 里写 `Agent` 合法（裸工具名，与其他工具同规则）。**

- 官方 frontmatter 参考：字段为 `allowed-tools`，"Accepts a space- or comma-separated string, or a YAML list"，示例为裸工具名（`allowed-tools: Read Grep`）或模式（`Bash(git add *)`）。支持 `${CLAUDE_SKILL_DIR}` / `${CLAUDE_PROJECT_DIR}`（插件技能为 `${CLAUDE_PLUGIN_ROOT}` / `${CLAUDE_PLUGIN_DATA}`）在 Bash 规则中替换。
  来源：https://code.claude.com/docs/en/skills.md （frontmatter reference + "Pre-approve tools for a skill"）
- 工具改名："In version 2.1.63, the Task tool was renamed to Agent. Existing `Task(...)` references in settings and agent definitions still work as aliases."
  来源：https://code.claude.com/docs/en/sub-agents.md
- `Agent(子agent名)` 语法官方只在 deny 规则 / `--disallowedTools` 语境明确给出（`Agent(subagent-name)`、`Agent(Explore)`）；在 `allowed-tools`（allow 侧）写 `Agent(name)` 未在文档中出现，allow 侧文档示例均为裸名。稳妥写法：裸 `Agent`。`Agent(description: ...)` 这种写法：未查到官方支持。
- 注意：skills.md 页面未提及 Task/Agent 工具；技能内派 subagent 官方推荐路径其实是 frontmatter 的 `context: fork` + `agent` 字段（fork 子上下文并指定 subagent 类型），而非在 allowed-tools 里放 Agent。
  来源：https://code.claude.com/docs/en/skills.md

## 2. subagent 能否再调用 Skill 工具（如 investigate）

**结论：能。`Skill` 在 subagent 默认保留工具列表中；subagent 可通过 Skill 工具调用未预载的 project/user/plugin 技能。**

- 默认继承规则："Subagents inherit the built-in tools and MCP tools available in the main conversation, narrowed by two filters."（第一层固定剔除列表；第二层针对默认的后台 subagent 收缩到固定集合。）
- 后台 subagent（默认形态）保留集合明确包含 `Skill`，原文："It also keeps `Read`, `Grep`, `Glob`, `LSP`, `Bash`, ..., `Skill`, `ToolSearch`, ..."
- 明确授权："Subagents can still invoke unlisted project, user, and plugin skills through the Skill tool"；要完全禁止则在 `tools` 中省略 `Skill` 或加入 `disallowedTools`。
- 嵌套：默认允许 subagent 再派 subagent，最多主会话下 3 层（`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` 可调）；到深度上限时 `Agent` 工具被剔除。
- 预载方式：subagent 定义的 `skills:` 字段可把技能全文注入上下文（最多 32 个；`disable-model-invocation: true` 的技能不可预载）。
  来源：https://code.claude.com/docs/en/sub-agents.md

## 3. `allowed-tools` 的实际约束力

**结论：它只是权限预批准（免提示），不是硬限制。硬限制用 `disallowed-tools`。**

- "When you or Claude invoke a skill, its `allowed-tools` field lets Claude use the listed tools without prompting you for approval." 且 "Unlisted tools: Claude can still call tools that aren't listed, under your permission settings."；主会话中授权在调用技能的 turn 结束后清除。
- `disallowed-tools` 才是硬限制："Tools removed from Claude's available pool while this skill is active"，规则同 deny。
- 例外/覆盖：组织设置 `allowManagedPermissionRulesOnly` 会使 project/personal 技能的 `allowed-tools` 被忽略（v2.1.282+）；MCP 来源技能忽略该字段；技能 frontmatter 声明 `hooks` 且开启 `strictPluginOnlyCustomization` 时失去预批准。
- 安全注意："Claude Code applies a project skill's `allowed-tools` even in a `-p` run in a folder you've never trusted."（审查入库技能的 allowed-tools）
- 官方文档中的用例：内置示例 `commit`（`Bash(git add *)` 等）与 `render-chart`（`${CLAUDE_SKILL_DIR}` 脚本）。第三方插件技能使用清单：未查到（文档未列出）。
  来源：https://code.claude.com/docs/en/skills.md

## 4. fore 仓库实证

**结论：fore 全仓库（所有 `skills/*/SKILL.md` 及其他 md/json/yaml）没有任何一处使用 `allowed-tools`（大小写不敏感 grep，仅命中散文里的 "allowed dependencies"）。所有「skill 派 subagent」和「调另一技能」的先例都是纯散文指令，依赖默认权限设置，不用 frontmatter 授权。**

具体先例（路径:行）：

- **skill 内派 subagent 调另一技能（与本调研问题同构，最直接先例）**
  - `fore/skills/engineering/wayfinder/SKILL.md:83`："- **Research** (AFK): ... Resolved by a subagent that calls the Skill tool with \"research\"."
  - `fore/skills/engineering/wayfinder/SKILL.md:130`："5. **Fire the research subagents.** For each `research` ticket ... spin up a subagent with a fresh context window that calls the Skill tool with \"research\" to resolve it in parallel"
- **skill 内并行派两个 subagent**
  - `fore/skills/engineering/code-review/SKILL.md:11`："Both axes run as **parallel sub-agents** so they don't pollute each other's context"；`:58` "### 4. Spawn both sub-agents in parallel"；`:60` "Issue both sub-agent calls together, in the foreground"
- **skill 内（inline）直接调 Skill 工具调其他技能**
  - `fore/skills/engineering/grill-with-docs/SKILL.md:13`："call the Skill tool three times: once for \"grilling\", once for \"domain-modeling\", and once for \"fence-walker\"."
  - `fore/skills/engineering/wayfinder/SKILL.md:85,139`："Always call the Skill tool twice, for \"grilling\" and \"domain-modeling\"."
  - `fore/skills/engineering/implement-spec/SKILL.md:47`："call the Skill tool with `code-review` on the integration branch. Fix all issues ... in a single **implementer subagent**."（subagent 内再调技能）
- **事实取证派 subagent（grilling 的取证原则）**
  - `fore/skills/productivity/grilling/SKILL.md:22`："When a question needs a fact from the environment ..., dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself."
- **research 技能本身要求以 background agent 方式运行**
  - `fore/skills/engineering/research/SKILL.md:5-9`："Spin up a **background agent** to do the research, so you keep working while it reads. Start it with a fresh context window."
- **大规模 subagent 编排**
  - `fore/skills/engineering/implement-spec/SKILL.md:15-45`（implementer/merger subagent、context pointer 约定）；`fore/skills/in-progress/chief-of-staff/SKILL.md:18-24`（"All work should be done in subagents. Protect your context window."）

即：fore 的惯例是 frontmatter 只留 `name` + `description`，派发行为全部写在正文里；不通过 `allowed-tools` 预批准 `Agent`/`Skill`。

## 5. 版本注意（2026-12）

- 当前推荐写法：**`Agent`**。`Task` 为 2.1.63 起保留的别名（settings 和 agent 定义中的 `Task(...)` 仍可用），新写的内容一律用 `Agent`。
  来源：https://code.claude.com/docs/en/sub-agents.md

## 对本仓 grill 技能的落地含义（综合判断）

1. 平台层面开箱即支持：技能正文指令「派 subagent，让其在 fresh context 里用 Skill 工具调 investigate」不需要任何 frontmatter 改动；`Skill` 是 subagent 默认保留工具。
2. 若想让该派发免权限提示，可加 `allowed-tools: Agent`（仅为预批准，非必须、非限制）；fore 仓库全部技能都没加，保持散文指令即可与 fore 惯例一致。
3. 若需 fork 式上下文（技能内容注入指定 subagent），官方另一路径是 `context: fork` + `agent` 字段（skills.md）。
