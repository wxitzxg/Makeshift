# solution · framing guide

Frame with scene=solution: solution forks in-frame; approved requirements stay out, not re-adjudicated; new evidence overturning requirement premises → list a requirement fork and escalate. Building trees and pruning are grill's job; targeted questions to the user about framing uncertainty are allowed per `SKILL.md`, but fact gaps go `need light + gaps[]`. Vocabulary is defined in `SKILL.md` § Nouns; boundary and crossing rules in `frame-rules.md`.

## ① Signals

Any hit → likely solution (goal clear, code path remains):

- Approved spec / explicit change target; ask is "how to implement", "which way".
- Talk is module split, interface design, data flow — not "what" or "why".
- Not goal-unclear (→ requirement), not embed-and-extend (→ increment), not deviated (→ defect).

## ② Facts to seek

- **Current constraints**: target modules' call chains, data flow, key types, error-handling conventions.
- **Reusable parts**: existing modules / interfaces / utils that can carry the goal.
- **Route options**: viable technical routes and their structural costs.
- **Test seams**: where verification points fit; migration and rollback constraints.

## ③ Frame focus

Three priorities (hints, not interview lists). Mapping rule: two answers that lead to different routes or contracts → fork candidate in-frame; a cheap reversible default → adopt and declare or exclude.

- **Route A vs B**: multiple paths — which? Structural costs and risks each?
- **Module / interface boundaries**: how to cut duties and define interfaces so implementers make no cross-module load-bearing decisions? Name `boundary` as module/slice from caller boundary clues before judging forks.
- **Migration / rollback**: path from current to target; how to retreat on failure?

Each fork gets its own goal, facts pointing at current constraints; scope bounds modules and interfaces. Forks converged + code form needs finalizing → hand to shape. Shape never re-interviews. Why: one goal scoped per fork keeps each independently depth-orderable; handing converged forks to shape stops the same decisions being interviewed twice; ruling migration details during framing settles a shape-level fork without its facts.

## ④ Out of frame

**Invariants (untouchable)** (curated baseline / approved contract only; derived current state is a fact, not an invariant source):

- Approved goals / scope, interface promises, module behavior outside this route — untouched. Touching = breach: stop, re-approve.
- Never re-interrogate decided requirements. New evidence overturning premises → declare a re-shoot (back to requirement lens); never silently rewrite the goal. Why: re-interrogating decided requirements reopens approved contracts; new evidence goes through a re-shoot diff instead of a silent rewrite.

**Typical exclusions (reason + later home mandatory)**:

- Undecided migration details → shape; not ruled during framing. Why: migration detail is a shape-level decision; ruling it here settles a fork without shape's facts.
- Modules outside this route: "not on this round's path", untouched.

## ⑤ Exit

- scene=solution (goal clear, path undecided), goal / scope approved, and not goal-unclear (requirement) or embed (increment).
- Frame snapshot leads with route / boundary forks, each with depth; goals concrete — never "what's a good design".
- Invariants and exclusions written; facts cover constraints and route options; boundary named with its module/slice source; invariants sourced from curated baseline / approved contract; crossing items routed per `frame-rules.md`.
- Load-bearing route A-vs-B fork → mark for caller decision. Don't decide.
