# Codex CLI - Alfred Workflow

Run core `codex-cli@1.21.6` auth and rate-limit diagnostics from Alfred.

## Screenshot

![Codex CLI workflow screenshot](./screenshot.png)

## Scope

- Auth: `auth login` (browser, `--api-key`, `--device-code`), `auth use <secret>` (direct or picker),
  `auth save [--yes] <secret.json>`, `auth remove [--yes] <secret.json>`, and `auth current --json` (`cxac`).
- Rate-limit diagnostics (`diag rate-limits`): default (`--json`), `--cached`, `--one-line`, `--all`, `--all --json`,
  and `--all --async --jobs 4`.
- Queue policy: all `cx*` Script Filters use a 1s queue delay with initial immediate run disabled; `cxac` and `diag`
  gate `<2`-char partial queries with `Keep typing (2+ chars)`.
- Diag cache: `cxau`, `cxd`, and `cxda` refresh expired/missing caches synchronously before rendering (TTL
  `CODEX_DIAG_CACHE_TTL_SECONDS`, default `300`; lock wait `CODEX_DIAG_CACHE_BLOCK_WAIT_SECONDS`, default `15`).
  `cxda result` sorts accounts by earliest `weekly_reset_epoch` with subtitle `<email> | reset <weekly_reset_local>`.
- Auth picker (`cxau`): lists the current `auth.json` first, followed by saved `*.json` files in `CODEX_SECRET_DIR`.
  Without saved secrets, `cxda` falls back to `diag rate-limits --json` and `cxd`/`cxda` still show the current auth
  hint row.
- Local vs. remote mode: with `CODEX_AUTH_REMOTE_SSH` unset, Enter runs local `codex-cli auth use <secret>`. When set,
  Enter delegates to `codex-auth-peer-pull` (access-only pull/sync, no fallback to local `auth use`), local
  `login`/`save`/`remove` writers are disabled (authority-only), and diag calls disable auto-refresh.

## Runtime Requirements

- Release `.alfredworkflow` packages bundle `codex-cli@1.21.6` (macOS `arm64`) from the matching `sympoies/nils-cli`
  GitHub release; pinned metadata lives in `scripts/lib/codex_cli_version.sh`.
- Fallback lookup order when the bundled binary is absent: `CODEX_CLI_BIN` (absolute path), then `PATH` (`codex-cli`).
- Manual fallback install: `brew install sympoies/tap/nils-cli`.

## Configuration

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `CODEX_CLI_BIN` | No | empty | Optional absolute path override for `codex-cli`. |
| `CODEX_AUTH_FILE` | No | empty | Auth file path override (`~` supported). Resolution: config -> inherited `CODEX_AUTH_FILE` -> `~/.codex/auth.json`. |
| `CODEX_SECRET_DIR` | No | empty | Saved secret directory override. Default: `$XDG_CONFIG_HOME/codex_secrets` or `~/.config/codex_secrets`. |
| `CODEX_AUTH_REMOTE_SSH` | No | empty | Optional SSH alias for the refresh-token authority. Enables access-only remote `cxau` switching; empty uses local `auth use`. |
| `CODEX_AUTH_PEER_PULL_BIN` | No | empty | Optional absolute path to `codex-auth-peer-pull` (default `~/.local/bin/codex-auth-peer-pull`). Required in remote mode. |
| `CODEX_DIAG_CACHE_TTL_SECONDS` | No | `300` | Diag cache TTL for `cxau`/`cxd`/`cxda` (`0` always refreshes before render). |
| `CODEX_DIAG_CACHE_BLOCK_WAIT_SECONDS` | No | `15` | Max wait seconds while another process refreshes the same diag cache mode. |
| `CODEX_LOGIN_TIMEOUT_SECONDS` | No | `60` | Login timeout in seconds (`1..3600`). |
| `CODEX_API_KEY` | No | empty | API key for `auth login --api-key` (prompts on macOS if empty). |
| `CODEX_SAVE_CONFIRM` | No | `1` | Require confirmation for `save` without `--yes` (`0` disables). |
| `CODEX_REMOVE_CONFIRM` | No | `1` | Require confirmation for `remove` without `--yes` (`0` disables). |

## Keywords

| Keyword | Behavior |
| --- | --- |
| `cx`, `codex` | Command palette for auth/save/remove/diag actions. |
| `cxa` | Alias of `cx auth ...`. |
| `cxau` | Alias of `cx auth use ...` (current + saved JSON picker). |
| `cxac` | Run `codex-cli auth current --json` and show parsed/raw result. |
| `cxd` | Alias of `cx diag ...`. |
| `cxda` | Alias of `cx diag all-json ...` (all-accounts JSON view). |
| `cxs` | Alias of `cx save ...`. |
| `cxr` | Alias of `cx remove ...`. |

## Query Examples

Login, save, and remove require local auth mode (`CODEX_AUTH_REMOTE_SSH` unset); remote replicas mark those actions
authority-only.

| Query | Result |
| --- | --- |
| `cx login` / `--api-key` / `--device-code` | Run `codex-cli auth login` (with optional flag) |
| `cx save [--yes] team-alpha.json` (`cxs`) | Run `codex-cli auth save` (confirms unless `--yes`) |
| `cx remove [--yes] team-alpha.json` (`cxr`) | Run `codex-cli auth remove` (confirms unless `--yes`) |
| `cx use alpha` / `cxau [alpha]` | Switch to `alpha`, or open current + saved secrets picker |
| `cxac` | Show `codex-cli auth current --json` output |
| `cx diag` (`cxd`) | Run `codex-cli diag rate-limits --json` |
| `cx diag cached` / `one-line` / `all` / `async` | Run corresponding `diag rate-limits` preset |
| `cxda` | Run `codex-cli diag rate-limits --all --json` |
| `cxd result` / `cxda result [raw]` | Show latest cached parsed result rows (`raw` raises row limit) |

## Maintainer Packaging Notes

- `scripts/workflow-pack.sh --id codex-cli` runs `workflows/codex-cli/scripts/prepare_package.sh` and bundles
  `codex-cli@1.21.6` from the `sympoies/nils-cli v1.21.6 release` `aarch64-apple-darwin` asset, verifying both the
  published checksum file and archive against the repository-pinned SHA-256 digest.
- Optional cache root override: `CODEX_CLI_PACK_INSTALL_ROOT=/absolute/path` (default under `$XDG_CACHE_HOME` or
  `~/.cache`).
- Test-only overrides require `CODEX_CLI_RELEASE_TEST_MODE=1` (`CODEX_CLI_RELEASE_BASE_URL`,
  `CODEX_CLI_RELEASE_TEST_SHA256`, `CODEX_CLI_PACK_BIN`); release packaging rejects them.

## Validation

- `bash workflows/codex-cli/tests/smoke.sh`
- `scripts/workflow-test.sh --id codex-cli`
- `scripts/workflow-pack.sh --id codex-cli`

## Troubleshooting

See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).
