# Architecture

Overview of how `nils-alfredworkflow` is structured and where each responsibility lives. For the full documentation
map, see [docs/README.md](README.md).

## Workspace layout

- **`crates/`** — Rust workspace crates owning reusable logic and standalone CLIs (`alfred-core`, `alfred-plist`,
  `workflow-common`, plus per-domain `*-cli` crates).
- **`workflows/<id>/`** — Thin Alfred workflow adapters (`workflow.toml`, `src/info.plist.template`, `scripts/*.sh`,
  `tests/smoke.sh`, `README.md`, `TROUBLESHOOTING.md`). Domain logic stays in Rust crates.
- **`scripts/lib/`** — Shared shell runtime helpers staged into every packaged workflow (helper loader, binary
  resolver, Script Filter query/coalesce/search/CLI drivers, action wrappers, smoke test helpers).
- **`scripts/`** — Deterministic lint, test, audit, packaging, and CI/release entrypoints.
- **Platform split** — Alfred runtime and UI acceptance are macOS-only; build, lint, unit/integration tests, and smoke
  checks run on both Linux (CI baseline) and macOS.

### `crates/google-cli` note

`crates/google-cli` (`nils-google-cli`, binary `google-cli`) is a native Rust CLI covering `auth`, `gmail`, `drive`,
and `calendar`. All four domains talk directly to Google REST endpoints via `reqwest::blocking` rather than shelling
out to external wrappers.

## Shared shell helper boundary

- Put cross-workflow runtime mechanics in `scripts/lib/` (helper loading, binary resolution, Script Filter guards,
  action wrappers, smoke scaffolding).
- Keep provider mapping, ranking, and user-facing error copy local to `workflows/<id>/scripts/`.
- Checked by:
  - `bash scripts/workflow-shared-foundation-audit.sh --check`
  - `bash scripts/workflow-sync-script-filter-policy.sh --check`

## Related guides

- [README.md](../README.md) — user-facing install and workflow catalog
- [DEVELOPMENT.md](../DEVELOPMENT.md) — maintenance principles and finish-line workflow
- [ALFRED_WORKFLOW_DEVELOPMENT.md](../ALFRED_WORKFLOW_DEVELOPMENT.md) — workflow development and troubleshooting standards
- [docs/MAINTENANCE.md](MAINTENANCE.md) — setup, build, lint, test, and coverage commands
- [docs/PACKAGING.md](PACKAGING.md) — packaging, install modes, and macOS acceptance
- [docs/RELEASE.md](RELEASE.md) — release automation, standalone CLI bundles, and crates.io publishing

## Specifications (`docs/specs/`)

Every spec starts with a `> Status:` banner indicating whether it is active or frozen.

### CLI runtime

- [`cli-shared-runtime-contract.md`](specs/cli-shared-runtime-contract.md) — `--output` modes, defaults, exit codes, and secret redaction.
- [`cli-json-envelope-v1.md`](specs/cli-json-envelope-v1.md) — v1 JSON envelope (`schema_version`, `command`, `ok`, `result`/`results`/`error`).
- [`cli-error-code-registry.md`](specs/cli-error-code-registry.md) — stable `NILS_<DOMAIN>_<NNN>` error code registry.

### Workflows and repository policy

- [`workflow-shared-foundations-policy.md`](specs/workflow-shared-foundations-policy.md) — extraction boundary for `scripts/lib/` vs workflow-local logic.
- [`workflow-script-refactor-contract.md`](specs/workflow-script-refactor-contract.md) — workflow script entrypoints, helper stack, and non-orphan rules.
- [`script-filter-input-policy.md`](specs/script-filter-input-policy.md) — Script Filter queue delay and input guard defaults.
- [`crate-docs-placement-policy.md`](specs/crate-docs-placement-policy.md) — allowed root/`docs/` paths and required crate docs.

### CI and compliance

- [`ci-refactor-contract.md`](specs/ci-refactor-contract.md) — canonical CI, release, and publish script entrypoints.
- [`third-party-artifacts-contract-v1.md`](specs/third-party-artifacts-contract-v1.md) — deterministic generation rules for `THIRD_PARTY_LICENSES.md` and `THIRD_PARTY_NOTICES.md`.

### Per-domain contracts

- [`google-cli-native-contract.md`](specs/google-cli-native-contract.md) — `google-cli` native command tree (`auth`, `gmail`, `drive`, `calendar`) and config contract.
- [`steam-search-workflow-contract.md`](specs/steam-search-workflow-contract.md) — Steam Store search, specials, cover caching, and region switching.
