# google-cli drive

Authoritative Drive documentation for `google-cli`.

## Scope

- `drive ls`
- `drive search <query...>`
- `drive get <fileId>`
- `drive download <fileId>`
- `drive upload <localPath>`
- `drive mkdir <name> --parent <folderId>`
- `drive update <fileId> <localPath> [--mime <type>]`
- `drive rename <fileId> --name <name>`
- `drive move <fileId> --parent <newFolderId> --from <oldFolderId>`
- `drive copy <fileId> --parent <folderId> [--name <name>]`
- `drive trash <fileId>` / `drive untrash <fileId>`

## Runtime model

- Default path calls live Drive API with OAuth bearer token from auth module.
- Fixture mode is enabled only when one of these env vars is set:
  - `GOOGLE_CLI_DRIVE_FIXTURE_PATH`
  - `GOOGLE_CLI_DRIVE_FIXTURE_JSON`

## Command notes

List:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com drive ls --max 10
```

Search:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com drive search "name:report" --max 5
```

`drive ls` and `drive search` return `next_page_token` in JSON output. Pass a
non-null token back with `--page <token>` and the same query to continue; a null
token means the listing is complete. `--all-drives` sets the Drive API corpus to
`allDrives`, including accessible shared drives. An `incompleteSearch` response
fails instead of returning a misleading partial listing. This means the
account-wide result is unavailable for that response; narrowing the query text
alone does not guarantee completeness. Google's recommended recovery is to
search the `user` or a specific `drive` corpus, but this CLI does not yet expose
per-drive corpus enumeration. Without `--all-drives`, the provider's default
user corpus is retained.

Get metadata:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com drive get <file_id>
```

Download:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  drive download <file_id> --out ./downloads/file.bin --overwrite
```

Export during download:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  drive download <file_id> --format pdf --out ./downloads/file.pdf --overwrite
```

Add `--max-bytes <positive integer>` to either download form to stop reading
after at most the limit plus one byte. An oversized response returns
`NILS_GOOGLE_018` and does not create the output artifact; without the flag,
existing unrestricted downloads remain available.

Upload:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  drive upload ./report.pdf --name report.pdf --parent <folder_id>
```

## Upload behavior

- MIME type is inferred by default; `--mime` can override.
- `--replace` updates an existing same-name file in the target parent when found.
- `--convert` requests conversion to Google Docs/Sheets/Slides where supported.
- The result re-reads the created or replaced file from Drive rather than
  trusting the upload response's partial metadata.

## Write behavior

Every new write command requires an explicit `-a <account>`. They return a
`result.file` read back from Drive after the mutation. `get`, list, and write
results include `md5_checksum`, `sha256_checksum`, `version`,
`modified_time`, and `trashed` when Drive supplies them; checksums are absent
for Google Docs editors files. The caller must treat a missing checksum as
unverified and compare downloaded content when necessary.

`drive update` replaces bytes by file ID. It does not use upload's
same-name `--replace` search. The live update streams source bytes from the
local file into its multipart request instead of buffering the whole file in
memory. `drive move` requires the current parent in
`--from`, checked before the provider call, and uses Drive's paired
`addParents`/`removeParents` update. `drive trash` is a soft delete;
`drive untrash` exists for operator recovery. No permanent-delete command is
exposed. A higher-level caller must still enforce its own audience and folder
scope before invoking any of these general-purpose CLI commands.
