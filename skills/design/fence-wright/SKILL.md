---
name: fence-wright
description: "Scan a Maven or npm repo — or explore a repo with neither manifest behind a human confirmation gate — and write or refresh docs/architecture/baseline.md: machine-derived structure plus human-confirmed module boundaries."
disable-model-invocation: true
---

# Fence Wright

A baseline has two zones. The **derived** zone is what the repo *is*: its modules, module-to-module dependency edges, and external entry points, scanned at module and package level. The **curated** zone is what the modules are *meant* to be: responsibility, non-responsibility, allowed and forbidden dependencies, seam contract, cross-repo ownership, and global red lines. The scan owns the derived zone. People confirm the curated zone, one section at a time.

Read `docs/agents/baseline-format.md` before writing. It fixes the zone markers, table columns, curated field labels, and drift definition; this skill owns that schema. When that file is missing, stop and tell the user to run `/setup` first; this skill does not bootstrap the shared schema.

The scan reads build files, module directories, package declarations, cross-module imports, and module READMEs. It does not read method bodies, measure code style, or detect duplicate code. It records the architecture that exists, never a target architecture.

This version scans Maven and npm manifests, and explores a repo with neither. A repo with `pom.xml` files gets the Maven scan; a repo with npm manifests gets the npm scan; a repo with both gets both. A repo with neither gets the exploration stage: a fresh-context subagent that invokes investigate fact-finds the module structure, and its sourced facts draft the derived rows behind a confirmation gate.

## 1. Gate the layout

Run from the repository root.

```bash
legacy=""
for p in GLOSSARY.md CONTEXT.md GLOSSARY-MAP.md CONTEXT-MAP.md docs/adr .agents/adr docs/decisions; do
  [ -e "$p" ] && legacy="$legacy $p"
done
for f in src/*/GLOSSARY.md src/*/CONTEXT.md src/*/docs/adr; do
  [ -e "$f" ] && legacy="$legacy $f"
done
[ -d docs/architecture ] && new=yes || new=no
```

When legacy documents exist and `docs/architecture/` does not, stop and say:

> Legacy architecture documents are present (`<paths>`), and `docs/architecture/` does not exist. Run `/setup` to migrate them. `fence-wright` does not migrate a layout.

Write nothing in this case. When both layouts exist, continue, scan normally, and add one line to the final report: the legacy copies are still on disk and `/setup` removes them. When neither exists, this is a fresh repo: `mkdir -p docs/architecture`. Within an existing `docs/architecture/`, a missing `baseline.md` is also a fresh baseline; leave `glossary.md` and `adr/` alone, they are created lazily by `domain-modeling`.

**Done when** the layout verdict is recorded, and a refused run has exited before any write.

## 2. Scan the derived facts

The scan is module and package level, nothing deeper.

Detect the build ecosystems first: any `pom.xml` outside `target/` runs the Maven scan; any `package.json` outside `node_modules/`, or a root `pnpm-workspace.yaml`, runs the npm scan. When no `pom.xml` is detected, the Maven scan contributes no rows and the report says no Maven modules were found. A repo with both gets both scans, and the report presents each ecosystem in its own section; the three derived tables hold every ecosystem's rows together. When neither ecosystem is detected, the exploration stage runs instead.

### Maven

**Modules.** List every build file:

```bash
find . -name pom.xml -not -path '*/target/*' -not -path './.git/*' | sort
```

For each `pom.xml`, read the project coordinates, not the `<parent>` block: the project `<groupId>`, falling back to the parent's `groupId`, and the project `<artifactId>`. The module directory is the pom's directory. A `<packaging>pom</packaging>` aggregator with no `src/main/java` is the build root, not a code module: leave it out of the table and name it in the run summary. Read `<modules>` to confirm the reactor covers every code module you found. When the list is empty, the three tables keep their headers and no rows, and the report says zero modules.

**Package roots.** For each module, collect every `package` declaration under `src/main/java`:

```bash
grep -rhE '^[[:space:]]*package[[:space:]]+[A-Za-z0-9_.]+;' --include='*.java' --exclude-dir=target <module>/src/main/java \
  | sed -E 's/^[[:space:]]*package[[:space:]]+//; s/;$//' | sort -u
```

The module's base package is the longest package prefix its source files share. When it shares none, each top-level package is a root of its own.

**Module dependency edges.** Collect every cross-module import with its file:

```bash
find . -path '*/src/main/java/*' -name '*.java' -not -path '*/target/*' \
  -exec grep -HE '^[[:space:]]*import[[:space:]]+(static[[:space:]]+)?[A-Za-z0-9_.]+;' {} + \
  | sed -E 's#:[[:space:]]*import[[:space:]]+(static[[:space:]]+)?# :: #; s/;$//'
```

