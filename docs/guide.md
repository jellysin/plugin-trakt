# Guide

!!! note "In development: no release exists"
    JellySin Trakt is in development for Jellyfin 12, and no release exists yet. This
    guide explains what the plugin is meant to cover and what the coverage table shows
    as done versus open today.

## Target platform and API baseline

JellySin Trakt targets Jellyfin 12; [`renovate.json`][renovate-json] restricts
`Jellyfin.*` packages and `jellyfin/jellyfin` dependency updates to major version 12.

The plugin is designed against the published [Trakt API](https://developer.trakt.tv/)
2.0.0 OpenAPI specification (`https://developer.trakt.tv/openapi.json`, SHA-256 prefix
`5210cd9716f2900f`, checked `2026-12-17`). [API coverage](api-coverage.md) tracks all
333 operations across 27 sections.

## Done in the coverage table

- **Implemented Trakt API operations:** 0 of 333 across all 27 sections.
- [`docs/api/coverage-status.json`][status-json] is currently empty (`{}`), and no
  Jellyfin plugin binary or C# runtime code has landed yet.
- The repository currently holds the digest-pinned matrix generator
  ([`tools/api_matrix.py`][api-matrix]), the generated [API coverage](api-coverage.md)
  table and its unit tests ([`tests/python/test_api_matrix.py`][test-api-matrix]).

## Open in the coverage table

All 333 operations in [API coverage](api-coverage.md) currently have the status
`planned` (0 are marked `out-of-scope`). The plugin's planned scope maps to these open
sections of the table:

### Authentication and account settings

- [`oauth`](api-coverage.md#oauth) (5 operations planned, 0 implemented): application
  authorization, device code generation and polling, token exchange and token
  revocation.
- [`users`](api-coverage.md#users) (101 operations planned, 0 implemented): includes
  `GET /users/settings`, from which the plugin is planned to read `user.vip` so it can
  account for VIP-only operations (HTTP 426 on other accounts) and VIP-enhanced limits
  (HTTP 420 when a free account reaches its limit).

### Scrobbling

- [`scrobble`](api-coverage.md#scrobble) (3 operations planned, 0 implemented):
  `POST /scrobble/start`, `POST /scrobble/pause` and `POST /scrobble/stop` for active
  playback in a media center.
- Related manual check-ins sit in [`checkin`](api-coverage.md#checkin) (2 operations
  planned, 0 implemented), and saved playback progress endpoints sit in
  [`sync`](api-coverage.md#sync).

### Watched-history and collection sync

- [`sync`](api-coverage.md#sync) (36 operations planned, 0 implemented): adding,
  reading and removing watched history and library collection items, checking
  `GET /sync/last_activities` and reading watched progress.
- User-scoped watched history, collection and sync history operations sit in
  [`users`](api-coverage.md#users), and per-show watched or collection progress sits in
  [`shows`](api-coverage.md#shows) (59 operations planned, 0 implemented).

### Ratings

- [`sync`](api-coverage.md#sync) covers adding, reading and removing ratings
  (`POST /sync/ratings`, `POST /sync/ratings/remove`,
  `GET /sync/ratings/{type}/{rating}`).
- Per-user and catalogue rating reads appear in [`users`](api-coverage.md#users),
  [`movies`](api-coverage.md#movies) (30 operations planned, 0 implemented) and
  [`shows`](api-coverage.md#shows).

### Watchlists and lists

- [`sync`](api-coverage.md#sync) includes watchlist and favorites sync, updates and
  reordering.
- Public list browsing and likes sit in [`lists`](api-coverage.md#lists) (15 operations
  planned, 0 implemented), smart lists sit in
  [`smart_lists`](api-coverage.md#smart_lists) (4 operations planned, 0 implemented),
  and personal lists, smart lists and watchlists sit in
  [`users`](api-coverage.md#users).

### Remaining Trakt API sections

The remaining 18 sections of Trakt API 2.0.0 are also listed as `planned` until each
operation is either implemented or marked `out-of-scope` in
`docs/api/coverage-status.json`: [`awards`](api-coverage.md#awards) (2),
[`calendars`](api-coverage.md#calendars) (12),
[`certifications`](api-coverage.md#certifications) (3),
[`comments`](api-coverage.md#comments) (18),
[`countries`](api-coverage.md#countries) (1),
[`episodes`](api-coverage.md#episodes) (2), [`genres`](api-coverage.md#genres) (1),
[`languages`](api-coverage.md#languages) (1), [`media`](api-coverage.md#media) (4),
[`networks`](api-coverage.md#networks) (1), [`notes`](api-coverage.md#notes) (5),
[`people`](api-coverage.md#people) (9),
[`recommendations`](api-coverage.md#recommendations) (4),
[`search`](api-coverage.md#search) (5), [`seasons`](api-coverage.md#seasons) (1),
[`team`](api-coverage.md#team) (1), [`watchnow`](api-coverage.md#watchnow) (2) and
[`younify`](api-coverage.md#younify) (6).

## Reading the coverage columns

Every operation row in [API coverage](api-coverage.md) reports the markers parsed from
the Trakt OpenAPI descriptions:

- **Auth:** `none`, `optional` or `required` for OAuth access tokens.
- **VIP:** `no`, `only` (VIP required; HTTP 426 otherwise) or `enhanced` (higher
  account limits for VIP; HTTP 420 when a free account limit is reached).
- **Pagination:** `no`, `optional` or `yes`.
- **Extended:** `yes` when the endpoint accepts Trakt extended metadata parameters,
  otherwise `no`.
- **Status:** `planned`, `implemented` or `out-of-scope`.

[api-matrix]: https://github.com/jellysin/plugin-trakt/blob/main/tools/api_matrix.py
[renovate-json]: https://github.com/jellysin/plugin-trakt/blob/main/renovate.json
[status-json]: https://github.com/jellysin/plugin-trakt/blob/main/docs/api/coverage-status.json
[test-api-matrix]: https://github.com/jellysin/plugin-trakt/blob/main/tests/python/test_api_matrix.py
