# Reframe · rules

Re-lensing is decided by this file and declared.

## Trigger

New facts may overturn the old framing; re-lensing is allowed. It is normal viewfinder use, not failure. The trigger is **facts that change `scene`** — never "another angle looks fine".

## Test

Both required:

- New facts change this round's **primary uncertainty class** (old `scene` invalid);
- The facts came from fill light (investigate), not subjective reclassification.

"Another angle looks nice" → no reframe; record as exclusion.

## Declaration (three elements, all mandatory)

| Element | Content |
|---|---|
| prev→new lens | old and new `scene`, each named |
| triggering facts | which fact, which source, invalidating the old lens |
| fate of decided items | which in-frame decisions die, which survive; dead ones state whether they return to grill for re-approval |

## Hard constraints

Never reframe silently. Silent replacement orphans approved contracts — same root as "locked never silently replaced". After re-shoot, hand the new snapshot back to the caller for the guard gate: the frame changed, so did the decision premises.

Locked items never auto-unlock. Unlocking needs explicit authority approval, written into the declaration.

Locked item overturned by new facts: pause that part, state impact, wait for re-approval — never silent. Pruned branches keep their reason. Revival (e.g. QueryBean → SyncQuery) re-approves at the original fork, never by patching downstream.