Map each importing file to its module and each imported name to the module whose base package prefixes it. A match is an edge from the importing module to the owning module. Evidence is the number of importing files, plus whether the importing module's pom declares the dependency. Imports that stay inside one module are not edges.

**External entry points.** For each module, the entry packages are the packages other modules import from it, plus any packages under `<base>.api`, `<base>.spi`, `<base>.client`, or `<base>.contract`. Every row's basis is `inferred`: a scan sees what is consumed, not what is meant to be public.

**Module READMEs.** Read each code module's top-level `README.md`. Its first heading and opening sentence seed the responsibility draft later. Do not read further into the file looking for intent.

**Done when** every code module has coordinates and a package root, every cross-module import maps to an edge, and every module's entry packages are listed with an `inferred` basis.

### npm

**Detection.** List every manifest:

```bash
find . -name package.json -not -path '*/node_modules/*' -not -path './.git/*' | sort
```

A root `package.json` with a `workspaces` field (an array, or the `packages` list inside one), or a root `pnpm-workspace.yaml`, makes the repo a workspace: the root manifest is the workspace root, and its packages are the manifests the workspace globs match. A manifest outside every workspace glob — a lone `frontend/package.json` in a repo with no root manifest, say — is its own module, found by the same directory scan.

**Modules.** Every `package.json` is a candidate module. The module key is the `name` field, a scoped name like `@org/name` kept as-is, and Coordinates is that same package name without any version. The directory is the manifest's directory relative to the repo root, with a trailing slash; the repo root itself is `./`.

- A repo with a single manifest and no workspace globs is a single-package repo: exactly one module with directory `./`. This holds even when the manifest looks like a pure meta package: record the module, never guess that it is not one.
- A workspace repo has one module per workspace package.
- A workspace root whose manifest declares no source entry of its own — no `exports`, no `main` — is a pure aggregator, the npm analog of a Maven `<packaging>pom</packaging>` root: leave it out of the table and name it in the run summary. A workspace root that does declare its own source entry counts as a module alongside its packages only when that entry points at real code: the declared target exists on disk, or the build-config mapping in the entry-points rule below resolves it to a source file that exists. A root whose `main` or `exports` name only missing files, with no build config mapping them, is still an aggregator: leave it out of the table and name it in the run summary.
- `private: true` never exempts a package; only the aggregator rule exempts a root.

When the npm ecosystem is not detected, or no module qualifies, the npm scan contributes no rows and the report says no npm packages were found.

**Module dependency edges.** Collect every module specifier with its importing file. Build output is not source: skip files the repo's `.gitignore` excludes, such as `distribution/` or `dist/`.

```bash
find . \( -name node_modules -o -name .git \) -prune -o -type f \( -name '*.js' -o -name '*.jsx' -o -name '*.ts' -o -name '*.tsx' -o -name '*.mjs' -o -name '*.cjs' -o -name '*.vue' \) -print \
  | xargs grep -HE "(^|[^A-Za-z0-9_$.])(from|import|require)[[:space:]]*\(?['\"][^'\"]+['\"]" \
  | sed -E "s/^([^:]+):.*['\"]([^'\"]+)['\"].*$/\1 :: \2/"
```

The grep is a collector, not a parser: read the matched lines and keep only genuine import, export-from, and require specifiers. Resolve each specifier against the modules of this scan:

- A relative specifier (`./`, `../`) stays inside its module and never produces an edge.
- A bare specifier equal to another module's package name, or a subpath of it (`fixture-ui/button` → `fixture-ui`), imports that module. A specifier resolving to the importing file's own module — a package's tests importing the package by name — is not an edge.
- A bare specifier matching no package name may be a tsconfig paths alias: read `compilerOptions.paths` from the tsconfig files at the repo root and in each module; when an alias target lands inside another module's directory, that module owns the import.
- A bare specifier resolving to no module and no alias (`express`, `node:timers`, any registry dependency) is external: never an edge, never recorded. External dependencies never feed the curated fields either; allowed and forbidden dependencies stay human-confirmed intent alone.

A resolution is an edge from the importing module to the owning module. Evidence is the number of importing files — one file counts once however many of its specifiers resolve to the same target — plus, when the importing package's `package.json` lists the owning package under `dependencies`, `devDependencies`, or `peerDependencies` (any version specifier, the `workspace:` protocol included), `declared in <importing package> dependencies`.

**External entry points.** For each module, read the explicit public-surface declarations in its `package.json`: `exports` — every subpath target and every condition target (`types`, `default`, `import`, `require`), whether the object maps subpaths or maps conditions directly — and, when there is no `exports`, `main`. Every declared target is an entry with Basis `declared`.

Record each entry as a source-file path relative to the module directory:

