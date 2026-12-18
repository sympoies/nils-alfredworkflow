# epoch-converter Troubleshooting

Reference: [ALFRED_WORKFLOW_DEVELOPMENT.md](../../ALFRED_WORKFLOW_DEVELOPMENT.md)

## Quick operator checks

1. Confirm latest package was installed:
   - `scripts/workflow-pack.sh --id epoch-converter --install`
2. Confirm migration state from the old workflow:
   - Old bundle id: `snooze92.epoch.converter`
   - New bundle id: `com.sympoies.epoch-converter`
   - If both workflows use keyword `ts`, Alfred routing can be unpredictable.
3. Confirm script-filter contract output is JSON:
   - `bash workflows/epoch-converter/scripts/script_filter.sh "1700000000" | jq -e '.items | type == "array"'`
4. Confirm expected output rows on epoch input:
   - `Local ISO-like`
   - `UTC ISO-like`
   - `Local formatted (YYYY-MM-DD HH:MM:SS)`

## Common failures and actions

| Symptom in Alfred | Likely cause | Action |
| --- | --- | --- |
| `epoch-cli binary not found` | Packaged binary missing or runtime path mismatch. | Re-pack workflow, or set `EPOCH_CLI_BIN` to executable path. |
| `Invalid input` | Unsupported query format. | Use epoch integer or supported datetime format (`YYYY-MM-DD HH:MM[:SS]`). |
| Clipboard rows do not appear on empty query | Clipboard tool unavailable/empty clipboard/unparseable clipboard text. | Confirm clipboard has parseable epoch/datetime content; behavior is best-effort. |
| Local/UTC rows differ unexpectedly | Timezone expectation mismatch or DST boundary. | Verify local timezone and compare against UTC rows; test with explicit date+time. |

## Validation

- Re-run quick operator checks after any runtime/config change.
- Recommended workflow check: `bash workflows/epoch-converter/tests/smoke.sh`

## Rollback guidance

1. Reinstall the previous known-good `.alfredworkflow` release, or disable `epoch-converter` in Alfred and re-enable
   the legacy `snooze92.epoch.converter` workflow if still installed.
2. If a source regression remains, revert the offending commit(s) under `workflows/epoch-converter/` and
   `crates/epoch-cli/`, then revalidate and repack:
   - `scripts/workflow-lint.sh --id epoch-converter`
   - `scripts/workflow-test.sh --id epoch-converter`
   - `scripts/workflow-pack.sh --id epoch-converter --install`
