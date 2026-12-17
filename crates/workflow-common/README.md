# nils-workflow-common

Shared open-project domain and output-contract utilities reused by workflow crates (Rust lib name: `workflow_common`).

## Public API summary

- **Configuration**: `RuntimeConfig`, defaults (`DEFAULT_PROJECT_DIRS`, `DEFAULT_USAGE_FILE`, `DEFAULT_VSCODE_PATH`,
  `DEFAULT_OPEN_PROJECT_MAX_RESULTS`), `parse_project_dirs`, `expand_home_tokens` (plus `config::parse_output_mode_env`
  and `config::output_mode_from_env`).
- **Ordered list parsing**: `split_ordered_list`, `parse_ordered_list_with` for comma/newline config lists.
- **Project discovery** (`discovery` module): `discovery::Project`, `discovery::discover_projects`,
  `discovery::filter_projects`.
- **Alfred feedback assembly**: `Feedback` (re-export), `ScriptFilterMode`, `build_feedback`,
  `build_script_filter_feedback`, `build_script_filter_feedback_with_mode`, `no_projects_feedback`, `subtitle_format`.
- **Git & errors**: `web_url_for_project`, `normalize_remote` (GitHub strict `owner/repo`; other hosts accept
  `host/path` with ≥2 segments), `AppError`, `CliErrorKind`, `WorkflowError`.
- **Output contract**: `OutputMode`, `ScriptFilterOutputModeArg` (opt-in `clap` feature), `ENVELOPE_SCHEMA_VERSION`,
  `EnvelopePayloadKind`, `build_success_envelope`, `build_error_envelope`, `build_feedback_result_envelope`,
  `build_error_details_json`, `build_alfred_error_feedback`, `redact_sensitive`.
- **HTTP** (opt-in `http` feature): `http::build_blocking_client`.
- **Usage log**: `record_usage`, `parse_usage_timestamp`.
- **Preference projection** (`preference_projection` module): `load_preference_projection` and `ProjectionStatus` for
  bounded, freshness-checked reads of an external preference projection file.

## References

- [docs/README.md](docs/README.md)
- [docs/preference-projection-contract.md](docs/preference-projection-contract.md)
- [docs/specs/cli-shared-runtime-contract.md](../../docs/specs/cli-shared-runtime-contract.md)

## Validation

- `cargo check -p nils-workflow-common`
- `cargo test -p nils-workflow-common`
