# Weather Forecast - Alfred Workflow

Show no-token weather forecasts from `weather-cli`, with `wt` for today/hourly flow and `ww` for city-pick/week flow.

## Screenshot

![Weather Forecast workflow screenshot](./screenshot.png)

## Keywords

| Keyword | Behavior |
| --- | --- |
| `wt`, `weather` | Show today rows first, then select a row to open hourly forecast. |
| `ww` | Pick city, then show 7-day forecast. |

## Query Format

- City name: `wt Taipei`
- Multi-city by comma: `wt Tokyo,Osaka,Taipei`
- Coordinates: `wt 25.03,121.56`
- Today view is two-stage:
  1. `wt <query>` shows current-day daily rows.
  2. Select a daily row to show hourly rows for that city.
- Week view is two-stage:
  1. `ww <query>` to pick a city.
  2. Select a city row to show fixed 7-day forecast rows.
- Empty query uses a valid fresh external preference projection when
  `PREFERENCE_PROJECTION_FILE` is set, otherwise `WEATHER_DEFAULT_CITIES`.

## Workflow Variables

Set these via Alfred's `Configure Workflow...` UI:

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `WEATHER_CLI_BIN` | No | `(empty)` | Optional executable path override for `weather-cli`. |
| `WEATHER_LOCALE` | No | `en` | Output locale for weather labels (`en` default, `zh` optional). |
| `WEATHER_DEFAULT_CITIES` | No | `Tokyo` | Default city list when query is empty (comma-separated). |
| `WEATHER_CACHE_TTL_SECS` | No | `900` | Cache TTL in seconds for weather responses (15 minutes). |
| `PREFERENCE_PROJECTION_FILE` | No | `(empty)` | Optional path to an external preference projection JSON file (`~/` supported). When valid and fresh, its locations replace `WEATHER_DEFAULT_CITIES` for empty queries. Empty keeps workflow settings. |

### External preference projection

`PREFERENCE_PROJECTION_FILE` lets another preference owner supply the
empty-query locations for both `wt` and `ww`. The workflow only reads the file;
queries never write anything. Precedence is: explicit query (including
`lat,lon`), then a valid fresh projection, then `WEATHER_DEFAULT_CITIES`, then
the built-in `Tokyo`.

- Locations are the projection default location followed by its saved
  locations, deduplicated case-insensitively in first-seen order.
- Two labels that geocode to the same coordinates, such as `Taipei, Taiwan`
  and `Taipei`, show one forecast at the first label's position. The city
  picker collapses them once both labels are in the geocode cache.
- Projection locations are never split on commas, so labels like
  `Springfield, Oregon` or `東京` stay whole; `weather-cli default-locations`
  returns them one per line.
- When the variable is set, the empty query adds one non-selectable status row,
  such as `Preferences: projection revision 2 · synced 12m ago` or
  `Preferences: projection invalid — using workflow settings`. It never shows
  the path or location values.
- `ww` query filtering keeps its existing behavior against the resolved default
  list.

The file format, validation, and freshness rules are defined in the
[preference projection contract](../../crates/workflow-common/docs/preference-projection-contract.md).

## Notes

- Row formats:
  - `wt` stage one and `ww` stage two: `City min~max°C Summary x%`
  - `wt` stage two (hourly): `City HH:MM Temp°C Summary x%`
  - Subtitle: `Thu, Feb 12 • Asia/Taipei (UTC+8) • 25.0330,121.5654` (English locale)
- `wt` stage-one autocomplete uses `city::<location>` and reuses cached geocoding coordinates when available; multi-city
  queries pass repeated `--city` flags to `weather-cli` for parallel geocoding and batched Open-Meteo daily calls.
- `weather-cli` is invoked with `--output alfred-json --lang <locale>` (`today`, `hourly`, `week`) and handles
  day/night icon selection (`assets/icons/weather/*.png`, generated from `assets-src/icons/weather/*.svg` via
  `scripts/generate_weather_icons.sh`).
- `jq` is recommended for local validation and single-city shell normalization.
- Enter on a result row copies the selected row argument.

## Local Validation

- `bash workflows/weather/tests/smoke.sh`
- `scripts/workflow-test.sh --id weather`
- `scripts/workflow-pack.sh --id weather`

## Optional live smoke (maintainer)

- `bash scripts/weather-cli-live-smoke.sh`
- This live check is optional maintainer validation for provider/fallback/contract behavior.
- It is not required for commit gates or CI pass/fail.

## Troubleshooting

See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).
