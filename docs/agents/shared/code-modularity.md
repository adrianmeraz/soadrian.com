<!-- Managed by engineering-core (source: standards/code-modularity.md, sha256: 7749182c586a).
     Do not edit this copy directly; edit upstream and run sync_standards.py. -->

# Module Size and Cohesion

Keep runtime modules focused, readable, and easy to maintain without fragmenting cohesive logic into artificial wrappers.

## Soft Size Targets and Split Triggers

- **Target range (`200` to `800` lines).** Aim for a single clear responsibility per new runtime module so readers and tools can understand a file quickly without loading unrelated subsystems.
- **Split trigger (`1,000` to `1,500` lines).** When a runtime module grows past roughly `1,200` lines, or accumulates a second independent concern (such as pure formatting or parsing, a queue or state machine, persistence or outbox handling, view or card rendering, or transport lifecycle), extract a focused sibling module instead of appending more code.
- **Start new subsystems modular.** When extending an already large file, place new self-contained subsystems (queues, schedulers, state managers, formatters, or parsers) in their own dedicated module from day one rather than adding to the monolith.
- **Refactor legacy monoliths incrementally.** Do not halt a small bug fix to rewrite an unrelated legacy file from scratch. Carve out natural seams progressively as you touch them, or run a dedicated refactor pass once a file becomes hard to navigate or review.

## Cohesion Over Mechanical Slicing

- **Split along real responsibility seams.** Separate pure stateless logic from stateful orchestration and I/O boundaries. Never break a single cohesive algorithm or closely coupled handler into arbitrary fragments just to hit a line count.
- **Keep imports strictly acyclic.** New module splits must form a clean directed acyclic graph with zero circular runtime dependencies.
- **Preserve public entrypoints with thin barrels.** When breaking up an existing public module, keep the original file as a thin re-export barrel (or facade) so existing imports, callers, and tests keep working without churn.

## Pragmatic Exceptions

Generated files, lockfiles, static lookup or selector tables, schema definitions, and thorough integration test suites may exceed the soft range when splitting them would reduce clarity or duplicate test fixtures.
