# google-cli calendar

Authoritative Calendar documentation for `google-cli`.

## Scope

- `calendar calendars list`
- `calendar events list`
- `calendar events get <eventId>`
- `calendar events create`
- `calendar events update <eventId>`
- `calendar events delete <eventId>`
- `calendar events respond <eventId>`

Calendar creation/deletion and ACL changes are deliberately out of scope. Update and delete are in scope because an
event a consumer created is an event it must be able to correct or retract. Respond is in scope because an invitation
is only answered by the attendee: it changes the account's own attendee status and nothing else.

## Runtime model

- The default path calls the live Calendar v3 API with the OAuth bearer token from the auth module, refreshing and
  persisting the access token the same way the Gmail and Drive clients do.
- `auth add` requests the `calendar` scope. Google returns the union of scopes already granted to this client for the
  account, so an existing grant can carry more; do not infer a scope boundary from the request list.
- Fixture mode is enabled only when one of these env vars is set:
  - `GOOGLE_CLI_CALENDAR_FIXTURE_PATH`
  - `GOOGLE_CLI_CALENDAR_FIXTURE_JSON`
- Fixture mode never mutates remote state. `events create` echoes the request it built, `events delete` resolves
  the id then reports success without removing anything, and `events respond` applies its attendee checks and echoes
  the answered event, so command wiring stays testable without network access.

## Calendar selection

`--calendar-id` is required for every `events` command. There is no default calendar and no alias resolution: a
consumer that maps its own identifiers (chat groups, projects, people) to calendars owns that mapping and its
fail-closed behavior.

List the calendars visible to the account to discover ids:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com calendar calendars list --max 50
```

## Time values

`events create` accepts either an all-day date pair or a timed pair, never a mix.

| Form | Example | Notes |
| --- | --- | --- |
| All-day | `--start 2026-08-15` | `--end` is **exclusive**, per the Calendar API. Omitted `--end` becomes start + 1 day. |
| Timed, with offset | `--start 2026-08-15T11:20:00+08:00` | The offset is preserved; `--time-zone` is optional. |
| Timed, wall clock | `--start 2026-08-15T11:20 --time-zone Asia/Taipei` | `--time-zone` is **required**; it is sent as the event body's `timeZone`. |

Seconds are optional on input and are filled in before the request is sent: Calendar v3 requires a complete RFC3339
`dateTime` and answers HTTP 400 for a bare `HH:MM`. A malformed clock (`1:20`, `24:00`, `11:60`) is rejected locally
rather than forwarded.

`events list` uses `--from` / `--to` for `timeMin` / `timeMax`, which must be RFC3339 instants carrying an offset or
`Z`. Unlike an event body, the list API has no companion `timeZone` field, so a bare wall-clock value is rejected
rather than assumed to be UTC.

## Back-references

`--private-property key=value` is repeatable and maps to `extendedProperties.private`. `events list` can filter on the
same pairs through `privateExtendedProperty`, which is the supported way to store and later find a consumer's own
identifiers on an event.

## Command notes

List calendars:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com calendar calendars list
```

List events in a window:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  calendar events list \
  --calendar-id "<calendar_id>" \
  --from 2026-08-01T00:00:00+08:00 \
  --to 2026-09-01T00:00:00+08:00 \
  --max 50
```

Find only the events a given consumer created:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  calendar events list \
  --calendar-id "<calendar_id>" \
  --private-property gn_group_id=C5be37c3cbf563864ed61df6a38f7c8b0
```

Get one event:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  calendar events get <event_id> --calendar-id "<calendar_id>"
```

Create a timed event with a back-reference (pass `--google-meet` to attach a Google Meet link):

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  calendar events create \
  --calendar-id "<calendar_id>" \
  --summary "Team Sync" \
  --start 2026-08-15T11:20 \
  --end 2026-08-15T13:00 \
  --time-zone Asia/Taipei \
  --location "Room 1" \
  --google-meet \
  --private-property gn_note_id=n_e923e876
```

Create an all-day event:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  calendar events create \
  --calendar-id "<calendar_id>" \
  --summary "Trip" \
  --start 2026-08-15 \
  --end 2026-08-18
```

Update an event (only supplied fields change; supports `--summary`, `--start`, `--end`, `--time-zone`, `--location`,
`--description`, and `--google-meet`):

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  calendar events update <event_id> \
  --calendar-id "<calendar_id>" \
  --summary "Updated Team Sync" \
  --google-meet
```

Delete an event:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  calendar events delete <event_id> --calendar-id "<calendar_id>"
```

`deleted: true` means that id is gone. An id that was never there, or was already deleted, is
`NILS_GOOGLE_016` — the command never reports success for an event it did not remove.

Answer an invitation:

```bash
cargo run -p nils-google-cli -- --output json -a you@example.com \
  calendar events respond <event_id> --calendar-id "<calendar_id>" \
  --response accepted --send-updates all
```

- `--response` is `accepted`, `declined`, or `tentative`. `--send-updates` is `all` (the default, which notifies the
  organizer), `externalOnly`, or `none`.
- Calendar marks one attendee `self`: the owner of the calendar named by `--calendar-id`. On the account's own
  calendar that is the account; on a delegated or shared calendar it is that calendar's owner.
- The command reads the event, finds the `self` attendee, and PATCHes only that entry with `attendeesOmitted: true`,
  which Calendar documents as the way to update just the participant's response. The rest of the guest list is never
  sent, so a hidden guest list cannot be overwritten.
- An event whose calendar is not invited, or whose calendar organizes it, is refused with `NILS_GOOGLE_015`; an
  organizer changes its own event with `events update`.
- Every event view carries `self_attendee` (`response_status`, `organizer`) when that calendar is an attendee, so a
  consumer can find unanswered invitations (`needsAction`) with `events list`.

## Error codes

| Code | Meaning |
| --- | --- |
| `NILS_GOOGLE_015` | User input error: unknown flag, missing required flag, ambiguous or malformed time value. |
| `NILS_GOOGLE_016` | Requested calendar or event was not found. |
| `NILS_GOOGLE_017` | Calendar runtime failure: transport error, non-2xx response, or unparseable body. |

## Validation

- `cargo test -p nils-google-cli --lib calendar`
- `cargo test -p nils-google-cli --test integration calendar`
