# Market CLI Contract

> Status: active

## Purpose

This document defines the command and JSON output contract for the `market-cli` capability.
Cross-references:

- Shared runtime + envelope: [`docs/specs/cli-shared-runtime-contract.md`](../../../docs/specs/cli-shared-runtime-contract.md)
- JSON envelope shape: [`docs/specs/cli-json-envelope-v1.md`](../../../docs/specs/cli-json-envelope-v1.md)
- Reserved error-code prefix `NILS_MARKET_*`: [`docs/specs/cli-error-code-registry.md`](../../../docs/specs/cli-error-code-registry.md)
- Expression grammar: [`expression-rules.md`](expression-rules.md)

Scope includes market data retrieval (`fx`, `crypto`) and Alfred-facing expression output (`expr`).
It also includes favorites-list output for the `market-expression` workflow empty-query state (`favorites`).

## Command Contract

### FX

- Command:
  - `market-cli fx --base <ISO4217> --quote <ISO4217> --amount <decimal> [--output <human|json|alfred-json>]`
- Required flags:
  - `--base`: base fiat currency (for example `USD`)
  - `--quote`: quote fiat currency (for example `JPY`)
  - `--amount`: amount to convert, must be a positive decimal
- Optional flags:
  - `--output`: output mode (`human`, `json`, `alfred-json`; default `human`)

### Crypto

- Command:
  - `market-cli crypto --base <SYMBOL> --quote <SYMBOL> --amount <decimal> [--output <human|json|alfred-json>]`
- Required flags:
  - `--base`: base asset symbol (for example `BTC`)
  - `--quote`: quote symbol (for example `USD`)
  - `--amount`: amount to convert, must be a positive decimal
- Optional flags:
  - `--output`: output mode (`human`, `json`, `alfred-json`; default `human`)

### Expr

- Command:
  - `market-cli expr --query "<expression>" [--default-fiat <ISO4217>] [--output <human|json|alfred-json>]`
- Required flags:
  - `--query`: expression string
- Optional flags:
  - `--default-fiat`: 3-letter fiat code used when query omits `to <fiat>` (default `USD`)
  - `--output`: output mode (`human`, `json`, `alfred-json`; default `alfred-json`)
- Expression behavior:
  - Numeric-only terms -> one Alfred item with final result (`1+5` -> `6`; supports `+ - * /`)
  - Asset-only terms -> unit-price items for each unique asset, then total item
  - Mixed asset and numeric terms -> user error
  - Asset expressions with unsupported operators (`*`, `/`) -> user error

### Favorites

- Command:
  - `market-cli favorites [--list "<comma/newline symbols>"] [--default-fiat <ISO4217>] [--output <human|json|alfred-json>]`
  - `market-cli favorites ... --preference-projection-file <PATH>` (optional external preference projection)
- Optional flags:
  - `--list`: ordered favorites list, typically sourced from Alfred workflow variable `MARKET_FAVORITE_LIST`
  - `--preference-projection-file`: optional external preference projection file, typically sourced from workflow
    variable `PREFERENCE_PROJECTION_FILE`; an empty value is ignored
  - `--default-fiat`: fallback fiat symbol used when the list is missing or empty (default `USD`)
  - `--output`: explicit output mode override (`human`, `json`, `alfred-json`; default `alfred-json`)
- Favorites behavior:
  - Empty-query workflow state may call `market-cli favorites`
    when workflow variable `MARKET_FAVORITES_ENABLED` is enabled;
    otherwise the workflow may render only the prompt row locally
  - Successful output is Alfred Script Filter JSON by default
  - Favorites output always starts with a non-actionable prompt row, followed by one non-actionable row per favorite symbol or explicit FX pair
  - Plain symbol tokens (for example `BTC`, `JPY`) use `--default-fiat` as quote
  - Explicit FX pair tokens (for example `JPY/USD`, `JPY/TWD`) keep their configured quote and bypass `--default-fiat` for that row
  - Quote rows render `1 <BASE> = <PRICE> <QUOTE>` when pricing succeeds
  - If one favorite quote cannot be resolved, that row falls back to a symbol/pair hint instead of failing the whole payload
  - Every favorites row remains non-actionable / non-selectable (`valid: false`)
  - Ordered parsing preserves source order, trims surrounding whitespace,
    accepts comma/newline separators, and de-duplicates by first occurrence of
    the effective base/quote pair
  - Empty or delimiter-only list input falls back to `BTC,ETH,<DEFAULT_FIAT>,JPY`
  - Invalid non-empty tokens surface a user error rather than being silently skipped
