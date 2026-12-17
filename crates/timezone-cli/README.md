# nils-timezone-cli

CLI backend for the `multi-timezone` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `timezone-cli now` | `[--query <QUERY>] [--config-zones <CONFIG_ZONES>] [--output <alfred-json\|json>]` | Render timezone rows (`--query` and `--config-zones` default to `""`). |

## Environment Variables

- Optional: `MULTI_TZ_LOCAL_OVERRIDE`, `TZ`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: writes Alfred Script Filter JSON to `stdout`; writes errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_TIMEZONE_001` / `NILS_TIMEZONE_002` on error).
- Exit codes: `0` success, `1` runtime error, `2` user/input error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-timezone-cli -- --help`
- `cargo run -p nils-timezone-cli -- now --help`
- `cargo test -p nils-timezone-cli`
