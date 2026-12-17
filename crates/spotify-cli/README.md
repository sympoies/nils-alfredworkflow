# nils-spotify-cli

CLI backend for the `spotify-search` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `spotify-cli search` | `--query <QUERY> [--output <alfred-json\|json>]` | Search Spotify tracks and print Alfred Script Filter JSON or v1 envelope JSON. |

## Environment Variables

- Required: `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`
- Optional: `SPOTIFY_MAX_RESULTS`, `SPOTIFY_MARKET`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: writes Alfred Script Filter JSON to `stdout`; writes errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_SPOTIFY_001` / `NILS_SPOTIFY_002` on error).
- Exit codes: `0` success, `1` runtime/API error, `2` user/config error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)

## Validation

- `cargo run -p nils-spotify-cli -- --help`
- `cargo run -p nils-spotify-cli -- search --help`
- `cargo test -p nils-spotify-cli`
