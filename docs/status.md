# Status

!!! note "In development: no release exists"
    JellySin Trakt is in early development for Jellyfin 12. No release, tag or
    installable plugin package exists yet.

## Current state

- **Plugin code:** Not yet in the repository. No Jellyfin plugin binary can be built or
  installed today.
- **Trakt API coverage:** [API coverage](api-coverage.md) tracks 333 operations across
  27 sections of Trakt API 2.0.0 (`https://developer.trakt.tv/openapi.json`, SHA-256
  `5210cd9716f2900f`, checked `2026-12-17`). Currently 0 operations are implemented and
  333 are `planned`.
- **Tooling and tests:** [`tools/api_matrix.py`][api-matrix] generates and checks the
  coverage table from [`docs/api/source.json`][source-json] and
  [`docs/api/coverage-status.json`][status-json], tested offline by
  [`tests/python/test_api_matrix.py`][test-api-matrix].
- **Security and dependency automation:** CodeQL
  ([`.github/workflows/codeql.yml`][codeql-yml]) scans Python and GitHub Actions
  workflows, and Renovate ([`renovate.json`][renovate-json]) pins dependencies while
  keeping `Jellyfin.*` and `jellyfin/jellyfin` updates on Jellyfin 12.

## Releases

No release has been published. When a build is ready for testing or use, it will be
published on [GitHub Releases](https://github.com/jellysin/plugin-trakt/releases).

## Planned work and links

- [Milestones](https://github.com/jellysin/plugin-trakt/milestones): planned work and
  upcoming targets.
- [Issues](https://github.com/jellysin/plugin-trakt/issues): open tasks and bug
  reports.
- [Guide](guide.md) and [API coverage](api-coverage.md): planned scope and per-endpoint
  status.
- [Discord](https://discord.gg/xrNmh56vb7): JellySin community chat.
- [JellySin](https://github.com/jellysin) and
  [jellysin/plugin-lastfm](https://github.com/jellysin/plugin-lastfm): organisation and
  sibling plugin.
- Licensing and upstream: distributed under EUPL-1.2 ([`LICENSE`][license-file],
  [`LICENSES/EUPL-1.2.txt`][eupl-file]); code adapted from upstream
  [jellyfin-plugin-trakt](https://github.com/jellyfin/jellyfin-plugin-trakt) keeps its
  MIT licence and copyright notices ([`LICENSES/MIT.txt`][mit-file]).

[api-matrix]: https://github.com/jellysin/plugin-trakt/blob/main/tools/api_matrix.py
[codeql-yml]: https://github.com/jellysin/plugin-trakt/blob/main/.github/workflows/codeql.yml
[eupl-file]: https://github.com/jellysin/plugin-trakt/blob/main/LICENSES/EUPL-1.2.txt
[license-file]: https://github.com/jellysin/plugin-trakt/blob/main/LICENSE
[mit-file]: https://github.com/jellysin/plugin-trakt/blob/main/LICENSES/MIT.txt
[renovate-json]: https://github.com/jellysin/plugin-trakt/blob/main/renovate.json
[source-json]: https://github.com/jellysin/plugin-trakt/blob/main/docs/api/source.json
[status-json]: https://github.com/jellysin/plugin-trakt/blob/main/docs/api/coverage-status.json
[test-api-matrix]: https://github.com/jellysin/plugin-trakt/blob/main/tests/python/test_api_matrix.py
