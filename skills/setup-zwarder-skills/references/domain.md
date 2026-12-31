# Domain Docs

How zwarder skills consume repository domain documentation before designing or implementing changes.

## Before exploring, read these

- Root glossary (`<repo>/GLOSSARY.md`) in single-context repos, or glossary map (`<repo>/GLOSSARY-MAP.md`) in multi-context repos (read each relevant context glossary).
- Architecture Decision Records under `<repo>/docs/adr/` (and `<repo>/src/<context>/docs/adr/` in multi-context repos) touching the target area.

If these files are absent, continue silently.

## Layout

Single-context repo:

```text
<repo>/
├── GLOSSARY.md
├── docs/adr/
└── src/
```

Multi-context repo:

```text
<repo>/
├── GLOSSARY-MAP.md
├── docs/adr/
└── src/<context>/
    ├── GLOSSARY.md
    └── docs/adr/
```

## Vocabulary and ADR alignment

- Use domain terms exactly as defined in the glossary across specs, ticket titles, contracts, and tests.
- Surface any contradiction with an existing ADR explicitly: `Contradicts ADR-NNNN (<topic>); reopening because ...`.
