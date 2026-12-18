# nils-workflow-readme-cli docs

Packaging-time CLI (binary: `workflow-readme-cli`), bundled in the standalone `nils-alfred-cli` release tarball
(`release/standalone-cli-bins.txt`) and invoked by `scripts/workflow-pack.sh`. No separate `workflow-contract.md` is
needed because its sole `convert` subcommand is documented in [../README.md](../README.md).

## `convert` inputs and outputs

Run `cargo run -p nils-workflow-readme-cli -- convert --help` for authoritative usage.

- **Required flags**:
  - `--workflow-root <path>`: workflow source directory (for example `workflows/<id>`).
  - `--readme-source <relative path>`: README path relative to `--workflow-root` (required; no default).
  - `--stage-dir <path>`: packaging stage directory where local image assets are copied.
  - `--plist <path>`: `info.plist` updated with the converted `<key>readme</key>` string.
- **Optional flags**: `--dry-run`, `--output <human|json>` (default `human`).
