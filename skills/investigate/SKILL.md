---
name: investigate
display_name_en: Investigate
description: "Fact-finding: investigate code, docs, history and runtime per named gaps; every fact carries source and confidence, unknowns are recorded not inferred; triggered by 'check it', 'how big is the blast radius' or a steer-named gap; no route choices, no interviewing, no decisions."
version: 1.1.0
author: zhangxinguang
allowed-tools: Read, Grep, Glob
category: coding
---

# investigate

Bring back facts only. Routes and decisions are not yours. Called by steer: fill only framing-named gaps. Called by grill (via a fresh-context subagent): fill the named gap, same rules. Called directly: scope by the question. Stop when classification and tree-drawing suffice; never read the whole repo.

## In → Out

| Item | Content |
|---|---|
| In | scene (question) + `gaps[]` (framing-named; empty when direct) + searchable sources (code / docs / history / logs / runtime) |
| Out | `facts[]` + `unknowns[]` + blast radius (on demand) → caller appends to evidence layer, numbered, sourced |
| Dead end | record unknown, state what blocks. Never infer into fact; never throw the question back at the user |
| Resume | with `issue #<N>`: read existing facts; fill gaps only, never re-verify confirmed items |

## Workflow

1. Take gaps: framing-named → only those. None → scope by the question: entries, data flow, reuse points, blast radius.
2. Search: code, docs, history, tests, logs. Stop at "enough to classify and draw the tree".
3. Record: every fact sourced + confidence. Unknowns recorded, not guessed.
4. Hand over the three artifacts to the caller.

## Output format

```text
Fact N: <statement>
Source: <file:line / commit / log / doc / runtime>
Time or version: <…>
Supports: what it proves
Doesn't prove: boundary
Confidence: code/config | runtime observation | doc/history | hearsay | model inference (high → low; last two are leads, never conclusions)

Unknown N: <what to find> | blocked by: <…> | suggest: <spike / authorized observation / materials>

Blast radius: <change> → affected: <callers / data / interfaces / tests> (sourced)
```

## Boundaries

No route or tech choice — grill + authority's. No asking the user: what you return is "missing materials", never "what's the architecture". No interviewing, no decisions, no coding, no reading files unrelated to gaps. Doc history, hearsay, model inference: never written as verified fact.

## Stop

Gaps filled, or you can state what blocks and what authorization or materials are missing. Facts sourced, unknowns homed. Stop at enough.
