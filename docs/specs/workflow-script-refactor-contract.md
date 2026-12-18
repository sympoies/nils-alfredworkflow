# Workflow Script Contract

> Status: frozen — rules below are enforced by `scripts/workflow-shared-foundation-audit.sh --check` and are not
> relaxed without an explicit successor spec.

## Scope

Governs workflow shell script entrypoints, shared helper usage, required non-manifest hooks, and non-orphan enforcement
across `workflows/<id>/scripts/*.sh`.

## Canonical entrypoint contract

1. Every workflow declares its primary entrypoints in `workflows/<id>/workflow.toml`:
   - `script_filter = "..."`
   - `action = "..."`
2. A script under `workflows/<id>/scripts/*.sh` is valid only when at least one of the following holds:
   - It is declared in `workflow.toml`.
   - It is referenced by `workflows/<id>/src/info.plist.template` (`./scripts/*.sh`).
   - It is referenced by another script under `workflows/<id>/scripts/` or `workflows/<id>/tests/`.
   - It is a recognized packaging hook (`prepare_package.sh`) or explicitly exempted non-runtime utility (for example
     `workflows/weather/scripts/generate_weather_icons.sh`).
3. Unreferenced scripts are treated as orphans and fail `bash scripts/workflow-shared-foundation-audit.sh --check`.

## Shared helper stack

### Loader and helper resolution

- Workflow scripts source `scripts/lib/workflow_helper_loader.sh` and load required helpers via `wfhl_source_helper`
  (or `wfhl_source_required_helper`).

### Script Filter runtime drivers

- Search-family Script Filters use `script_filter_query_policy.sh`, `script_filter_async_coalesce.sh`, and
  `script_filter_search_driver.sh`.
- Non-search Script Filters use `script_filter_cli_driver.sh`.

### Action wrappers

- URL-open actions route through `scripts/lib/workflow_action_open_url.sh`.
- Clipboard-copy actions route through `scripts/lib/workflow_action_copy.sh`.

## Required non-manifest scripts

These scripts are required by workflow wiring, packaging, or smoke tests and must remain present and executable:

| File | Why it is required |
| --- | --- |
| `workflows/google-search/scripts/script_filter_direct.sh` | Direct-search (`gb`) Script Filter wired in `workflows/google-search/src/info.plist.template` and tested in `workflows/google-search/tests/smoke.sh`. |
| `workflows/codex-cli/scripts/prepare_package.sh` | Packaging hook called by `scripts/workflow-pack.sh` and tested in `workflows/codex-cli/tests/smoke.sh`. |

## Enforcement

`scripts/workflow-lint.sh` runs `bash scripts/workflow-shared-foundation-audit.sh --check` by default to verify:

1. Shared-foundation loader and driver wiring on migrated scripts.
2. Presence and executability of required non-manifest hook scripts.
3. Absence of orphan workflow scripts outside the documented exemption list.
