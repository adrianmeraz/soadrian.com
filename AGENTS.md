# Agent Rules for soadrian.com

Working rules for any coding agent or editor operating in this repository. Plain Markdown with no tool-specific syntax.

## Shared Standards

Vendored read-only copies of cross-repository standards live in [`docs/agents/shared/`](docs/agents/README.md) (synced from `engineering-core` via [`.standards.json`](.standards.json)). Edit upstream and re-run `sync_standards.py` rather than editing local copies directly. Read the matching file in full before starting that kind of work.

- [`docs/agents/shared/code-modularity.md`](docs/agents/shared/code-modularity.md) for module cohesion, soft `200` to `800` line target and `1,000` to `1,500` line split trigger, acyclic imports, and thin public barrels.
- [`docs/agents/shared/git-and-ci-hygiene.md`](docs/agents/shared/git-and-ci-hygiene.md) for parallel-session staging, local-only defaults, CI watching, billed runner minutes, and IDE independence.
- [`docs/agents/shared/ux-laws.md`](docs/agents/shared/ux-laws.md) for Laws of UX and multi-viewport element geometry and screenshot verification on site UI changes.
- [`docs/agents/shared/writing-style.md`](docs/agents/shared/writing-style.md) for prose punctuation and tone rules across site copy, documentation, and commits.

## Repository-Specific Rules

- **Static artifact.** `dist/` is the committed production website (buildless static HTML/CSS/JS plus artwork in `dist/assets/`). Preview locally with `python -m http.server 4173 --directory dist`.
- **Production deployment.** Every authorized push to `main` touching `dist/`, `infrastructure/` (non-Markdown), or `.github/workflows/deploy.yml` applies Terraform under `infrastructure/`, syncs `dist/` to the private S3 bucket behind CloudFront OAC, and invalidates CloudFront. Documentation-only updates skip builds and deploys. Never auto-push without explicit user instruction.
- **Infrastructure blueprint.** Edge hosting follows the AWS Terraform OIDC pattern documented in `engineering-core/blueprints/aws-terraform-oidc.md` and [`infrastructure/README.md`](infrastructure/README.md).
