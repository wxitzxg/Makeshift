# Draw the frame · rules

Judge each scene item by this file; produce three columns plus the boundary line. Vocabulary is defined in `SKILL.md` § Nouns.

Frame = decision closure + invariant boundary. Split the scene into three **mutually exclusive, exhaustive** columns, after naming the scope boundary. Each has admission rules, verified item by item — not by gut listing. You judge frame items; load-bearing forks go to the caller, not decided by framing.

## Scope boundary (name it first)

Before judging any item, name this round's `boundary` with its source: code lenses use one module/slice, requirement uses goal/non-goals, defect uses repro range, direct uses a minimal range or `direct`. Take boundary clues and curated baseline entries from caller `facts[]`; never read `docs/architecture/baseline.md` yourself (reading it breaks the thin contract and duplicates the caller's baseline gate — see `SKILL.md` § Boundaries). Why: without a named boundary and curated source, derived current state poses as a red line and out-of-boundary work blurs the frame.

Invariants accept **curated baseline** or **approved contract** only. **Derived baseline** (machine-scanned current state) is a current-state fact, never an invariant source — locking derived state freezes today's implementation. Missing boundary basis or curated source → `need light + gaps[]`.

## Scope before scan

After naming the boundary, collect candidates only from caller `facts[]` and items **inside** the boundary. No full scan, no theoretical refactor, no drive-by improvement. Missing facts to judge an in-boundary item → `need light + gaps[]`. Why: scanning before bounding swallows out-of-boundary items and theoretical refactors.

## Crossing sort (boundary-crossing items)

| Candidate | Route |
|---|---|
| Missing fact to judge it | `need light + gaps[]` — caller investigates, then re-shoot |
| Boundary / seam ownership decision | in-frame with `rule hit` recorded, or load-bearing fork marked for caller |
| Other-module change / out-of-boundary | exclusions with `reason + later home`, or hand to caller |
| Never | in-frame |

Why: without a fixed route, cross-boundary items either bloat in-frame or get silently dropped as orphans.

## Admission rules

For each candidate, any hit → in-frame:

- **Forks**: undecided, it will fork or force rework later;
- **Changes contract**: decided, it changes locked / observable behavior / external interfaces;
- **No default**: no reversible, cheap, instantly-fixable default exists.

None hit → adopt a default and declare it, or list as exclusion. Why: gut listing leaves no rule hit to audit and lets candidates get stuffed in-frame.

| Column | Admission | Output |
|---|---|---|
| In-frame (decision closure) | any of the three, and inside the scope boundary | fork + goal + scope + rule hit + depth |
| Out · invariants (no-touch) | source is curated baseline / approved contract — not "we don't care", but "nobody may touch" | constraint + source + untouchable |
| Out · exclusions (not this round) | seen but not handled now — reason and later home mandatory. Line vs invariants: invariants are untouchable; exclusions may return later | item + reason + later home |

## Completeness

`in-frame ∪ invariants ∪ exclusions = scene`, pairwise disjoint, every in-frame item inside the scope boundary, every invariant source curated/approved, every field present. Any item in no column → an **orphan** (defined in `SKILL.md` § Nouns) → framing incomplete; no snapshot. Giving "seen but not handled" a legal slot is the anti-rot structure: without it, the agent either stuffs it in-frame (frame bloat, grill diverges) or silently drops it (orphan, unowned). The three admission rules also gate frame bloat — item by item, most candidates exit on "has a default / touches no contract / prunes nothing".

## Worked example (apiBaseUrl, no orphans)

Boundary: config-loading slice (module/slice), source: caller fact "scope = AppConfigMount config loading". Curated baseline: "existing config indentation stays as is" (curated, human-confirmed).

- Configure the item or not → forks → in-frame, requirement fork;
- Reuse AppConfigMount vs new chain → forks + contract → in-frame, solution fork;
- Config indentation style → reversible cheap default → adopt and declare;
- Default address behavior → contract → out, invariant, untouchable, source curated baseline;
- Neighboring module logging change → outside boundary → exclusions, reason + later home.

All five placed. No orphans.

## Depth

Depth = in-frame order (P0 / P1 / …), not frame size. It orders grill's rounds; it never widens the frame. Why: using depth to admit or drop items would bypass the admission rules and bloat the frame, so depth only reorders admitted forks.