- When the declared target is a source file on disk (a workspace package pointing at `src/index.ts`), use that path as-is.
- When the target is a build output — gitignored or absent from disk, like `./distribution/index.js` — map it back to its source through the TypeScript build config that produces it: the tsconfig whose `outDir` matches the target directory, reversing `rootDir` → `outDir` (`<outDir>/index.js` and its `index.d.ts` sibling both come from `<rootDir>/index.ts`). The row records the source file, still with Basis `declared`: the manifest names the public surface, the source file is where it lives. When no build config maps the target, record the declared path as-is and name the unmapped entry in the run report.

A module with no explicit declaration gets an entry row for each file other modules import from it, with Basis `inferred`; a deep import that bypasses `exports` adds an `inferred` entry even for a declared module. Deduplicate rows per module and entry file. A module neither declared nor consumed contributes no entry row.

**Module READMEs.** Read each module's top-level README, whatever the filename casing. Its first heading and opening sentence seed the responsibility draft later; a README opening with a logo block or badges before any heading still yields its first prose or blockquote sentence. Do not read further into the file looking for intent.

**Done when** every npm module has its key, directory, and coordinates, every bare specifier is resolved to an edge or dismissed as relative, own-module, or external, every declared entry is mapped to a source file, or recorded as declared when no build config maps it, with its basis recorded, and every exempted aggregator root is named for the run summary.

### Exploration

Runs only when neither ecosystem was detected. With no build manifest there are no deterministic scan facts, so this stage commissions fact-finding instead and gates every row behind human confirmation: one LLM pass never masquerades as a machine scan.

**Dispatch.** Dispatch a fresh-context subagent that invokes investigate, this skill pack's fact-finding skill, in its direct-use form ("Called directly: scope by the question"). The subagent works read-only, within investigate's tool bounds — it never runs the repo's code — and gets the scene plus the three module-structure gaps:

- Scene: the repository root has no build manifest of any ecosystem; `/fence-wright` must record its module structure.
- Module boundaries: which directories form cohesive modules, and which files belong to each.
- Cross-module dependency edges: which module's files consume which other module's files, through whatever mechanism the repo actually uses (`source`, `sys.path` entries, include or load paths), not only standard import syntax.
- Entry points: which files the outside world runs or consumes — user-facing scripts named in documentation, and files consumed across module boundaries.

The subagent returns `facts[]` and `unknowns[]`, every fact with its source and confidence. An unsourced statement is not a fact: when the return carries no sources, re-dispatch with the output contract restated; do not patch the tables from your own reading.

**Draft the tables.** Draft every row from the facts alone:

- A module row per boundary fact: the key is the directory's short name — a draft the user may rename at the gate — the directory is relative to the repo root with a trailing slash, and Coordinates is `none`: no build-manifest identity exists, and `none` states that fact, where `unknown` would claim the scan failed to find one.
- An edge row per consumption fact: Evidence is the count of importing files, with no `declared in` half — no manifest exists to declare a dependency, and Evidence never invents the half.
- An entry row per entry fact: the file path relative to the module directory, Basis `inferred` — `declared` requires a build-manifest declaration, which cannot exist here.

The facts also seed the curated Responsibility drafts (section 4).

**Unknowns never enter the tables.** The investigation's `unknowns[]` go verbatim into the run report and nowhere else — never into a derived row, never into a curated field. A directory the investigation cannot source (an unowned leftover, an ambiguous purpose) stays an unknown and never becomes a draft row; a candidate module the facts do source may appear as a draft row even when its evidence is thin — the confirmation gate is where the user keeps or drops it.

**Confirmation gate.** Present the complete draft in one shot: all three tables in full, every row tagged with the facts and sources behind it, plus the unknowns destined for the run report. Nothing is written until the user confirms. The user may rename keys, drop rows, or add rows; the derived zone records the confirmed set, not the raw investigation output. On a refusal, write nothing and report the refusal. After confirmation, section 3 writes the zone as usual, with a provenance line naming the exploration source and the confirmation time:

> _Explored by `/fence-wright` through an investigate subagent, confirmed by the user on <timestamp>, from the repository root. Machine-written; edit the curated zone instead._

A rescan keeps the confirmation time and adds the latest check time (`last checked on <timestamp>`).

**Red line.** Exploration facts never draft Allowed or Forbidden dependencies; curated intent stays human-confirmed (section 4). Facts never enter a table cell without a source.

**Rescan of a confirmed exploration.** When the derived zone's provenance already records a confirmed exploration and the repo still has no build manifest, never dispatch the investigation again: a second exploration pass is non-deterministic, and its noise would pollute the drift report. Check the confirmed set incrementally, with deterministic facts only:

