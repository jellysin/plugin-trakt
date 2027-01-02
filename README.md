<!-- markdownlint-disable MD013 MD023 MD033 MD036 MD041 -->

# JellySin Trakt

JellySin Trakt will sync watch history, ratings and lists between [Jellyfin](https://jellyfin.org/) 12 and [Trakt](https://trakt.tv/).

[![CodeQL](https://img.shields.io/github/actions/workflow/status/jellysin/plugin-trakt/codeql.yml?branch=main&style=for-the-badge&label=CodeQL&labelColor=111a35&color=06b6d4)](https://github.com/jellysin/plugin-trakt/actions/workflows/codeql.yml)
[![License: EUPL-1.2](https://img.shields.io/badge/License-EUPL--1.2-8b5cf6?style=for-the-badge&labelColor=111a35)](LICENSE)
[![Documentation](https://img.shields.io/badge/Docs-Project_plan-06b6d4?style=for-the-badge&labelColor=111a35)](https://jellysin.github.io/plugin-trakt/)

<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/assets/readme-phone.png">
  <img src="docs/assets/readme.png" width="100%" alt="plugin-trakt — keeps track of watching. A film projector, a screen and a counter.">
</picture>

</div>

**There is nothing to install yet.** No release exists, and none of the 333 functions
Trakt offers to programs is built in so far.

If you use Trakt and Jellyfin, the plugin is meant to record what you watch, and to keep
your history, collection, ratings and lists in step with Trakt.

To follow the work, see
[what is planned and what is done](https://jellysin.github.io/plugin-trakt/api-coverage/)
or watch this repository for its first release.

**[Documentation](https://jellysin.github.io/plugin-trakt/)** ·
[Get started](https://jellysin.github.io/plugin-trakt/get-started/) ·
[Guide](https://jellysin.github.io/plugin-trakt/guide/) ·
[Status](https://jellysin.github.io/plugin-trakt/status/)

## Why JellySin Trakt

JellySin Trakt aims to connect Jellyfin 12 servers to the current
[Trakt API](https://developer.trakt.tv/) for scrobbling, watched-history and collection
sync, ratings, watchlists and lists. Dependency rules in
[`renovate.json`](renovate.json) keep Jellyfin updates pinned to major version 12.

Rather than tracking endpoints by hand, [`tools/api_matrix.py`](tools/api_matrix.py)
renders [`docs/api-coverage.md`](docs/api-coverage.md) from the published Trakt OpenAPI
document pinned by SHA-256 digest in [`docs/api/source.json`](docs/api/source.json).
Each operation lists its OAuth, VIP (`GET /users/settings` `user.vip`, HTTP 426 for
VIP-only and HTTP 420 for free-account limits), pagination and extended-info markers,
and `--check` fails whenever the matrix is stale or the upstream specification changes.

## Get started

There is nothing to install into Jellyfin yet because no release exists. To inspect the
source, check the generated API coverage matrix and run the offline unit tests:

```bash
git clone https://github.com/jellysin/plugin-trakt.git
cd plugin-trakt
python3 tools/api_matrix.py --check
python3 -m unittest discover -s tests/python
```

See [`docs/get-started.md`](docs/get-started.md) for `--spec` usage and regeneration
steps.

## Architecture

JellySin Trakt is planned to run inside a Jellyfin 12 server and exchange scrobbling,
watched-history and collection updates, ratings, watchlists and lists with the Trakt
API. Today the repository holds the pinned OpenAPI coverage matrix and its generator
while plugin runtime work is open.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#111a35','primaryTextColor':'#e2e8f0','primaryBorderColor':'#06b6d4','lineColor':'#3b82f6','secondaryColor':'#111a35','tertiaryColor':'#111a35'}}}%%
flowchart LR
    JF["Jellyfin 12 server"]:::cyan --> PL["JellySin Trakt (in development)"]:::blue
    PL --> SC["Scrobbling"]:::blue
    PL --> HC["History and collection"]:::blue
    PL --> RT["Ratings"]:::blue
    PL --> WL["Watchlists and lists"]:::blue
    SC --> API["Trakt API 2.0.0"]:::violet
    HC --> API
    RT --> API
    WL --> API

    classDef cyan fill:#111a35,stroke:#06b6d4,stroke-width:2px,color:#e2e8f0
    classDef blue fill:#111a35,stroke:#3b82f6,stroke-width:2px,color:#e2e8f0
    classDef violet fill:#111a35,stroke:#8b5cf6,stroke-width:2px,color:#e2e8f0
```

## Guides and reference

- [`docs/index.md`](docs/index.md): documentation overview and architecture diagram.
- [`docs/get-started.md`](docs/get-started.md): source checkout, `tools/api_matrix.py`
  commands and unit test execution.
- [`docs/guide.md`](docs/guide.md): planned plugin features mapped to implemented and
  open Trakt API sections.
- [`docs/api-coverage.md`](docs/api-coverage.md): generated coverage matrix for all 333
  Trakt API 2.0.0 operations.
- [`docs/status.md`](docs/status.md): current project state, release status and links.
- [`docs/api/source.json`](docs/api/source.json) and
  [`docs/api/coverage-status.json`](docs/api/coverage-status.json): pinned OpenAPI
  digest and per-operation status file.

## Contribute

Pull requests need a Conventional Commit title and a signed commit.

## Support

Report bugs or open questions in
[GitHub Issues](https://github.com/jellysin/plugin-trakt/issues), or join the community
on [Discord](https://discord.gg/xrNmh56vb7).

## Roadmap and releases

No release exists yet. Track planned work on
[Milestones](https://github.com/jellysin/plugin-trakt/milestones), check future builds
on [Releases](https://github.com/jellysin/plugin-trakt/releases), and see
[`docs/status.md`](docs/status.md) and [`docs/api-coverage.md`](docs/api-coverage.md)
for operation-level progress.

## Name

JellySin Trakt is a project of the [JellySin](https://github.com/jellysin) organisation.
JellySin is Jellyfin plus sin, a little temptation for your media server; said JELLY-sin.
Trakt is the service it connects to. The sibling plugin is
[jellysin/plugin-lastfm](https://github.com/jellysin/plugin-lastfm).

## Upstream and licence

The desktop and mobile illustrations come from [Lineamentum](https://github.com/plurano/lineamentum/blob/bca66120e008c6f4f83f6c74a0fbf8b6a6c73005/tools/look/projects/plugin-trakt.py) and are licensed under [EUPL-1.2](LICENSES/EUPL-1.2.txt).

EUPL-1.2 (see [`LICENSE`](LICENSE) and
[`LICENSES/EUPL-1.2.txt`](LICENSES/EUPL-1.2.txt)). Code adapted from the upstream
[jellyfin-plugin-trakt](https://github.com/jellyfin/jellyfin-plugin-trakt) keeps its MIT
licence and copyright notices ([`LICENSES/MIT.txt`](LICENSES/MIT.txt)).

<!-- praetor:readme-governance:start -->
[![HISS Adopted][praetor-hiss-badge]][praetor-hiss-agents]

Praetor manages this repository's declared governance policy. This managed
block records adoption state; it is not a verification certificate.

**Verification**: `make verify-all` runs the repository's configured
verification cascade.

**HISS Audit**: `praetorctl audit` enforces policy, generated-surface
integrity, and the debt ratchet.

**Context Sync**: `praetorctl compile-context --verify` verifies every
generated agent context against `AGENTS.md`.

**Debt Baseline**: `.standards-baseline.json` anchors the debt ratchet at
0 recorded infractions; audit forbids growth.

[praetor-hiss-badge]: https://img.shields.io/badge/Standards-HISS%20Adopted-blue
[praetor-hiss-agents]: https://github.com/jellysin/plugin-trakt/blob/HEAD/AGENTS.md
<!-- praetor:readme-governance:end -->
