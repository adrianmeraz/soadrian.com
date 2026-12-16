<!-- Managed by engineering-core (source: standards/git-and-ci-hygiene.md, sha256: 096125e41cbd).
     Do not edit this copy directly; edit upstream and run sync_standards.py. -->

# Git Hygiene, CI Watching & Billed Runner-Minute Optimization

Universal Git, CI, and IDE-independence rules shared across repositories. Each repository's `AGENTS.md` sets its own local policy overrides (such as auto-commit locally vs. wait for explicit commit approval, direct `main` vs. `develop` + release-tag flow, and coverage thresholds).

## Parallel Sessions & Staging Safety

- Multiple agent sessions or human edits may share the same working tree concurrently. Unrelated dirty files in `git status` are expected, not a defect to clean up.
- Stage only the specific files created or modified during the current session, named explicitly in `git add <path>...`.
- **Never** run `git add -A`, `git add .`, or `git add <dir>` — any of these can sweep another session's uncommitted work into your commit.
- **Never** revert, discard, stash, `checkout --`, or `git clean` files you did not touch during the current session.
- Before committing, check `git status --short` and verify every staged path belongs to your task. In your commit summary, note any unrelated dirty files deliberately left out.
- Never change git config, skip hooks (`--no-verify`), or run destructive commands (`push --force`, `reset --hard`, `clean -f`, `branch -D`) without explicit permission.
- Keep secrets, `.env` files, credentials, tokens, and local scratch directories out of every commit.

## Remote Actions Require Explicit Approval

- **Never auto-push**, auto-tag, auto-release, or dispatch remote workflows unless the user explicitly asks in that request. Finishing implementation or verification is not authorization to start remote CI or modify remote branches.
- A repository's standing permission for local milestone commits never extends to `git push`.

## Watch Every Triggered CI Run to Completion

- A push, tag, or workflow dispatch is not finished when `git push` returns. Always identify every workflow run triggered for that commit SHA and ref and watch each run until it reaches a terminal state.
- Use `gh run list` to find the matching run ID(s) and `gh run watch <run-id> --exit-status` (or `gh run view <run-id> --json status,conclusion,jobs`) until completed.
- If a docs-only push is skipped by workflow `paths` filters, verify with `gh run list --limit 1` that no new run started rather than assuming.
- On failure, inspect the failing logs (`gh run view <run-id> --log-failed`), fix the root cause, push the correction (once authorized), and track the replacement run to completion. Never re-push blindly over a red run.
- Do not report a push, deploy, or release as successful while any expected run is queued, in progress, or blocked.

## Optimize GitHub Actions for Billed Runner Minutes

GitHub bills each hosted job separately and rounds each job's duration up to a whole minute. Optimize the sum of rounded job durations, not just wall-clock time.

- Keep related validation in one job by default. Do not split backend, frontend, packaging, or infrastructure checks onto additional runners merely to finish sooner.
- Skip builds, tests, and deployments on documentation-only and agent-rule updates by filtering workflow triggers with `paths-ignore` (such as `docs/**`, `**/*.md`, `.standards.json`, and `.kiro/**`) or explicit deployable `paths` allowlists. Keep `workflow_dispatch` available for manual runs, keep docs checked by automated tests (such as API contract docs) in scope, and account for any required branch-protection checks or release-gate checks that expect a run on a tagged commit.
- On a shared runner, parallelize network-bound setup only when it reduces measured runtime. Run CPU-heavy test, coverage, type-check, lint, and build tasks sequentially when concurrency causes contention or crosses another billed-minute boundary.
- Reuse tested artifacts in deployment jobs and avoid repeating checks that already passed for the same commit. Prefer eliminating duplicate work over adding runners.
- Evaluate cache restore and save time as part of the billed job. Keep a cache only when repeated runs show it reduces rounded duration or materially improves reliability.
- Before retaining a CI optimization, compare completed before/after runs and calculate rounded minutes per job. Treat faster wall time with higher or unchanged billed minutes as no cost win.
- Never trigger extra pushes solely to benchmark CI. Collect timing evidence from an already authorized run and keep workflow experiments local until a push is explicitly requested.

## Dependency Parity & Cache Safety in CI

- Prevent dev-vs-prod dependency resolution drift. Promote the exact tested artifact or lockfile from CI into production deployments, or install both from the same locked dependency manifest rather than resolving floating specs independently at deploy time.
- Hash every file that declares cached dependency specs in the cache key. If a workflow installs inline package specs while the cache key hashes only a manifest file, changing the inline specs restores stale cached packages unless the workflow file is hashed or the cache version is bumped.
- Inspect newly resolved or bumped package versions in CI logs and lockfile diffs. Treat an unexpected major version jump as a release-gate signal that requires real import and contract verification against the packaged artifact before promotion.

## IDE Independence

- Repositories must not depend on any single IDE or agent.
- The single entry point for repo rules is `AGENTS.md` (plain Markdown, no tool-specific syntax).
- Editor-specific files (`.kiro/`, `.cursor/`, `.claude/`, `.gemini/`, `.github/copilot-instructions.md`) are allowed only as thin convenience wrappers over version-controlled, IDE-neutral scripts that also work from a plain terminal and CI.
