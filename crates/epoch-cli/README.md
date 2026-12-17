# nils-epoch-cli

CLI backend for the `epoch-converter` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `epoch-cli convert` | `[--query <QUERY>] [--output <alfred-json\|json>]` | Convert epoch/date-time values (`--query` defaults to `""`) and print Alfred Script Filter JSON or v1 envelope JSON. |

## Environment Variables

- None required by this crate.

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: prints Alfred Script Filter JSON to `stdout`; writes user/runtime errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_EPOCH_001` / `NILS_EPOCH_002` on error).
- Exit codes: `0` success, `1` runtime error, `2` user/input error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-epoch-cli -- --help`
- `cargo run -p nils-epoch-cli -- convert --help`
- `cargo test -p nils-epoch-cli`
