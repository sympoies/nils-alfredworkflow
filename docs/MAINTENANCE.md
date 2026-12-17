# Maintenance Reference

Command-by-command reference for setting up, building, linting, testing, and maintaining `nils-alfredworkflow`. Start
with [DEVELOPMENT.md](../DEVELOPMENT.md) for general principles, or [docs/README.md](README.md) for the full doc map.

- Toolchain prerequisites: [BINARY_DEPENDENCIES.md](../BINARY_DEPENDENCIES.md)
- Packaging and macOS acceptance: [PACKAGING.md](PACKAGING.md)
- Release and publishing: [RELEASE.md](RELEASE.md)
- Workflow standards: [ALFRED_WORKFLOW_DEVELOPMENT.md](../ALFRED_WORKFLOW_DEVELOPMENT.md)

## Platform scope

- Alfred runtime checks and install acceptance are macOS-only.
- Build, lint, unit/integration tests, and smoke checks run on Linux (CI baseline: Ubuntu in `.github/workflows/ci.yml`)
  and macOS. `scripts/setup-rust-tooling.sh` supports both macOS and Debian/Ubuntu.

## Setup

- Rust and cargo tools: `scripts/setup-rust-tooling.sh`
- Python helper venv: `.envrc` creates `.venv` via `uv venv` when direnv loads (`direnv allow`). For one-off isolated
  runs: `uv run --python python3 --isolated python <script-or-module>`.
- Node and Playwright (for scraper tests): `scripts/setup-node-playwright.sh` (add `--install-browser` only for live
  scraping checks).
- Manual fallback: install stable Rust with `rustfmt` and `clippy`, Node.js 24+ (`fnm use` reads `.node-version`), and
  run `npm ci`.

## Build and run

- Build workspace: `cargo build`
- Run shared workflow CLI: `cargo run -p nils-workflow-cli -- --help`
- List workflows: `scripts/workflow-pack.sh --list`

## Formatting and linting

- Full lint entrypoint: `scripts/workflow-lint.sh`
- Format check / fix: `cargo fmt --all -- --check` / `cargo fmt --all`
- Clippy: `cargo clippy --workspace --all-targets -- -D warnings -A clippy::unwrap_used -A clippy::expect_used`
- CLI standards audit: `scripts/cli-standards-audit.sh` (add `--strict` to fail on warnings)
- Docs placement audit: `bash scripts/docs-placement-audit.sh --strict`
- Markdown lint and local-link audit: `bash scripts/ci/markdownlint-audit.sh --strict`
- Shared foundation audit: `bash scripts/workflow-shared-foundation-audit.sh --check`
- Script Filter policy check: `bash scripts/workflow-sync-script-filter-policy.sh --check`

`clippy::unwrap_used` and `clippy::expect_used` are warn-only at the workspace level while CI tracks their count in the
step summary. Individual crates may opt into `#![deny(clippy::unwrap_used, clippy::expect_used)]` once production paths
return `?` with a registered `NILS_<DOMAIN>_NNN` error code from
[cli-error-code-registry.md](specs/cli-error-code-registry.md).

### Documentation placement and devlog

- Placement policy: [crate-docs-placement-policy.md](specs/crate-docs-placement-policy.md) (enforced by
  `bash scripts/docs-placement-audit.sh --strict`). Every publishable crate needs `README.md` and `docs/README.md`.
- Development log: [devlog/README.md](devlog/README.md) (`docs/devlog/YYYY-MM.md`, newest entry first; search with
  `devlog search <term> [--month YYYY-MM]`). Update canonical docs first; use the devlog for durable context worth
  looking up later.

## Testing

### Routine pre-commit gate

```bash
bash scripts/local-pre-commit.sh
```

This checks Node.js >= 24, runs `npm ci`, and runs the repository gate sequence:

1. `scripts/ci/third-party-artifacts-change-gate.sh` (strict freshness check when relevant inputs changed)
2. `scripts/workflow-lint.sh --skip-third-party-audit`
3. `scripts/workflow-sync-script-filter-policy.sh --check`
4. `npm run test:cambridge-scraper`
5. `scripts/workflow-test.sh --skip-third-party-audit` (workspace Rust tests + shell script tests + workflow smoke tests)

Useful variants:

- Exact CI gate order: `scripts/local-pre-commit.sh --mode ci`
- Append release-style package smoke: `scripts/local-pre-commit.sh --with-package-smoke`
- Run shell tests only: `bash scripts/script-tests.sh`

### Iteration shortcuts (not final validation)

- Single workflow smoke:
  `scripts/workflow-test.sh --id <workflow-id> --skip-third-party-audit --skip-workspace-tests`
- Skip shell tests: `scripts/workflow-test.sh --skip-script-tests`
- Skip Node scraper tests: `scripts/local-pre-commit.sh --skip-node-scraper-tests`

### CI-style test reporting and coverage

Install `cargo-nextest` and `cargo-llvm-cov` with `scripts/setup-rust-tooling.sh`, then run:

```bash
cargo nextest run --profile ci --workspace

mkdir -p target/coverage
cargo llvm-cov nextest --profile ci --workspace --lcov --output-path target/coverage/lcov.info
cargo llvm-cov report --html --output-dir target/coverage
```

## Third-party artifacts and Dependabot

### Local regeneration

- Regenerate: `bash scripts/generate-third-party-artifacts.sh --write`
- Check freshness: `bash scripts/generate-third-party-artifacts.sh --check`
- Generator regression tests: `bash tests/third-party-artifacts/generator.test.sh`

### Dependabot automation

Every Dependabot Cargo bump rewrites `Cargo.lock`, which drifts `THIRD_PARTY_LICENSES.md` and `THIRD_PARTY_NOTICES.md`.
Two split workflows handle this without running PR code in a privileged context:

1. `.github/workflows/dependabot-third-party-artifacts.yml` (unprivileged, `pull_request`): regenerates both files
   (passing `GITHUB_TOKEN: ${{ github.token }}` for GitHub Releases lookups) and uploads the `third-party-refresh`
   artifact.
2. `.github/workflows/dependabot-third-party-apply.yml` (privileged, `workflow_run`): commits only those two files onto
   the PR branch via the Git Data API without checking out PR code, then squash-merges
   `dependabot/cargo/cargo-minor-patch-*` once both `CI` and `cargo-deny` pass on that exact commit. Major and
   single-crate bumps are refreshed but never auto-merged.

Operational notes:

- **Secrets**: requires `BOT_APP_ID` and `BOT_APP_PRIVATE_KEY` for a GitHub App (`sympoies-bot`) with
  `Contents: read and write`, `Pull requests: read and write`, and `Actions: read`. Do not substitute
  `sympoies-reviewer` (lacks `Actions: read` and causes the commit job to succeed silently without applying anything).
  A GitHub App token is required because commits made with the default `GITHUB_TOKEN` do not trigger CI runs.
- **Rebasing after refresh**: Dependabot stops auto-rebasing a PR after another actor pushes to its branch. If `main`
  moves `Cargo.lock` later, comment `@dependabot rebase` on the PR (or close and let Dependabot reopen it).
- **Manual fallback**: run `bash scripts/generate-third-party-artifacts.sh --write` locally and push.
