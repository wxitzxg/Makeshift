# Chain Workflow: grill-with-docs → to-spec → to-tickets → implement-spec → submit

The chain is this repo's user-invoked delivery workflow: five commands the user runs in order to take a design question to a merged pull request. This file tells agent consumers what the chain is, in what order its five commands run, and how it relates to `steer` — so that reading steer's "sole orchestrator" responsibility (see the steer entry in [../architecture/baseline.md](../architecture/baseline.md)) is not misread as the chain being a violation of it.

## The five steps, in order

Each command is invoked on its own, in this order:

1. `grill-with-docs` — opens the design session. It loads the architecture baseline and runs the interview from it.
2. `to-spec` — turns the session's settled decisions into a spec issue, labelled `spec` (see [triage-labels.md](./triage-labels.md)).
3. `to-tickets` — splits the spec into tickets and publishes them per the tracker conventions (see [issue-tracker.md](./issue-tracker.md)).
4. `implement-spec` — implements the tickets one by one, with the baseline hard gate before coding.
5. `submit` — commits the branch, opens the pull request, and closes the chain out.

The output of each step is the input of the next: `grill-with-docs` produces the consensus `to-spec` writes down, `to-spec` produces the spec `to-tickets` splits, `to-tickets` produces the tickets `implement-spec` works through, and `submit` finishes what `implement-spec` built.

## Parallel entry, not a routed flow

The chain is a **user-invoked parallel entry**: the user invokes each command directly. It coexists with `steer` the same way `wayfinder` does — an alternate way into the skill pack, not a path `steer` dispatches.

This resolves the apparent conflict with steer's "sole orchestrator" wording: that uniqueness is scoped to **a single work item** — within one work item, `steer` is the only orchestrator. The chain lives outside any single work item; it is not routed through steer, and steer does not route to it. The steer entry in the baseline says the same thing in its Not-responsible-for field. Neither workflow outranks the other; they are parallel entries serving different ways of working.

## No nesting

The five commands are flat: each is invoked standalone, one after another. No step wraps or invokes another step of the chain, and none of them re-enters itself mid-run. The chain does not call steer, and steer does not call into the chain — the two entry points stay disjoint at every step.
