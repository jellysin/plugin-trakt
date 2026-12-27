---
hide: [navigation, toc]
---

<div class="vx-hero" markdown>

<div class="vx-hero__intro" markdown>

# JellySin Trakt

JellySin Trakt is a plugin in development that will connect your Jellyfin 12 server
to [Trakt](https://trakt.tv/). There is nothing to install yet.

[Get started](get-started.md){ .md-button .md-button--primary }
[API coverage](api-coverage.md){ .md-button }

</div>

<div class="vx-hero__command" markdown>

Clone the source repository (no release yet)

```text
git clone https://github.com/jellysin/plugin-trakt.git
```

</div>

</div>

## Start here

<div class="vx-steps" markdown>

1. **Clone the source.** Check out the repository with Git; no installable Jellyfin
   plugin package or release exists yet.

1. **Check the API matrix.** Verify or regenerate the 333-operation Trakt API table with
   `tools/api_matrix.py` as shown in [Get started](get-started.md).

1. **Run the unit tests.** Execute the offline Python test suite under `tests/python` to
   validate marker parsing and rendering.

1. **Review planned scope.** Compare planned plugin features against
   [API coverage](api-coverage.md) in the [Guide](guide.md).

</div>

## What it is planned to cover

- Scrobbling playback from Jellyfin 12 to Trakt.
- Watched-history and collection sync.
- Ratings for watched media.
- Watchlists and user lists.
- Operation-by-operation coverage tracking against the published
  [Trakt API](https://developer.trakt.tv/) 2.0.0 specification in
  [API coverage](api-coverage.md).

## How it is planned to fit

JellySin Trakt is planned to sit inside a Jellyfin 12 server and exchange playback,
collection, rating and list updates with Trakt.

<div class="vx-figure" markdown>

![Jellyfin server to JellySin Trakt to Trakt](assets/how-it-works.light.svg#only-light)
![Jellyfin server to JellySin Trakt to Trakt](assets/how-it-works.dark.svg#only-dark)

</div>

## The name

JellySin is Jellyfin plus sin, a little temptation for your media server, pronounced
JELLY-sin. Trakt is the service it connects to. The project belongs to the
[JellySin](https://github.com/jellysin) organisation alongside its sibling plugin,
[jellysin/plugin-lastfm](https://github.com/jellysin/plugin-lastfm).

Status: in development with no release yet; see [Status](status.md) for current work.
