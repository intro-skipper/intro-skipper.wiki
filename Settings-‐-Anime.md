# Anime Settings

These settings are found under the **Detection** tab. They provide special handling for anime series, which often follow different intro and credits conventions than other content.

## First Episode Handling

- **Ignore Intros for First Episode of a Season** (Default: Disabled)
  - Prevents the skip button from appearing on the first episode of each season, even when an intro segment is detected.
  - The first episode is still analyzed; segment data is simply not returned to clients for that episode.
  - Useful because many anime do not have an opening theme in the pilot episode.

- **Only Ignore First Episode of an Anime Season** (Default: Disabled)
  - Restricts the above behavior to anime series only, leaving other series unaffected.
  - Must be used together with "Ignore Intros for First Episode of a Season".

## Post-Credits Preview Generation

- **Set After-Credits Scene as Preview for Anime** (Default: Disabled)
  - When credits are detected but no preview segment exists, creates a Preview segment from the end of the first credits run to the next credits block or the end of the episode, provided the resulting range meets the minimum preview duration.
  - Intended for anime episodes that include a post-credits stinger or scene shown after the ending theme.
  - The same option can be overridden per show or season from **Timestamps -> Manage**.

## Chapter Detection for Anime

Anime commonly uses Japanese shorthand in chapter names. The default chapter detection patterns already include:

- `OP` for Opening (matches as an introduction)
- `ED` for Ending (matches as credits)
- `PV` for Preview (matches as a preview)

These patterns can be customized in the [Chapter Detection Patterns](https://github.com/intro-skipper/intro-skipper/wiki/Chapter-Detection-Patterns) settings if your files use different naming conventions.

## How to Identify Anime

The plugin recognizes anime when the series has an `anime` tag or an `anime` genre in Jellyfin metadata. TheTVDB plugin can help supply metadata, but it is not required by the plugin.

## Anime Detection Tips

For better anime support:

1. Ensure your anime series are tagged with `anime` as a Jellyfin tag or genre.
2. Configure first-episode handling and post-credits previews under **Detection**.
3. Use **Timestamps -> Manage** for a per-season preview override.
4. Configure anime-friendly chapter patterns in [Chapters](https://github.com/intro-skipper/intro-skipper/wiki/Chapter-Detection-Patterns) if needed.
