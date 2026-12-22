# requirement · framing guide

Frame with scene=requirement: goal / scope forks in-frame; approved routes and unrelated scope stay out. Solution facts that change goals or costs enter the Frame snapshot too. Grill-style interviewing, building trees and pruning are grill's job; targeted questions to the user about framing uncertainty are allowed per `SKILL.md`, but fact gaps go `need light + gaps[]`. Vocabulary is defined in `SKILL.md` § Nouns; boundary and crossing rules in `frame-rules.md`.

## ① Signals

Any hit → likely requirement (goal unknown, even if tech terms were given):

- New idea, new system, vague wish — "I want to build…", "can we have…".
- Goals, behavior, value unclear — no definition of "what counts as done".
- No existing system to attach to (exists + add/change → increment; behavior deviates → defect).

## ② Facts to seek

These are classification-changers; framing does not investigate — when missing and needed to finish the frame, return `need light + gaps[]` naming the gap class so the caller sends investigate (code facts as needed, not mandatory first):

- **Stakeholders & scenarios**: who uses it, where, what pain.
- **Existing workarounds**: how it's solved today; nearby implementations to learn from.
- **Constraints**: hard limits — compliance, performance, budget, existing commitments.
- **Value anchor**: what outcome counts as valuable — observable signals.

## ③ Frame focus

Three priorities (mapping hints, not interview lists). Mapping rule: two answers that lead to different goals or contracts → fork candidate in-frame; a cheap reversible default → adopt and declare or exclude.

- **Do vs don't**: scope boundary — this round's targets vs explicit non-goals. Name `boundary` as goal/non-goals from caller boundary clues before judging forks.
- **Value vs cost**: worth it? Conflicting goals — who wins?
- **Normal vs abnormal behavior**: expected behavior at edges and under failure.

Each fork gets its own goal: `remove the uncertainty of "<fork>"`, backed by facts pointing at goals and constraints; scope bounds that fork. Code facts forming constraints → list a separate solution fork. Never pre-answer solution inside a requirement fork. Why: one fork per uncertainty keeps each goal fact-backed and independently depth-ordered; folding code constraints into a requirement fork or pre-answering solution hides a solution decision under goal talk.

## ④ Out of frame

**Invariants (untouchable)** (curated baseline / approved contract only; derived current state is a fact, not an invariant source):

- Approved routes, existing interface promises, behavior outside this round's goal — untouched. Touching = breach: stop, re-approve.
- Never pre-write implementation paths into requirement forks. Never piggyback code changes onto requirement talk. Why: pre-writing paths or piggybacking code pre-answers solution forks without their own admission check.

**Typical exclusions (reason + later home mandatory)**:

- Implementation paths, code organization → solution lens; goal unset, "how" waits.
- Explicitly dropped goals: "no X; handled in work item Y".
- Undecided implementation details: not ruled here, not disguised as decided. Why: an undecided detail recorded as decided acts as a false invariant and shuts down a solution fork that belongs to another round.

## ⑤ Exit

Framing is right when:

- scene=requirement (goal / value / scope undecided), and not "only code path left" (solution) or "attach to existing" (increment).
- Frame snapshot leads with goal / scope forks, each with depth; every goal concrete — never "what do you want to build".
- Invariants and exclusions written; facts cover stakeholders, outcomes, constraints; boundary named with its goal/non-goals source; invariants sourced from curated baseline / approved contract; solution forks only with fact backing; crossing items routed per `frame-rules.md`.
- Load-bearing "A vs B" fork → mark for caller decision. Don't decide.
