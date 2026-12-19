# solution · framing guide

Frame with scene=solution: solution forks in-frame; approved requirements stay out, not re-adjudicated; new evidence overturning requirement premises → list a requirement fork and escalate. Never build trees or prune.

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

## ③ Map focus

Three priorities (hints, not interview lists):

- **Route A vs B**: multiple paths — which? Structural costs and risks each?
- **Module / interface boundaries**: how to cut duties and define interfaces so implementers make no cross-module load-bearing decisions?
- **Migration / rollback**: path from current to target; how to retreat on failure?

Each fork gets its own goal, facts pointing at current constraints; scope bounds modules and interfaces. Forks converged + code form needs finalizing → hand to shape. Shape never re-interviews.

## ④ Out of frame

**Invariants (untouchable)**:

- Approved goals / scope, interface promises, module behavior outside this route — untouched. Touching = breach: stop, re-approve.
- Never re-interrogate decided requirements. New evidence overturning premises → declare a reframe (back to requirement lens); never silently rewrite the goal.

**Typical exclusions (reason + later home mandatory)**:

- Undecided migration details → shape; not ruled during framing.
- Modules outside this route: "not on this round's path", untouched.

## ⑤ Exit

- scene=solution (goal clear, path undecided), goal / scope approved, and not goal-unclear (requirement) or embed (increment).
- Map leads with route / boundary forks, each with depth; goals concrete — never "what's a good design".
- Bands written; facts cover constraints and route options; scope bounds modules and interfaces.
- Route A vs B load-bearing with comparable costs → mark for caller decision. Don't decide.
