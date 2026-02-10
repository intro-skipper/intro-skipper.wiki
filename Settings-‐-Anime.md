# Anime Settings

These settings provide special handling for anime series, which often have different intro/credit patterns than Western television.

## Skip First Episode Intro

**Skip First Episode Introduction** (Default: Disabled)

- When enabled, the plugin will not analyze introductions for the first episode of a season
- Useful because many anime don't have an intro in the pilot episode
- Can be enabled globally or configured per series in the Segment Editor

## Skip First Episode (Anime Only)

**Skip First Episode (Anime Only)** (Default: Disabled)

- When enabled, Skip First Episode behavior only applies to anime series
- Requires the series to be tagged as "Anime" in Jellyfin
- Allows you to exclude first episode intros only for anime while analyzing other series normally

## Full Length Chapters

**Use Full Length Chapters** (Default: Disabled)

- When enabled, chapter detection uses full chapter duration instead of just determining detection
- Can improve accuracy for anime with properly named chapters
- Useful if your anime files have well-structured chapter markers

## How to Identify Anime

The plugin recognizes anime through:

- Jellyfin's genre tags (must include "Anime")
- Series metadata from TheTVDB plugin
- Per-series configuration in the Segment Editor

## Anime Detection Tips

For better anime support:

1. Ensure your anime series are tagged with the "Anime" genre in Jellyfin
2. Install the TheTVDB plugin for accurate series identification
3. Check the "Anime" checkbox in the Segment Editor for manual correction if detection fails
4. Configure anime-specific regex patterns in "Chapter Detection Options" if needed
