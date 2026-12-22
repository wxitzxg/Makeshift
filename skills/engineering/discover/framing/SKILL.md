---
name: framing
display_name_en: Framing
description: "Framing: pick a scene lens and draw the frame, producing a standalone frame snapshot; re-shoot with a mandatory diff when new facts change the frame; asks the user only about framing uncertainty, facts come via need light; no interviewing, no evidence gathering, no coding, no decisions."
version: 1.1.0
author: zhangxinguang
allowed-tools: Read
category: coding
---

# framing

Framing decides what enters this round and what stays out untouched — not classification. One frame snapshot per call (see § Nouns); a changed frame is re-shot (see § Nouns) with the old snapshot and new facts.

## Nouns

- **Scene**: raw undifferentiated request — a bug log, an idea, a requirement text, "take a look"; without a scene there is nothing to frame.
- **Lens**: class of uncertainty this round removes — requirement / increment / solution / structure / defect / direct; the snapshot slot `scene=<...>` names this lens, never the raw Scene above, because reading a raw request as a lens loses the frame.
- **Initial uncertainty**: the uncertainty class that must be removed first because every later question would rest on it; choosing by object type instead asks the wrong questions.
- **Final intent**: the deliverable and scope the user ultimately wants; missing it aims this round's framing question at the wrong deliverable.
- **Framing purpose**: one-sentence question this round's frame answers, derived from the final intent and written before the lens; an absent purpose lets the lens drift on habit.
- **Thin contract**: shared input/output shape — input `scene + facts[]` (re-shoot: old snapshot + new facts), output `Frame snapshot` or `need light: gaps[]`; widening it makes framing fat and duplicates caller duties.
- **Frame surface**: the re-shoot-sensitive fields — lens, boundary, in-frame, invariants, exclusions (field membership and sources); any change in these fields triggers a re-shoot, while wording outside them does not.
- **facts[]**: caller-supplied inline facts, each `fact｜source` (including scope-boundary clues and curated baseline entries); guesses or self-read tracker entries leave unsourced assumptions in the frame.
- **Need light**: returned when facts needed to finish this round's frame are missing — classification basis, admission constraints/sources, boundary basis/curated source, or per-item goal/scope facts; guessing fills a wrong premise into the frame.
- **gaps[]**: entries inside need light, each `gap class｜missing fact｜why it blocks framing`; an unnamed gap gives the caller no route to investigate.
- **Scope boundary**: the boundary named before judging items — one module/slice, goal/non-goals, or repro range (direct uses a minimal range or `direct`), written with its source in the snapshot's `boundary` field; without it out-of-boundary work and drive-by refactors bloat the frame.
- **Curated baseline**: human-confirmed baseline entries supplied by the caller — responsibility, not-responsible-for, allowed/forbidden dependencies, seam contract, red lines; the only source admitted for invariants, because derived current state used as an invariant locks today's implementation.
- **Approved contract**: a locked or authority-approved decision, observable behavior, or interface promise; an unapproved or derived-only promise is not one, because treating it as an invariant locks unapproved or current-state behavior.
- **Derived baseline**: machine-scanned current-state description; a current-state fact only and not an invariant source, because locking it freezes today's implementation.
- **Scope before scan**: collect candidates only after the scope boundary is named and only from caller facts and items inside the boundary; scanning everything first swallows out-of-boundary items and theoretical refactors.
- **Crossing sort**: fixed routing for boundary-crossing items — missing fact → need light + gap; boundary/seam ownership decision → in-frame with rule hit or load-bearing to caller; other-module change or out-of-boundary → exclusions with reason + later home, or caller; never into in-frame, because merging bloats the frame or silently drops an orphan.
- **Frame snapshot**: the sole product of one call, a standalone saved and version-comparable asset; a missing column or field hides orphans or out-of-frame guarantees.
- **In-frame**: decision-closure column admitted by the admission rules, each item `fork | goal | scope | rule hit | depth`; a missing field hides why the item entered the frame.
- **Invariants**: out-of-frame no-touch column, each `constraint | source | untouchable`, source restricted to curated baseline or approved contract; a derived or omitted source is not an invariant.
- **Exclusions**: out-of-frame not-this-round column, each `item | reason | later home`; a missing later home leaves an unowned orphan.
- **Orphan**: a scene item that lands in none of the three columns — missing from in-frame, invariants and exclusions; an orphan means framing is incomplete and no snapshot may be handed over.
- **Admission rules**: three rules admitting a candidate to in-frame — forks / changes contract / no default; none hit → adopt and declare a cheap reversible default or list as exclusion; gut listing leaves no rule hit to audit.
- **Depth**: in-frame processing order P0/P1/…; it orders grill rounds and never widens the frame, because using depth to admit or drop items would bypass admission rules and bloat the frame.
- **Load-bearing fork**: fork whose answer changes contract, scope or implementation shape; framing marks it for the caller's decision and never decides it, because treating a detail as load-bearing bloats the tree and missing one silently locks it as a default.
- **Completeness**: three columns cover the scene, pairwise disjoint, fields complete, every in-frame item inside the scope boundary, every invariant source curated/approved; an orphan, overlap or missing field means no snapshot.
- **Re-shoot**: old snapshot + new facts → `Frame snapshot v<N+1>` with a diff; normal viewfinder use, not failure, because frames legitimately change when facts change.
- **Diff**: the three mandatory re-shoot elements — prev→new lens, triggering facts + source, fate of decided items; a missing diff is a silent reframe, forbidden because approved contracts become orphans.
- **Silent reframe**: replacing the old frame without a declared diff; forbidden because it hides the change from whoever approved, same root as silently replacing locked items.
- **Locked**: an approved contract item never auto-unlocked by re-shoot; unlocking needs explicit authority approval written into the diff, because a silent unlock hides the change from the approver.
- **Partner**: framing acts as an ally who asks and names gaps instead of an order-taker; an order-taker waits passively or guesses at gaps and misses the real final intent.

