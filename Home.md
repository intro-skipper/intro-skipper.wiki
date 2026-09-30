<div align="center">
    <p>
        <img alt="Plugin Banner" src="https://github.com/user-attachments/assets/49f29d61-179a-41d7-93da-7b8f00021fe2" />
    </p>
    <p>
        Analyzes the audio and video of television episodes and movies to detect skippable segments.
    </p>
</div>

## System requirements

* Jellyfin 12.0.0 (or newer)
* Jellyfin's [fork](https://github.com/jellyfin/jellyfin-ffmpeg) of `ffmpeg`, version `7.1.3-1` or newer
  * `jellyfin/jellyfin` 12.z containers: preinstalled
  * `linuxserver/jellyfin` 12.z containers: preinstalled
  * Debian Linux based native installs: provided by the `jellyfin-ffmpeg7` package
  * MacOS native installs: [build ffmpeg with chromaprint support](https://github.com/intro-skipper/intro-skipper/wiki/Custom-FFMPEG-(MacOS))
  * Gentoo Linux native installs: enable `xarblu-overlay` and install `media-video/jellyfin-ffmpeg`

## Optional: File Transformation plugin

Intro Skipper works without the File Transformation plugin. Install it only if you want web-interface enhancements such as the configurable skip-button hide delay.

Plugin repo: <https://github.com/IAmParadox27/jellyfin-plugin-file-transformation>

**Easiest way to install:**

* Add this repository to your Jellyfin server: `https://www.iamparadox.dev/jellyfin/plugins/manifest.json`
* Find "File Transformation" in the Catalog and install it

Jellyfin 12 clients use the native MediaSegments API. Intro Skipper does not replace Jellyfin's web interface.

## How the current plugin works

Intro Skipper analyzes episodes and movies and publishes the resulting segments through Jellyfin's native **MediaSegments** provider. The plugin database is the source of truth; Jellyfin's MediaSegments table is a synchronized mirror.

Multiple segments of the same type are supported. Automatic detections and user edits are kept separately. Deleting an automatic segment suppresses it so the same overlapping result is not immediately re-added by a later scan; it can be restored from the dashboard.

## Limitations

* SyncPlay behavior is controlled by the client and Jellyfin; it is not a reliable way to synchronize skipping between participants.

## Detection parameters

The plugin can detect multiple types of segments in media files:

### Introductions

* Located within the first 25% of an episode or the first 10 minutes, whichever is smaller
* Between 15 seconds and 2 minutes long

### Credits (Endings)

* Detected between 15 seconds and 5 minutes long

### Previews

* Detected between 15 seconds and 2 minutes long

### Recaps

* Detected between 15 seconds and 2 minutes long

### Commercials

* Detected between 15 seconds and 2 minutes long

### Movies

* Movies are analyzed as individual items, including chapter and black-frame analysis.
* Movie credits use a separate maximum analysis window of 900 seconds (15 minutes) by default.
* Chromaprint is most useful when multiple items share the same audio; chapter and visual analysis do not require duplicate movies.

**Note:** These parameters can be configured in the plugin settings under **Analysis**.

See [Movies and Segment Types](https://github.com/intro-skipper/intro-skipper/wiki/Movies-and-Segment-Types) for detailed information about each segment type and movie detection.

## Detection types

### Chapter

Detection uses chapter markers placed in the file by the encoder. Named chapters can provide start and end points without decoding the whole video. This is the fastest method, but it relies on meaningful chapter names. SponsorBlock labels can also be enabled in addition to the configured regular expressions.

### Chromaprint

Chromaprint is an FFmpeg extension that allows comparing audio between files to find matching segments. By comparing multiple files, recurring audio clips can be detected and processed to find likely matches for intros, credits, and other common uses of specific audio clips.

A more detailed explanation can be found at <https://oxygene.sk/2011/01/how-does-chromaprint-work/>

### Black frame

The credits analyzer scans keyframes for black-frame evidence and visual statistics. It can detect rolling credits on black and, when enabled, credits rendered on a near-uniform low-saturation card. Boundary refinement can probe between keyframes for a more precise start.

### Silence

Silence detection adjusts an already detected boundary to a nearby quiet point. It is a boundary-refinement option, not a standalone segment detector.

## Analysis and re-analysis

The methods explained above are combined according to the selected mode and per-season analyzer action. Chromaprint creates fingerprints from the audio of each item and compares them to find repeated spans. Those spans become stored start and end boundaries; the dashboard keeps the historical name **Timestamps** for this view.

The plugin keeps two kinds of reusable state:

* An analysis record for each item and segment type, including the configuration hash and the media-file version.
* Detection caches such as Chromaprint fingerprints and keyframe scans.

When you change a setting, the stored boundaries may change, but valid detection caches can usually be reused. For example, changing a boundary adjustment or duration setting does not automatically require Chromaprint to decode the same media again. The affected analysis record is reopened on the next scan, and the analyzer applies the new settings to the reusable evidence. A changed media file, a setting that changes the evidence itself, or an explicit erase with **Include cached fingerprints** requires more work.

A manual scan can therefore finish quickly: it may be checking current analysis records and cached evidence rather than starting every detector from zero. Use **Scan Season**, **Scan Series**, **Scan Movie**, or the scheduled analysis task to apply changed settings. Existing results remain in place until that scan replaces or removes them.

### Stored segments and Jellyfin MediaSegments

In older releases, “timestamps” described the plugin's analysis output and MediaSegments were treated as a later conversion step. In the current Jellyfin 12 plugin, the plugin database stores the segment records directly and is the source of truth. Jellyfin's native MediaSegments rows are a synchronized mirror used by playback clients.

This distinction matters when editing:

* Use **Intro Skipper -> Timestamps** to add or move a user segment, delete an automatic segment, restore a suppressed segment, or disable automatic output for an individual item.
* User edits are durable. Deleting an automatic segment creates a suppression so a later analysis does not immediately recreate the same overlapping result.
* A direct edit to Jellyfin's mirrored MediaSegments data is not the durable place to customize a result. A later plugin projection can reconcile the mirror with the plugin database. Make the edit in Intro Skipper's Timestamps view instead.
* A scan or maintenance operation that changes an item's servable segments queues a mirror update. If Jellyfin is unavailable or MediaSegments updates are disabled, the plugin keeps the committed change and retries or leaves the projection pending according to that setting.

The Manage panel can select analyzer actions and analysis-window overrides for a season or movie, queue a targeted scan, or erase stored results and optionally cached detection data.
