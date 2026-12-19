---
name: mr-review
description: "Advisory review of an open pull request along four axes (architecture, design, correctness, intent) with PR metadata checks. Produces an adjudicated report — Request changes / Approve — that recommends but never blocks. User-invoked after /submit. Use when the user wants an MR/PR reviewed before merging."
disable-model-invocation: true
---

Review an open pull request on GitHub. The request is judged along four axes; the report opens with a decision — `Request changes` or `Approve` — that is **advisory**: nothing blocks the merge, the decision only organizes the findings. Everything `should-fix` or `nit` becomes a follow-up issue.

This skill reviews **your own pipeline's output** (the integration branch `/submit` turned into a PR). It is not a gate and carries no tri-state semantics: only the user accepts risk or declares the work done. Run it manually after `/submit`; nothing triggers it automatically.

Read [REVIEW-RUBRIC.md](REVIEW-RUBRIC.md) for the axes and blocking criteria. Read [OUTPUT-FORMAT.md](OUTPUT-FORMAT.md) before drafting.

## 1. Pin the request

Accept a URL, `#36`, `36`, or a branch. Resolve the host from `origin` (`git remote get-url origin`); this skill ships for GitHub (`gh`). Read the title, description, source and target branches, head SHA, commits, comments, conflicts, pipeline status, and linked issues.

**Done when** title, description, head SHA, target branch, commits, and linked issues are in hand.

## 2. Build the worktree

```bash
git fetch origin <source-branch> <target-branch>
git worktree add --detach <tmpdir>/mr-review-<n> <head-sha>
```

Run every read there. Remove it when the run ends.

**Done when** `git rev-parse HEAD` equals the head SHA.

## 3. Preflight

```bash
base=$(git merge-base origin/<target-branch> <head-sha>)
git log "$base"..<head-sha> --oneline
git diff "$base"...<head-sha>
```

Stop with `Blocked by preflight` and the exact remedy when the review is invalid: empty diff, conflicts, unfetchable head or worktree, a non-converged diff (the PR's merge commit ref differs from the local merge base), or a stale diff (files the PR page lists that the local diff does not touch).

A missing description, a failing pipeline, and unlinked closed issues are **findings, not blockers** (Axis 4).

**Done when** a preflight verdict is recorded.

## 4. Load context

When `docs/architecture/baseline.md` is missing from the worktree, **refuse the review**: stop before dispatching the axes, read no legacy path, and name the baseline as the missing gate. Point at `/setup` when legacy documents (`GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, `docs/decisions/`) exist, and at `/fence-wright` on a fresh repo. A missing baseline is not an `Approve`, a `Request changes`, or a `Blocked by preflight`; it is a refusal to review.

Read `docs/agents/architecture.md` first. It is the single source for the layout and the read order. Then read the sources it names: the baseline (curated zone first, then derived), the glossary or the glossary the map names, the ADRs, and the conventions. Parse the baseline against `docs/agents/baseline-format.md`. Do not fall back to a legacy path.

Build the **baseline slice** for the touched modules: responsibility, non-responsibility, allowed and forbidden dependencies, entry points, seam contracts, red lines, relevant ADRs. A module without an entry is reviewed from its code and public interface, and its conclusions are labelled **inferred**.

Record a baseline that is stale about pre-existing code as a **gap**, never a blocking finding. When the diff redefines a module's positioning, entry point, dependency, seam contract, or red line and the baseline carries no matching change, that is **blocking**.

Write the claimed intent in one sentence from the title, description, linked issues, commits, and any spec the branch's tickets point at (search `docs/`, `specs/`, `.scratch/`). An empty description makes the intent `inferred`.

**Done when** the baseline gate passed, every touched module has a cited entry or an `inferred` label, every stale pre-existing fact is recorded as a gap, and the intent has a source.

## 5. Dispatch the axes

Start each axis agent with a fresh context. Axes 1 (architecture and placement) and 4 (intent and scope) read the full diff. Axes 2 (design and reuse) and 3 (correctness and tests) read it whole when small; above 20 files or 800 changed lines, group by module or directory and give each group its own agent.

Each brief carries the worktree path, the diff command, the baseline slice, the PR metadata (title, description, linked issues, pipeline status), the intent, and the rubric. Each finding cites `path:line`; judgement calls are named; a severity is proposed. The agent reviews directly, spawns no agents, and invokes no other review skill.

**Done when** every axis and every file group has reported.

## 6. Verify blocking findings

Each candidate blocking finding goes to a fresh verifier with the cited location, the baseline or ADR line, and the claimed defect. It returns `CONFIRMED`, `REJECTED`, or `DOWNGRADE` (to `should-fix` or `nit`). The verifier reviews directly, spawns no agents, and invokes no other review skill.

Drop rejected findings, apply downgrades, and recompute the decision. `should-fix` and `nit` stay unverified.

**Done when** every blocking finding has a verdict, and the draft holds only confirmed or downgraded findings.

## 7. Decide

| Condition | Decision |
| --- | --- |
| Preflight blocked the review | `Blocked by preflight` |
| At least one confirmed blocking finding | `Request changes` |
| No blocking findings | `Approve` |

The decision is **advisory**. It opens the report and recommends; it stops no merge and holds no authority. A blocking finding cites a baseline entry, an ADR, a documented convention, or a concrete failure path. A preference is `should-fix` or `nit`.

**Done when** the decision follows from the verified findings, and the report names the rule that produced it.

## 8. Draft

Follow [OUTPUT-FORMAT.md](OUTPUT-FORMAT.md): decision first, findings by axis with evidence, why, and fix, then an ordered fix plan for the blocking items. Group `should-fix` and `nit` findings into follow-up issues by module or theme; a pre-existing problem goes to an issue or a baseline gap, never the blocking list.

**Done when** the draft note and the proposed issue list are ready to read.

## 9. Publish

Show the draft and the issues. Publish after the user confirms, following the publication checklist in OUTPUT-FORMAT.md. Remove the worktree whether the result is published or declined.

### Sticky summary note

The PR carries **one** review note, not one per run. Before posting, search the PR comments for one whose first line **starts with** `## MR review:` (prefix match only — the decision word after the colon changes on re-review and must not break the match). When found, **edit** that comment in place (incremental update, never a new comment); when absent, create it. This keeps the note current across re-runs.

### Inline line comments

Post blocking findings as inline review comments on the cited `path:line` when the host supports it (`gh api` repos/.../pulls/.../comments). A finding that was downgraded or rejected is never posted inline.

### Re-review

On a second run for the same PR:

1. Read the new head SHA and rebuild the worktree.
2. Search open issues that reference the PR, and skip duplicates.
3. State at the top of the note which earlier findings are now fixed.

**Done when** the result is published or explicitly declined, and the worktree is removed.
