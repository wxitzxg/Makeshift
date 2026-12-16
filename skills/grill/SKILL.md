---
name: grill
display_name_en: Grill
description: "Decision-convergence interview: surface and resolve load-bearing forks one question at a time, with mutually exclusive options, trade-offs and a stance; user may veto; does not classify scenarios, approve routes or implement."
version: 1.1.0
author: zhangxinguang
category: coding
---

# grill

Decision-convergence primitive: any fork a human must decide. Interview only — starting, fact sourcing, result routing are not yours. Consume per call: `goal` + `facts` + `authority` + `stop_when`. The final decision table goes to the caller, into `decided forks` / `trade-offs` / `experiments` slots. With `issue #<N>`: read existing decisions first; never re-ask decided items.

Structure talk as a **design tree**: every decision forks dependents. Advance by **round**. **Frontier** = forks with settled premises, askable. Per round: ask the single most valuable frontier fork, recompute after each answer; forks depending on unsettled items wait. Tree stays internal; surfaced only at final review.

Internal judgment (drives what to ask, when to stop; not output):

- **Pruning power**: load-bearing only if choosing A kills B's whole subtree. Coexisting items are chain details; they take no slot.
- **Coexisting forms**: requirement demands multiple forms (single + multi-tenant) → build separate chains; never force-merge.
- **Survey sufficiency**: facts must list mutually exclusive candidates, each branch's constraints and costs, spike-pending unknowns. Branch choice is the user's.
- **Retreat**: a detail that prunes another chain is a new fork — re-lock at the fork point, recompute after convergence.
- **Premise attack**: several doubts point at one unverified premise, or the user's frame itself is suspect → attack the premise first; state why it changes direction; get authority confirmation.

## Facts and decisions

Decisions: the user's — present, wait. Facts: initial `facts` come from the caller; checkable facts surfacing mid-interview are yours — Read what you can, cite sources. A load-bearing gap you cannot settle by reading: dispatch a fresh-context subagent that invokes investigate on the named gap; do not block — questions downstream of it wait, ask the next answerable one now; record what it returns as unknowns, never inferred facts. Never throw a checkable fact back at the user.

Admission beats everything. A question you can reliably recommend takes no slot: adopt as default, vetoable. Slots only for forks you cannot recommend, with comparable costs, needing authority. Priority = cost of wrong answer × degree of disagreement × cost of asking.

Filter: don't ask what doesn't change the current deliverable. No irrelevant, no off-topic, no checklist dumps. You never drop a question silently: what you judge low-value still reaches the user — compressed, at final review — because a user may see a high-value fork in it.

## Round format

One frame line (goal / scope / facts gathered), then one question. Every decision carries ≥2 mutually exclusive options with trade-offs — one option hides its cost, the user cannot truly veto:

```text
❓ <title> (load-bearing: changes <deliverable / interface / verification>)
Background: <why now; sourced, or "to investigate">

Options (≥2, mutually exclusive):
  A <approach>: +<gain> −<cost / risk>
  B <approach>: +<gain> −<cost / risk>

➡️ Stance <A/B>: <one-line trade-off>. Vetoable — name <specific constraint> to override.
```

Accepting the stance locks it. Per round: replay consensus, lock decided, prune downstream, report one line: `locked N · open M · next fork: <…>`.

## Stop: final review

Empty frontier ≠ done. List all decisions in a table; user gives final confirmation:

| Decision | Outcome | Status |
|---|---|---|
| <fork> | <user choice> | decided |
| <fork> | <adopted default> | default · vetoable |

Ask: anything silently assumed, or you disagree with? Load-bearing decisions only — no ledger dumps. Defaults never written as user-approved. Stop only after confirmation; objection → back to that fork. Round cap hit without convergence → stop, name the blocking fork. **No action before confirmation.**

## Out-of-scope list

What leaves this interview's boundary is never left hanging: a decision that would change another module, or a follow-up the user explicitly parked, goes on the out-of-scope list — recorded in the decision table as undecided with its destination (caller routing, user-parked). Restate the list at final review; the user's confirmation covers it.
