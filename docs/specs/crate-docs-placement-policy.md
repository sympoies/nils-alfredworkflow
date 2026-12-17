# Crate Documentation Placement Policy

> Status: active

Enforced by `scripts/docs-placement-audit.sh --strict`. Keep crate-owned docs beside their crate and workspace-level
docs in governed root or `docs/` paths.

## Allowed paths

### Repository root (workspace-level only)

- Entrypoints: `README.md`, `AGENTS.md`
- Maintainer/operator guides (must be linked from canonical entry docs):
  - `ALFRED_WORKFLOW_DEVELOPMENT.md` (linked from `TROUBLESHOOTING.md` or `docs/ARCHITECTURE.md`)
  - `BINARY_DEPENDENCIES.md` (linked from `DEVELOPMENT.md`)
  - `DEVELOPMENT.md` (linked from `docs/ARCHITECTURE.md` or `docs/PACKAGING.md`)
  - `TROUBLESHOOTING.md` (linked from `README.md`)
- Generated compliance artifacts (linked from `docs/RELEASE.md`):
  - `THIRD_PARTY_LICENSES.md`
  - `THIRD_PARTY_NOTICES.md`

Adding a new repository-root Markdown file requires updating this policy and `scripts/docs-placement-audit.sh`.

### `docs/` (workspace-level only)

- Top-level guides: `docs/README.md`, `docs/ARCHITECTURE.md`, `docs/MAINTENANCE.md`, `docs/PACKAGING.md`,
  `docs/RELEASE.md`
- Governed categories:
  - `docs/specs/*.md` — workspace-wide contracts and standards
  - `docs/plans/*.md` — active implementation plans
  - `docs/reports/*.md` — workspace-level reports
  - `docs/devlog/*.md` — append-only monthly development log (`YYYY-MM.md` + `README.md`)

Crate-specific docs (`docs/*contract*.md`, `docs/*expression-rules*.md`, `docs/*port-parity*.md`) are forbidden at the
top level of `docs/` and must live under `crates/<crate>/docs/`.

### Per-crate and per-workflow docs

- Every publishable crate (listed in `release/crates-io-publish-order.txt`) must have `crates/<crate>/README.md` and
  `crates/<crate>/docs/README.md`.
- Every additional file in `crates/<crate>/docs/*.md` must be linked from `crates/<crate>/README.md` or
  `crates/<crate>/docs/README.md`.
- Every non-README file in `workflows/<id>/*.md` (such as `TROUBLESHOOTING.md`) must be linked from
  `workflows/<id>/README.md`.

## Cross-crate ownership

- If one crate owns a topic, place the doc under `crates/<crate>/docs/` and link to it from other docs.
- If a topic is truly workspace-wide, place it under an allowed `docs/` category.
- Do not keep root compatibility stubs; migrate references directly and delete the obsolete file.
