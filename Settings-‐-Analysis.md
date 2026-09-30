# Analysis Settings

> **Note:** Settings changes take effect when the affected items are scanned again. Use **Scan Season**, **Scan Series**, **Scan Movie**, or the scheduled analysis task. Existing stored segments remain until that scan changes them.

## Analysis Parameters

- **Prefer Chromaprint Analysis** (Default: Disabled)
  - Runs Chromaprint before chapter analysis for introductions and recaps. Credits use their own chapter/black-frame/card combination policy.
  - Useful when chapter names are missing or unreliable, but slower than chapter-only detection.
  - A per-season analyzer action in **Timestamps -> Manage** overrides the normal order for that season.

- **Enhance chapter credits** (Default: Disabled)
  - Combines a recognized credits chapter with black-frame, card-visual, and Chromaprint candidates. This can extend the authored range or find additional credits blocks.
  - When disabled, a valid credits chapter is authoritative and is not expanded by the other credits analyzers.
  - Changing this option reopens credits analysis on the next scan; it does not erase existing segments immediately.

- **Ignore Duration Limits for Chapters** (Default: Disabled)
  - Allows segments detected from chapters to extend beyond the configured minimum/maximum duration limits.
  - Useful when chapters are unusually long but correctly named.

- **Percent of Media to Analyze** (Default: 25%, Range: 1–50%)
  - Limits analysis to this percentage of each item's runtime. For example, 25% restricts analysis to the first quarter of each item.

- **Maximum Runtime to Analyze (minutes)** (Default: 10)
  - Caps analysis at this number of minutes per item. The actual limit applied is the minimum of `(duration × percent)` and this value.
  - Increasing this setting will cause analysis to take longer.

## Segment Duration Limits

For each segment type, minimum and maximum durations define what qualifies as a valid detection. Audio or chapters that fall outside these ranges are not reported as segments.

| Segment Type | Setting | Default |
|---|---|---|
| Introduction | Minimum duration (seconds) | 15 |
| Introduction | Maximum duration (seconds) | 120 |
| Credits | Minimum duration (seconds) | 15 |
| Credits | Maximum duration (seconds) | 450 |
| Credits (movies) | Maximum duration (seconds) | 900 |
| Recap (chapter-based) | Minimum duration (seconds) | 15 |
| Recap (chapter-based) | Maximum duration (seconds) | 120 |
| Recap (detected) | Minimum duration (seconds) | 15 |
| Recap (detected) | Maximum duration (seconds) | 120 |
| Preview | Minimum duration (seconds) | 15 |
| Preview | Maximum duration (seconds) | 120 |
| Commercial | Minimum duration (seconds) | 15 |
| Commercial | Maximum duration (seconds) | 120 |

> **Recap (chapter-based)** limits apply when a chapter name matches the recap regex pattern.  
> **Recap (detected)** limits apply when black frame or chromaprint detection is used as a fallback.  
> **Preview** and **Commercial** duration limits are only used when chapter detection is active (i.e. Ignore Duration Limits for Chapters is disabled).

## Audio stream selection

- **Probe audio duration for credits** reads the selected audio stream's duration when the container runtime is inflated by other streams.
- **Preferred stream audio language** selects a matching language tag when available.
- **Prefer highest audio channel count** chooses the stream with the most channels, using the lowest stream index as the tie breaker.

These options affect newly generated Chromaprint data and are most useful when files contain multiple audio streams.
