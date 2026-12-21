# Execution ledger

The ledger is `implement`'s evidence trail, one entry per batch. It records what was done and what was observed inside the approved contract; it is not an acceptance verdict and not a design document. `steer` reads it to continue or to request re-approval.

## Per-batch entry

| Field | Content |
|---|---|
| Intent | What this batch changes and which contract clause it serves (clause + source) |
| Change surface | Files / modules touched, diff scope, dependencies used |
| Ran & results | Commands and checks run, each with its outcome as observed |
| Uncovered & risk | What was not run or not covered, unknowns, remaining risk |
| Autonomous decisions | Local choices made under the contract's `autonomous` scope (e.g. private naming, local statement organization, ordinary data structures inside established interfaces), each with its reason |
| Conflicts | Load-bearing conflicts: code facts (sourced), contract clause, impact, alternatives, status (awaiting re-approval / resolved by …); `none` when there are none |

## Template

```text
batch: <n> — <intent>
contract: <clause> | source: <issue / shape contract item>
change surface: <files / modules / diff range>
ran & results:
  - <command or check> → <observed result>
uncovered & risk: <not run / not covered / unknowns / remaining risk>
autonomous decisions:
  - <decision> — <reason>
conflicts:
  - <none | code fact (source) | contract clause | impact | alternatives | status>
```

## Global red lines

The global red lines in [../SKILL.md](../SKILL.md) apply to every ledger entry: facts carry their source (file:line, command output, log excerpt), unknowns stay unknowns, conclusion slots are never written, no gate verdict is recorded, and a locked decision is never recorded as changed without a re-approval link.

## Hand-back to steer

Return with the batch: change surface, ledger entries, local verification report (what ran / result / what did not run / remaining risk), and any load-bearing conflict reports. `steer` decides whether to continue, request re-approval, route to `bug-diagnose`, or move toward acceptance. Local edits stay on the current branch.