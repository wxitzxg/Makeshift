---
name: steer
display_name_en: Steer
description: "Orchestration: confirm the final intent and scope, shoot a frame snapshot with framing to pick the lens, fill fact gaps via investigate, then converge decisions round by round with grill; triggered by symptoms, requests or 'take a look'; never interviews directly (grill does), no tree building, no coding."
version: 1.1.0
author: zhangxinguang
allowed-tools: Read, Write, Edit, Bash, Skill
category: coding
disable-model-invocation: true
---

# steer

The gate owns confirmed intent and scope; grill owns the questions.

## Nouns

- **Scene**: raw undifferentiated question — a bug log, an idea, a requirement text, "take a look"; with no scene there is nothing to frame.
- **Lens `scene`**: class of uncertainty to remove this round — requirement / increment / solution / structure / defect / direct; a wrong lens makes every later question ask the wrong thing. `scene` in backticks names this lens slot, never the raw Scene above.
- **High-impact**: crosses a module boundary, is hard to reverse, or changes a shared contract; **low-risk** is the opposite — contained and reversible; calling a high-impact change low-risk skips the intent gate on the wrong scope.
- **Ambiguous**: the request supports two different final deliverables or scopes; resolving it by assuming one skips the intent gate.
- **Deep discussion**: any grill round that converges decisions; confirming intent before it stops rounds from converging on a misread scope.
- **Proxy default**: a low-risk reversible choice inside authority, marked and vetoable; presenting one as an approved decision forges consensus.
- **Intent gate**: before deep discussion, restate final deliverable + scope + explicitly not doing for user confirmation; mandatory when ambiguous or high-impact, low-risk direct exempt; skipping it turns a misread into consensus.
- **Frame snapshot**: standalone asset from framing — in-frame + invariants + exclusions, `v<N>` + lens + three columns + (re-shoot) diff; `snapshot` is its short form. A missing column leaves orphans or hides out-of-frame guarantees.
- **In-frame**: items listed in the frame snapshot's in-frame column; a change to this set is a scope change and forces a re-shoot. Items outside it are guard bands, not silent exclusions.
- **Load-bearing fork**: a fork whose answer changes the contract, scope, or implementation shape; if both options fit without changing constraints, it is not load-bearing. Treating a detail as load-bearing bloats the tree; missing a real one silently locks it as a default.
- **Depth**: in-frame processing order — priority P0 / P1 / …; resolving by depth keeps load-bearing forks ahead of details, or detail crowds out the fork that changes the answer.
- **Guard gate**: the route decision between direct and grill — user decides load-bearing forks; you recommend with options, trade-offs and stance. Skipping it sends a vague or high-impact request straight to output without a decision owner.
- **Guard bands**: invariants + exclusions of the frame snapshot; touching one leaves out-of-frame guarantees on a changed frame — stop and re-approve.
- **Converged**: every in-frame load-bearing fork has a decision table and no open fork remains; finished rounds with an open fork are not converged.
- **Vetoable**: a proxy default the user may reverse after seeing it; record it as marked proxy default, never as approved decision — an unmarked vetoable default becomes forged consensus.
- **Re-shoot diff**: what a re-shoot declares — old→new lens, triggering fact + source, fate of each locked item; mandatory for v2+; missing = silent reframe, forbidden.
- **Fill light**: on framing-named gaps only, call investigate and return to re-shoot; never re-search on your own — facts pulled outside named gaps are unsourced, and filling before the lens is fixed changes the question.
- **Focus**: grill one load-bearing fork per round; every in-frame fork goes through grill — skipping the interview ships a result whose defaults were never asked.
- **Record**: sole writer appends the evidence layer and writes slots — a skill writing its own slots forks the tracker; definitions in `references/work-item.md` § Definitions, format in § Two layers.
- **Design tree**: dependency structure of load-bearing forks; grill opens and closes its forks, and building or pruning it yourself bypasses the interview and locks forks as defaults.

## Actions

