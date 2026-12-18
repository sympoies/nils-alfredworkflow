# nils-workflow-common docs

Library-only crate (no CLI binary or separate `workflow-contract.md`).

- [../README.md](../README.md) — public API summary and validation commands.
- [preference-projection-contract.md](preference-projection-contract.md) — external preference projection schema,
  freshness, precedence, status-row wording, and privacy rules.

## Key surfaces

- **Output contract helpers** (`OutputMode`, `ScriptFilterOutputModeArg`, `build_success_envelope`,
  `build_error_envelope`, `build_feedback_result_envelope`, `redact_sensitive`, `ENVELOPE_SCHEMA_VERSION`): shared
  implementation of [cli-shared-runtime-contract.md](../../../docs/specs/cli-shared-runtime-contract.md).
- **Host-agnostic git remote helpers** (`web_url_for_project`, `normalize_remote`): `github.com` requires strict
  `<owner>/<repo>`; all other hosts accept two or more path segments (GitLab subgroups, Gitea, Bitbucket, self-hosted).
- **Ordered list parser** (`split_ordered_list`, `parse_ordered_list_with`): comma/newline tokenization preserving input
  order; domain validation stays in each caller crate.
