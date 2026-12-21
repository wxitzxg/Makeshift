<!-- fence-wright:format 1 -->
# Architecture baseline

<!-- maintenance:start -->
**Maintenance.** The derived zone is machine-written by `/fence-wright`; never edit it by hand. The curated zone is human-confirmed: `/fence-wright` drafts entries for confirmation, and `/fence-walker` records a design decision once it has settled. Read curated first, then derived. A rescan refreshes only the derived zone and reports drift.
<!-- maintenance:end -->

<!-- pointers:start -->
## Pointers

- Domain language: [glossary.md](glossary.md)
- Decisions: [adr/](adr/)
- Consumer contract: [../agents/architecture.md](../agents/architecture.md)
<!-- pointers:end -->

<!-- curated:start -->
## Curated

Each module has one section, with the six fields in this order. Use `unknown` for a field that is not settled; never drop the field.

Makeshift is a skill pack: its "modules" are the skills. Entries reflect the design docs (makeshift-development-system-v0.2.md), not code.

<!-- module: steer -->
### steer
- **Responsibility**: orchestration — framing calls, fact-gap filling via investigate, grill round scheduling, sole writer of work-item conclusion slots, guard gate.
- **Not responsible for**: interviewing, tree building, coding, fact-finding; the manual chain (grill-with-docs → to-spec → to-tickets → implement-spec → submit) — user-invoked parallel entry, not routed through steer; "sole orchestrator" scopes to a single work item.
- **Allowed dependencies**: framing, investigate, grill, shape (calls); work-item.md (format).
- **Forbidden dependencies**: implement, work-seal, bug-diagnose (not in its loop).
- **Seam contract**: callers invoke steer with a scene; it returns work-item slots and a tracker label. Skills it calls receive only their documented thin inputs.
- **Cross-repo owner**: wxitzxg/Makeshift (tracker: GitHub)

<!-- module: grill -->
### grill
- **Responsibility**: decision-convergence interview — design tree, one load-bearing fork per round, admission, final review table, out-of-scope list.
- **Not responsible for**: scenario classification, governance (scope/authority/typing/re-approval — steer's), starting, result routing, coding.
- **Allowed dependencies**: investigate (via fresh-context subagent, mid-interview fact gaps).
- **Forbidden dependencies**: steer, shape, implement (grill returns its decision table to the caller; it never routes or acts).
- **Seam contract**: consumes `goal + facts + authority + stop_when`; returns the decision table (decided / default·vetoable / undecided-with-destination) to the caller.
- **Cross-repo owner**: wxitzxg/Makeshift (tracker: GitHub)

<!-- module: investigate -->
### investigate
- **Responsibility**: fact-finding with sources and confidence — code, docs, history, runtime, per named gaps.
- **Not responsible for**: route or tech choices, interviewing, decisions.
- **Allowed dependencies**: none (reads the repo directly).
- **Forbidden dependencies**: every other skill (it hands facts back to its caller, never routes).
- **Seam contract**: consumes scene + `gaps[]`; returns `facts[]` + `unknowns[]` (+ blast radius on demand), every fact sourced. Callers: steer (framing-named gaps), grill (mid-interview gaps, via fresh-context subagent), fence-wright (module-structure gaps in manifest-less repos, via fresh-context subagent), direct use.
- **Cross-repo owner**: wxitzxg/Makeshift (tracker: GitHub)

<!-- module: framing -->
### framing
- **Responsibility**: frame snapshot — in-frame, invariants, exclusions, gap naming for fill-light.
- **Not responsible for**: filling the gaps it names, decisions, coding.
- **Allowed dependencies**: none (consumes scene + facts, returns the snapshot).
- **Forbidden dependencies**: steer, grill, investigate (it names gaps; it does not commission them).
- **Seam contract**: consumes scene + facts (+ old snapshot for re-shoot); returns snapshot v<N> or need-light + gaps[].
- **Cross-repo owner**: wxitzxg/Makeshift (tracker: GitHub)

<!-- module: fence-wright -->
### fence-wright
- **Responsibility**: sole machine-writer of the baseline's derived zone (schema in `docs/agents/baseline-format.md`, which it owns); scans build manifests for modules, dependency edges, entry points, and reports structural drift on rescan. In a repo with no build manifest, commissions module-structure fact-finding through investigate and drafts derived rows from its sourced facts.
- **Not responsible for**: settling curated intent from scan or exploration facts — allowed/forbidden dependencies and other intent fields are human-confirmed only; exploration-drafted derived rows are written only after human confirmation.
- **Allowed dependencies**: investigate (via fresh-context subagent, manifest-less repos only).
- **Forbidden dependencies**: unknown
- **Seam contract**: writes only the derived zone of `docs/architecture/baseline.md`; the curated zone stays byte-identical. Investigation `unknowns[]` never enter the tables — they surface in the run report only.
- **Cross-repo owner**: wxitzxg/Makeshift (tracker: GitHub)

<!-- module: mr-review -->
### mr-review
- **Responsibility**: advisory four-axis review of an open pull request (own pipeline's output, diff + PR metadata) — adjudicated report (Request changes / Approve), blocking findings independently verified, follow-up issues drafted.
- **Not responsible for**: merge gate or tri-state judgment (work-seal/authority), implementing fixes, merging, automatic triggering, in-loop diff review (code-review, implement-spec step 7).
- **Allowed dependencies**: none (fresh-context subagents; reads baseline, glossary, ADRs as review inputs; GitHub via `gh`).
- **Forbidden dependencies**: every other skill (never invokes work-seal, code-review, implement-spec, or implement; user-invoked parallel entry after submit).
- **Seam contract**: user-invoked after `/submit` with a PR URL, number, or branch; refuses without `docs/architecture/baseline.md`; returns an advisory report, one sticky PR note, inline comments on confirmed blocking findings, and follow-up issues.
- **Cross-repo owner**: wxitzxg/Makeshift (tracker: GitHub)

### Global red lines

- A skill never writes another skill's artifacts (grill never writes work-item slots; only steer writes conclusions).
- Facts never enter a conclusion slot without a source; unknowns never written as facts.
- Locked decisions are never silently replaced; overturning re-approves at the original fork.
- A session never decides inside another module's internals — interfaces only; internal changes route to that module's owner.
<!-- curated:end -->

<!-- derived:start -->
## Derived

_Scanned by `/fence-wright` on 2026-12-16 from the repository root. Machine-written; edit the curated zone instead._

### Modules

| Module | Directory | Coordinates |
| --- | --- | --- |

### Module dependencies

| From | To | Evidence |
| --- | --- | --- |

### External entry points

| Module | Entry package | Basis |
| --- | --- | --- |
<!-- derived:end -->
