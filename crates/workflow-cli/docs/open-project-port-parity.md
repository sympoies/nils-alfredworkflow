# Open Project Port Parity Contract

## Target

- Reference workflow: `alfred-open-project-in-vscode` (`src/info.plist`)
- Port target in this repo:
  - `crates/alfred-core`
  - `crates/workflow-common`
  - `crates/workflow-cli`
  - `workflows/open-project/scripts/*`
  - `workflows/open-project/src/info.plist.template`
  - `workflows/open-project/workflow.toml`

## Required Parity

| Behavior | Contract | Target Files |
| --- | --- | --- |
| `PROJECT_DIRS` default/expansion | Default to `$HOME/Project,$HOME/.config`; support comma-separated roots; expand `$HOME` and `~`. | `crates/workflow-common/src/config.rs`, `workflows/open-project/workflow.toml` |
| `USAGE_FILE` default/expansion | Default to `$HOME/.config/zsh/cache/.alfred_project_usage.log`; support `$HOME` and `~`. | `crates/workflow-common/src/config.rs`, `crates/workflow-common/src/usage_log.rs`, `workflows/open-project/workflow.toml` |
| `VSCODE_PATH` default | Default to `/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code`; allow override by env var. | `workflows/open-project/workflow.toml`, `workflows/open-project/scripts/action_open.sh` |
| Project discovery depth | Scan each root up to depth 3 for Git repositories. Missing/unreadable roots are skipped without fatal error. | `crates/workflow-common/src/discovery.rs` |
| Query filter | Empty query returns all projects; non-empty query uses basename substring matching. | `crates/workflow-common/src/discovery.rs` |
| No-project fallback | Return Alfred JSON with one invalid item (`valid=false`) instead of process failure. | `crates/workflow-common/src/feedback.rs`, `crates/alfred-core/src/lib.rs` |
| Usage key resolution | Resolve usage timestamp by full path key first, then basename fallback for legacy entries. | `crates/workflow-common/src/usage_log.rs` |
| Usage sort order | Parse `%Y-%m-%d %H:%M:%S`, sort descending by timestamp; invalid/missing timestamp falls back predictably. | `crates/workflow-common/src/feedback.rs`, `crates/workflow-common/src/usage_log.rs` |
| Subtitle format | Emit `commit_text • last_used_text`; missing values render as `No recent commits` and `N/A`. | `crates/workflow-common/src/feedback.rs`, `crates/workflow-common/src/git.rs` |
| Alfred entrypoints | Support `c`, `code`, and `github` script-filter entrypoints in workflow object graph. | `workflows/open-project/src/info.plist.template` |
| Shift routing | Shift modifier route from project list opens GitHub action path. | `workflows/open-project/src/info.plist.template`, `crates/alfred-core/src/lib.rs` |
| Remote URL behavior | Normalize `git@host:path(.git)`, `ssh://git@host[:port]/path(.git)`, and `https://host/path(.git)` to `https://<host>/<path>`. `github.com` is the single strict case (path must be exactly `owner/repo`); any other host accepts two or more path segments, so GitLab subgroups, Gitea organizations, and self-hosted instances resolve without configuration. Missing origin or unparseable URL → explicit error. | `crates/workflow-common/src/git.rs`, `crates/workflow-cli/src/main.rs`, `workflows/open-project/scripts/action_open_github.sh` |
| CLI command contract | `script-filter` defaults to Alfred JSON and also supports `human` and `json` envelope via `--output`; `record-usage` and `github-url` print plain text. | `crates/workflow-cli/src/main.rs` |

## Status

All parity items above are implemented and covered by unit tests and `workflows/open-project/tests/smoke.sh`.
