# nils-cambridge-cli

CLI backend for the `cambridge-dict` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `cambridge-cli query` | `--input <INPUT> [--output <alfred-json\|json>]` | Query Cambridge dictionary and print Alfred Script Filter JSON or v1 envelope JSON. |

## Environment Variables

- Required: `CAMBRIDGE_SCRAPER_SCRIPT`
- Optional: `CAMBRIDGE_DICT_MODE`, `CAMBRIDGE_MAX_RESULTS`, `CAMBRIDGE_TIMEOUT_MS`, `CAMBRIDGE_HEADLESS`, `CAMBRIDGE_NODE_BIN`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: prints Alfred Script Filter JSON to `stdout`; writes user/runtime errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_CAMBRIDGE_001` / `NILS_CAMBRIDGE_002` on error).
- Exit codes: `0` success, `1` runtime error, `2` user/config error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-cambridge-cli -- --help`
- `cargo run -p nils-cambridge-cli -- query --help`
- `cargo test -p nils-cambridge-cli`
