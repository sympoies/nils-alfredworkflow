# CLI JSON Envelope v1

> Status: active

Defines the shared JSON envelope emitted by `crates/*-cli` when invoked with `--output json`.

## Required top-level keys

Every service JSON response must include:

- `schema_version` (string): fixed to `"cli-envelope@v1"`.
- `command` (string): stable command identifier (for example `"weather.today"`).
- `ok` (boolean): `true` for success, `false` for failure.
- Exactly one payload branch:
  - `result`: single success object
  - `results`: success list
  - `error`: failure object

## Examples

### Single result

```json
{
  "schema_version": "cli-envelope@v1",
  "command": "weather.today",
  "ok": true,
  "result": {
    "location": "Taipei",
    "temp_c": 21.4
  }
}
```

### Multiple results

```json
{
  "schema_version": "cli-envelope@v1",
  "command": "quote.feed",
  "ok": true,
  "results": [
    { "text": "stay hungry", "author": "steve jobs" },
    { "text": "simplicity is hard", "author": "alan kay" }
  ]
}
```

### Failure

```json
{
  "schema_version": "cli-envelope@v1",
  "command": "spotify.search",
  "ok": false,
  "error": {
    "code": "NILS_SPOTIFY_001",
    "message": "spotify credentials are missing",
    "details": {
      "missing_env": ["SPOTIFY_CLIENT_ID", "SPOTIFY_CLIENT_SECRET"]
    }
  }
}
```

## Error object contract

- `error.code` (string, required): stable machine code from [cli-error-code-registry.md](cli-error-code-registry.md).
- `error.message` (string, required): human-readable summary safe for logs/UI.
- `error.details` (object, optional): structured context; must not include secrets.

## Output mode relationship

- Alfred feedback JSON (`--output alfred-json`, top-level `items`) is for Alfred Script Filter consumers.
- Service/automation clients should use `--output json` (`cli-envelope@v1`).

## Validation requirements

- Contract tests must assert `schema_version`, `command`, and `ok`.
- Success tests must assert `result` or `results`.
- Failure tests must assert `error`, `error.code`, and secret-safe `error.details`.
