The **Timestamps** tab displays the plugin's stored segments, organized by library, show, season, and segment type. Movies appear as individual items; episodes are grouped under their Jellyfin season.

Despite the historical tab name, these are the plugin's current segment records. They are the durable source of truth; Jellyfin's native MediaSegments API receives a synchronized projection for playback. Direct changes made only to Jellyfin's mirror may be reconciled by a later plugin projection.

Selecting a show or movie opens a table of timestamps separated by season.

Click the **Manage** button (gear icon, top right) to open the season management menu, where you can:

- Set an analyzer action for each segment type in the season: **Default**, **Chapter**, **Chromaprint**, **BlackFrame**, or **None**.
- Set per-season analysis-window overrides for the percentage/runtime and anime post-credits preview option.
- **Scan Season** — Erase the selected season's stored results and queue a fresh targeted analysis.
- **Scan Series** — Queue the same operation for every season in the selected series.
- **Scan Movie** — Erase and re-analyze the selected movie.
- **Erase Season/Series/Movie Timestamps** — Remove stored segments and analysis state, with an option to include cached detection data.

Each episode or movie also has an item-level visibility toggle. Disabling an item withholds its automatic segments from Jellyfin without deleting the stored analysis; user segments remain servable. Re-enabling it projects the stored automatic segments again without re-analysis.

Segments can be added, moved, deleted, and restored from the item editor in this tab. User edits are durable. Deleting an automatic segment suppresses that range so it is not immediately recreated by a later analysis; use restore when the automatic segment should be served again.
