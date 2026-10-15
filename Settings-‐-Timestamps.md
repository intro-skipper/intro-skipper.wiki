The **Timestamps** page displays the plugin's stored segments, organized by library, show, season, and segment type. Movies appear as individual items; episodes are grouped under their Jellyfin season.

Despite the historical page name, these are the plugin's current segment records. They are the durable source of truth; Jellyfin's MediaSegments table receives a synchronized projection. Direct changes made only to Jellyfin's copy may be reconciled by a later plugin projection.

Selecting a show or movie opens its segments by season.

Click **Manage** (the gear icon) to open season management:

- Set an analyzer action for each segment type: **Default**, **Chapter**, **Chromaprint**, **BlackFrame**, or **None**.
- Set per-season analysis-window overrides and subtitle-based recap or preview detection.
- **Scan Season** queues a targeted analysis for the selected season.
- **Scan Series** queues a targeted analysis for every season in the selected series.
- **Scan Movie** queues analysis for the selected movie.
- **Erase Season/Series/Movie Timestamps** removes stored automatic segments and analysis state. User-created segments are kept. The confirmation can include cached fingerprints and can let deleted automatic segments be detected again by removing their deletion locks.

Each episode or movie also has an item-level visibility toggle. Disabling an item withholds its automatic segments from Jellyfin without deleting stored analysis; user-created segments remain available. Re-enabling it projects the stored automatic segments again without re-analysis.

Segments can be added, moved, deleted, and restored from the item editor. User edits are durable. Deleting an automatic segment suppresses that range so a later scan does not immediately recreate it; restoring it makes the automatic segment servable again. The **Let deleted segments be detected again** erase option removes these deletion locks.

Subtitle recap and preview detection can be enabled separately for each show or season. A season without its own setting inherits the global default. Configure subtitle languages and matching patterns on the [Tracks Settings](https://github.com/intro-skipper/intro-skipper/wiki/Settings-%E2%80%90-Tracks) page.
