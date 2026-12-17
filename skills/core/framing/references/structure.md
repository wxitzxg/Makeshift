# structure · framing guide

Frame with scene=structure: "behavior unchanged, quality or structure improved" in-frame; observable behavior stays out. Never interview, build trees, or prune.

## ① Signals

Any hit → structure lens (target is a quality attribute, not a feature):

- Wording: "refactor / apply design patterns / extensibility / maintainability / remove duplication / decouple / split duties".
- Clear quality ask, **without changing external observable behavior** — "swap this if-else for strategy, behavior unchanged".
- Dependencies, boundaries, module duties, or migration fall short of the goal. Architecture design, behavior-preserving refactor, legacy evolution all live here.
- Not feature add/change (→ increment), not goal-unclear (→ requirement), not deviated (→ defect), not goal-set-path-missing (→ solution).
- Observable behavior must also change → not pure refactor. Switch to increment or legacy evolution. Never hide feature changes inside refactoring.

## ② Facts to seek

- **Current structure**: module / class duties, call chains, data flow, dependency direction, duplication, hotspots.
- **Invariants**: which observable behaviors must hold — interface contracts, return semantics, edge / error behavior, concurrency and timing.
- **Quality criteria**: which attribute this round optimizes, what counts as better (fewer core edits per new variant, complexity / duplication, dependency direction, testability).
- **Verification seams**: characterization tests, behavior diffs, snapshots, trusted baselines. Missing → add first; never "looks cleaner".
- **Migration & rollback**: sliceable steps, coexistence, rollback, whether public interfaces may move.

## ③ Map focus

Four fork classes (hints, not interview lists):

- **Quality goals**: extensibility vs maintainability vs testability vs performance — conflicts, priority, what counts as done.
- **Behavior-preservation boundary**: strict behavior-freeze (pure refactor) vs allowed internal interface / boundary changes (redesign); the latter needs an explicit allowed-change list.
- **Structure route**: strategy / template method / dependency inversion vs extract-and-move; each's migration cost, blast radius, **over-engineering risk** (patterns for patterns' sake).
- **Verification evidence**: what proves "behavior unchanged"; how quality attributes are observable; slice acceptance points.

Each fork gets its own goal, facts pointing at structure and invariants; scope bounds modules, interfaces, slice range. Four classes share one map, depth-ordered, one grill entry — never "quality goals first, then route".

## ④ Out of frame — the lifeline. Write it; never just assume it.

**Invariants (untouchable)**:

- **Observable behavior**: interface contracts, return semantics, edge / error behavior, concurrency and timing — untouched. Touching = breach: stop, re-approve.
- **Locked items**: approved goals, public interface promises, decided solutions — never re-adjudicated via refactor.
- Observable behavior must change → authority approval + written allowed-change list, else breach.

**Typical exclusions (reason + later home mandatory)**:

- Drive-by bug fixes / features → separate defect / increment lens, separate work item.
- Optimizing other quality attributes: priority unset, not this round.
- Undecided forks: state reason and home; never stuffed in-frame.

## ⑤ Exit

- scene=structure (quality / structure goal), and this round declared behavior-preserving refactor or redesign.
- Four fork classes on one fact-backed map, each with priority; goals concrete — never "what's a good design".
- Bands written, including observable-behavior list and evidence method; facts cover structure, invariants, criteria, seams.
- Solution forks converged + code form needs finalizing → shape; shape lands contract and seams, no re-interview.
- "Behavior-freeze vs allowed change" or quality priorities load-bearing with comparable costs → mark for caller decision. Don't decide.
