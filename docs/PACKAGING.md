# Packaging Guide

Maintainer guide for packaging, installing, and verifying Alfred workflows on macOS.

- Documentation index: [README.md](README.md)
- Development principles: [DEVELOPMENT.md](../DEVELOPMENT.md)
- Local tool prerequisites: [BINARY_DEPENDENCIES.md](../BINARY_DEPENDENCIES.md)
- Release and publishing: [RELEASE.md](RELEASE.md)
- Workflow runtime standards: [ALFRED_WORKFLOW_DEVELOPMENT.md](../ALFRED_WORKFLOW_DEVELOPMENT.md)

## Packaging commands

- List workflow IDs: `scripts/workflow-pack.sh --list`
- Pack one workflow: `scripts/workflow-pack.sh --id <workflow-id>`
- Pack all workflows: `scripts/workflow-pack.sh --all`
- Pack and install via Alfred UI import: `scripts/workflow-pack.sh --id <workflow-id> --install --mode ui`
- Pack and background-install an already-installed workflow (preserves `prefs.plist`, hotkeys, and keywords by default;
  add `--no-preserve-customizations` to reset):
  `scripts/workflow-pack.sh --id <workflow-id> --install --mode background`
- Install the latest already-built package from `dist/` without rebuilding:
  `scripts/workflow-pack.sh --id <workflow-id> --install-only`
- Pack all workflows and background-install already-installed ones:
  `scripts/workflow-pack.sh --all --install`

## Packaging policies

### Bundled runtime binaries

- For workspace binaries declared in `rust_binary`, the packer runs `cargo build --release` and stages the binary in `bin/`.

#### External `codex-cli` runtime

- Production packaging always downloads the official pinned target archive and its checksum from the upstream GitHub
  Release, then verifies both against the repository-pinned SHA-256 before extracting the binary. Local builds and
  crates.io `cargo install` paths are excluded for this runtime (enforced by `scripts/ci/ci-workflow-audit.sh`).
- Repository-pinned per-target digests are the source of truth so packaging stays reproducible across machines without
  relying on a local binary or a mutable remote checksum alone.
- Test-mode overrides (for `codex-cli`: `CODEX_CLI_PACK_BIN`, `CODEX_CLI_RELEASE_BASE_URL`, and checksum override) are
  accepted only when `CODEX_CLI_RELEASE_TEST_MODE=1` is set for hermetic tests.
- Reference implementation: `workflows/codex-cli` consumes `codex-cli` from `sympoies/nils-cli` GitHub Releases, pinned
  in `scripts/lib/codex_cli_version.sh` (updated via `.agents/skills/project-pin-crates/`).

### Dependency pinning

- Workspace crates declare shared dependencies in root `Cargo.toml` (`[workspace.dependencies]`) using semver ranges,
  locked by the committed `Cargo.lock`.
- Individual crates also use exact `=x.y.z` pins, for example the Google client dependencies in `crates/google-cli`.
- Commit `Cargo.toml` and `Cargo.lock` together whenever dependency versions change.

## macOS acceptance

- Rebuild and install the target workflow: `scripts/workflow-pack.sh --id <workflow-id> --install`.
- Verify bundled binary execution passes Gatekeeper/quarantine. If macOS blocks a binary, see
  [ALFRED_WORKFLOW_DEVELOPMENT.md](../ALFRED_WORKFLOW_DEVELOPMENT.md) or run the fallback script
  `scripts/workflow-clear-quarantine-standalone.sh`.
- Verify shared CLI resolver wiring (read-only check, no `--apply` mode; fix drift manually):
  `bash scripts/workflow-cli-resolver-audit.sh --check`

### Runtime inventory audit commands

```bash
# Workflows using helper-based binary resolution
rg -n "wfcr_resolve_binary|wfcr_clear_workflow_quarantine_once_if_needed" \
  workflows/*/scripts/*.sh workflows/*/scripts/*/*.sh

# workflow.toml inventory (id + rust_binary)
for manifest in workflows/*/workflow.toml; do
  wf="$(basename "$(dirname "$manifest")")"
  rb="$(awk -F'=' '/^[[:space:]]*rust_binary[[:space:]]*=/{gsub(/^[[:space:]]*"|"[[:space:]]*$/, "", $2); gsub(/^[[:space:]]+|[[:space:]]+$/, "", $2); print $2; exit}' "$manifest")"
  printf '%s\trust_binary=%s\n' "$wf" "${rb:-<none>}"
done | sort
```
