# Architecture Docs

How every skill consumes this repo's architecture documentation. This file is the single source of truth for the layout and the read order.

## Layout

```
docs/architecture/
├── baseline.md        # fence-tool artifact: module boundaries, read only when a fence skill is in play
├── glossary.md        # the project's domain language
└── adr/               # architecture decisions, numbered
    ├── 0001-...
    └── 0002-...
```

`baseline.md` is written and read by the fence skills, not by the consumers. `fence-wright` owns it and its schema; the schema is [baseline-format.md](./baseline-format.md). Do not create `baseline.md` by hand.

In a multi-context repo, `docs/architecture/glossary-map.md` points at one glossary per context. Each context keeps its glossary and its ADRs under `docs/architecture/<context>/`, while system-wide decisions stay in `docs/architecture/adr/`.

## Read order

1. `docs/architecture/glossary.md`, or the glossary the map names.
2. The ADRs under `docs/architecture/adr/` that touch the area you are working in.
3. The project conventions: `CONVENTIONS.md`, `CODING_STANDARDS.md`, or `CONTRIBUTING.md`.

ADRs and documented conventions are the citable rules. A module's own code and public interface carry the rest.

No consumer falls back to `GLOSSARY.md`, `CONTEXT.md`, `GLOSSARY-MAP.md`, `CONTEXT-MAP.md`, `docs/adr/`, `.agents/adr/`, or `docs/decisions/`. `/setup` migrates the legacy layout into `docs/architecture/` and keeps no copy.
