# Scheduled Tasks

Scheduled tasks automate analysis and maintenance of your media library. They run in the background and can be configured to run on a schedule.

## Detect and Analyze Media Segments

**Task Name:** "Detect and Analyze Media Segments"

This is the main analysis task. It scans your library and detects intros, credits, and other segment types.

### What It Does

- Analyzes eligible episodes and movies in your Jellyfin library.
- Detects intro sequences, credits, previews, recaps, and commercials.
- Updates Jellyfin's native MediaSegments mirror when stored results change.
- Respects plugin settings for analysis methods and parameters.

### When to Run

- **Initial Setup:** Run manually after installing the plugin to analyze your existing library.
- **Ongoing:** Schedule it automatically, for example daily or weekly.
- **After Changes:** Run after changing analysis settings to apply them to eligible media.

### Performance Considerations

Run time depends on:

- Number of seasons and movies in the library.
- File sizes and codecs.
- FFmpeg and CPU performance.
- The **Maximum degree of parallelism** setting, which controls how many seasons are analyzed concurrently. Episodes within each season are analyzed sequentially.

Run tasks at low-traffic times and monitor system resources during analysis.

### First Run

The first analysis can take longer because detection caches and analysis records must be created. Later scans reuse valid cache entries and skip items whose file version and configuration still match. Newly added or changed media are queued automatically when **Automatically Analyze New Media** is enabled. When **Update Missing Segments During Scan** is enabled, a library scan also updates uncached media, including recently added, modified, or previously skipped (but not ignored) files.

## Clean Cache Task

**Task Name:** "Clean Intro Skipper Cache"

Removes unused detection-cache data and maintains the local cache.

### What It Does

- Removes cache data for media that no longer exists or is no longer referenced.
- Cleans up unused cache rows and files.
- Does not remove active stored segments.

### When to Run

- Run periodically to maintain cache efficiency.
- Run manually after removing episodes from the library.

### Does NOT

- Delete fingerprints for existing media.
- Require library re-analysis.
- Clear MediaSegments from Jellyfin.

## Scheduling Tasks

To schedule tasks in Jellyfin:

1. Go to **Dashboard**.
2. Select **Scheduled Tasks**.
3. Find the Intro Skipper task: **Detect and Analyze Media Segments** or **Clean Intro Skipper Cache**.
4. Open the task and configure its interval and time.
5. Save the schedule.

## Manual Task Execution

To run a task immediately, open **Dashboard -> Scheduled Tasks**, find the task, and click its **Play** button (▶). Monitor the log for progress and completion.

## Troubleshooting

### Task Fails Immediately

- Check the FFmpeg installation and path.
- Verify Chromaprint support in FFmpeg.
- Check Jellyfin and Intro Skipper logs.
- See [Troubleshooting - Scheduled tasks fail instantly](https://github.com/intro-skipper/intro-skipper/wiki/Troubleshooting#scheduled-tasks-fail-instantly).

### Task Blocks Other Operations

- Lower **Maximum degree of parallelism** to reduce resource use.
- Schedule the task during off-peak hours.
- Reduce the task frequency.

### Fingerprints Not Being Created

- Verify FFmpeg Chromaprint support.
- Check file format compatibility.
- Ensure sufficient disk space for cache.
- Review log files for errors.

## Settings Integration

- **Automatically Analyze New Media** queues newly added media.
- **Update Missing Segments During Scan** lets library scans queue uncached, modified, and previously skipped (but not ignored) media.
- **Maximum degree of parallelism** controls concurrent seasons; episodes within a season run sequentially.
- **FFmpeg Priority, codec threads, and scan timeout** control process priority, CPU use, and long-running scans.
- **Cache Compression Level** trades cache size against CPU time for newly written data.

Manual season, series, and movie scans are available from **Intro Skipper -> Timestamps -> Manage**. These are targeted operations and do not require a full-library pass. See [FFmpeg Settings](https://github.com/intro-skipper/intro-skipper/wiki/Settings-%E2%80%90-Performance) for process settings.
