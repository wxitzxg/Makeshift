# increment · framing guide

Frame with scene=increment: requirement and solution forks in-frame together, depth-ordered; unchanged existing behavior stays out. Grill-style interviewing, building trees and pruning are grill's job; targeted questions to the user about framing uncertainty are allowed per `SKILL.md`, but fact gaps go `need light + gaps[]`. Vocabulary is defined in `SKILL.md` § Nouns; boundary and crossing rules in `frame-rules.md`.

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

## ③ Frame focus

Four fork classes together (hints, not interview lists). Mapping rule: two answers that lead to different contracts or routes → fork candidate in-frame; a cheap reversible default → adopt and declare or exclude.

- **Requirement boundary**: add or not; how far this round; explicit non-goals.
- **Route — reuse vs new**: extend the chain, or start one? (Evidence: "add an apiBaseUrl config" → requirement fork "config or not" + solution fork "reuse AppConfigMount vs new config model" in one Frame snapshot — grill takes one concrete goal per round.)
- **Compat vs change**: keep old behavior / interfaces, or allow change? How wide?
- **Boundary**: which module / slice contains the change; no spill into neighbors. Name `boundary` as module/slice from caller boundary clues before judging forks.

Each fork gets its own goal, facts pointing at the current state; scope bounds modules and blast radius. Priority is processing order — never "ask all requirement forks before any solution fork". Why: one fork per uncertainty keeps each goal fact-backed; shared depth lets the most load-bearing fork lead regardless of class, while serial lens phases hide cross-class tradeoffs and delay the answer later discussion rests on.

## ④ Out of frame

**Invariants (untouchable)** (curated baseline / approved contract only; derived current state is a fact, not an invariant source):

- Existing behavior not asked to change, old interface / data compat promises, neighboring modules — untouched. Touching = breach: stop, re-approve.
- Compat-vs-change unapproved → treat as "keep old behavior". Never change first, approve later. Why: changing first silently breaks old behavior the user may still rely on; the safe default keeps behavior until approval flips it.

**Typical exclusions (reason + later home mandatory)**:

- Drive-by optimization of unrelated modules → separate work item.
- Migration details beyond this round: decide "change or not" first; migration waits for shape. Why: deciding change or not sets whether migration is needed at all; ruling migration details before that invites work for a change that may be rejected.
- No drive-by refactoring of unrelated modules.

## ⑤ Exit

- scene=increment (embedding into existing behavior + structure), and not goal-unclear (requirement) or deviated (defect).
- Requirement and solution forks in one fact-backed Frame snapshot, each with depth; goals concrete — never "how to implement this feature".
- Invariants and exclusions written; facts cover current chain and reuse points; boundary named with its module/slice source; invariants sourced from curated baseline / approved contract; crossing items routed per `frame-rules.md`.
- Load-bearing reuse-vs-new fork → mark for caller decision. Don't decide.
