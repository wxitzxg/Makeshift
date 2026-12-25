# Draw the frame · rules

Judge each scene item by this file; produce the three columns. Vocabulary is defined in `SKILL.md` § Nouns.

Frame = decision closure + invariant boundary. Split the scene into three **mutually exclusive, exhaustive** columns. Each has admission rules, verified item by item — not by gut listing. You judge frame items; load-bearing forks go to the caller, not decided by framing.

## Scope before scan

Collect candidates only from caller `facts[]` and the items the scene itself names. No full scan, no theoretical refactor, no drive-by improvement. Missing facts to judge a candidate → `need light + gaps[]`. Why: scanning before framing swallows drive-by refactors and theoretical work.

## Crossing sort (items that belong elsewhere)

"Belongs elsewhere" is judged from the caller's facts and the repo's own ownership evidence — the glossary, the ADRs, and the module or directory structure. No evidence names an owner → the item stays in-frame or becomes a gap; never route it on a guess.

| Candidate | Route |
|---|---|
| Missing fact to judge it | `need light + gaps[]` — caller investigates, then re-shoot |
| Seam ownership decision | in-frame with `rule hit` recorded, or load-bearing fork marked for caller |
| Other-module change / work outside this round | exclusions with `reason + later home`, or hand to caller |
| Never | in-frame |

Why: without a fixed route, foreign items either bloat in-frame or get silently dropped as orphans.

## Admission rules

For each candidate, any hit → in-frame:

- **Forks**: undecided, it will fork or force rework later;
- **Changes contract**: decided, it changes locked / observable behavior / external interfaces;
- **No default**: no reversible, cheap, instantly-fixable default exists.

None hit → adopt a default and declare it, or list as exclusion. Why: gut listing leaves no rule hit to audit and lets candidates get stuffed in-frame.

| Column | Admission | Output |
|---|---|---|
| In-frame (decision closure) | any of the three | fork + goal + scope + rule hit + depth |
| Out · invariants (no-touch) | source is the approved contract — not "we don't care", but "nobody may touch" | constraint + source + untouchable |
| Out · exclusions (not this round) | seen but not handled now — reason and later home mandatory. Line vs invariants: invariants are untouchable; exclusions may return later | item + reason + later home |

## Completeness

`in-frame ∪ invariants ∪ exclusions = scene`, pairwise disjoint, every invariant source is the approved contract, every field present. Any item in no column → an **orphan** (defined in `SKILL.md` § Nouns) → framing incomplete; no snapshot. Giving "seen but not handled" a legal slot is the anti-rot structure: without it, the agent either stuffs it in-frame (frame bloat, grill diverges) or silently drops it (orphan, unowned). The three admission rules also gate frame bloat — item by item, most candidates exit on "has a default / touches no contract / prunes nothing".

## Worked example (apiBaseUrl, no orphans)

Approved contract: "existing config indentation stays as is" (locked decision).

- Configure the item or not → forks → in-frame, requirement fork;
- Reuse AppConfigMount vs new chain → forks + contract → in-frame, solution fork;
- Config indentation style → reversible cheap default → adopt and declare;
- Default address behavior → contract → out, invariant, untouchable, source approved contract;
- Neighboring module logging change → belongs to another module → exclusions, reason + later home.

All five placed. No orphans.

## Depth

Depth = in-frame order (P0 / P1 / …), not frame size. It orders grill's rounds; it never widens the frame. Why: using depth to admit or drop items would bypass the admission rules and bloat the frame, so depth only reorders admitted forks.