- Preference projection behavior (see
  [`preference-projection-contract.md`](../../workflow-common/docs/preference-projection-contract.md)):
  - Precedence: valid fresh projection watchlist > `--list` > built-in default set
  - ISO 4217 fiat watchlist entries become explicit pairs `SYM/<projection default_quote_currency>`; a fiat equal
    to that currency is omitted
  - Other entries that pass crypto symbol validation stay bare symbols quoted in `--default-fiat`; the projection
    quote currency never replaces `--default-fiat`
  - Rejected entries are dropped and counted in the status row subtitle; if nothing usable remains, `--list`
    applies
  - When the flag is set, one non-selectable status row (no `uid`, no `arg`) follows the prompt row, for example
    `Preferences: projection revision 2 · synced 12m ago` or
    `Preferences: projection stale — using workflow settings`; `human` output appends the same title as a second line
  - Status rows and errors never include the projection path or preference values

### Exit Behavior

- Exit code `0`: success (`human` text by default for `fx`/`crypto`, Alfred JSON by default for `expr`/`favorites`, or
  `cli-envelope@v1` JSON with `--output json`)
- Exit code `2`: user/input error (invalid symbol format, invalid expression, non-positive amount, missing required flags)
- Exit code `1`: runtime/provider/cache error without usable fallback

## Provider and Cache Policy

- No API key is required for any command path.
- FX provider stack:
  - Primary: `Frankfurter`
  - Fallback: `FloatRates`
  - Default TTL: `86400` seconds (`24h`)
  - Optional override: `MARKET_FX_CACHE_TTL` (`1s`, `1m`, `1h`, `1d`)
- Crypto provider stack:
  - Primary: `Coinbase`
  - Fallback: `Kraken`
  - Default TTL: `300` seconds (`5m`)
  - Optional override: `MARKET_CRYPTO_CACHE_TTL` (`1s`, `1m`, `1h`, `1d`)
- Freshness states:
  - `live`: freshly fetched from provider
  - `cache_fresh`: served from cache within TTL
  - `cache_stale_fallback`: provider failed, stale cache returned as fallback
- Retry/backoff policy:
  - bounded retries only (`max_attempts = 3`)
  - exponential backoff from base `200ms` (200ms, 400ms)
  - retryable: transport failures and HTTP `429`/`5xx`
  - non-retryable: invalid payload and unsupported pair errors (fail fast)

## Alfred Icon Policy

- Alfred row icons for supported market symbols are resolved inside `market-cli`, not in workflow shell scripts.
- The pinned icon source is `cryptocurrency-icons@0.18.1` served via jsDelivr under `32/color/*.png`.
- The version pin is intentional so cache paths and upstream asset names stay stable until maintainers explicitly upgrade the contract.
- Cache root stays under the existing market cache directory and uses a versioned subtree:
  - `<MARKET_CACHE_DIR>/market-cli/icons/cryptocurrency-icons/0.18.1/32/color/`
  - When Alfred variables are used, `ALFRED_WORKFLOW_CACHE` / `ALFRED_WORKFLOW_DATA` follow the same subtree rule.
- Resolution is best-effort:
  - supported symbol icon -> use the cached symbol PNG
  - missing upstream icon / unsupported symbol -> fall back to cached `generic.png`
  - download/cache failure -> keep the quote row and omit or degrade icon metadata rather than failing the command
- This icon policy must not change FX/crypto quote cache semantics or provider fallback behavior.

## Output JSON Schema

With `--output json`, `fx` and `crypto` return a `cli-envelope@v1` JSON envelope whose `result` object has this shape
(default `--output human` prints readable text):

```json
{
  "kind": "fx|crypto",
  "base": "USD",
  "quote": "JPY",
  "amount": "100",
  "unit_price": "31.25",
  "converted": "3125",
  "provider": "frankfurter",
  "fetched_at": "2026-02-10T09:30:12Z",
  "cache": {
    "status": "live|cache_fresh|cache_stale_fallback",
    "key": "fx-usd-twd",
    "ttl_secs": 86400,
    "age_secs": 0
  }
}
```

For `expr`, successful output is Alfred Script Filter JSON:

```json
{
  "items": [
    {
      "title": "1 BTC = 3200000 JPY",
      "subtitle": "provider: coinbase · freshness: live",
      "arg": "3200000 JPY",
      "valid": true
    },
    {
      "title": "Total = 12800000 JPY",
      "subtitle": "Formula: 1*3200000(BTC) + 3*3200000(BTC) = 12800000 JPY",
      "arg": "12800000 JPY",
      "valid": true
    }
  ]
}
```

For `favorites`, successful output is Alfred Script Filter JSON with a prompt row plus non-actionable favorite quote rows:

