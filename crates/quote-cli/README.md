# nils-quote-cli

CLI backend for the `quote-feed` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `quote-cli feed` | `[--query <QUERY>] [--output <alfred-json\|json>]` | Build quote feed items (`--query` defaults to `""`) and print Alfred Script Filter JSON or v1 envelope JSON. |

## Environment Variables

- Optional: `QUOTE_DISPLAY_COUNT`, `QUOTE_REFRESH_INTERVAL`, `QUOTE_FETCH_COUNT`, `QUOTE_MAX_ENTRIES`, `QUOTE_DATA_DIR`, `ALFRED_WORKFLOW_DATA`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: prints Alfred Script Filter JSON to `stdout`; writes user/runtime errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_QUOTE_001` / `NILS_QUOTE_002` on error).
- Exit codes: `0` success, `1` runtime/storage/network error, `2` user/config error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-quote-cli -- --help`
- `cargo run -p nils-quote-cli -- feed --help`
- `cargo test -p nils-quote-cli`
