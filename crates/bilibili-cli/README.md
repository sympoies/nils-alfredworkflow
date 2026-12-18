# nils-bilibili-cli

CLI backend for the `bilibili-search` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `bilibili-cli query` | `--input <QUERY> [--output <alfred-json\|json>]` | Query bilibili suggestions from workflow-style input and print Alfred Script Filter JSON or v1 envelope JSON. |
| `bilibili-cli search` | `--query <QUERY> [--output <alfred-json\|json>]` | Alias command for explicit query callers; returns Alfred Script Filter JSON or v1 envelope JSON. |

## Environment Variables

- Optional: `BILIBILI_UID`, `BILIBILI_MAX_RESULTS`, `BILIBILI_TIMEOUT_MS`, `BILIBILI_USER_AGENT`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: prints Alfred Script Filter JSON to `stdout`; writes user/runtime errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_BILIBILI_001` / `NILS_BILIBILI_002` on error).
- Exit codes: `0` success, `1` runtime/API error, `2` user/config/input error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-bilibili-cli -- --help`
- `cargo run -p nils-bilibili-cli -- query --help`
- `cargo test -p nils-bilibili-cli`
