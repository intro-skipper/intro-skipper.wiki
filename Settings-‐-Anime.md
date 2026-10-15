# Anime Settings

These settings are found under the **Detection** page. They provide special handling for anime series, which often follow different intro and credits conventions than other content.

## First Episode Handling

- **First episode intro handling (per season)** (Default: Analyze first episode intros)
  - Choose whether to analyze the first episode's intro, ignore first-episode intros for every series, or ignore them only for anime.
  - Ignoring an intro prevents the segment from being returned to clients; the episode is still analyzed.

## Post-Credits Preview Generation

- **Set post-credits scene as preview for anime** (Default: Disabled)
  - When enabled and no preview was detected, creates a segment from the end of the last credits block to the end of the episode, provided it meets the minimum preview duration.
  - Intended for anime episodes with a post-credits stinger or scene. The option can also be set per show or season in **Timestamps -> Manage**.

## Chapter Detection for Anime

Anime commonly uses Japanese shorthand in chapter names. The default chapter patterns already include:

- `OP` for Opening (Introduction)
- `ED` for Ending (Credits)
- `PV` for Preview

These patterns can be customized in [Chapter Detection Patterns](https://github.com/intro-skipper/intro-skipper/wiki/Chapter-Detection-Patterns).

## How to Identify Anime

The plugin recognizes anime when the series has an `anime` tag or genre in Jellyfin metadata. TheTVDB plugin can help supply metadata, but it is not required.

## Anime Detection Tips

1. Tag anime series with `anime` as a Jellyfin tag or genre.
2. Configure first-episode handling and post-credits previews under **Detection**.
3. Use **Timestamps -> Manage** for per-season overrides.
4. Configure anime-friendly chapter patterns if needed. Audio and subtitle track settings are under **Tracks**.
