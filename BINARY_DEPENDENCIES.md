# Binary Dependencies

Local tools required for development, linting, testing, and packaging.

## Platform scope

- Alfred runtime and interactive acceptance are macOS-only.
- Linux support is kept for CI (`.github/workflows/ci.yml` runs on Ubuntu) and headless build/lint/test/package checks.
  `scripts/setup-rust-tooling.sh` handles Debian/Ubuntu as well as macOS.

## Required tools

- **Rust toolchain**: `rustup`, `cargo`, `rustc` with `rustfmt`, `clippy`, and `llvm-tools-preview`
- **Cargo tools**: `cargo-nextest`, `cargo-llvm-cov`
- **Core CLI/runtime**: `git`, `jq`, `rg` (ripgrep), `curl`, `python3`
- **Shell tooling**: `shellcheck`, `shfmt`
- **Node runtime**: `node` (`>=24`, matching `.node-version` and `package.json`), `npm`
- **Node dependencies**: `playwright` and `rumdl` (installed from root `package.json` via `npm ci`)
- **Python runner**: `uv` (isolated helper runs / `.envrc` `.venv`)
- **SHA-256 provider** (at least one): `shasum`, `sha256sum`, or `openssl`
- **Packaging/runtime helpers**: `zip`, `unzip`, `open` (macOS), `xdg-open` (Linux smoke compatibility)
- **Optional**:
  - `image-processing` (from `nils-cli`): needed only when regenerating SVG-based workflow assets
  - Playwright Chromium (`npx playwright install chromium`): needed only for live scraping checks

## Third-party artifacts generator prerequisites

- Regenerate: `bash scripts/generate-third-party-artifacts.sh --write`
- Verify freshness: `bash scripts/generate-third-party-artifacts.sh --check`
- Regression tests: `bash tests/third-party-artifacts/generator.test.sh`
- Required tools: `cargo`, `jq`, `curl`, `python3`, one SHA-256 provider (`shasum`, `sha256sum`, or `openssl`), and
  standard shell utilities (`awk`, `cmp`, `mktemp`, `sed`, `sort`).

## Related maintainer docs

- Documentation index: [docs/README.md](docs/README.md)
- Packaging, install, and macOS acceptance: [docs/PACKAGING.md](docs/PACKAGING.md)
- Release and publish flow: [docs/RELEASE.md](docs/RELEASE.md)
- Cross-workflow runtime and troubleshooting standards: [ALFRED_WORKFLOW_DEVELOPMENT.md](ALFRED_WORKFLOW_DEVELOPMENT.md)

## Install (macOS)

```bash
# Rust + cargo tools used by this repo
scripts/setup-rust-tooling.sh

# Shell, Python, and packaging tools
brew install shellcheck shfmt uv zip unzip

# Optional: SVG asset conversion (`image-processing`)
brew install nils-cli

# Node 24+ dependencies (rumdl + Playwright)
npm ci
# Optional: only for live scraping checks
npx playwright install chromium
```

## Install (Ubuntu/Debian)

```bash
# Base build + shell + packaging tools
sudo apt-get update
sudo apt-get install -y build-essential pkg-config libssl-dev git jq ripgrep python3 shellcheck shfmt zip unzip

# Rust + cargo tools used by this repo
scripts/setup-rust-tooling.sh

# Python runner
curl -LsSf https://astral.sh/uv/install.sh | sh

# Node 24+ dependencies (rumdl + Playwright)
npm ci
# Optional: only for live scraping checks
npx playwright install chromium
```

## Verify

```bash
rustc --version
cargo --version
cargo fmt --version
cargo clippy --version
cargo nextest --version
cargo llvm-cov --version
git --version
jq --version
rg --version
python3 --version
shellcheck --version
shfmt --version
node --version
npm --version
npx playwright --version
uv --version
zip -v | head -n 1
```
