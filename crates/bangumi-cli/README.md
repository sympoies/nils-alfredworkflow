# nils-bangumi-cli

CLI backend for the `bangumi-search` workflow.

## Commands

| Command | Options | Description |
| --- | --- | --- |
| `bangumi-cli query` | `--input <INPUT> [--output <alfred-json\|json>]` | Parse `[type] query` and print Alfred Script Filter JSON or v1 envelope JSON. |
| `bangumi-cli search` | `--query <QUERY> [--type <TYPE>] [--output <alfred-json\|json>]` | Explicit typed search entrypoint printing Alfred Script Filter JSON or v1 envelope JSON. |

## Environment Variables

- Optional: `BANGUMI_API_KEY`, `BANGUMI_MAX_RESULTS`, `BANGUMI_TIMEOUT_MS`, `BANGUMI_USER_AGENT`
- Optional: `BANGUMI_CACHE_DIR`, `BANGUMI_IMAGE_CACHE_TTL_SECONDS`, `BANGUMI_IMAGE_CACHE_MAX_MB`
- Optional: `BANGUMI_API_FALLBACK` (`auto`, `never`, `always`)
- Future bridge (disabled by default): `BANGUMI_SCRAPER_ENABLE`, `BANGUMI_SCRAPER_SCRIPT`

## Output Contract

- `--output <alfred-json|json>` (default: `alfred-json`):
  - `alfred-json`: prints Alfred Script Filter JSON to `stdout`; writes user/runtime errors to `stderr`.
  - `json`: writes `cli-envelope@v1` JSON to `stdout` (`NILS_BANGUMI_001` / `NILS_BANGUMI_002` on error).
- Exit codes: `0` success, `1` runtime/API error, `2` user/config/input error.

## Standards Status

- README/command docs: compliant.
- JSON service envelope (`cli-envelope@v1`, `schema_version/command/ok`): implemented via `--output json`.
- Human-readable mode: not implemented (workflow JSON-first contract).

## Documentation

- [`docs/README.md`](docs/README.md)
- [`docs/workflow-contract.md`](docs/workflow-contract.md)
- [`docs/playwright-bridge-design.md`](docs/playwright-bridge-design.md)

## Validation

- `cargo run -p nils-bangumi-cli -- --help`
- `cargo run -p nils-bangumi-cli -- query --help`
- `cargo test -p nils-bangumi-cli`