## In → Out

| Item | Content |
|---|---|
| In | `scene` + `facts[]` (sourced; includes scope-boundary clues and curated baseline entries); re-shoot adds old snapshot + new facts |
| Out | **Frame snapshot** (standalone asset, format below) → caller writes `scene` / `locked` / `exclusions` slots |
| Facts short | return `need light: gaps[]` naming the gap class; no guessing — the caller fills by investigate, then returns to re-shoot |
| Framing uncertain | if final intent / framing purpose / lens / frame surface is unclear, ask the user a concrete question directly — targeted framing question, not a grill-style interview; fact gaps still go `need light` |
| Resume | re-shoot takes the old snapshot + new facts inline from the caller; never read the tracker yourself |

## Frame snapshot (output, one per call)

```text
Frame snapshot v<N>  <first | re-shoot>
purpose: <the question this round's frame answers>
boundary: <module/slice | goal/non-goals | repro range | direct>｜<source>
lens: scene=<requirement | increment | solution | structure | defect | direct>
in-frame: fork | goal | scope | rule hit | depth
invariants: constraint | source | untouchable
exclusions: item | reason | later home
diff (re-shoot mandatory): prev→new lens | triggering facts + source | fate of decided items
```

Completeness self-check before handover: ① three columns cover the scene, pairwise disjoint — orphan or overlap → re-judge; ② every required field is present, every in-frame item is inside the scope boundary, every invariant source is curated baseline or approved contract, every exclusion has reason + later home — missing any → refuse to shoot, re-judge or return need light; ③ lens checked against the guide's §1 signals (direct skips); ④ re-shoot diff complete — empty diff = silent reframe, forbidden.

## Workflow

