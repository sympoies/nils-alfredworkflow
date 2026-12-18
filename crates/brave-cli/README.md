# nils-brave-cli

CLI backend for the `google-search` workflow using Brave Search API.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `brave-cli search` | `--query <QUERY> [--output <alfred-json\|json>]` | Search Brave web results and print Alfred Script Filter JSON or v1 envelope JSON. |
| `brave-cli query` | `--input <QUERY_OR_TOKEN> [--output <alfred-json\|json>]` | Two-stage query mode: plain text returns an Enter-to-load direct-result row plus Google suggestions; `res::<query>` returns Brave web results. |

## Environment Variables

- Required: `BRAVE_API_KEY`
- Optional: `BRAVE_MAX_RESULTS`, `BRAVE_SAFESEARCH`, `BRAVE_COUNTRY`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: prints Alfred Script Filter JSON to `stdout`; writes user/runtime errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_BRAVE_001` / `NILS_BRAVE_002` on error).
- Exit codes: `0` success, `1` runtime error, `2` user/config error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-brave-cli -- --help`
- `cargo run -p nils-brave-cli -- search --help`
- `cargo test -p nils-brave-cli`
