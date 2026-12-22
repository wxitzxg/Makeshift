# structure · framing guide

Frame with scene=structure: "behavior unchanged, quality or structure improved" in-frame; observable behavior stays out. Grill-style interviewing, building trees and pruning are grill's job; targeted questions to the user about framing uncertainty are allowed per `SKILL.md`, but fact gaps go `need light + gaps[]`. Vocabulary is defined in `SKILL.md` § Nouns; boundary and crossing rules in `frame-rules.md`.

## ① Signals

Any hit → structure lens (target is a quality attribute, not a feature):

- Wording: "refactor / apply design patterns / extensibility / maintainability / remove duplication / decouple / split duties".
- Clear quality ask, **without changing external observable behavior** — "swap this if-else for strategy, behavior unchanged".
- Dependencies, boundaries, module duties, or migration fall short of the goal. Architecture design, behavior-preserving refactor, legacy evolution all live here.
- Not feature add/change (→ increment), not goal-unclear (→ requirement), not deviated (→ defect), not goal-set-path-missing (→ solution).
- Observable behavior must also change → not pure refactor. Switch to increment or legacy evolution. Never hide feature changes inside refactoring. Why: a hidden feature change rides past increment's goal/contract admission and breaks the behavior-freeze boundary.

## ② Facts to seek

- **Current structure**: module / class duties, call chains, data flow, dependency direction, duplication, hotspots.
- **Invariants**: which observable behaviors must hold — interface contracts, return semantics, edge / error behavior, concurrency and timing.
- **Quality criteria**: which attribute this round optimizes, what counts as better (fewer core edits per new variant, complexity / duplication, dependency direction, testability).
- **Verification seams**: characterization tests, behavior diffs, snapshots, trusted baselines. Missing → add first; never "looks cleaner". Why: without a pre-agreed verification seam, "behavior unchanged" is unprovable and "looks cleaner" passes as evidence.
- **Migration & rollback**: sliceable steps, coexistence, rollback, whether public interfaces may move.

## ③ Frame focus

Four fork classes (hints, not interview lists). Mapping rule: two answers that lead to different quality targets or contracts → fork candidate in-frame; a cheap reversible default → adopt and declare or exclude.

- **Quality goals**: extensibility vs maintainability vs testability vs performance — conflicts, priority, what counts as done.
- **Behavior-preservation boundary**: strict behavior-freeze (pure refactor) vs allowed internal interface / boundary changes (redesign); the latter needs an explicit allowed-change list.
- **Structure route**: strategy / template method / dependency inversion vs extract-and-move; each's migration cost, blast radius, **over-engineering risk** (patterns for patterns' sake).
- **Verification evidence**: what proves "behavior unchanged"; how quality attributes are observable; slice acceptance points.

Each fork gets its own goal, facts pointing at structure and invariants; scope bounds modules, interfaces, slice range. Name `boundary` as module/slice from caller boundary clues before judging forks. Four classes share one Frame snapshot, depth-ordered, one grill entry — never "quality goals first, then route". Why: one goal scoped per fork keeps each depth-orderable; shared depth exposes quality-vs-route tradeoffs, while running quality goals first then route delays the route evidence that shapes quality priorities.

## ④ Out of frame — the lifeline. Write it; never just assume it. Why: an unwritten invariant is invisible at review, so an assumed no-touch band silently turns an allowed change into a breach.

**Invariants (untouchable)** (curated baseline / approved contract only; derived current state is a fact, not an invariant source):

- **Observable behavior**: interface contracts, return semantics, edge / error behavior, concurrency and timing — untouched. Touching = breach: stop, re-approve.
- **Locked items**: approved goals, public interface promises, decided solutions — never re-adjudicated via refactor.
- Observable behavior must change → authority approval + written allowed-change list, else breach.

**Typical exclusions (reason + later home mandatory)**:

- Drive-by bug fixes / features → separate defect / increment lens, separate work item.
- Optimizing other quality attributes: priority unset, not this round.
- Undecided forks: state reason and home; never stuffed in-frame.

## ⑤ Exit

- scene=structure (quality / structure goal), and this round declared behavior-preserving refactor or redesign.
- Four fork classes in one fact-backed Frame snapshot, each with priority; goals concrete — never "what's a good design".
- Invariants and exclusions written, including observable-behavior list and evidence method; facts cover structure, invariants, criteria, seams; boundary named with its module/slice source; invariants sourced from curated baseline / approved contract; crossing items routed per `frame-rules.md`.
- Solution forks converged + code form needs finalizing → shape; shape lands contract and seams, no re-interview.
- Load-bearing "behavior-freeze vs allowed change" or quality-priority fork → mark for caller decision. Don't decide.
