# Alfred Workflow Development Standard

Repository-wide standards for developing, wiring, and troubleshooting Alfred workflows in `nils-alfredworkflow`.

- For workflow-specific failures, env vars, and recovery steps, see `workflows/<workflow-id>/TROUBLESHOOTING.md`.
- For workspace build, lint, and test commands, see [docs/MAINTENANCE.md](docs/MAINTENANCE.md).
- For packaging, install modes, and macOS acceptance, see [docs/PACKAGING.md](docs/PACKAGING.md).

## Adding a new workflow

1. Scaffold with `scripts/workflow-new.sh --id <workflow-id>`.
2. Edit `workflows/<workflow-id>/workflow.toml` and `workflows/<workflow-id>/src/info.plist.template`.
3. Implement thin shell adapters under `workflows/<workflow-id>/scripts/` and keep domain logic in Rust crates.
4. Validate and package:
   - `scripts/workflow-lint.sh --id <workflow-id>`
   - `scripts/workflow-test.sh --id <workflow-id>`
   - `scripts/workflow-pack.sh --id <workflow-id> --install`

### Manifest (`workflow.toml`) contract

- Required top-level keys: `id`, `name`, `bundle_id`, `version`, `script_filter`, `action`.
- Optional top-level keys: `rust_binary`, `assets`, `readme_source`.
- Standard tables: `[alfred]` (`min_alfred`, `min_macos`) and `[env]` (default workflow variables).

### README sync during packaging

- `scripts/workflow-pack.sh` syncs `workflows/<id>/README.md` (or `readme_source` relative to the workflow root) into
  the packaged `info.plist` readme using `cargo run -p nils-workflow-readme-cli -- convert` (binary:
  `workflow-readme-cli`).
- Markdown tables are converted into Alfred-friendly text so packaged `info.plist` readmes do not contain raw `|---|`
  separators.
- Keep any local image referenced by a workflow README (such as `./screenshot.png`) inside the workflow root so
  packaging stages it into `build/workflows/<id>/pkg/`.
- Spot-check converted output:

  ```bash
  scripts/workflow-pack.sh --id codex-cli && \
    plutil -convert json -o - build/workflows/codex-cli/pkg/info.plist \
      | jq -r ".readme" \
      | rg -n "# Codex CLI - Alfred Workflow|\\|---\\|"
  ```

## Script Filter and runtime standards

### Script Filter JSON contract

- Script Filter scripts must always emit valid Alfred JSON, including on error paths.
- Error rows should be non-actionable (`valid=false`) with clear guidance.
- Keep payload `arg` values newline-safe for action-chain handoff.
- When items carry stable `uid` values but emitted order must stay authoritative, set top-level `skipknowledge=true`
  (`Feedback::with_skip_knowledge(true)` in Rust). Do not put `skipknowledge` on individual items.
- Leave Alfred knowledge sorting enabled when usage-based reordering is desired; items without `uid` already keep
  their emitted order.

### Preference projection status wording

- Status rows for external preference projection use the shared `ProjectionDefaults` sentence in
  `crates/workflow-common` rather than hand-written per-workflow copy.
- State what is shown and what typing does (for example, `"Type a city to see its weather instead."`). Never say
  "override" or imply that a query modifies saved preferences. See
  [crates/workflow-common/docs/preference-projection-contract.md](crates/workflow-common/docs/preference-projection-contract.md).

### `alfredfiltersresults` and `config.type` guardrails

- Keep `alfredfiltersresults=false` when the script controls filtering and ranking.
- Script Filter and script action nodes backed by external files must set `config.type=8` and a valid `scriptfile`.
- Spot-check packaged plist:

  ```bash
  plutil -convert json -o - build/workflows/<workflow-id>/pkg/info.plist \
    | jq -e '(.objects[] | select(.type == "alfred.workflow.input.scriptfilter") | .config.alfredfiltersresults) == false'
  ```

### Queue delay policy

- Search workflows follow the 1-second queue delay policy in
  [docs/specs/script-filter-input-policy.md](docs/specs/script-filter-input-policy.md).
- Check: `bash scripts/workflow-sync-script-filter-policy.sh --check --workflows <workflow-id>`
- Apply: `bash scripts/workflow-sync-script-filter-policy.sh --apply --workflows <workflow-id>`

### Hotkey trigger standard

