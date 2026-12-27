# Get started

!!! note "In development: no release exists"
    JellySin Trakt is in development for Jellyfin 12. There is no release, plugin
    catalogue manifest or installable binary yet. Home server owners cannot install
    the plugin today; check [Status](status.md) for planned work.

Today the repository contains the Trakt API 2.0.0 coverage matrix generator, the
generated [API coverage](api-coverage.md) table and its offline unit tests. You only
need Git and Python 3 (standard library only; no third-party packages are required).

## Get the source

Clone the repository from GitHub and enter the working tree:

```bash
git clone https://github.com/jellysin/plugin-trakt.git
cd plugin-trakt
```

## Check and regenerate the API coverage table

[`docs/api-coverage.md`](api-coverage.md) lists all 333 operations of the published
Trakt API 2.0.0 OpenAPI document. The upstream OpenAPI file belongs to Trakt and is not
committed to this repository. Instead, [`docs/api/source.json`][source-json] pins its
HTTPS URL (`https://developer.trakt.tv/openapi.json`), its SHA-256 digest and the last
check date.

Implementation statuses live in [`docs/api/coverage-status.json`][status-json]. Valid
values are `planned`, `implemented` and `out-of-scope`. Any operation omitted from that
file defaults to `planned`, and unknown operation keys fail validation so upstream
renames cannot hide.

Verify that the committed table matches a fresh render from the pinned OpenAPI digest:

```bash
python3 tools/api_matrix.py --check
```

`--check` fetches the OpenAPI document over HTTPS, compares its SHA-256 against
`docs/api/source.json` and exits non-zero if the upstream specification changed or if
`docs/api-coverage.md` is stale.

Regenerate `docs/api-coverage.md` after editing `docs/api/coverage-status.json` (or
after reviewing an API update and updating `docs/api/source.json`):

```bash
python3 tools/api_matrix.py
```

Render or check against a downloaded local copy of the OpenAPI JSON document instead of
fetching over the network:

```bash
python3 tools/api_matrix.py --spec /path/to/openapi.json
python3 tools/api_matrix.py --spec /path/to/openapi.json --check
```

[`tools/api_matrix.py`][api-matrix] still checks the local file against the SHA-256
digest pinned in `docs/api/source.json`.

## Run the tests

[`tests/python/test_api_matrix.py`][test-api-matrix] runs against a small built-in
fixture document and makes no network requests. It covers access-marker parsing, table
rendering, status validation, HTTPS-only and size-bounded fetching and CLI exit codes.

Run the test suite from the repository root with Python's `unittest` runner:

```bash
python3 -m unittest discover -s tests/python
```

You can also run the test file directly:

```bash
python3 tests/python/test_api_matrix.py
```

[api-matrix]: https://github.com/jellysin/plugin-trakt/blob/main/tools/api_matrix.py
[source-json]: https://github.com/jellysin/plugin-trakt/blob/main/docs/api/source.json
[status-json]: https://github.com/jellysin/plugin-trakt/blob/main/docs/api/coverage-status.json
[test-api-matrix]: https://github.com/jellysin/plugin-trakt/blob/main/tests/python/test_api_matrix.py
