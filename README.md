# nils-alfredworkflow

Alfred workflows for macOS users.

![Quote Feed workflow screenshot](workflows/quote-feed/screenshot.png)

## Install

1. Download a `.alfredworkflow` package from [Releases](https://github.com/sympoies/nils-alfredworkflow/releases).
2. Double-click the package to import it into Alfred.
3. For API-based workflows, open Alfred's `Configure Workflow...` and fill in required credentials.
4. Workflow-local runtimes bootstrap on first use when supported (for example, Cambridge Dict installs its bundled
   Playwright/Chromium runtime inside its workflow directory on the first live lookup).

## Workflows

| Workflow | Keyword(s) | What it does | Requires setup |
| --- | --- | --- | --- |
| [Google Search](workflows/google-search/README.md) | `gg`, `google`, `gb` | Search Google suggestions (`gg`, `google`) or direct Brave web results (`gb`) and open selected links. | Required: `BRAVE_API_KEY`; Optional: `BRAVE_COUNTRY`, `BRAVE_SAFESEARCH` |
| [Google Service](workflows/google-service/README.md) | `gs`, `gsa`, `gsd`, `gsm` | `gs` shows account status (optional all-account + per-account unread rows); `gsa` manages auth login/remove/switch; `gsd` supports Drive home/search/download; `gsm` lists Gmail unread/latest/search results. | Optional: `GOOGLE_CLI_CONFIG_DIR`, `GOOGLE_DRIVE_DOWNLOAD_DIR`, `GOOGLE_GS_SHOW_ALL_ACCOUNTS_UNREAD` |
| [YouTube Search](workflows/youtube-search/README.md) | `yt`, `youtube` | Search YouTube videos and open selected videos in the browser. | Required: `YOUTUBE_API_KEY`; Optional: `YOUTUBE_REGION_CODE`, `YOUTUBE_MAX_RESULTS` |
| [Netflix Search](workflows/netflix-search/README.md) | `nf`, `netflix` | Search Netflix title pages (`site:netflix.com/title`) and open selected links. | Required: `BRAVE_API_KEY`; Optional: `NETFLIX_CATALOG_REGION`, `BRAVE_COUNTRY` |
| [Spotify Search](workflows/spotify-search/README.md) | `sp`, `spotify` | Search Spotify tracks and open selected results in Spotify. | Required: `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`; Optional: `SPOTIFY_MARKET` |
| [Wiki Search](workflows/wiki-search/README.md) | `wk`, `wiki` | Search Wikipedia articles and open selected pages. | Optional: `WIKI_LANGUAGE`, `WIKI_LANGUAGE_OPTIONS`, `WIKI_MAX_RESULTS` |
| [Steam Search](workflows/steam-search/README.md) | `st`, `steam` | Search Steam Store games, browse featured specials on empty query, switch regions, and open app pages. | Optional: `STEAM_REGION`, `STEAM_SHOW_REGION_OPTIONS`, `STEAM_LANGUAGE`, `STEAM_SPECIALS_MAX_RESULTS` |
| [IMDb Search](workflows/imdb-search/README.md) | `im`, `imdb` | Search IMDb suggestions and open result pages in the browser. | Optional: `IMDB_SEARCH_SECTION`, `IMDB_MAX_RESULTS` |
| [Bilibili Search](workflows/bilibili-search/README.md) | `bl`, `bilibili` | Search Bilibili suggestions and open selected links in the browser. | Optional: `BILIBILI_UID`, `BILIBILI_MAX_RESULTS`, `BILIBILI_TIMEOUT_MS` |
| [Bangumi Search](workflows/bangumi-search/README.md) | `bgm`, `bangumi`, `bgmb`, `bgma`, `bgmm`, `bgmg`, `bgmr` | Search Bangumi subjects (with optional type shortcuts) and open subject pages in the browser. | Optional: `BANGUMI_API_KEY`, `BANGUMI_MAX_RESULTS`, `BANGUMI_API_FALLBACK` |
| [Weather Forecast](workflows/weather/README.md) | `wt`, `ww`, `weather` | Show today/hourly (`wt`) and 7-day (`ww`) forecasts across one or more cities and copy selected rows. | Optional: `WEATHER_CLI_BIN`, `WEATHER_LOCALE`, `WEATHER_DEFAULT_CITIES`, `WEATHER_CACHE_TTL_SECS`, `PREFERENCE_PROJECTION_FILE` |
| [Cambridge Dict](workflows/cambridge-dict/README.md) | `cd`, `cds`, `cambridge` | Smart Cambridge lookup: exact matches open detail rows directly, `cds` forces suggestions, and `Cmd+Enter` returns to suggestions. | Optional: `CAMBRIDGE_DICT_MODE`, `CAMBRIDGE_MAX_RESULTS`, `CAMBRIDGE_TIMEOUT_MS`, `CAMBRIDGE_HEADLESS` |
| [Market Expression](workflows/market-expression/README.md) | `mx`, `market` | Show favorite quotes on empty query or evaluate FX/crypto market expressions (`+ - * /` numeric, `+ -` assets) and copy results. | Optional: `MARKET_DEFAULT_FIAT`, `MARKET_FX_CACHE_TTL`, `MARKET_CRYPTO_CACHE_TTL`, `MARKET_FAVORITES_ENABLED`, `MARKET_FAVORITE_LIST`, `PREFERENCE_PROJECTION_FILE` |
| [Quote Feed](workflows/quote-feed/README.md) | `qq`, `quote` | Show cached quotes, refresh in the background, and copy a selected quote. | Optional: `QUOTE_DISPLAY_COUNT`, `QUOTE_REFRESH_INTERVAL`, `QUOTE_FETCH_COUNT` |
| [Memo Add](workflows/memo-add/README.md) | `mm`, `memo`, `mmq`, `mma`, `mmu`, `mmd`, `mmc`, `mmr` | Add, search, list, update, and delete memos in SQLite storage from Alfred. | Optional: `MEMO_DB_PATH`, `MEMO_REQUIRE_CONFIRM`, `MEMO_SEARCH_MATCH` |
| [Open Project](workflows/open-project/README.md) | `c`, `code`, `github` | Fuzzy-find local Git projects, open them in your editor, and jump to Git host remotes (GitHub, GitLab, Gitea, Bitbucket, etc.). | Optional: `PROJECT_DIRS`, `OPEN_PROJECT_MAX_RESULTS`, `VSCODE_PATH` |
| [Epoch Converter](workflows/epoch-converter/README.md) | `ts`, `epoch` | Convert epoch/datetime values and copy selected output. | None |
| [Multi Timezone](workflows/multi-timezone/README.md) | `tz`, `timezone` | Show current time across one or more IANA timezones and copy selected output. | Optional: `MULTI_TZ_ZONES`, `MULTI_TZ_LOCAL_OVERRIDE` |
| [Randomer](workflows/randomer/README.md) | `rr`, `rrv`, `rrvv`, `random` | Generate random values by format and copy results. | None |
| [Codex CLI](workflows/codex-cli/README.md) | `cx`, `codex`, `cxa`, `cxau`, `cxac`, `cxd`, `cxda`, `cxs`, `cxr` | Manage Codex auth (`login`, `use`, `current`, `save`, `remove`, remote replica sync) and rate-limit diagnostics from Alfred. | Optional: `CODEX_AUTH_FILE`, `CODEX_SECRET_DIR`, `CODEX_CLI_BIN`, `CODEX_AUTH_REMOTE_SSH` |
| [Forge Inbox](workflows/forge-inbox/README.md) | `fi`, `fih`, `fil` | Show GitHub/GitLab PR, MR, issue, and todo inbox rows from `forge-cli inbox` (`fih` GitHub-only, `fil` GitLab-only). | Required: `forge-cli` on `PATH` or `FORGE_CLI_BIN`; Optional: `FORGE_INBOX_GITLAB_HOST`, `FORGE_INBOX_PROVIDER_MODE`, `FORGE_INBOX_ITEM_MODE`, `FORGE_INBOX_SHOW_CONFIG_WARNINGS`, `FORGE_INBOX_LIMIT` |

## macOS Gatekeeper standalone script

- Download `workflow-clear-quarantine-standalone.sh` from [Releases](https://github.com/sympoies/nils-alfredworkflow/releases).
- Bulk fix (safe when some workflows are not installed):
  `chmod +x ./workflow-clear-quarantine-standalone.sh && ./workflow-clear-quarantine-standalone.sh --all`
- Single workflow fix:
  `./workflow-clear-quarantine-standalone.sh --id <workflow-id>`
- Repo checkout helper (maintainers):
  `scripts/workflow-clear-quarantine.sh --id <workflow-id>`

## Troubleshooting and docs

- Quick troubleshooting index: [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- Workflow-specific runbooks: `workflows/<workflow-id>/TROUBLESHOOTING.md`
- Maintainer documentation map: [docs/README.md](docs/README.md)
