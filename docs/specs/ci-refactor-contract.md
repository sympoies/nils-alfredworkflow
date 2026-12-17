# CI Routing Contract

> Status: active

Canonical CI, release, and crate-publishing routing for:

- `.github/workflows/ci.yml`
- `.github/workflows/release.yml`
- `.github/workflows/publish-crates.yml`

All bootstrap and gate execution in these workflows must route through the shared scripts under `scripts/` and
`scripts/ci/` (enforced by `scripts/ci/ci-workflow-audit.sh`).

## Canonical entrypoints

| Layer | Entrypoint | Purpose |
| --- | --- | --- |
| Bootstrap | `scripts/ci/ci-bootstrap.sh` | Shared runtime setup for CI, release, and publish jobs. |
| Project validation | `scripts/local-pre-commit.sh --mode ci` | Locked `npm ci` plus ordered ordinary CI gates. |
| Phase dispatcher | `scripts/ci/ci-run-gates.sh` | Dispatches validation phases plus package smoke, release, and publish gates. |

## Workflow step mapping

### `.github/workflows/ci.yml` (`validate` job)

| Step | Entrypoint |
| --- | --- |
| Checkout / Node / Rust / Cache / nextest | `actions/checkout@v7`, `actions/setup-node@v7`, `dtolnay/rust-toolchain@stable`, `Swatinem/rust-cache@v2`, `taiki-e/install-action@v2` |
| Bootstrap CI runtime | `bash scripts/ci/ci-bootstrap.sh --context ci --install-codex-cli` |
| Clippy unwrap/expect summary | Warn-only visibility step (`continue-on-error: true`) publishing counts to the step summary |
| Validate project | `bash scripts/local-pre-commit.sh --mode ci` (with `GITHUB_TOKEN: ${{ github.token }}`) |
| Package smoke | `bash scripts/ci/ci-run-gates.sh package-smoke --skip-arch-check` |

### `.github/workflows/release.yml`

| Job | Runner | Key steps / entrypoints |
| --- | --- | --- |
| `verify_ci` | `ubuntu-latest` | `actions/github-script@v9` verifying a green `validate` check on the tagged commit |
| `package_workflows` | `macos-14` | `actions/checkout@v7`, Rust + cache, `brew install ripgrep`, `ci-bootstrap.sh --context release --install-codex-cli`, `ci-run-gates.sh release-package --tag "$GITHUB_REF_NAME"` (with `GITHUB_TOKEN`), `actions/upload-artifact@v7` |
| `build_cli` | 4-target matrix | `actions/checkout@v7`, Rust + cache, `generate-third-party-artifacts.sh --write` (with `GITHUB_TOKEN`), `cross` for `aarch64-unknown-linux-gnu`, `build-standalone-cli-release-tarball.sh`, `release-standalone-cli-tarball-audit.sh`, `actions/upload-artifact@v7` |
| `release` | `ubuntu-latest` | `actions/download-artifact@v8`, `softprops/action-gh-release@v3` |
| `dispatch_homebrew_tap` | `ubuntu-latest` | `actions/github-script@v9` dispatching `nils-alfred-cli-release` to `sympoies/homebrew-tap` (`HOMEBREW_TAP_DISPATCH_TOKEN`) |

### `.github/workflows/publish-crates.yml` (`publish` job)

| Step | Entrypoint |
| --- | --- |
| Checkout / Rust / Cache | `actions/checkout@v7`, `dtolnay/rust-toolchain@stable`, `Swatinem/rust-cache@v2` |
| Bootstrap publish runtime | `bash scripts/ci/ci-bootstrap.sh --context publish-crates` |
| Publish selected crates | `bash scripts/ci/ci-run-gates.sh publish-crates --mode "$PUBLISH_MODE" --crates "$PUBLISH_CRATES" --registry "$PUBLISH_REGISTRY"` |

## Routing invariants

- Do not bypass `scripts/ci/ci-bootstrap.sh`, `scripts/local-pre-commit.sh --mode ci`, or `scripts/ci/ci-run-gates.sh`
  with inline workflow-local fallbacks.
- Keep `GITHUB_TOKEN: ${{ github.token }}` on every step that invokes `generate-third-party-artifacts.sh` (directly or
  through `local-pre-commit.sh` / `ci-run-gates.sh`) so GitHub Releases lookups stay authenticated.
- Dependabot artifact automation (`.github/workflows/dependabot-third-party-artifacts.yml` and
  `dependabot-third-party-apply.yml`) and `cargo-deny.yml` are also audited by `scripts/ci/ci-workflow-audit.sh`.