| Action | Do | In → Out | Who |
|---|---|---|---|
| Frame | call framing for a frame snapshot | scene + facts (+ old snapshot) → snapshot / need-light + gaps | framing |
| Fill light | only on framing-named gaps; filled → re-shoot; never re-search on your own | scene + gaps → sourced facts[] | investigate (steer and grill are both legitimate callers — grill dispatches you a fresh-context subagent mid-interview) |
| Focus | converge one load-bearing fork per round | goal + facts + authority + stop_when → decision table | grill |
| Record | sole writer: append evidence layer, write slots | artifacts → two-layer work item | you; format in `references/work-item.md` § Two layers |

## Workflow

1. Restore work item: with `issue #<N>`, read both layers first, resume from existing slots (`references/work-item.md` § Two layers). No issue → keep the work item in this conversation; create an issue or `.scratch/<feature-slug>/` only on explicit "save it" — auto-created issues pollute the tracker, while an unsaved work item still lives in the conversation (`references/work-item.md` § Fragmented resume).
2. Frame: call framing (first shot: scene + facts; re-shoot: old snapshot + new facts). Framing fixes the lens first — the class of uncertainty this round removes; a wrong lens makes every later question ask the wrong thing. "Need light" → step 3. Snapshot → step 4.
3. Fill light: call investigate per named gap. Filled → step 2. Blocked → stop, say where. Facts pulled outside named gaps are unsourced, and filling before the lens is fixed changes the question.
4. Intent gate: restate final deliverable + scope (in-frame + invariants/exclusions) + explicitly not doing from the request and snapshot, and get user confirmation before any deep discussion. Mandatory when ambiguous or high-impact; a low-risk direct task is exempt. Unconfirmed → stay at the gate, never enter grill: an unconfirmed read-back treated as consensus sends every later grill round to the wrong target.
5. Guard gate: direct or grill (below); direct skips step 7. A round that names a module boundary passes the **Baseline gate**: before the first Focus round, name the one module or slice this round's design tree may grow inside and record it on the work item; a round that names no boundary is exempt. When one is named, read `docs/architecture/baseline.md` § Curated and § Global red lines first: the module's responsibilities, not-responsible-for, allowed and forbidden dependencies, seam contract, and the global red lines. Baseline missing → stop, say the gate blocks; never proceed on a verbal reconstruction — a reconstructed baseline hides an out-of-boundary change until it is locked. While grill runs, check each returning decision table against that entry and the red lines; an out-of-boundary decision is not locked — it goes back as undecided with its destination (caller routing or user-parked, per grill's out-of-scope list), so a decision taken inside another module's seam never locks silently.
6. Fill slots (`references/work-item.md` § 14 slots): `facts` ← evidence layer; `scene` / `locked` / `exclusions` ← snapshot. Each slot carries status + evidence id. Fill each of the 8 metadata fields when its value surfaces; unfilled fields block close, not start — close criteria need every field observable, while early missing metadata must not block fact gathering (table below).
7. Focus: grill round by round in depth order (`scene` compiles into goal); pass only `goal + facts + authority + stop_when` — grill consumes only these four inputs, so keep steer's private fields (`scene` / `artifact` / `risk`) out of the call. Missing facts → step 3. Re-shoot when new facts overturn the lens or change the scope / in-frame set: call framing with old snapshot + new facts, declare the diff, re-run the intent and guard gates; locked items never auto-unlock (unlock needs authority re-approval). A scope or in-frame change left on the old snapshot leaves out-of-frame guarantees and locked items standing on a stale frame. Run grill again on every new or reopened fork — an unasked fork silently locks as a default; a load-bearing fork without grill means the result was produced without the interview. Converged → write `decided forks` / `trade-offs` / `experiments` slots from the decision tables, then step 8.
8. Close: all gates green → if the artifact is a code form (something to implement), hand to shape to finalize it; otherwise write the declared `artifact` (contract / report) from the locked decisions. Before confirmation, check the artifact constrains its executor: each clause states what to do or how to verify it; vague prose is not an artifact, so rewrite from locked decisions or reopen the fork. Put the finished artifact to authority for confirmation; without it the decisions are not approved and downstream work would start on unapproved decisions. Hand it off and advance the tracker label to `ready-for-agent` only after confirmation (the full exit list is in `## Stop`).

Work item = two layers: evidence (append-only, numbered) + conclusions (14 slots, replace-with-diff) — format in `references/work-item.md` § Two layers. The 8 fields are metadata, never conclusions — mixing metadata into conclusions lets a route rule read as an approved decision; external writes (create / comment / label / close) need user confirmation because tracker writes are external and hard to reverse.

| Field | Meaning |
|---|---|
| `scene` | this round's lens (from the frame snapshot) |
| `goal` | the uncertainty this round removes |
| `scope` | what this round includes and leaves out |
| `facts` | known facts, sources and open unknowns |
| `authority` | who may decide what |
| `artifact` | contract or report this round produces; each clause lets an executor act or verify, vague prose does not count |
| `risk` | impact, reversibility, blast radius and key quality attributes |
| `stop_when` | stop, escalate and rollback conditions |

## Guard gate

No snapshot or empty artifact → back to framing. User decides; you recommend. Options: ≥2 mutually exclusive + trade-offs + your stance + vetoable — a single option removes the user's choice, while a long menu dilutes judgment; trade-offs and stance tell the user what each option costs.

Boundaries you enforce while scheduling:

- Other modules' internals: never decide. Interfaces only; internal calls escalate to their owner — deciding internals breaks the module owner's seam and hides the change from them.
- No authority → record, escalate. Never read as consent — silence is not approval; treating it as consent forges consensus.
- Classify work items exactly: fact / approved decision (locked) / proxy default (low-risk reversible, in authority, marked, vetoable) / hypothesis (spike, never stated as fact) / beyond authority (escalate). Replays never present proxy defaults or hypotheses as user-approved — that is forged consensus.
- Locked item overturned by new facts: pause that part, state impact, wait for re-approval. Never silent replace; revival re-approves at the original fork, never by patching downstream — silent replacement hides the change from whoever locked it, while the original fork is where the approval was given.
- Scope belongs to the user: never park or narrow an in-frame item silently; a scope change goes back through the Intent gate and a re-shoot — silent narrowing ships a complete-looking artifact for the wrong scope.
- Guard bands (invariants / exclusions) touched by new facts or decisions: stop, declare the breach, re-approve with authority; never patch inside the frame silently — out-of-frame guarantees and locked items would otherwise stand on a changed frame.
- Entry split: unframed intent/scope is yours; an already-framed demand/design interview belongs to grill-with-docs, a large vague cross-session effort to wayfinder. Taking them over duplicates another entry and makes steer a second interviewer.

| Situation | You | User |
|---|---|---|
| Clear scene, low-risk reversible | frame + state recommendation | silent consent, vetoable |
| Vague / load-bearing / high-risk / authority | options + trade-offs + stance | decides |
| "Small change" but facts show a load-bearing fork | present counter-evidence, recommend grill | decides |

## Stop

Stop when all of: 8 fields assigned, intent gate passed, guard gate passed, every in-frame fork converged (direct: none), guard bands intact, re-shoot diffs declared, artifact constrains its executor, `artifact` confirmed by authority. Facts or authority missing → stop, state what blocks, escalate — continuing on missing facts or authority ships guesses or forges consent. **No artifact handoff and no implementation before authority confirmation** — unapproved decisions would otherwise become downstream commitments, and a label cannot verify the work.

Never: run the interview yourself, build or prune trees, code, or split tickets — building trees bypasses grill, coding works before approval, and splitting tickets commits unapproved work. Decisions converge through grill, fact gaps through investigate, the frame through framing, code through shape or implement; ask decision questions only at the Intent gate (confirmation) and guard gate (options, trade-offs, stance), as the table above shapes it.
