# Agent Rules Index

Working rules for any coding agent or editor operating in this repository.

## Shared Standards (`engineering-core/standards/`)

Vendored read-only copies synced from `engineering-core` via [`.standards.json`](../../.standards.json). Edit upstream and run `sync_standards.py` rather than editing these copies directly.

| Rule file | Covers |
| --- | --- |
| `engineering-core/standards/code-modularity.md` | Module cohesion, soft 200 to 800 line target and 1,000 to 1,500 line split trigger, acyclic imports, and thin public barrels |
| `engineering-core/standards/git-and-ci-hygiene.md` | Parallel-session staging safety, local-only defaults, CI watching, billed runner minutes, IDE independence |
| `engineering-core/standards/ux-laws.md` | Laws of UX and 4-viewport element geometry plus screenshot verification |
| `engineering-core/standards/writing-style.md` | Prose punctuation and direct tone rules |

## Entry Point

[`AGENTS.md`](../../AGENTS.md) at the repository root is the single entry point automatically discovered by compatible coding agents and editors.
