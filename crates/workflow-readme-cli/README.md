# nils-workflow-readme-cli

Convert a workflow `README.md` into Alfred-compatible readme markdown and inject it into plist `readme`.

## Usage

```bash
cargo run -p nils-workflow-readme-cli -- convert \
  --workflow-root workflows/codex-cli \
  --readme-source README.md \
  --stage-dir build/workflows/codex-cli/pkg \
  --plist build/workflows/codex-cli/pkg/info.plist
```

Dry-run mode (no file writes):

```bash
cargo run -p nils-workflow-readme-cli -- convert \
  --workflow-root workflows/codex-cli \
  --readme-source README.md \
  --stage-dir build/workflows/codex-cli/pkg \
  --plist build/workflows/codex-cli/pkg/info.plist \
  --dry-run
```

JSON output mode:

```bash
cargo run -p nils-workflow-readme-cli -- convert \
  --workflow-root workflows/codex-cli \
  --readme-source README.md \
  --stage-dir build/workflows/codex-cli/pkg \
  --plist build/workflows/codex-cli/pkg/info.plist \
  --output json
```

Behavior summary:

- Reads full README content.
- Downgrades markdown tables to deterministic bullet rows (no raw `|---|` table separators).
- Detects markdown image references and copies local assets into `--stage-dir` with the same relative path.
- Rejects remote image URLs.
- Injects converted markdown into `<key>readme</key><string>...</string>` with XML-safe escaping.

## Exit codes

- `0`: success
- `1`: runtime failure (I/O, file write/copy/create-dir errors)
- `2`: user/input failure (invalid paths, missing README/image/plist, malformed markdown image syntax, remote image URL,
  missing plist readme key)

## Output Contract

- Human mode (`--output human`, default):
  - `stdout`: single-line progress summary (`converted ... bytes, copied ... local image asset(s)`).
  - `stderr`: `error[<code>]: <message>` on failure.
- JSON mode (`--output json`):
  - `stdout`: JSON envelope (`schema_version/command/ok`) for both success and failure.
  - `stderr`: unused for structured command errors.
- Exit code mapping:
  - `0` success
  - `1` runtime failure
  - `2` user/input failure

## Troubleshooting

- `error[NILS_WORKFLOW_README_003]`: ensure `--readme-source` exists under `--workflow-root`.
- `error[NILS_WORKFLOW_README_005]`: replace remote image URL with a local relative path inside the workflow root.
- `error[NILS_WORKFLOW_README_008]`: ensure plist contains `<key>readme</key>` followed by a `<string>...</string>`.
- `error[NILS_WORKFLOW_README_012]`: check the reported image paths, source readability, destination permissions, and free space.

## Standards Status

- README/command docs: compliant.
- Human-readable mode: compliant.
- JSON service envelope (`schema_version/command/ok`): compliant.

## Documentation

- [`docs/README.md`](docs/README.md)

## Validation

- `cargo test -p nils-workflow-readme-cli`
- `cargo run -p nils-workflow-readme-cli -- --help`
