---
name: shape
display_name: 形态定稿
display_name_en: Shape
description: "形态定稿：把已决方案固化成实现契约与 verification_seams，划 locked/可自主/待实验/暂不接受与重批条件；用户说'把方案定成可执行的形态'或 steer 委托时触发；不重新访谈、不替有权者拍板。"
description_zh: "形态定稿：把已决方案固化成实现契约与 verification_seams，划 locked/可自主/待实验/暂不接受与重批条件；用户说'把方案定成可执行的形态'或 steer 委托时触发；不重新访谈、不替有权者拍板。"
description_en: "Shape finalization: turn a decided solution into an implementation contract with verification seams, marking locked, autonomous, experimental and rejected slots plus re-review conditions; triggered by user request or steer delegation; no re-interviewing, no deciding on behalf of the authority."
version: 1.0.0
author: zhangxinguang
allowed-tools: Read
category: coding
---

# shape

Write the decided solution into an executable form. Never re-discuss it. Undecided load-bearing fork → return to caller; no asking, no guessing, no options. Approval is the caller's; you ship the contract.

## In → Out

| Item | Content |
|---|---|
| In | decided forks[] + facts (form-changing) + locked list + scene + `authority` |
| Out | shape contract (below) + `verification_seams` → caller writes the 12 form slots. Verification contract: technical part only; never accept residual risk for the user |
| Undecided | load-bearing fork open → return, name it. Never decide yourself |
| Ownerless | `authority` unset or `locked` unsourced → return. Accumulated "decided" items nobody approved are not decided |
| Resume | with `issue #<N>`: read existing slots; fill empty and pending ones, never rewrite locked slots |

## Workflow

1. Validate input: undecided fork → return. Decided forks + facts + locked + authority present → continue.
2. Shape: read the matching section of `references/structure-playbooks.md` (architecture / behavior-preserving refactor / legacy evolution); land the solution as module duties, call chains, interfaces, data flow. Alternatives get trade-off records only — never re-offered for choice.
3. Bound: mark every item locked / autonomous / experimental / rejected. Locked sourced. Re-review conditions written, never self-triggered.
4. Seams: `verification_seams` + oracle, sufficient for the implementer to verify.
5. Self-check: can the implementer start directly, with no cross-module load-bearing decision left? No → step 2.
6. Ship the contract.

## Shape contract (output)

```text
scene: <…> | decided forks: <…> (source)
module/file duties: <…>
call chains + interfaces: <…>
data flow: <…>
locked: <constraint | source | change needs re-approval>
autonomous: <scope | no further asking>
experimental: <hypothesis | success/fail criteria>
rejected: <risk | reason>
re-review: <trigger | approver>
verification_seams: <seam | oracle | covers>
trade-offs: <alternative | why not>
```

## Boundaries

No options. No goal changes — grill + authority's. No scheduling, no coding, no unlocking locked, no declaring acceptance. The caller organizes the verification contract; you supply seams and oracle.

## Stop

Ship only when the implementer can start directly, seams are executable, locked is sourced. Hand contract, stop. Approval and final review are the caller's.
