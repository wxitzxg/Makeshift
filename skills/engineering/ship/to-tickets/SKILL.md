---
name: to-tickets
display_name_en: To Tickets
description: "Break a spec or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published as GitHub issues with native blocking links."
version: 1.0.0
author: zhangxinguang
allowed-tools: Read, Grep, Glob, Bash
category: coding
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary are defined in `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md`. Read them first.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

After the slices and their edges are settled, add one ticket that is not a tracer bullet: the **integration acceptance ticket**, blocked by every terminal ticket (a ticket nothing else depends on). It gets quizzed with the slices in step 4 and published last in step 5.

### 4. Quiz the user

Present the proposed breakdown as a numbered list, tracer-bullet tickets followed by the integration acceptance ticket. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work; for the acceptance ticket, that it verifies the spec read-only instead of delivering a slice

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish the tickets to the tracker

Publish the approved tickets as GitHub issues, per `docs/agents/issue-tracker.md`: one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Create every ticket as a native sub-issue of the source spec issue (`gh api` on the sub-issues endpoint; where sub-issues aren't enabled, put `Part of #<spec>` at the top of the ticket body), and apply the `ready-for-agent` label to every ticket (`gh issue edit <number> --add-label ready-for-agent`). Set native blocking edges (`gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, per `docs/agents/issue-tracker.md`); where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the ticket body. Publish the acceptance ticket last, blocked by every terminal ticket.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Tracer-bullet tickets never close or modify the parent spec issue. Only the acceptance ticket does, and only after it passes; see the next section.

### The integration acceptance ticket

Every spec gets exactly one acceptance ticket in addition to its tracer-bullet tickets, no matter the shape of the dependency graph. Its only blockers are the terminal tickets: the tickets nothing else depends on. It carries `ready-for-agent` like the task tickets.

Its job is read-only verification:

- Go through the spec's user stories and acceptance criteria one by one, each with a pass or gap conclusion.
- Run the full test suite and the project's other verification commands.
- Change no product code and no skill content.

When it finds a gap:

1. Create a fix ticket as a sub-issue of the same spec parent, labeled `ready-for-agent`.
2. Add a blocked-by edge from the acceptance ticket to the fix ticket.
3. Re-run the acceptance ticket after the fix lands. Verification is repeatable, not a one-shot action.

When every check passes, close the parent spec issue from the acceptance ticket's pull request with a closing reference (`Closes #<spec>`).

<issue-template>

## Parent (optional)

The parent issue's title followed by its reference on the tracker, such as `Spec title #1` (the ticket is also created as a native sub-issue of it). If the source was the conversation rather than an existing issue, omit this section.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

</issue-template>

Avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