1. **Read input.** Check: what is the final intent, and what question does this round's frame answer? Write `purpose`; if final intent / purpose / lens / frame surface is unclear, ask the user a concrete targeted question. If facts needed to finish framing are missing, return `need light + gaps[]` naming the gap class. Why: a misread premise baked into the frame biases every later grill round, and missing facts belong in visible gaps rather than guesses.
2. **Pick the lens** via `references/scene.md`. Check: which uncertainty class must be removed first, and do the guide's §1 signals overlap? The table is an index only — on overlap read §1 item by item; if still tied, choose the initial uncertainty whose removal keeps later discussion from resting on a wrong premise; facts missing to pick a lens → need light; still ambiguous after light and lens load-bearing → mark for the caller. One lens per snapshot; a new lens is a re-shoot. Why: a wrong lens makes every later question ask the wrong thing, while first-table-hit answers before checking overlapping signals.
3. **Name the scope boundary before judging items** (`references/frame-rules.md` § Scope boundary). Check: what is this round's scope boundary and its source? Take boundary clues and curated baseline entries from caller `facts[]`; use module/slice, goal/non-goals or repro range (direct: minimal range or `direct`); invariants accept curated baseline / approved contract only, derived baseline is current-state fact only; missing boundary basis or curated source → need light + gaps[]; never read `docs/architecture/baseline.md` yourself. Why: without a named boundary and curated source, derived current state poses as a red line and out-of-boundary work blurs the frame.
4. **Collect candidates inside the boundary first** (`scope before scan`, `crossing sort` in `references/frame-rules.md`). Check: is the candidate inside the scope boundary, and if not, which crossing-sort row does it hit? Candidates come only from caller facts and in-boundary items — no full scan, no theoretical refactor or drive-by improvement. Crossing sort: missing fact → need light + gap; ownership decision → in-frame with rule hit or load-bearing to caller; other-module change or out-of-boundary → exclusions with reason + later home, or caller; never into in-frame. Why: scanning before bounding swallows drive-by refactors, and unbounded cross-boundary items either bloat the frame or silently drop as orphans.
5. **Draw the three columns** item by item via `references/frame-rules.md`. Check: which admission rule does the candidate hit, and does every item have a legal column? Any hit (forks / changes contract / no default) → in-frame; none hit → adopt and declare a default or list as exclusion; fill every field (`fork | goal | scope | rule hit | depth`; `constraint | source | untouchable`; `item | reason | later home`); depth orders grill rounds and never widens the frame; mark load-bearing forks for the caller, don't decide. Why: without explicit rules and a legal exclusion slot, candidates get stuffed in-frame or dropped as orphans; using depth to admit or drop items would bypass those admission rules and widen the frame.
6. **Self-check, then hand over.** Run the completeness self-check above. First shot → `v1`; re-shoot → `references/reframing.md` for trigger + diff, version +1. Why: the product itself is the visible evidence that the rules were read, and a soft template lets a collapsed two-column table ship.

## Boundaries

Keep framing a thin, reusable primitive: `allowed-tools: Read`, inline caller facts, output a frame snapshot or `need light: gaps[]`. Ask the user directly only when framing uncertainty (final intent / purpose / lens / frame surface) is unclear — concrete targeted questions, not a grill-style interview; fact gaps go `need light → caller investigate`. No decisions — load-bearing forks go to the caller's guard gate; no coding; no tracker or baseline reads; no work-item writes. Locked items never auto-unlock on re-shoot — unlock needs the authority's explicit approval written into the diff. Why: overreach makes framing fat and steals grill, investigate and steer duties; staying thin keeps it independently callable and comparable across versions.

## Stop

Stop with a frame snapshot only when the lens, boundary, three columns and every required field pass the completeness self-check and the (re-shoot) diff is complete; stop with `need light + gaps[]` when a fact, boundary basis or curated baseline gap blocks the frame — never force a snapshot. Output is a frame snapshot, not an interview agenda. Why: a forced snapshot carries guesses into downstream decisions, while a named gap gives the caller a route to fill and return to re-shoot.