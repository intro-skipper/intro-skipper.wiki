# Performance Settings

These settings control how the plugin utilizes system resources during analysis.

## Analysis Parallelism

**Maximum Parallelism** (Default: 2)

- Controls how many episodes can be analyzed simultaneously
- Lower values reduce CPU and memory usage but slow down analysis
- Higher values increase resource usage and may impact server responsiveness
- Recommended: 2-4 for most systems

## Process Priority

**FFmpeg Process Priority** (Default: Below Normal)

- Controls the CPU priority of FFmpeg processes
- Options: Low, Below Normal, Normal, Above Normal, High
- Lower priority helps prevent server performance degradation during analysis

## Process Threads

**FFmpeg Process Threads** (Default: Auto)

- Number of threads each FFmpeg instance will use
- Leave at 0 (Auto) to let FFmpeg determine optimal thread count
- Useful for limiting CPU usage on lower-powered systems

## UI Settings

**Skip Button Hide Delay** (Default: 8 seconds)

- How long the skip button remains visible during playback before auto-hiding
- Range: 0-30 seconds
- Only applies when skip button is enabled

**Enable Main Menu Entry** (Default: Enabled)

- Shows a link to Intro Skipper in the Jellyfin main menu
- Useful for quick access to the plugin dashboard and segment editor

## Alternative Black Frame Analyzer

**Use Alternative Black Frame Analyzer** (Default: Disabled)

- Enables an alternative, more CPU-intensive black frame detection method
- Can provide better detection accuracy in some cases but uses more resources
- Useful if the default method produces poor results for your content
