# nils-wiki-cli

CLI backend for the `wiki-search` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `wiki-cli search` | `--query <QUERY> [--output <alfred-json\|json>]` | Search Wikipedia articles and print Alfred Script Filter JSON or v1 envelope JSON. |

## Environment Variables

- Optional: `WIKI_LANGUAGE`, `WIKI_LANGUAGE_OPTIONS`, `WIKI_MAX_RESULTS`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: writes Alfred Script Filter JSON to `stdout`; writes errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_WIKI_001` / `NILS_WIKI_002` on error).
- Exit codes: `0` success, `1` runtime/API error, `2` user/config/input error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-wiki-cli -- --help`
- `cargo run -p nils-wiki-cli -- search --help`
- `cargo test -p nils-wiki-cli`
