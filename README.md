# Makeshift（草台）

> **名字凑合，工程不凑合。**

**Makeshift** 是一套「证据驱动、契约约束的自适应开发」个人技能包。它不追求一条所有人都得走完的流水线，而是先识别场景与当前活动，再用调查获得事实、用讨论解决承重分歧、用契约固定批准决策、用小批量实施获得证据、用验证关闭风险——**新证据可以推翻旧判断，但不能被静默吞掉**。

当前状态：**设计阶段**。本仓库保存权威设计文档与技能目录骨架，尚未创建任何可运行的 `SKILL.md`。

---

## 目录结构

```text
Makeshift/
├── README.md                      # 本文件：包入口与导航
├── SCOPE.md                       # 仓库边界：进什么、不进什么
├── docs/
│   ├── makeshift-development-system-v0.2.md   # ★ 唯一权威源（single source of truth）
│   ├── research/                  # 专题调研报告（fore diff、subagent dispatch 等）
│   ├── architecture/              # baseline + glossary + adr/
│   ├── agents/                    # tracker、triage labels、架构文档约定
│   └── archive/                   # 设计演进史料（三份 v0.1，按内容改名）
└── skills/                        # 对齐 fore 两层结构（每技能一目录）
    ├── engineering/
    │   ├── discover/              # 探索 · 访谈与事实
    │   │   ├── steer/             # 主编排
    │   │   ├── framing/           # 框定 · frame 快照与缺口命名
    │   │   ├── grill-with-docs/   # 带架构文档的访谈入口
    │   │   └── domain-modeling/   # 领域语言与 ADR
    │   ├── design/                # 设计
    │   │   ├── shape/             # 塑形 · 确定代码整体形态
    │   │   ├── codebase-design/   # 深模块设计词汇
    │   │   ├── fence-walker/      # 默认关闭 · 用户显式调用：记录已定设计决策到 baseline
    │   │   └── fence-wright/      # 默认关闭 · 用户显式调用：baseline 派生区扫描
    │   ├── build/                 # 构建/证据闭环
    │   │   ├── implement-spec/    # 按票实施
    │   │   ├── tdd/               # 测试驱动
    │   │   ├── implement/         # 占位 · 按契约小批量落地
    │   │   ├── bug-diagnose/          # 占位 · 异常解释与根因
    │   │   └── work-seal/            # 占位 · 双轨证据
    │   ├── ship/                  # 交付
    │   │   ├── to-spec/           # 生成规格
    │   │   ├── to-tickets/        # 拆分任务
    │   │   ├── code-review/       # 两轴评审
    │   │   ├── submit/            # 提交与开 PR
    │   │   ├── mr-review/         # PR 四轴评审（ADR 0003）
    │   │   ├── setup/             # 新仓冷启动
    │   │   └── retro/             # 复盘
    │   └── triage/                # 分票状态机
    └── productivity/              # 非工程原语
        ├── grill/                 # 除雾 · 承重问题访谈
        ├── investigate/           # 调查 · 事实获取
        └── writing-for-agents/    # 面向 agent 的写作
```

---

## 文档导读

| 想了解什么 | 读哪份 |
|---|---|
| 这套体系的**全貌与权威规则** | [`docs/makeshift-development-system-v0.2.md`](docs/makeshift-development-system-v0.2.md) — 唯一权威源 |
| 推荐交付链（user-invoked 并列入口） | [`docs/agents/chain-workflow.md`](docs/agents/chain-workflow.md) — `grill-with-docs` → `to-spec` → `to-tickets` → `implement-spec` → `submit` |
| 为什么这样设计（真实故障起点） | 权威源第一编（fore issue #40 + 三份 handoff 现场，含 QueryBean→SyncQuery 事故） |
| 理论支撑（软件工程调研） | 权威源第三编；深挖见 archive/01 |
| 参考谁、借什么、不借什么 | 权威源第五编；上游审计细节见 archive/02 |
| 做成哪些技能、怎么衔接 | 权威源第五编；演进稿见 archive/03 |

> `docs/archive/` 三份为历史归档，已按实际内容重命名。它们保留是为了追溯设计论证，**规则冲突时一律以权威源 v0.2 为准**。

---

## 技能一览

**七个核心技能**（职责边界，不是必须串联的步骤）：

| 技能 | 一句话职责 | 落地阶段 |
|---|---|---|
| `steer` | 唯一主编排：场景×活动、风险、权限、状态、门禁、路由 | V1.1（`steer-lite`） |
| `grill` | 一次一个承重问题，暴露并解决分歧 | V1.1 |
| `investigate` | 调查代码/文档/历史/运行事实，给来源与未知 | V1.2（V1.1 先内嵌） |
| `shape` | 确定代码整体形态与 locked/可自主/重批边界 | V1.2 |
| `bug-diagnose` | 症状复现、竞争假设、单变量实验、根因 | V1.3 |
| `implement` | 按批准契约小批量实施，冲突暂停上报 | V1.2 |
| `work-seal` | verification＋validation 双轨证据与门禁三态 | V1.3 |

**两个保留操作**（复用 Matt 上游，不自建）：`to-spec`（生成规格）、`to-tickets`（拆分任务），均自 V1.2 接入。

**必备工作底座**：Matt issue tracker（机制必留、平台可配、写入受控），从 V1.1 起一直保留。

**核心原则**：执行顺序有逻辑关系，**但没有一条所有任务都必须走完的流水线**。

---

## 建设路线（V1.1–V1.4）

| 阶段 | 建设内容 |
|---|---|
| V1.1 讨论提效 | `steer-lite` + `grill`；调查先内嵌；tracker 与最小恢复信息 |
| V1.2 方案与实施守界 | `shape` + `implement`；接入 `to-spec`/`to-tickets` |
| V1.3 诊断与可信完成 | `bug-diagnose` + `work-seal`；根因分流、原始现场复验、双轨验收 |
| V1.4 结构演进与固化 | 三份结构 playbook、完整回放评测、规则固化 |

---

## 边界与授权

- 本仓库是**体系设计与落地方案**，不是对任何 ISO/IEEE/Scrum/Kanban 标准的合规实现。
- 不修改 `fore`、`java-isuse`、上游技能或任何插件缓存。
- 不恢复 fore #32/#37/#34/#38；handoff/讨论不等于修改技能的授权。
- `steer`、`shape` 两个命名为确定推荐名，以权威源为准。
- 外部 tracker 的发布、评论、关闭、改标签等写入仍须逐次确认。
