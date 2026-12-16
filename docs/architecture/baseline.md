# Architecture baseline

Single source of truth for module boundaries. Consumers: steer (baseline gate, before grill Focus rounds), implement, verify. Format follows fore's six-field module schema, hand-maintained.

## Maintenance rule

This file is **hand-written**: curated entries come only from decisions a human confirmed (grill final review, ADRs). No tool writes it. Update trigger: whenever a module's responsibility, dependency, or seam contract changes by decision, the session that made the decision updates the entry in the same change. An entry nobody can trace to a decision gets flagged `inferred` and is treated as read-only context, never as a gate.

## Module entry format

Six fields, fixed order; `Cross-repo owner` written `unknown` when not applicable.

```markdown
<!-- module: <key> -->
### <key>
- **Responsibility**: …
- **Not responsible for**: …
- **Allowed dependencies**: …
- **Forbidden dependencies**: …
- **Seam contract**: consumers use …; … is private
- **Cross-repo owner**: <owner>/<repo> (tracker: …) | unknown
```

## Modules

Makeshift is a skill pack: its "modules" are the skills. Entries reflect the design docs (makeshift-development-system-v0.2.md), not code.

<!-- module: steer -->
### steer
- **Responsibility**: orchestration — framing calls, fact-gap filling via investigate, grill round scheduling, sole writer of work-item conclusion slots, guard gate.
- **Not responsible for**: interviewing, tree building, coding, fact-finding.
- **Allowed dependencies**: framing, investigate, grill, shape (calls); work-item.md (format).
- **Forbidden dependencies**: implement, verify, diagnose (not in its loop).
- **Seam contract**: callers invoke steer with a scene; it returns work-item slots and a tracker label. Skills it calls receive only their documented thin inputs.
- **Cross-repo owner**: unknown

<!-- module: grill -->
### grill
- **Responsibility**: decision-convergence interview — design tree, one load-bearing fork per round, admission, final review table, out-of-scope list.
- **Not responsible for**: scenario classification, governance (scope/authority/typing/re-approval — steer's), starting, result routing, coding.
- **Allowed dependencies**: investigate (via fresh-context subagent, mid-interview fact gaps).
- **Forbidden dependencies**: steer, shape, implement (grill returns its decision table to the caller; it never routes or acts).
- **Seam contract**: consumes `goal + facts + authority + stop_when`; returns the decision table (decided / default·vetoable / undecided-with-destination) to the caller.
- **Cross-repo owner**: unknown

<!-- module: investigate -->
### investigate
- **Responsibility**: fact-finding with sources and confidence — code, docs, history, runtime, per named gaps.
- **Not responsible for**: route or tech choices, interviewing, decisions.
- **Allowed dependencies**: none (reads the repo directly).
- **Forbidden dependencies**: every other skill (it hands facts back to its caller, never routes).
- **Seam contract**: consumes scene + `gaps[]`; returns `facts[]` + `unknowns[]` (+ blast radius on demand), every fact sourced. Callers: steer (framing-named gaps), grill (mid-interview gaps, via fresh-context subagent), direct use.
- **Cross-repo owner**: unknown

<!-- module: framing -->
### framing
- **Responsibility**: frame snapshot — in-frame, invariants, exclusions, gap naming for fill-light.
- **Not responsible for**: filling the gaps it names, decisions, coding.
- **Allowed dependencies**: none (consumes scene + facts, returns the snapshot).
- **Forbidden dependencies**: steer, grill, investigate (it names gaps; it does not commission them).
- **Seam contract**: consumes scene + facts (+ old snapshot for re-shoot); returns snapshot v<N> or need-light + gaps[].
- **Cross-repo owner**: unknown

## Global red lines

- A skill never writes another skill's artifacts (grill never writes work-item slots; only steer writes conclusions).
- Facts never enter a conclusion slot without a source; unknowns never written as facts.
- Locked decisions are never silently replaced; overturning re-approves at the original fork.
- A session never decides inside another module's internals — interfaces only; internal changes route to that module's owner.
