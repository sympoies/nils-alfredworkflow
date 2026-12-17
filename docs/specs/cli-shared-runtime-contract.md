# CLI Shared Runtime Contract

> Status: active

Shared output mode, JSON envelope, error, and exit-code contract for CLI crates under `crates/*-cli` and shared
helpers in `crates/workflow-common`. Audited by `scripts/cli-standards-audit.sh`.

## Output mode contract

1. Output mode selection uses `--output <value>`. Standard values:
   - `human` — human-readable terminal output
   - `json` — service JSON envelope (`cli-envelope@v1`)
   - `alfred-json` — Alfred Script Filter feedback JSON
2. Each CLI accepts the subset of `--output` values it implements (for example, Script Filter CLIs accept
   `--output <alfred-json|json>`, while terminal CLIs accept `--output <human|json>` or
   `--output <human|json|alfred-json>`).
3. CLI-specific extensions (such as `google-cli`'s `--output plain`) are permitted as extra values on `--output`
   without redefining standard values.
4. Legacy compatibility aliases are forbidden:
   - Forbidden flags: `--mode`, `--json`, `--plain`, and short toggles `-j`, `-p`
   - Forbidden values: `text`, `alfred`, `alfred_json`, `service-json`
5. Defaults:
   - Direct terminal commands default to `human`.
   - Alfred Script Filter commands default to `alfred-json`.
   - No command may implicitly default to service JSON mode (`cli-envelope@v1`).

## JSON envelope and error contract

- Service JSON (`--output json`) must include `schema_version`, `command`, `ok`, and exactly one payload branch
  (`result`, `results`, or `error`).
- Failure payloads require `error.code` (registered in [cli-error-code-registry.md](cli-error-code-registry.md)) and
  `error.message`, with optional secret-safe `error.details`.
- Runtime output must redact tokens, passwords, and similar secrets before printing machine or human errors.

## Exit codes

- `0`: success
- `1`: runtime, dependency, or upstream provider failure
- `2`: user input or configuration failure

## Shared implementation

Canonical helpers live in `crates/workflow-common/src/output_contract.rs` (`OutputMode`, `ScriptFilterOutputModeArg`,
envelope builders, and `redact_sensitive`). CLI crates should reuse these helpers instead of duplicating envelope or
redaction logic.

## Related specs

- [cli-json-envelope-v1.md](cli-json-envelope-v1.md)
- [cli-error-code-registry.md](cli-error-code-registry.md)
