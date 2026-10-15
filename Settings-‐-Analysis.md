# Analysis Settings

Settings changes take effect when affected media is scanned again. Use **Scan Season**, **Scan Series**, **Scan Movie**, or the scheduled analysis task. Existing stored segments remain until a scan changes them.

## Analysis Parameters

- **Prefer Chromaprint Analysis** (Default: Disabled)
  - Runs Chromaprint before chapter analysis for introductions and recaps. Credits use a separate combination of chapter, black-frame, visual, and audio evidence.
  - Useful when chapter names are missing or unreliable, but slower than chapter-only detection.
  - A per-season analyzer action in **Timestamps -> Manage** can override the normal order.

- **Percent of Media to Analyze** (Default: 25%, Range: 1–50%)
  - Limits analysis to this percentage of each item's runtime. For example, 25% restricts analysis to the first quarter of an item.

- **Maximum Runtime to Analyze (minutes)** (Default: 10)
  - Caps the amount analyzed per item. The applied limit is the smaller of `(duration × percent)` and this value.
  - Increasing this setting can make analysis take longer.

## Segment Duration Limits

For each segment type, minimum and maximum durations define what qualifies as a valid detection. Audio or chapters outside these ranges are not reported as segments.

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

> **Recap (chapter-based)** limits apply when a chapter name matches the recap pattern. **Recap (detected)** limits apply to black-frame or Chromaprint detection. Preview and Commercial duration limits are used when chapter detection is active and **Ignore duration limits for chapters** is disabled.

## Chapter Options

- **Ignore duration limits for chapters** (Default: Disabled)
  - Lets a chapter-detected segment extend to the chapter end when the chapter marker goes beyond other configured limits, such as duration or analysis length.

- **Enhance chapter credits** (Default: Disabled)
  - When enabled, combines recognized credits chapters with black-frame and Chromaprint results. This can extend the credits or find additional blocks.
  - Credits are not re-analyzed until the next scan. When disabled, a recognized credits chapter is used as authored.

For audio and subtitle track settings, see [Tracks Settings](https://github.com/intro-skipper/intro-skipper/wiki/Settings-%E2%80%90-Tracks).
