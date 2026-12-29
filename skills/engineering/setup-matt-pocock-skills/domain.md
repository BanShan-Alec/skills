# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root, or
- **`GLOSSARY-MAP.md`** at the repo root if it exists: it points at one `GLOSSARY.md` per context. Read each one relevant to the topic.
- **`docs/adr/`**: read ADRs that touch the area you're about to work in. In multi-context repos, also check `src/<context>/docs/adr/` for context-scoped decisions.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

Single-context repo (most repos):

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 20261222-event-sourced-orders.md
│   └── 20270108-postgres-for-write-model.md
└── src/
```

Multi-context repo (presence of `GLOSSARY-MAP.md` at the root):

```
/
├── GLOSSARY-MAP.md
├── docs/adr/                          ← system-wide decisions
└── src/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── docs/adr/                  ← context-specific decisions
    └── billing/
        ├── GLOSSARY.md
        └── docs/adr/
```

## ADR convention overrides

Rules listed in this section override the defaults in `domain-modeling`'s `ADR-FORMAT.md` (ADR location, filename convention, citation format, and what happens when a decision changes).

No repo-specific overrides are recorded yet. When this repo has an ADR convention that differs from the skill default (for example `NNNN-slug.md` numbering, a custom ADR directory, or an `ADR-NNNN` citation style), write the rules here and delete this placeholder paragraph.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-20261222-event-sourced-orders (event-sourced orders), but worth reopening because…_

Cite by the full identifier (`ADR-YYYYMMDD-<slug>` for date-named ADRs, or the existing `ADR-000N` for legacy numbered ADRs), link it with a relative path in Markdown documents, and follow a `Superseded by` banner before treating an ADR as current.
