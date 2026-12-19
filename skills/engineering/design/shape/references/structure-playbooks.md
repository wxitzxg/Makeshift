# Structure finalization · three paths

Pick one path to finalize. Framing lives in `skills/engineering/discover/framing/references/structure.md`; this file only lands decided solutions into contracts.

## Architecture design

In: business drivers, quality scenarios, system constraints.
Checkpoints: sensitive spots identified; trade-offs recorded; prototype or architecture evaluation evidenced.
Out: Architecture Contract — quality scenarios, structural decisions, invariants, compatibility, coexistence, migration, rollback, trade-offs.

## Behavior-preserving refactor

In: current behavior, invariants, hotspots, structural goals.
Checkpoints: characterization tests or behavior baseline present; sliceable small steps with rollback; observable behavior in guard bands, intact.
Out: Change Contract. Acceptance logic not shared with the other two paths.

## Legacy evolution

In: target outcome, seams, data and runtime dependencies.
Checkpoints: coexistence, rollout, migration, rollback, retirement — each evidenced with triggers.
Out: Change Contract + migration/rollback runbook.
