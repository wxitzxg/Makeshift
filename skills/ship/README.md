# ship/ — 交付层

交付类技能预留桶：提交、评审门禁（mr-gate 类）等真正的交付验证活动。

注意：`verify` 不在此层——它是小批量实施后的双轨证据验证，与 `implement`/`diagnose` 构成「做→验→诊」循环，归 `build/`。

当前技能：`submit`（交付链第五步：分支提交、开 PR）、`code-review`（链内：implement-spec step 7 自动运行）、`mr-review`（链外：submit 后用户手动触发的 PR 四轴评审，裁决式建议性报告，ADR 0003）、`retro`、`setup`（新仓冷启动：配置 issue tracker、triage 标签词表、架构文档布局）。均为自包含技能，见 `docs/agents/chain-workflow.md`。
