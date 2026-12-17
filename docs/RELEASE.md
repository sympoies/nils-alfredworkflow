# Release Guide

Versioning, GitHub Releases, standalone CLI tarballs, crates.io publishing, and compliance assets.

## Versioning

- Workflow versions live in `workflows/<id>/workflow.toml`.
- Rust crate versions inherit `[workspace.package].version` from root `Cargo.toml`.
- Release tags (`vX.Y.Z`) match both (`X.Y.Z`).

Using `.agents/skills/project-release-workflow/scripts/project-release-workflow.sh` syncs explicit versions in tracked
`Cargo.toml` files and `workflows/*/workflow.toml` (excluding `_template`), refreshes `Cargo.lock`, commits/pushes
version bumps when needed, and creates/pushes the release tag.

## Local release dry run

```bash
scripts/workflow-lint.sh
scripts/workflow-test.sh
scripts/workflow-pack.sh --all
```

Packaged workflows are written to `dist/<workflow-id>/<version>/`.

## Crates.io publishing

Publish order is tracked in [release/crates-io-publish-order.txt](../release/crates-io-publish-order.txt).

- Dry-run all crates: `scripts/publish-crates.sh --dry-run`
- Dry-run one crate: `scripts/publish-crates.sh --dry-run --crates "<crate-name>"`
- Publish all crates in dependency order: `CARGO_REGISTRY_TOKEN=... scripts/publish-crates.sh --publish`
- Publish a subset: `scripts/publish-crates.sh --publish --crates "nils-alfred-core nils-workflow-common"`

## GitHub Release workflow (`.github/workflows/release.yml`)

Pushing a `v*` tag triggers `.github/workflows/release.yml`. The tagged commit must already have a green `validate` CI
check on `main` (`verify_ci` job).

The workflow publishes two asset groups to the same GitHub Release:

- **Alfred workflows** (`package_workflows` on `macos-14`):
  - per-workflow `.alfredworkflow` packages
  - `workflows-vX.Y.Z.zip`
  - `workflow-clear-quarantine-standalone.sh`
  - [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md), [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md), and
    their `.sha256` checksums
- **Standalone CLI tarballs** (`build_cli` across 4 targets):
  - `nils-alfred-cli-vX.Y.Z-<target>.tar.gz` and `.sha256`
  - Targets: `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, `x86_64-apple-darwin`, `aarch64-apple-darwin`

After publishing the GitHub Release, `dispatch_homebrew_tap` sends a `nils-alfred-cli-release` repository dispatch to
`sympoies/homebrew-tap` (using `HOMEBREW_TAP_DISPATCH_TOKEN`) to update and validate the `nils-alfred-cli` formula.

## Standalone CLI bundle

The manifest [release/standalone-cli-bins.txt](../release/standalone-cli-bins.txt) is the source of truth for CI builds,
tarball packaging, and tarball audits.

### Included binaries (13)

`bangumi-cli`, `bilibili-cli`, `epoch-cli`, `google-cli`, `market-cli`, `quote-cli`, `randomer-cli`, `steam-cli`,
`timezone-cli`, `weather-cli`, `wiki-cli`, `workflow-cli`, `workflow-readme-cli`.

### Excluded binaries (5)

- `brave-cli`, `spotify-cli`, `youtube-cli`: require third-party API keys and expose Alfred/service JSON output only
  (no terminal `human` mode yet).
- `cambridge-cli`: depends on the external Node/Playwright scraper runtime.
- `memo-workflow-cli`: Alfred-focused local SQLite workflow wrapping `nils-memo` (`rusqlite` / native `libsqlite3-sys`),
  kept out of the cross-compiled standalone bundle for now.

### Local tarball validation

Validate packaging logic without building release binaries:

```bash
bash scripts/tests/standalone_cli_release_tarball.test.sh
bash scripts/ci/release-standalone-cli-tarball-audit.sh \
  --tag v9.9.9 --target x86_64-unknown-linux-gnu --dist-dir <test-dist-dir>
```

Build and package a real local tarball for the current host target:

```bash
bins=()
while IFS= read -r bin; do
  bins+=("$bin")
done < <(awk -F'|' '/^[[:space:]]*($|#)/ { next } { gsub(/^[[:space:]]+|[[:space:]]+$/, "", $1); print $1 }' release/standalone-cli-bins.txt)
args=(--release --locked)
for bin in "${bins[@]}"; do
  args+=(--bin "$bin")
done
cargo build "${args[@]}"
bash scripts/ci/build-standalone-cli-release-tarball.sh \
  --tag v0.0.0-test --target "$(rustc -vV | awk '/host:/ { print $2 }')"
```

## Third-party compliance assets

Release CI (`scripts/ci/ci-run-gates.sh release-package --tag <tag>`) runs:

1. `bash scripts/generate-third-party-artifacts.sh --write`
2. `bash scripts/generate-third-party-artifacts.sh --check`
3. `bash scripts/workflow-pack.sh --all`
4. `bash scripts/ci/build-release-bundle.sh --tag <tag>`
5. `bash scripts/ci/release-bundle-third-party-audit.sh --tag <tag> --dist-dir dist/release-bundles`

To validate the same bundle locally:

```bash
bash scripts/generate-third-party-artifacts.sh --write
bash scripts/generate-third-party-artifacts.sh --check
bash scripts/workflow-pack.sh --all
bash scripts/ci/build-release-bundle.sh --tag v0.0.0-test
bash scripts/ci/release-bundle-third-party-audit.sh --tag v0.0.0-test --dist-dir dist/release-bundles
```

### Third-party artifacts gate remediation

If release checks fail on artifact freshness or bundle verification:

1. `bash scripts/generate-third-party-artifacts.sh --write`
2. `bash scripts/generate-third-party-artifacts.sh --check`
3. `bash scripts/ci/third-party-artifacts-audit.sh --strict`
4. `bash scripts/ci/release-bundle-third-party-audit.sh --tag <tag> --dist-dir dist/release-bundles`

For GitHub Releases metadata lookup failures and recovery details, see
[TROUBLESHOOTING.md](../TROUBLESHOOTING.md) (`Third-party artifacts route`).
