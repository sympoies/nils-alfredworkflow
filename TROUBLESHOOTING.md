# Troubleshooting Index

Quick routing index for common failures. For cross-workflow runtime standards (Script Filter JSON, queue policy,
packaging wiring, Gatekeeper) and the complete list of workflow runbooks, see
[`ALFRED_WORKFLOW_DEVELOPMENT.md`](ALFRED_WORKFLOW_DEVELOPMENT.md).

## Global checks

- `scripts/workflow-lint.sh`
- `scripts/workflow-test.sh`
- `scripts/workflow-pack.sh --all`

## Third-party artifacts route

Use this route when `THIRD_PARTY_LICENSES.md` or `THIRD_PARTY_NOTICES.md` drifts, GitHub Releases metadata lookup
fails, or the CI/release compliance gate fails.

1. Regenerate and verify:
   - `bash scripts/generate-third-party-artifacts.sh --write`
   - `bash scripts/generate-third-party-artifacts.sh --check`
2. If the generator reports `failed to fetch runtime release metadata`:
   - Check network access (or pass `GITHUB_TOKEN` if GitHub API rate limits apply) and retry `--write`.
   - Inspect the pinned `codex-cli` release metadata in `scripts/lib/codex_cli_version.sh`.
3. Re-run the audit gates locally:
   - `bash scripts/ci/third-party-artifacts-audit.sh --strict`
   - `bash scripts/ci/release-bundle-third-party-audit.sh --tag <tag> --dist-dir dist/release-bundles`
4. For schema and release rules, see:
   - [docs/specs/third-party-artifacts-contract-v1.md](docs/specs/third-party-artifacts-contract-v1.md)
   - [docs/RELEASE.md](docs/RELEASE.md) (`Third-party artifacts gate remediation`)

## Frequently visited workflow runbooks

Every workflow has a local runbook at `workflows/<workflow-id>/TROUBLESHOOTING.md`. The full alphabetical list lives in
[`ALFRED_WORKFLOW_DEVELOPMENT.md`](ALFRED_WORKFLOW_DEVELOPMENT.md); the ones below are linked here for quick access:

- [workflows/bangumi-search/TROUBLESHOOTING.md](workflows/bangumi-search/TROUBLESHOOTING.md)
- [workflows/bilibili-search/TROUBLESHOOTING.md](workflows/bilibili-search/TROUBLESHOOTING.md)
- [workflows/forge-inbox/TROUBLESHOOTING.md](workflows/forge-inbox/TROUBLESHOOTING.md)
- [workflows/google-search/TROUBLESHOOTING.md](workflows/google-search/TROUBLESHOOTING.md)
- [workflows/google-service/TROUBLESHOOTING.md](workflows/google-service/TROUBLESHOOTING.md)
- [workflows/wiki-search/TROUBLESHOOTING.md](workflows/wiki-search/TROUBLESHOOTING.md)
- [workflows/youtube-search/TROUBLESHOOTING.md](workflows/youtube-search/TROUBLESHOOTING.md)
