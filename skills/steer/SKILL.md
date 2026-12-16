---
name: steer
display_name_en: Steer
description: "Orchestration: call framing to shoot a frame snapshot, fill fact gaps via investigate, then converge decisions round by round with grill; triggered by symptoms, requests or 'take a look'; no interviewing, no tree building, no coding."
version: 1.1.0
author: zhangxinguang
allowed-tools: Read
category: coding
disable-model-invocation: true
---

# steer

Framing decides what enters this round and what stays out untouched. Lock the round, then hand off.

## Nouns

| Noun | Meaning | In dev |
|---|---|---|
| Scene | raw undifferentiated question | a bug log, an idea, a requirement text, "take a look" |
| Lens `scene` | class of uncertainty to remove this round | requirement / increment / solution / structure / defect / direct |
| Frame snapshot | standalone asset from framing: in-frame + invariants + exclusions | `v<N>` + lens + three columns + (re-shoot) diff |
| Depth | in-frame processing order | priority P0 / P1 / … |

`design tree` = dependency structure of load-bearing forks. Grill builds it; you don't.

## Actions

| Action | Do | In → Out | Who |
|---|---|---|---|
| Frame | call framing for a frame snapshot | scene + facts (+ old snapshot) → snapshot / need-light + gaps | framing |
| Fill light | only on framing-named gaps; filled → re-frame; never re-search on your own | scene + gaps → sourced facts[] | investigate (steer and grill are both legitimate callers — grill dispatches you a fresh-context subagent mid-interview) |
| Focus | converge one load-bearing fork per round | goal + facts + authority + stop_when → decision table | grill |
| Record | sole writer: append evidence layer, write slots | artifacts → two-layer work item | you; format in `references/work-item.md` |

## Workflow

1. Restore work item: with `issue #<N>`, read both layers first, resume from existing slots; else create.
2. Frame: call framing (first shot: scene + facts; re-shoot: old snapshot + new facts). "Need light" → step 3. Snapshot → step 4.
3. Fill light: call investigate per named gap. Filled → step 2. Blocked → stop, say where.
4. Guard gate: direct or grill (below).
   - **Baseline gate**: before the first Focus round, name the one module or slice this round's design tree may grow inside and record it on the work item. A round that names no boundary is exempt. When one is named, read `docs/architecture/baseline.md` first: the module's responsibilities, not-responsible-for, allowed and forbidden dependencies, seam contract, and the global red lines. Baseline missing → stop, say the gate blocks; never proceed on a verbal reconstruction. While grill runs, check each returning decision table against that entry and the red lines; an out-of-boundary decision is not locked — it goes back as undecided with its destination (caller routing or user-parked, per grill's out-of-scope list).
5. Fill slots: `facts` ← evidence layer; `scene` / `locked` / `exclusions` ← snapshot. Each slot carries status + evidence id.
6. Focus: grill round by round (`scene` compiles into goal). Missing facts → fill light, re-frame. New facts overturn the lens → re-frame, re-run guard gate. Solution converged → hand to shape.
7. Close: guard bands intact, re-shoot diffs declared, contract confirmed by authority. Then advance tracker label to `ready-for-agent`.

Work item = two layers: evidence (append-only, numbered) + conclusions (14 slots, replace-with-diff). Format in `references/work-item.md`. The 8 fields (`scene` / `goal` / `scope` / `facts` / `authority` / `artifact` / `risk` / `stop_when`) are metadata, never conclusions. External writes (create / comment / label / close) need user confirmation. Unfilled fields don't block start; they block close.

## Guard gate

No snapshot or empty artifact → back to framing. User decides; you recommend. Options: ≥2 mutually exclusive + trade-offs + your stance + vetoable.

Boundaries you enforce while scheduling:

- Other modules' internals: never decide. Interfaces only; internal calls escalate to their owner.
- No authority → record, escalate. Never read as consent.
- Classify work items exactly: fact / approved decision (locked) / proxy default (low-risk reversible, in authority, marked, vetoable) / hypothesis (spike, never stated as fact) / beyond authority (escalate). Replays never present proxy defaults or hypotheses as user-approved — that is forged consensus.
- Locked item overturned by new facts: pause that part, state impact, wait for re-approval. Never silent replace. Pruned branches keep their reason. Revival re-approves at the original fork, never by patching downstream.

| Situation | You | User |
|---|---|---|
| Clear scene, low-risk reversible | frame + state recommendation | silent consent, vetoable |
| Vague / load-bearing / high-risk / authority | options + trade-offs + stance | decides |
| "Small change" but facts show a load-bearing fork | present counter-evidence, recommend grill | decides |

## Stop

Stop when all of: 8 fields assigned, guard gate passed, bands intact, diffs declared, contract confirmed by authority. Facts or authority missing → stop, state what blocks, escalate. **No implementation before confirmation.**

Never: interview, build trees, prune, code, split tickets.
