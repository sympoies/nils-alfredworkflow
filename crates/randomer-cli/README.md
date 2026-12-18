# nils-randomer-cli

CLI backend for the `randomer` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `randomer-cli list-formats` | `[--query <QUERY>] [--output <alfred-json\|json>]` | List supported formats as Alfred menu items. |
| `randomer-cli list-types` | `[--query <QUERY>] [--output <alfred-json\|json>]` | List type keys for selector flow in `rrv` mode. |
| `randomer-cli generate` | `--format <FORMAT> [--count <COUNT>] [--output <alfred-json\|json>]` | Generate values for a specific format. |

## Environment Variables

- None required by this crate.

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: writes Alfred Script Filter JSON to `stdout`; writes errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_RANDOMER_001` / `NILS_RANDOMER_002` on error).
- Exit codes: `0` success, `1` runtime error, `2` user/input error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-randomer-cli -- --help`
- `cargo run -p nils-randomer-cli -- list-formats --help`
- `cargo run -p nils-randomer-cli -- list-types --help`
- `cargo run -p nils-randomer-cli -- generate --help`
- `cargo test -p nils-randomer-cli`
