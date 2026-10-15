# General Settings

## Segment Types to Scan

Choose which types of segments to detect during analysis:

- **Introduction** — Theme songs and opening sequences
- **Credits** — Ending credits
- **Recap** — “Previously on...” segments
- **Preview** — “Next time...” or preview segments
- **Commercials** — Commercial breaks

## Automatic Analysis

- **Automatically Analyze New Media** (Default: Enabled)
  - Automatically queues newly added media for segment analysis.
  - To configure when the scheduled task runs, see [Scheduled Tasks](https://github.com/intro-skipper/intro-skipper/wiki/Scheduled-Tasks).

- **Re-analyze Settled Seasons** (Default: Disabled)
  - When a season has no new episodes for the configured delay, re-analyzes the season using cached fingerprints so its segments can be recomputed against the full season.
  - Media is not re-decoded.

- **Settled Season Delay (hours)** (Default: 24, shown when Re-analyze Settled Seasons is enabled)
  - Number of hours without new episodes before a season is treated as settled and eligible for re-analysis.

- **Update Missing Segments During Scan** (Default: Enabled)
  - During a library scan, updates media segments for any uncached media, including recently added, modified, or previously skipped (but not ignored) files.
  - **Warning:** Disable this if you use media segment providers other than Intro Skipper.

- **Analyze Season 0 (Specials / Extras)** (Default: Disabled)
  - Includes specials and extras (Season 0) in analysis.
  - If a show has both a specials and an extras folder, Jellyfin identifies extras as Season 0 regardless of this setting.

## Exclusions

- **Excluded Series**
  - Series names to exclude from analysis, matched exactly and case-insensitively. Start typing to choose a series from your libraries.

- **Excluded Movies**
  - Movie names to exclude from analysis, matched exactly and case-insensitively.

- **Excluded Paths**
  - Filesystem paths to exclude from analysis. Media under these paths is skipped.

- **Clear Excluded Timestamps**
  - Removes stored automatic timestamp and detection-cache rows for media currently matched by the exclusion lists. User-created segments and included media in the same seasons are kept.
  - The confirmation option **Let deleted segments be detected again** removes deletion locks so a later scan can recreate automatic segments that were previously deleted.

## Other Settings

- **Auto-skip intros / Auto-skip credits-outros** (Default: Disabled)
  - Requests server-side automatic skipping for users who have not explicitly chosen a Jellyfin preference. An explicit user preference takes precedence.

- **Hide skip button before segment end** (Default: 0 seconds)
  - Hides the skip button this many seconds before the segment ends. The regular skip-button hide delay still applies.

- **Use File Transformation Plugin** (Default: Disabled)
  - Enables integration with the [File Transformation Plugin](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation) to add skip-button styles to the Jellyfin web interface. The plugin must be installed separately.

- **Skip Button Hide Delay (seconds)** (Default: 8, shown when File Transformation Plugin is enabled)
  - How long the skip button remains visible before automatically hiding. Set to 0 to keep it always visible. Only applies to the web client.

- **Show Intro Skipper in Main Menu** (Default: Enabled)
  - Adds a link to the Intro Skipper dashboard in Jellyfin's main navigation. Save and refresh the client to apply.

## Per-item visibility

An item can be disabled from **Timestamps** without deleting its analysis. Automatic segments for that item are withheld from Jellyfin, while user-created segments remain available. Re-enable the item to restore its automatic segments without re-analysis.