```json
{
  "skipknowledge": true,
  "items": [
    {
      "uid": "market-favorites-ordered-prompt-v1",
      "title": "Enter a market expression",
      "subtitle": "Example: 1 BTC + 3 ETH to JPY (default fiat: USD)",
      "valid": false
    },
    {
      "uid": "market-favorite-ordered-v1-btc-usd",
      "title": "1 BTC = 68194 USD",
      "subtitle": "provider: coinbase · freshness: live",
      "valid": false
    },
    {
      "uid": "market-favorite-ordered-v1-usd-usd",
      "title": "1 USD = 1 USD",
      "subtitle": "provider: identity · freshness: fixed",
      "valid": false
    }
  ]
}
```

Field requirements:

| Field | Type | Notes |
| --- | --- | --- |
| `kind` | string | `fx` or `crypto` |
| `base` | string | Uppercase symbol |
| `quote` | string | Uppercase symbol |
| `amount` | string | Requested conversion amount (normalized decimal string) |
| `unit_price` | string | Price of 1 `base` in `quote` (normalized decimal string) |
| `converted` | string | `amount * unit_price` (normalized decimal string) |
| `provider` | string | Final provider used for returned data |
| `fetched_at` | string | RFC3339 UTC timestamp of source data |
| `cache` | object | Cache metadata block |
| `cache.status` | string | `live`, `cache_fresh`, or `cache_stale_fallback` |
| `cache.key` | string | Stable cache key (`<kind>-<base>-<quote>`) |
| `cache.ttl_secs` | number | Effective TTL in seconds. Defaults to `86400` for FX or `300` for crypto, unless `MARKET_FX_CACHE_TTL` or `MARKET_CRYPTO_CACHE_TTL` overrides the corresponding market kind. |
| `cache.age_secs` | number | Cache age in seconds at response time |

Favorites row requirements:

| Field | Type | Notes |
| --- | --- | --- |
| `skipknowledge` | boolean | Always `true` so stable item UIDs do not override configured favorite order |
| `items[].uid` | string | Stable Alfred row identity for prompt and favorite quote rows (`market-favorite-ordered-v1-<base>-<quote>`) |
| `items[].title` | string | Prompt title or favorite quote title (`1 BTC = ... USD`, `1 JPY = ... TWD`) |
| `items[].subtitle` | string | Prompt guidance, quote metadata, or symbol/pair-hint fallback when quote lookup fails |
| `items[].valid` | boolean | Must be `false` for every favorites item (non-actionable / non-selectable policy) |

## `script_filter.sh` Integration Notes

- `market-expression` workflow calls `market-cli favorites`
  for `mx` empty query only when `MARKET_FAVORITES_ENABLED` is enabled,
  then passes through Alfred JSON.
- `market-expression` workflow calls `market-cli expr` for `mx <expression>` and passes through Alfred JSON.
- Workflow variable `MARKET_FAVORITES_ENABLED` defaults to enabled;
  `0`, `false`, `no`, or `off` should disable favorite quote rows
  and keep only the prompt row.
- Workflow variable `MARKET_FX_CACHE_TTL` may be passed through environment;
  empty keeps the built-in FX default, values like `15m` or `1d` override FX cache TTL only.
- Workflow variable `MARKET_CRYPTO_CACHE_TTL` may be passed through environment;
  empty keeps the built-in crypto default, values like `30s` or `1h` override crypto cache TTL only.
- Workflow variable `MARKET_FAVORITE_LIST` should be passed to `--list`;
  plain symbol tokens use `MARKET_DEFAULT_FIAT`, explicit FX pair tokens keep
  their configured quote, and empty or delimiter-only config falls back to
  `BTC,ETH,<MARKET_DEFAULT_FIAT>,JPY`.
- Workflow variable `PREFERENCE_PROJECTION_FILE` is trimmed, home-expanded, and passed to
  `--preference-projection-file` only when non-empty; `mx <expression>` never passes it.
- For non-zero exits, script filter should render one fallback item with `valid: false`.

Minimal shell examples:

```bash
# FX (v1 JSON envelope)
json="$(market-cli fx --base USD --quote JPY --amount 100 --output json)"
JSON="$json" python3 - <<'PY'
import json, os
data = json.loads(os.environ["JSON"])["result"]
print(data["converted"])
PY

# Crypto (v1 JSON envelope)
json="$(market-cli crypto --base BTC --quote USD --amount 0.5 --output json)"
JSON="$json" python3 - <<'PY'
import json, os
data = json.loads(os.environ["JSON"])["result"]
print(f'{data["provider"]} / {data["cache"]["status"]}')
PY

# Expr (Alfred JSON passthrough)
market-cli expr --query "1 btc + 3 eth to jpy" --default-fiat USD

# Favorites (Alfred JSON passthrough)
market-cli favorites --list "btc,eth,jpy/usd,jpy/twd" --default-fiat USD
```
