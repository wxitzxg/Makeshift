# increment · framing guide

Frame with scene=increment: requirement and solution forks in-frame together, depth-ordered; unchanged existing behavior stays out. Never interview, build trees, or prune.

## ① Signals

Any hit → likely increment (behavior and structure both change):

- Running system / module exists; ask is "add one", "change it", "make it also support…".
- Wording names existing features, config keys, interfaces, pages — current-state context present.
- Not from scratch (→ requirement), not path-only (→ solution), not deviated behavior (→ defect).

## ② Facts to seek

- **Current chain**: how it works now — entries, config model, call chain, data flow.
- **Reuse points**: existing structures that can carry the ask — config model, mount points, interfaces.
- **Blast radius**: which modules, public interfaces, existing behaviors the change touches.
- **Compat & migration**: must old data / behavior hold? Switches, rollback needs.

## ③ Map focus

Four fork classes together (hints, not interview lists):

- **Requirement boundary**: add or not; how far this round; explicit non-goals.
- **Route — reuse vs new**: extend the chain, or start one? (Evidence: "add an apiBaseUrl config" → requirement fork "config or not" + solution fork "reuse AppConfigMount vs new config model" on one map — grill takes one concrete goal per round.)
- **Compat vs change**: keep old behavior / interfaces, or allow change? How wide?
- **Boundary**: which module / layer contains the change; no spill into neighbors.

Each fork gets its own goal, facts pointing at the current state; scope bounds modules and blast radius. Priority is processing order — never "ask all requirement forks before any solution fork".

## ④ Out of frame

**Invariants (untouchable)**:

- Existing behavior not asked to change, old interface / data compat promises, neighboring modules — untouched. Touching = breach: stop, re-approve.
- Compat-vs-change unapproved → treat as "keep old behavior". Never change first, approve later.

**Typical exclusions (reason + later home mandatory)**:

- Drive-by optimization of unrelated modules → separate work item.
- Migration details beyond this round: decide "change or not" first; migration waits for shape.
- No drive-by refactoring of unrelated modules.

## ⑤ Exit

- scene=increment (embedding into existing behavior + structure), and not goal-unclear (requirement) or deviated (defect).
- Requirement and solution forks on one fact-backed map, each with depth; goals concrete — never "how to implement this feature".
- Bands written; facts cover current chain and reuse points; scope bounds modules and blast radius.
- Reuse-vs-new load-bearing with comparable costs → mark for caller decision. Don't decide.
