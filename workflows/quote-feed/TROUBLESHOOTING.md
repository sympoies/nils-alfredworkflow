# quote-feed Troubleshooting

Reference: [ALFRED_WORKFLOW_DEVELOPMENT.md](../../ALFRED_WORKFLOW_DEVELOPMENT.md)

## Quick operator checks

1. Confirm latest package was used:
   - `scripts/workflow-pack.sh --id quote-feed --install`
2. Confirm Alfred workflow variables are valid:
   - `QUOTE_DISPLAY_COUNT` (optional, default `3`)
   - `QUOTE_REFRESH_INTERVAL` (optional, default `1h`, format `<positive-int><s|m|h>`)
   - `QUOTE_FETCH_COUNT` (optional, default `5`)
   - `QUOTE_MAX_ENTRIES` (optional, default `100`)
   - `QUOTE_DATA_DIR` (optional, default empty: overrides cache directory when set)
3. Confirm script-filter contract output is JSON:
   - `bash workflows/quote-feed/scripts/script_filter.sh "" | jq -e '.items | type == "array"'`
4. Confirm cache files are written to the workflow storage path:
   - preferred when set: `$QUOTE_DATA_DIR/quotes.txt` and `$QUOTE_DATA_DIR/quotes.timestamp`
   - otherwise preferred: `$ALFRED_WORKFLOW_DATA/quotes.txt` and `$ALFRED_WORKFLOW_DATA/quotes.timestamp`
   - fallback: `${TMPDIR:-/tmp}/nils-quote-feed/quotes.txt` and `${TMPDIR:-/tmp}/nils-quote-feed/quotes.timestamp`

## Common failures and actions

| Symptom in Alfred | Likely cause | Action |
| --- | --- | --- |
| `Invalid Quote workflow config` | One or more `QUOTE_*` variables are invalid (for example `QUOTE_REFRESH_INTERVAL=90x`). | Fix variable values in workflow config and retry. |
| `quote-cli binary not found` | Packaged binary missing, wrong runtime path, or invalid `QUOTE_CLI_BIN`. | Re-pack workflow, or set `QUOTE_CLI_BIN` to an executable `quote-cli` path. |
| `Quote refresh unavailable` | ZenQuotes request failed due to network/DNS/TLS/timeout/upstream `5xx`. | Retry later; cached quotes continue to work when local cache exists. |
| `No quotes cached yet` | New install with empty cache and no successful refresh yet. | Retry after network is available, or run again after refresh interval window. |
| `No quotes match query` | Query text is too narrow for current local cache. | Clear query or use broader keywords. |
| `"quote-cli" Not Opened` / `Apple could not verify ...` | Downloaded/packaged `quote-cli` carries `com.apple.quarantine`; Gatekeeper blocks execution. | Run `./workflow-clear-quarantine-standalone.sh --id quote-feed` (from release assets), then retry Alfred query. |

## Validation

- Re-run quick operator checks after any runtime/config change.
- Recommended workflow check: `bash workflows/quote-feed/tests/smoke.sh`

## Rollback guidance

1. Reinstall the previous known-good `.alfredworkflow` release (or disable `quote-feed` in Alfred).
2. If you previously loaded quotes from a shell startup script (for example `~/.config/zsh/...`), re-enable it while the
   workflow is disabled.
3. If a source regression remains, revert the offending commit(s) under `workflows/quote-feed/` and `crates/quote-cli/`,
   then revalidate and repack:
   - `scripts/workflow-lint.sh --id quote-feed`
   - `scripts/workflow-test.sh --id quote-feed`
   - `scripts/workflow-pack.sh --id quote-feed --install`
