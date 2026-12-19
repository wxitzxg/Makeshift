# ADR 0003: MR 审查技能独立立项，verify 挂起，OCR 仅参照

Date: 2026-12-19 · Status: accepted

## Context

grill-with-docs 会话（2026-12-19，#36）核对主链条（grill-with-docs → to-spec → to-tickets → implement-spec）时确认：链内代码检查不缺位——implement-spec step 7 已自动在 integration branch 上运行 code-review（双轴、全量 diff）。链条真正的缺位是 submit 之后：PR 开出后没有任何评审环节。用户提出参照 fore:mr-gate 与 alibaba/open-code-review（OCR）设计一个 MR 审查技能。

verify 的处置随设计裁决：其完成验收门禁职责（三态/双轨证据）暂无排期，主流程在可预见的时期内无完成验收门禁——该风险经用户显式接受。

## Decision

1. **verify 挂起**：保持占位 README，优先级降低；#36 的可选消费接口行降为 V1.3 落地备忘（措辞届时按权威源校对）。不改 code-review 本体，ADR 0002 维持不变。
2. **新 MR 审查技能**（user-invoked，无自动触发），定位为 submit 后的独立评审槽位，不占 verify 职责、无三态门禁语义。已裁定的接缝决策：
   - **报告形态**：裁决式（报告首行给出 Request changes / Approve 结论），效力为建议——不阻断、不替代人工收口。
   - **评审范围**：diff + PR 元数据（描述完整性、关联 issue、pipeline、conflict）。
   - **baseline 硬门禁**：无 `docs/architecture/baseline.md` 拒审，与 fore 全系技能纪律一致。保留意见：对 thin-baseline 仓库该门禁收益暂未显现，待更多真实案例后重开评估。
   - **评审轴**：沿用 mr-gate 四轴（架构与放置 / 设计与复用 / 正确性与测试 / 意图与范围；轴④意图源为 spec + tickets + 关联 issue）。
   - **发现分级与核实**：blocking / should-fix / nit；blocking 逐条送独立 verifier 核实（CONFIRMED / REJECTED / DOWNGRADE），仅核实后的 blocking 撑起 Request changes；should-fix 与 nit 归组为 follow-up issue，不核实。
   - **OCR 仅参照、不集成**：不引入 `ocr` 二进制依赖。原因：OCR 与 mr-gate 式 subagent 评审是同一评审大脑的两种实现（delegation 模式下评审方即 Claude Code 本身），集成不带来能力增量。借鉴两个设计点：行级评论定位、增量 sticky 评论（re-review 更新同一条评论而非新开）。

## Consequences

- 链条长期无完成验收门禁（无三态判定环节）：implement-spec 跑完 → submit 之间只有 code-review 双轴意见与 MR 审查的裁决式报告，均无门禁效力。此风险显式接受，verify 落地时消除。
- 新技能落地时需按 fence-walker 纪律补 baseline curated 条目（当前技能尚不存在，本会话不动 baseline）。
- baseline 硬门禁的价值评估点：积累若干 MR 审查案例后重估硬门禁 vs 降级为 finding。
- 关联：#36（已按本裁决更新）、ADR 0002（维持不变）。
