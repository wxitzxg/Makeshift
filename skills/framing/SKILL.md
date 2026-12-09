---
name: framing
display_name: 取景
display_name_en: Framing
description: "取景定框：选机位＋划框，产出独立资产「框快照」；新事实推翻旧机位则重拍并附差异。用户说'帮我看看这件事的范围边界''重构影响面多大''这个问题从哪下手'时触发；不访谈、不编码、不拍板。"
description_zh: "取景定框：选机位＋划框，产出独立资产「框快照」；新事实推翻旧机位则重拍并附差异。用户说'帮我看看这件事的范围边界''重构影响面多大''这个问题从哪下手'时触发；不访谈、不编码、不拍板。"
description_en: "Framing: pick a scene lens and draw the frame, producing a standalone frame snapshot; re-shoot with a mandatory diff when new facts overturn the lens; triggered by scope, blast-radius or entry-point questions; no interviewing, no coding, no decisions."
version: 1.0.0
author: zhangxinguang
allowed-tools: Read
category: coding
disable-model-invocation: true
---

# framing

Framing decides what enters this round and what stays out untouched — not classification. One frame snapshot per call. Wrong? Re-shoot with the old snapshot and new facts.

## In → Out

| Item | Content |
|---|---|
| In | scene (raw request) + `facts[]` (classification-changing, sourced); re-shoot adds old snapshot + new facts |
| Out | **frame snapshot** (standalone asset, format below) → caller writes `scene` / `locked` / `exclusions` slots |
| Facts short | return "need light" naming the missing fact class. No guessing, no asking the user |
| Resume | with `issue #<N>`: read existing slots and old snapshot first; continue from current version, never restart |

## Frame snapshot (output, one per call)

```text
Frame snapshot v<N>  <first | re-shoot>
lens: scene=<requirement | increment | solution | structure | defect | direct>
in-frame: fork | goal | scope | rule hit | depth
invariants: constraint | source | untouchable
exclusions: item | reason | later home
diff (re-shoot mandatory): prev→new lens | triggering facts + source | fate of decided items
```

Verify three: ① three columns cover the scene, pairwise disjoint — orphan or overlap → re-judge. ② lens checked against guide §1 (direct skips). ③ re-shoot diff complete — empty = silent reframe, forbidden.

## Workflow

1. Check input: do `facts` suffice to classify? No → "need light". Re-shoot → verify old snapshot's three columns first.
2. Pick lens via `references/scene.md`; check guide §1 (direct skips).
3. Apply `references/frame-rules.md` item by item; produce three columns; verify completeness.
4. First shot → `v1`. Re-shoot → `references/reframing.md` for trigger + diff; version +1.
5. Hand over the snapshot.

## Boundaries

No asking the user (facts short → "need light"). No interviewing — grill's. No decisions — load-bearing goes to the caller's guard gate. No coding. Locked items never auto-unlock on re-shoot; unlocking is governance, the caller's call.

## Stop

Output is a frame snapshot, not an interview agenda. Ship only with lens, columns, diff (re-shoot) complete. Facts short → "need light"; never forced.
