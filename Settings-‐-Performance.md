# FFmpeg Settings

These settings control how the plugin uses system resources during analysis and caching.

## FFmpeg Process Settings

- **Maximum degree of parallelism** (Default: 2)
  - Maximum number of seasons analyzed concurrently. Episodes within each season are analyzed sequentially.
  - Higher values can speed up library-wide analysis but use more CPU and memory.

- **FFmpeg Priority** (Default: Below Normal)
  - Sets the CPU scheduling priority of FFmpeg analysis processes.
  - Options: Idle, Below Normal, Normal, Above Normal, High, Highest. Lower priority reduces the impact on server responsiveness during analysis.

- **FFmpeg codec threads** (Default: 0 / automatic)
  - Number of codec threads per FFmpeg process. 0 lets FFmpeg choose. Lower values reduce CPU use but may slow scans.

- **FFmpeg scan timeout (seconds)** (Default: 300)
  - Stops a fingerprint or detection scan that exceeds this limit. Increase it for high-bitrate media or slow storage. Set it to 0 to disable the limit.

## Detection Cache

- **Cache Compression Level** (Default: Optimal)
  - Brotli compression level applied to detection-cache data.
  - Options: No Compression, Fastest, Optimal, Smallest Size.
  - Higher compression reduces disk usage at the cost of more CPU time during writes. Changing this affects only newly written cache entries.

Audio and subtitle track settings are documented on the [Tracks Settings](https://github.com/intro-skipper/intro-skipper/wiki/Settings-%E2%80%90-Tracks) page.

The support log under **Information** includes the detected FFmpeg path, version checks, scan state, warnings, and storage usage.
