# Reframe · rules

Re-shoot is decided by this file and declared. Re-shoot is normal viewfinder use, not failure. Vocabulary is defined in `SKILL.md` § Nouns.

## Trigger

Re-shoot on **new sourced facts** when either holds:

- The new fact invalidates the old `scene` (lens); or
- The new fact changes the frame surface — any change in lens, boundary, in-frame, invariants, or exclusions field membership or source.

Why: checking only lens changes misses scope and boundary changes, and a pure subjective new angle is not a fact.

## Test

All required:

- New facts are **sourced** (caller-supplied `fact｜source`, whether returned by investigate or supplied directly by the caller);
- They invalidate the lens or change the frame surface above;
- Re-shoot produces `Frame snapshot v<N+1>` with the diff. A new lens without new sourced facts is not a re-shoot.

"Another angle looks nice" → no re-shoot; record as exclusion. Missing facts → `need light + gaps[]`, not a re-shoot.

## Diff (three elements, all mandatory)

| Element | Content |
|---|---|
| prev→new lens | old and new `scene`, each named |
| triggering facts + source | which fact, which source, invalidating the old lens or changing the frame surface |
| fate of decided items | which in-frame decisions die, which survive; dead ones state whether they return to grill for re-approval |

Why: a missing diff is a silent reframe — approved contracts become orphans and the change is hidden from whoever approved.

## Hard constraints

A silent reframe is forbidden. Silent replacement orphans approved contracts — same root as "locked never silently replaced". After re-shoot, hand the new snapshot back to the caller for the guard gate: the frame changed, so did the decision premises.

Locked items never auto-unlock. Unlocking needs explicit authority approval, written into the diff.

Locked item overturned by new facts: pause that part, state impact, wait for re-approval — never silent. Pruned branches keep their reason. Revival (e.g. QueryBean → SyncQuery) re-approves at the original fork, never by patching downstream. Why: a pruned branch without its reason gets re-litigated or silently dropped, and patching downstream bypasses the fork's original approval, orphaning the approved contract.