- Every Script Filter must have its own dedicated unassigned hotkey trigger (`type = alfred.workflow.trigger.hotkey`,
  `version = 2`, `config.hotkey = 0`, `config.hotmod = 0`) connected to that Script Filter and placed to its left in
  `uidata` (for example `xpos = 70`, matching `ypos`).
- Users can then bind shortcuts in Alfred's *Configure Workflow* UI without editing the graph.
- Check (also run by `scripts/workflow-lint.sh`): `bash scripts/workflow-hotkey-policy.sh --check`

### Ordered config list parsing

- For comma- or newline-delimited lists (such as timezone IDs or language options), use `split_ordered_list` or
  `parse_ordered_list_with` from `workflow_common` (`nils-workflow-common`).
- Keep domain validation local to the workflow crate, preserve input order, and cover ordering in unit and smoke tests.

## Shared shell helpers (`scripts/lib/`)

`scripts/workflow-pack.sh` stages `scripts/lib/*.sh` automatically into every packaged workflow under `scripts/lib/`.
Workflow scripts should resolve the packaged helper first, then fall back to the repo checkout for local tests, and
emit a `valid=false` Alfred error item (`exit 0`) if a required helper is missing.

Current helpers in `scripts/lib/`:

- **Loader & resolver**: `workflow_helper_loader.sh` (`wfhl_*`), `workflow_cli_resolver.sh` (`wfcr_*`)
- **Script Filter drivers & guards**: `script_filter_query_policy.sh` (`sfqp_*`), `script_filter_async_coalesce.sh`
  (`sfac_*`), `script_filter_search_driver.sh` (`sfsd_*`), `script_filter_cli_driver.sh` (`sfcd_*`),
  `script_filter_error_json.sh` (`sfej_*`)
- **Action helpers**: `workflow_action_copy.sh`, `workflow_action_open_url.sh`, `workflow_action_requery.sh`
- **Catalog, versioning & tests**: `workflow_catalog.sh`, `codex_cli_version.sh`, `workflow_smoke_helpers.sh`

Key rules (full policy in [docs/specs/workflow-shared-foundations-policy.md](docs/specs/workflow-shared-foundations-policy.md)):

- **Extraction boundary**: share cross-workflow runtime mechanics only. Keep API mapping, ranking, domain copy, and
  provider error wording local to each workflow.
- **Binary resolution**: adapters executing `../bin/*` must resolve binaries via `wfcr_resolve_binary`
  (`bash scripts/workflow-cli-resolver-audit.sh --check`).
- **Path expansion**: expand `~/...` in path-like env overrides (`*_CLI_BIN`, `*_PATH`, `*_DIR`, `*_FILE`) with
  `wfcr_expand_home_path` in shell adapters and match that behavior in Rust config parsers.
- **Query policy (`sfqp_*`)**: normalize input with `sfqp_resolve_query_input` / `sfqp_trim`, guard short queries with
  `sfqp_is_short_query`, and emit errors via `sfqp_emit_short_query_item_json`.
- **Async coalesce & cache (`sfac_*` / `sfsd_run_search_flow`)**:
  - Initialize with `sfac_init_context "<workflow-id>" "<fallback-cache-dir>"`.
  - Keep `<PREFIX>_QUERY_CACHE_TTL_SECONDS` opt-in (default `0`) and settle window at `0` when Alfred's 1-second queue
    delay is active. Default rerun interval is `0.4`.
  - If a workflow opts into non-zero cache TTL, document the tradeoff in its README and smoke-test both cached and
    uncached paths.
- **Boundary audit**: `bash scripts/workflow-shared-foundation-audit.sh --check`

## Troubleshooting standards

### Workflow runbook contract

Every `workflows/<workflow-id>/TROUBLESHOOTING.md` must use these four sections (exact names):

- `## Quick operator checks`
- `## Common failures and actions`
- `## Validation`
- `## Rollback guidance`

Only `workflows/_template/TROUBLESHOOTING.md` may add `## Placeholder checklist` for scaffolding; remove it before
shipping a new workflow.

### Installed-workflow debug checklist (macOS)

1. Reinstall the latest package (`scripts/workflow-pack.sh --id <workflow-id> --install`, or `--install-only` to reuse
   the latest build in `dist/`).
2. Find the installed workflow directory in Alfred preferences by `bundleid`.
3. Inspect the installed `info.plist` (`type`, `scriptfile`, `connections`).
4. Run the installed script directly from that directory to isolate Alfred UI behavior.
5. Verify action-chain payload handoff with exact query/`arg` inputs.

