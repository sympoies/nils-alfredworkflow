# nils-youtube-cli

CLI backend for the `youtube-search` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `youtube-cli search` | `--query <QUERY> [--output <alfred-json\|json>]` | Search YouTube videos and print Alfred Script Filter JSON or v1 envelope JSON. |

## Environment Variables

- Required: `YOUTUBE_API_KEY`
- Optional: `YOUTUBE_MAX_RESULTS`, `YOUTUBE_REGION_CODE`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: writes Alfred Script Filter JSON to `stdout`; writes errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_YOUTUBE_001` / `NILS_YOUTUBE_002` on error).
- Exit codes: `0` success, `1` runtime/API error, `2` user/config/input error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-youtube-cli -- --help`
- `cargo run -p nils-youtube-cli -- search --help`
- `cargo test -p nils-youtube-cli`
