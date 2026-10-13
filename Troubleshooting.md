# Troubleshooting

## No segments detected or segments are not being skipped

- Open **Intro Skipper -> Timestamps** and select the affected library, show, season, or movie.
- Confirm that the segment type is enabled in **Settings -> General** and that the item is not disabled in the Timestamps view.
- If the media was added or changed recently, run **Detect and Analyze Media Segments** or use **Scan Season**, **Scan Series**, or **Scan Movie** from **Timestamps -> Manage**.
- If the segment exists in Timestamps but playback does not skip it, confirm that the client supports Jellyfin MediaSegments and that the user's Jellyfin playback preference allows a button or automatic skipping.

If detections are missing or have unexpected boundaries:

- Use **Chapters** when files contain useful named chapters.
- Enable **Prefer Chromaprint Analysis** for recurring audio when chapters are missing or unreliable.
- For a single season, choose a per-season analyzer action in **Timestamps -> Manage**, save it, and run the targeted scan.
- Adjust duration limits and boundary-refinement settings, then scan the affected selection again.

## SQLite or database errors

The plugin has a built-in recovery path:

1. Open **Intro Skipper -> Tools** and choose **Rebuild Local Database**.
2. Confirm the operation and restart Jellyfin fully when prompted.
3. The current database is backed up when possible. Imported legacy data is read-only; the legacy file is not modified.
4. After restart, review **Timestamps** and run the analysis task or a targeted scan for any items that need rebuilding.

If the database cannot be backed up, the tool presents a second confirmation before discarding it and starting empty. Use that only when losing stored segment and analysis state is acceptable.

## Plugin not shown in Catalog

Confirm that the server is running Jellyfin 12.0.0 or newer and that the repository URL is exactly:

`https://intro-skipper.org/manifest.json`

The manifest is selected by Jellyfin version. Refresh the plugin page without cache after adding the repository.

## Status NotSupported

You have installed a plugin version that does not support your Jellyfin version. Intro Skipper 12.x requires the newest Jellyfin 12.x; use the plugin release matching the server major version with the newest minor version.

## Scheduled tasks fail instantly

- Verify that Intro Skipper can detect FFmpeg with Chromaprint:
  - **Dashboard -> Plugins -> Intro Skipper -> Information -> Intro Skipper Support Log**
- Verify that FFmpeg is installed and detected by Jellyfin:
  - **Dashboard -> Playback -> FFmpeg path**
- Verify that the installed Jellyfin FFmpeg is version `7.1.3-1` or newer and includes `--enable-chromaprint`.
- If a scan hangs on a difficult file, check **FFmpeg Scan Timeout** and review the support log.
- Enable plugin debug logging when you need more detail: [How to enable plugin debug logs](https://github.com/intro-skipper/intro-skipper/blob/12.0/docs/debug_logs.md).

## Skip button is missing

Jellyfin 12 clients consume native MediaSegments; Intro Skipper does not patch the Jellyfin web interface. Confirm the following:

- The analysis task or a targeted scan completed successfully.
- The affected segment appears in **Intro Skipper -> Timestamps**.
- The client supports Jellyfin MediaSegments and its playback skip preference is enabled.
- The browser or client cache has been refreshed after changing client settings.

The File Transformation plugin is optional. It is needed only for web-interface enhancements such as the configurable skip-button hide delay.

## Auto-skip is not working

Client playback preferences take precedence over the plugin's server-side auto-skip settings. Check both:

1. **Intro Skipper -> General -> Auto-skip intros / Auto-skip credits-outros**.
2. The user's Jellyfin playback settings for skip behavior.

If the user has explicitly selected a Jellyfin preference, that preference is retained.

## Tizen or other client-specific issues

Client support for Jellyfin MediaSegments varies. First verify the segment in the Timestamps dashboard, then check the client project's current release notes or issue tracker. A client that does not expose a native skip button may still be able to play the media normally; this is a client limitation rather than an analysis failure.
