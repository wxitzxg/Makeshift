# Output format

Read this before drafting. The report is the public artifact, so its shape is fixed even when the findings are few.

## Language

Write the report, the fix plan, and the follow-up issues in the language the user is using. Keep identifiers, paths, commands, and code in English.

## The summary note

One note per pull request, updated in place across re-runs (sticky note — see SKILL.md step 9). The decision opens the note, and the findings are grouped by axis with a severity tag on each one. The first line is the note header the sticky search matches on.

```markdown
## MR review: Request changes

<One paragraph: what produced the decision, how many blocking findings there are, and what to change before the next review. State in the user's language that this decision is advisory: it recommends, it does not block the merge.>

### Findings by axis

#### Axis 1: architecture and placement

1. **`blocking` <title>** at `path:line`
   - Evidence: <the code, the baseline line, or the ADR line>
   - Why it blocks: <the rule or the failure path>
   - Fix: <the concrete change>
2. **`should-fix` <title>** at `path:line`: <one line, with the fix>

#### Axis 2: design and reuse

...

#### Axis 3: correctness and tests

...

#### Axis 4: intent and scope

...

### Follow-up issues

- <issue title>: <link, or "proposed in this run">

### Baseline gaps

- `<baseline path:line>`: <the stale pre-existing fact, and what the code actually does>. Not blocking; refresh with `/fence-wright`.

### Fix plan

1. <the first change, which unblocks the rest>
2. <the next change>
3. Rerun `/mr-review` after the blocking items are done.
```

Omit an axis subsection that has no findings. For `Approve`, keep the same body without the blocking findings and with the remaining items under their axes.

A stale baseline about pre-existing code is a gap, not a finding. Put it under `Baseline gaps`, say it is not blocking, and keep it out of `Findings by axis` and the fix plan. Omit the subsection when the baseline is current.

For `Blocked by preflight`, the body is short:

```markdown
## MR review: Blocked by preflight

<What makes the review invalid, and why the real increment cannot be trusted.>

- Remedy: <the exact command or action>
- Then: rerun `/mr-review`.
```

For a refused review, no axis ran and there is no decision. The body is one short note:

```markdown
## MR review: Refused

`docs/architecture/baseline.md` is missing, so the architecture gate cannot run. <Legacy documents exist: run `/setup` to migrate them, then `/fence-wright` to refresh. | No architecture layout exists: run `/fence-wright` to create it.>

- Then: rerun `/mr-review`.
```

## Finding format

Every finding carries three lines, whatever the severity:

- **Evidence**: the cited `path:line`, quoted or summarised.
- **Why**: the rule it breaks, or the failure path it opens.
- **Fix**: one concrete change the author can make.

A finding with no citation is not published. Rewrite it with a citation or drop it.

## Follow-up issue format

One issue per module or theme. A single finding that stands alone may get its own issue when it is separable.

```markdown
Title: <module> <cleanup summary>

Body:

Found while reviewing <pull request link>.

- [ ] `path:line`: <finding one>
- [ ] `path:line`: <finding two>

Evidence: <the baseline line, the code path, or both>
Acceptance: <how a reviewer can tell the issue is done>
```

Apply the repo's cleanup or tech-debt label when the tracker defines one. Leave the issue unassigned unless the user says otherwise.

## Publication checklist

1. The user has read the draft and the proposed issues, and confirmed.
2. Post one summary note — edit the existing sticky note when one exists, create it when not.
3. Add inline discussions for the confirmed blocking findings (`gh api` repos/.../pulls/.../comments). Never inline a downgraded or rejected finding.
4. Create the follow-up issues in the repo that owns the module. Use the owning repo recorded in the baseline when it names one; otherwise use the current repo.
5. Link the created issues from the summary note, and edit the note with the links.
