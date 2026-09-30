# Scheduled Tasks

Scheduled Tasks automate the analysis and maintenance of your media library. These tasks run in the background and can be configured to run automatically on a schedule.

## Detect and Analyze Media Segments

**Task Name:** "Detect and Analyze Media Segments"

This is the main analysis task that scans your library and detects intro, credits, and other segment types.

### What It Does

- Analyzes all episodes and movies in your Jellyfin library
- Detects intro sequences, credits, previews, recaps, and commercials
- Updates Jellyfin's native MediaSegments mirror for items whose stored result changed
- Respects your plugin settings for analysis methods and parameters

### When to Run

- **Initial Setup:** Run manually after plugin installation to analyze existing library
- **Ongoing:** Schedule to run automatically (recommended: daily or weekly)
- **After Changes:** Run manually after modifying analysis settings to re-analyze with new parameters

### Performance Considerations

- Duration depends on:
  - Number of episodes/movies in library
  - File sizes and codec types
  - FFmpeg and CPU performance
  - "Maximum Parallelism" setting (higher = faster but more resource usage)
- Choose low-traffic times to run automatically
- Monitor system resources during analysis

### First Run

The first analysis can take longer because detection caches and analysis records must be created. Subsequent scans reuse valid cache entries and skip items whose file version and configuration still match. Newly added or changed items are queued automatically when **Automatically Analyze New Media** is enabled.

## Clean Cache Task

**Task Name:** "Clean Intro Skipper Cache"

Removes unused detection-cache data and maintains the local cache.

### What It Does

- Removes cache data for media that no longer exists or is no longer referenced
- Cleans up unused cache rows and files
- Does not remove active stored segments

### When to Run

- Run periodically to maintain cache efficiency
- Manually after removing episodes from library
- Before upgrading plugin versions

### Does NOT

- Delete fingerprints for existing media
- Require library re-analysis
- Clear Media Segments from Jellyfin

## Scheduling Tasks

To schedule tasks in Jellyfin:

1. Go to **Dashboard**
2. Select **Scheduled Tasks**
3. Find the Intro Skipper task:
   - "Detect and Analyze Media Segments"
   - "Clean Intro Skipper Cache"
4. Click on the task
5. Configure:
   - **Interval Type:** How often to run (minutes, hourly, daily, etc.)
   - **Interval Factor:** How many of the interval (e.g., every 2 days)
   - **Time:** When to run (for daily/weekly schedules)
6. Click "Save" and then "OK"

## Manual Task Execution

To run a task immediately:

1. Go to **Dashboard**
2. Select **Scheduled Tasks**
3. Find the task
4. Click the **Play** button (▶)
5. Monitor the log for progress and completion

## Troubleshooting

### Task Fails Immediately

- Check FFmpeg installation and path
- Verify Chromaprint support in FFmpeg
- Check Jellyfin and Intro Skipper logs for error details
- See [Troubleshooting - Scheduled tasks fail instantly](https://github.com/intro-skipper/intro-skipper/wiki/Troubleshooting#scheduled-tasks-fail-instantly)

### Task Blocks Other Operations

- Lower the **Maximum Parallelism** setting to reduce resource usage
- Schedule during off-peak hours
- Reduce the task frequency

### Fingerprints Not Being Created

- Verify FFmpeg Chromaprint support
- Check file format compatibility
- Ensure sufficient disk space for cache
- Review log files for specific errors

## Settings Integration

Scheduled task behavior is controlled by:

- **AutoDetectIntros** - Automatically include newly added media
- **Update Missing Segments During Scan** - Allow library scans to queue uncached, changed, or previously skipped items
- **Maximum degree of parallelism** - How many items can be analyzed at once
- **FFmpeg Priority / Threads / Scan timeout** - Control process scheduling, concurrency, and hung-scan limits
- **Cache Compression Level** - Trade cache size against CPU time for newly written cache data

Manual season, series, and movie scans are available from **Intro Skipper -> Timestamps -> Manage**. They are targeted operations and do not require running a full-library pass.

See [Performance Settings](https://github.com/intro-skipper/intro-skipper/wiki/Settings-%E2%80%90-Performance) for more details.