- A confirmed module directory that no longer exists, or a confirmed entry or consumed file that no longer exists, leaves the tables and is reported as structural drift (modules removed, entry packages removed).
- A visible top-level directory that is neither a confirmed module nor the `docs/` layout the skills maintain is reported in the run report as unexplored; it never becomes a row silently. Re-exploration happens only on the user's explicit request and goes through the same confirmation gate.
- When the repo has grown a build manifest since the confirmation, the ladder picks that ecosystem's scan stage, and the scan replaces the exploration rows like any prior derived zone.

**Done when** the investigation has returned sourced facts — or, on a rescan, the incremental check is complete — every written row traces to a confirmed fact, the unknowns appear only in the run report, and nothing was written before confirmation.

## 3. Refresh the derived zone

Read the existing `baseline.md` first. Its curated zone is human-owned; nothing in this step may change it. When `baseline.md` does not exist, create it from the skeleton in `docs/agents/baseline-format.md`: maintenance header, pointers, an empty curated zone, and an empty derived zone. Then replace the derived zone as below.

Build the new derived block per `docs/agents/baseline-format.md`: a provenance line and the three tables. Compare it with the old derived zone before writing, and report structural drift:

- modules added or removed
- dependency edges added or removed
- entry packages added or removed per module
- curated sections whose module no longer exists (report, do not delete)

Evidence-cell changes such as an import count are not structural drift and are refreshed silently. With no prior derived zone, report `Initial scan` instead of drift.

Replace only the derived zone. Everything outside its markers stays byte-for-byte identical:

```bash
new_block=<path to the block without the markers>
tmp=$(mktemp)
awk -v block="$new_block" '
  /<!-- derived:start -->/ { print; while ((getline line < block) > 0) print line; inside = 1; next }
  /<!-- derived:end -->/ { inside = 0 }
  !inside { print }
' docs/architecture/baseline.md > "$tmp" && mv "$tmp" docs/architecture/baseline.md
```

If either marker is missing, duplicated, or nested, stop and ask the user to repair or regenerate the file. Never guess a splice around a broken marker.

**Done when** the derived zone is current, the curated zone is unchanged, and the drift report names every structural change.

## 4. Draft and confirm the curated zone

On a first baseline, every code module needs a curated section; on a rescan, only report what is missing unless the user asks to fill it now. The scan drafts, the user confirms.

Draft each field from the narrow evidence the scan already holds:

| Field | Draft source |
| --- | --- |
| Responsibility | the module README's opening sentence, else `unknown` |
| Not responsible for | `unknown`; the scan cannot invent an exclusion |
| Allowed dependencies | the module's current outgoing edges, proposed for confirmation |
| Forbidden dependencies | `unknown` |
| Seam contract | the module's entry packages, described as what consumers may use |
| Cross-repo owner | the current repo from `git remote get-url origin`, with its tracker from `docs/agents/issue-tracker.md` when that file names one, when the module directory is inside this repo; otherwise `unknown`; the user confirms or corrects it |

After an exploration run, the drafts come from the confirmed investigation facts instead of the scan: Responsibility from the fact describing what each module does — its directory README's opening sentence when the investigation recorded one — and Seam contract from the confirmed entry facts. Allowed and Forbidden dependencies stay `unknown` for exploration-sourced modules: exploration facts never draft intent fields; the user settles intent from the confirmed derived tables if they wish.

Take one module at a time: show its six drafts, wait for the user's wording, and write the confirmed section before moving on. Keep the field labels and order from the schema, and write `unknown` for a field the user leaves unsettled. Never silently fill a curated field from code.

After the modules, confirm the global red lines: ask which boundaries no module may cross, and draft from the forbidden dependencies when any exist.

On a rescan, leave every existing curated section untouched. List each derived module that has no `<!-- module: -->` anchor. If the user asks to fill the missing entries now, draft and confirm them in this same run; otherwise finish with:

> Curated entry missing: `<module>`. The derived facts are recorded; run `/fence-wright` again and confirm the missing entries.

That list is a prompt, never a reason to block or delay the refresh.

**Done when** a first run has a confirmed section for every code module and the red lines, or a rescan has an untouched curated zone and either a missing-entry list or the entries the user asked for in that run.

## 5. Report

Report:

- mode: `Initial scan` or rescan
- counts: modules, dependency edges, entry points
- drift, line by line, or `No drift`
- on a first exploration run: the investigation's `unknowns[]` and the confirmation outcome
- on an exploration rescan: any unexplored changes the incremental check found
- curated: confirmed sections on a first run, or the missing-entry prompt on a rescan, or the entries confirmed in that run when the user asked to fill them
- the legacy-leftovers reminder, when both layouts existed

**Done when** `docs/architecture/baseline.md` exists, its derived zone is current, the curated zone is either confirmed (first run), preserved (rescan), or filled in on request, and the report covers drift and missing curated entries.