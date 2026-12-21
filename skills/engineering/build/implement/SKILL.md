---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

# implement

Implement approved work in small batches inside the implementation contract. You do not decide the route, approve acceptance, or rewrite the goal.

## Baseline gate

`docs/architecture/baseline.md` is a hard gate. When it is missing, refuse to run before reading the ticket: name the baseline as the missing gate, and point at `/setup` when legacy architecture documents exist (`GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`), or at `/fence-wright` on a fresh repo.

Call the Skill tool with "fence-walker" at the start, so a positioning decision that settles during the build lands in the curated zone as it happens.

Before building, read the baseline slice for every module the work touches: the curated zone first, then the derived zone, in the order `docs/agents/architecture.md` fixes. A module with no curated entry is `inferred`. Keep the change inside the module's responsibility, allowed dependencies, seam contract, and the global red lines.

## Branch gate

Resolve the current branch before building:

```bash
git rev-parse --abbrev-ref HEAD
```

If it is the default branch (`main` or `master`), branch off it first so the
work never lands on the default branch. Ask one `AskUserQuestion` to name it:
`Auto: <proposal>` (default) or `Type my own`. The proposal is a short
kebab-case slug from the ticket, the spec title, or the latest commit subject,
whichever is nearest. Then `git switch -c <name>`.

## Before building: plan and contract

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Read the plan and approved implementation contract for the ticket before touching code (§1.5.2 plan semantics):

- **Plan** is the code-level overall change approach between requirement and task: methods, files, modules, key type changes, alternatives and risks at whole-approach grain — not a line-by-line script, and not written into the ticket text. Read it where the spec carries it (the spec issue's overall-approach section or a linked plan issue).
- **Implementation contract** states each decision as `locked` (changing it needs re-approval), `autonomous` (decide inside the stated scope), `experimental` (resolved by a named experiment with success/fail criteria), or `rejected` (out of scope).
- **`verification_seams`** and their oracles come from shape's finalized contract. Never re-ask the user to confirm seams or establish a new one during implementation.
- Missing plan, contract, or `verification_seams` → stop and ask the caller. Do not invent a contract.

## Batch discipline

Every batch has: clear intent, limited blast radius, runnable or checkable, independently reviewable, matching verification, revertible. A mechanical slice that cannot be independently verified is a formal split, not a batch.

Choose the verification means by batch type (§4.10.1):

- **New behaviour / test-first batch**: call the Skill tool with "tdd". Its seams are the contract's `verification_seams`; tdd's "agree seams with the user" step is already settled there.
- **Pure refactor**: characterization tests and behaviour comparison first.
- **Performance**: establish a credible baseline first.
- **Technical unknown**: controlled spike; conclusions return to the contract, experimental code does not ship.
- **Docs / config / generated output**: checks matching the risk.

TDD is an important tool, not the only one. A seam the contract does not cover is a load-bearing conflict; never establish one privately.

## Load-bearing conflict protocol (§4.10.2)

Contract-internal local autonomy may continue: private naming, local statement organization, ordinary data structures inside established interfaces. Record these in the ledger.

A load-bearing conflict is a divergence from the approved contract that local autonomy cannot absorb. Stop the conflicting part, then:

1. Record the code facts and the contract clause, both sourced.
2. State the impact and the alternatives.
3. Wait for re-approval from the authorized approver.
4. Update the contract and verification, then continue.

Examples: replacing an approved module or query model, expanding the public interface, changing pagination or DSL exposure, adding migration scope. Never implement the "better" option first and report it in the summary — that is ex-post notification disguised as ex-ante approval. Never silently expand the contract.

## Ledger and local verification

Keep the ledger in [references/execution-and-ledger.md](references/execution-and-ledger.md). Per batch record: intent, change surface, ran & results, uncovered & risk, autonomous decisions, conflicts.

Local verification reports state: what ran, the result, what did not run, and the remaining risk. Never write "not run" as "pass".

Global red lines:

- Facts carry their source; unknowns are never written as facts.
- Do not write work-item conclusion slots — `steer` is the sole writer.
- Never write a gate verdict (`PASS` / `BLOCKED` / `UNKNOWN`); completion acceptance belongs to `steer` and the authority.
- Never record a locked decision as changed without a re-approval link; a conflict stays awaiting re-approval until the approver resolves it.

## Verification rhythm

Run typechecking regularly and single test files regularly; run the full test suite once at the end. A local test failure whose cause is unknown → hand off to `bug-diagnose`, which returns diagnosis evidence and a suggested scene.

## Batch close

At the close of each batch, call the Skill tool with "code-review" (two-axis, discovery-only, no adjudication, no gate effect). Fix the findings you can resolve inside the contract; load-bearing conflicts go back for re-approval.

Do not call `work-seal` (suspended per ADR 0003). Completion acceptance stays with `steer` and the authority.

## Boundaries

- Do not modify locked items, do not accept or declare completion, do not redefine the goal, do not write conclusion slots.
- Hand back to `steer`: the changes, ledger, local verification results, and any load-bearing conflict reports, so it can continue or request re-approval.
- Commit your work to the current branch.