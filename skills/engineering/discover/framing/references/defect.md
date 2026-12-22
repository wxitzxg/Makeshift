# defect · framing guide

Frame with scene=defect: root-cause forks in-frame; root-cause evidence decides whether requirement or solution forks join. Building trees and pruning are grill's job; targeted questions to the user about framing uncertainty are allowed per `SKILL.md`, but fact gaps go `need light + gaps[]`. Evidence gathering is bug-diagnose's job; you bound "which root-cause class to search". Vocabulary is defined in `SKILL.md` § Nouns; boundary and crossing rules in `frame-rules.md`.

## ① Signals

Any hit → likely defect (actual behavior deviates from expectation):

- Errors, wrong results, regressions, recurrence — "this is wrong", "broken again", "why is it now…".
- Clear expected behavior to compare against; reality doesn't match.
- Not from scratch (→ requirement), not add/change (→ increment), not path-only (→ solution).
- Only technical feasibility unknown, no deviation → controlled experiment first. Not a defect.

## ② Facts to seek

- **Expectation basis**: what correct behavior is, per what — spec, old version, user expectation.
- **Raw symptom signals**: error text, wrong output, repro steps, occurrence conditions.
- **Minimal repro**: stable reproduction, minimal trigger.
- **Competing hypotheses**: root-cause classes, each with supporting / counter evidence.

## ③ Frame focus

Prioritize "which root-cause class" — it decides the whole route (hints, not interview lists). Mapping rule: two root-cause classes that point to different routes or contracts → fork candidate in-frame; a cheap reversible default → adopt and declare or exclude.

- **Local implementation bug**: wrong code → small fix + regression. No drive-by refactoring.
- **Requirement misunderstanding**: goal misread → back to requirement lens to fix the goal contract. Never disguised as "bug fix".
- **Structural design flaw**: structure invites the bug → back to architecture / refactor talk. No special-case patches at call sites.
- **Environment / data / external**: external factor → fix environment, data, or interaction contract. No blind business-code changes.
- **Not reproducible**: evidence gap → gather environment, logs, authorized observation first. Never treat non-reproducible as nonexistent.

Root-cause fork goal: `remove the uncertainty of "root cause is <class>"`, facts pointing at expectation and symptom; scope bounds repro range and modules. Name `boundary` as repro range from caller boundary clues before judging forks. Never pre-select a fix. Root cause demanding goal / structure changes → list the corresponding requirement / solution fork. Why: each class sends the fix down a different route, so misnaming the class makes the fix target the wrong place — a goal misread disguised as a bug fix blames code, a structural flaw patched at call sites hides the structure, business-code changes chase external factors, drive-by refactoring drags unrelated structure work into a code fix, and treating an evidence gap as nonexistent drops a real defect. One goal-scoped root-cause fork per class keeps each depth-orderable; pre-selecting a fix skips root-cause uncertainty, and goal/structure changes need their own lens forks.

## ④ Out of frame

**Invariants (untouchable)** (curated baseline / approved contract only; derived current state is a fact, not an invariant source):

- Behavior unrelated to the defect, approved goals, modules unrelated to the root cause — untouched. Touching = breach: stop, re-approve.

**Typical exclusions (reason + later home mandatory)**:

- Drive-by features / big refactors → separate lens, separate work item.
- Guessy fixes on thin evidence: observe first, never guess. Why: guessing on thin evidence violates facts-before-lens and hides the missing evidence.
- Non-reproducible gaps: never disguised as "doesn't exist"; hand to bug-diagnose for evidence. Why: declaring a non-reproducible bug nonexistent turns an evidence gap into a silent drop.

## ⑤ Exit

- scene=defect (why actual deviates), with a clear expectation-vs-actual gap; not "not built yet", not "want a feature".
- Frame snapshot leads with root-cause forks, each with depth; goals concrete — never "how to fix this bug" (classify the cause first, fix later).
- Invariants and exclusions written; facts cover expectation basis, raw symptoms, repro conditions; boundary named with its repro-range source; invariants sourced from curated baseline / approved contract; crossing items routed per `frame-rules.md`.
- Load-bearing cross-class root-cause fork → mark for caller decision. Don't decide.
