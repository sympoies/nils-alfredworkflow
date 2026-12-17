# wiki-search Troubleshooting

Reference: [ALFRED_WORKFLOW_DEVELOPMENT.md](../../ALFRED_WORKFLOW_DEVELOPMENT.md)

## Quick operator checks

1. Confirm latest package was used:
   - `scripts/workflow-pack.sh --id wiki-search --install`
2. Confirm Alfred workflow variables are set:
   - `WIKI_LANGUAGE` (optional, default `en`)
   - `WIKI_MAX_RESULTS` (optional, default `10`)
3. Confirm script-filter contract output is JSON:
   - `bash workflows/wiki-search/scripts/script_filter.sh "rust language" | jq -e '.items | type == "array"'`
4. Confirm queue policy is synced:
   - `bash scripts/workflow-sync-script-filter-policy.sh --check --workflows wiki-search`

## Common failures and actions

| Symptom in Alfred | Likely cause | Action |
| --- | --- | --- |
| `Invalid Wiki workflow config` | `WIKI_LANGUAGE` format invalid or `WIKI_MAX_RESULTS` is not a base-10 integer. | Fix variable values and retry (`WIKI_LANGUAGE` lowercase letters `2..12`, `WIKI_MAX_RESULTS` integer). |
| `Keep typing (2+ chars)` | Query is shorter than minimum length (`<2`). | Continue typing until at least 2 characters; no API request is sent before that. |
| `Wikipedia API unavailable` | Network/DNS/TLS issue, timeout, malformed upstream response, or upstream `5xx`. | Check local network/DNS, retry later, and verify Wikipedia status. |
| `No articles found` | Query is too narrow or selected language has no matching articles. | Use broader keywords or switch `WIKI_LANGUAGE`. |
| `"wiki-cli" Not Opened` / `Apple could not verify ...` | Downloaded/packaged `wiki-cli` carries `com.apple.quarantine`; Gatekeeper blocks execution. | Run `./workflow-clear-quarantine-standalone.sh --id wiki-search` (from release assets), then retry Alfred query. |

## Validation

- Re-run quick operator checks after any runtime/config change.
- Recommended workflow check: `bash workflows/wiki-search/tests/smoke.sh`

## Rollback guidance

1. Reinstall the previous known-good `.alfredworkflow` release (or disable `wiki-search` in Alfred).
2. If a source regression remains, revert the offending commit(s) under `workflows/wiki-search/` and
   `crates/wiki-cli/`, then revalidate and repack:
   - `scripts/workflow-lint.sh --id wiki-search`
   - `scripts/workflow-test.sh --id wiki-search`
   - `scripts/workflow-pack.sh --id wiki-search --install`
