# defect · framing guide

Frame with scene=defect: root-cause forks in-frame; root-cause evidence decides whether requirement or solution forks join. Never build trees or prune. Evidence gathering is bug-diagnose's job; you bound "which root-cause class to search".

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

## ③ Map focus

Prioritize "which root-cause class" — it decides the whole route (hints, not interview lists):

- **Local implementation bug**: wrong code → small fix + regression. No drive-by refactoring.
- **Requirement misunderstanding**: goal misread → back to requirement lens to fix the goal contract. Never disguised as "bug fix".
- **Structural design flaw**: structure invites the bug → back to architecture / refactor talk. No special-case patches at call sites.
- **Environment / data / external**: external factor → fix environment, data, or interaction contract. No blind business-code changes.
- **Not reproducible**: evidence gap → gather environment, logs, authorized observation first. Never treat non-reproducible as nonexistent.

Root-cause fork goal: `remove the uncertainty of "root cause is <class>"`, facts pointing at expectation and symptom; scope bounds repro range and modules. Never pre-select a fix. Root cause demanding goal / structure changes → list the corresponding requirement / solution fork.

## ④ Out of frame

**Invariants (untouchable)**:

- Behavior unrelated to the defect, approved goals, modules unrelated to the root cause — untouched. Touching = breach: stop, re-approve.

**Typical exclusions (reason + later home mandatory)**:

- Drive-by features / big refactors → separate lens, separate work item.
- Guessy fixes on thin evidence: observe first, never guess.
- Non-reproducible gaps: never disguised as "doesn't exist"; hand to bug-diagnose for evidence.

## ⑤ Exit

- scene=defect (why actual deviates), with a clear expectation-vs-actual gap; not "not built yet", not "want a feature".
- Map leads with root-cause forks, each with depth; goals concrete — never "how to fix this bug" (classify the cause first, fix later).
- Bands written; facts cover expectation basis, raw symptoms, repro conditions; scope bounds repro range.
- Root-cause class load-bearing, cross-class, costs comparable → mark for caller decision. Don't decide.
