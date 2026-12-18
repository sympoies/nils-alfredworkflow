# Documentation Index

Map of documentation in `nils-alfredworkflow`.

## Start here

| Audience | Document | What it covers |
| --- | --- | --- |
| End users | [README](../README.md) | Install workflows, keyword catalog, setup requirements, Gatekeeper script. |
| End users / operators | [TROUBLESHOOTING](../TROUBLESHOOTING.md) | Quick failure routing and third-party artifact checks. |
| Maintainers | [DEVELOPMENT](../DEVELOPMENT.md) | Maintenance principles and routine finish-line workflow. |
| Maintainers | [MAINTENANCE](MAINTENANCE.md) | Setup, build, lint, test, coverage, and Dependabot automation commands. |
| Agents | [AGENTS](../AGENTS.md) | Repo-local boundaries and doc routing for coding agents. |

## Maintainer guides

| Document | Scope |
| --- | --- |
| [ARCHITECTURE](ARCHITECTURE.md) | Workspace layout, crate/workflow boundaries, and contract overview. |
| [ALFRED_WORKFLOW_DEVELOPMENT](../ALFRED_WORKFLOW_DEVELOPMENT.md) | Workflow scaffolding, Script Filter standards, shared helpers, and runbook index. |
| [BINARY_DEPENDENCIES](../BINARY_DEPENDENCIES.md) | Required local tools for macOS and Linux development/CI. |
| [PACKAGING](PACKAGING.md) | Packing, installing, bundled runtime policy, and macOS acceptance. |
| [RELEASE](RELEASE.md) | Versioning, GitHub releases, standalone CLI tarballs, crates.io publishing, and compliance assets. |

## Contracts and specs (`docs/specs/`)

### CLI runtime

- [cli-shared-runtime-contract.md](specs/cli-shared-runtime-contract.md) — `--output` flags, defaults, exit codes, and redaction.
- [cli-json-envelope-v1.md](specs/cli-json-envelope-v1.md) — v1 JSON envelope (`schema_version`, `command`, `ok`, `result`/`results`/`error`).
- [cli-error-code-registry.md](specs/cli-error-code-registry.md) — stable `NILS_<DOMAIN>_<NNN>` error codes.

### Workflows and repository policy

- [workflow-shared-foundations-policy.md](specs/workflow-shared-foundations-policy.md) — what belongs in `scripts/lib/` vs workflow-local scripts.
- [workflow-script-refactor-contract.md](specs/workflow-script-refactor-contract.md) — workflow script entrypoints, helper stack, and non-orphan rules.
- [script-filter-input-policy.md](specs/script-filter-input-policy.md) — Alfred Script Filter queue delay and input guard defaults.
- [crate-docs-placement-policy.md](specs/crate-docs-placement-policy.md) — where root, `docs/`, crate, and workflow docs live.

### CI and compliance

- [ci-refactor-contract.md](specs/ci-refactor-contract.md) — canonical CI, release, and publish script entrypoints.
- [third-party-artifacts-contract-v1.md](specs/third-party-artifacts-contract-v1.md) — deterministic generation rules for `THIRD_PARTY_LICENSES.md` and `THIRD_PARTY_NOTICES.md`.

### Domain contracts

- [google-cli-native-contract.md](specs/google-cli-native-contract.md) — native `google-cli` commands (`auth`, `gmail`, `drive`, `calendar`).
- [steam-search-workflow-contract.md](specs/steam-search-workflow-contract.md) — Steam Store search, specials, cover caching, and region switching.

## Per-crate and per-workflow docs

- **Rust crates**: each crate has `crates/<crate>/README.md` and `crates/<crate>/docs/README.md`
  with links to crate-specific contracts where available.
- **Alfred workflows**: each workflow has `workflows/<id>/README.md` (bundled into Alfred's workflow README on pack) and `workflows/<id>/TROUBLESHOOTING.md`.

## History

- [Development log](devlog/README.md) — append-only monthly notes on notable decisions and past work (`docs/devlog/YYYY-MM.md`).