### Gatekeeper and quarantine (macOS)

If macOS blocks a bundled binary (`Not Opened` / `Apple could not verify`):

```bash
WORKFLOW_DIR="$(for p in "$HOME"/Library/Application\ Support/Alfred/Alfred.alfredpreferences/workflows/*/info.plist; do
  [ -f "$p" ] || continue
  bid="$(plutil -extract bundleid raw -o - "$p" 2>/dev/null || true)"
  [ "$bid" = "<bundle-id>" ] && dirname "$p"
done | head -n1)"

[ -n "$WORKFLOW_DIR" ] || { echo "workflow not found"; exit 1; }
xattr -dr com.apple.quarantine "$WORKFLOW_DIR"
```

### Rollback basics

1. Revert the offending workflow code and doc changes together.
2. Run `scripts/workflow-lint.sh`, `scripts/workflow-test.sh`, and `scripts/workflow-pack.sh --id <workflow-id>`.
3. Reinstall or publish the known-good `.alfredworkflow` package.

## Workflow-local runbooks

All workflows under `workflows/` (sorted alphabetically):

- [workflows/_template/TROUBLESHOOTING.md](workflows/_template/TROUBLESHOOTING.md)
- [workflows/bangumi-search/TROUBLESHOOTING.md](workflows/bangumi-search/TROUBLESHOOTING.md)
- [workflows/bilibili-search/TROUBLESHOOTING.md](workflows/bilibili-search/TROUBLESHOOTING.md)
- [workflows/cambridge-dict/TROUBLESHOOTING.md](workflows/cambridge-dict/TROUBLESHOOTING.md)
- [workflows/codex-cli/TROUBLESHOOTING.md](workflows/codex-cli/TROUBLESHOOTING.md)
- [workflows/epoch-converter/TROUBLESHOOTING.md](workflows/epoch-converter/TROUBLESHOOTING.md)
- [workflows/forge-inbox/TROUBLESHOOTING.md](workflows/forge-inbox/TROUBLESHOOTING.md)
- [workflows/google-search/TROUBLESHOOTING.md](workflows/google-search/TROUBLESHOOTING.md)
- [workflows/google-service/TROUBLESHOOTING.md](workflows/google-service/TROUBLESHOOTING.md)
- [workflows/imdb-search/TROUBLESHOOTING.md](workflows/imdb-search/TROUBLESHOOTING.md)
- [workflows/market-expression/TROUBLESHOOTING.md](workflows/market-expression/TROUBLESHOOTING.md)
- [workflows/memo-add/TROUBLESHOOTING.md](workflows/memo-add/TROUBLESHOOTING.md)
- [workflows/multi-timezone/TROUBLESHOOTING.md](workflows/multi-timezone/TROUBLESHOOTING.md)
- [workflows/netflix-search/TROUBLESHOOTING.md](workflows/netflix-search/TROUBLESHOOTING.md)
- [workflows/open-project/TROUBLESHOOTING.md](workflows/open-project/TROUBLESHOOTING.md)
- [workflows/quote-feed/TROUBLESHOOTING.md](workflows/quote-feed/TROUBLESHOOTING.md)
- [workflows/randomer/TROUBLESHOOTING.md](workflows/randomer/TROUBLESHOOTING.md)
- [workflows/spotify-search/TROUBLESHOOTING.md](workflows/spotify-search/TROUBLESHOOTING.md)
- [workflows/steam-search/TROUBLESHOOTING.md](workflows/steam-search/TROUBLESHOOTING.md)
- [workflows/weather/TROUBLESHOOTING.md](workflows/weather/TROUBLESHOOTING.md)
- [workflows/wiki-search/TROUBLESHOOTING.md](workflows/wiki-search/TROUBLESHOOTING.md)
- [workflows/youtube-search/TROUBLESHOOTING.md](workflows/youtube-search/TROUBLESHOOTING.md)

## Validation

- Runbook headings check: `rg -n "^## (Quick operator checks|Common failures and actions|Validation|Rollback guidance)$" workflows/*/TROUBLESHOOTING.md`
- Placement and markdown checks: `bash scripts/docs-placement-audit.sh --strict && bash scripts/ci/markdownlint-audit.sh --strict`
- Optional local maintainer check (when `agent-docs` is installed locally; not part of CI):
  `agent-docs audit --target all --strict --format text`
