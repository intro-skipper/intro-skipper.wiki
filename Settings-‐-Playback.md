# Detection Settings

These settings control how segment boundaries are adjusted after analysis.

## Keyframe and Chapter Snapping

- **Enable Keyframe Snapping** (Default: Enabled)
  - Moves segment endpoints to nearby video keyframes for smoother seeking.

- **Enable Chapter Snapping** (Default: Enabled)
  - Moves segment starts or ends to nearby chapter boundaries.

- **Adjustment Window (Inward) (seconds)** (Default: 5.0)
  - Maximum number of seconds to look inside a detected segment for a better start or end point. A larger value can trim extra time from the beginning or end.

- **Adjustment Window (Outward) (seconds)** (Default: 2.0)
  - Maximum number of seconds to look beyond a detected segment for a better start or end point. A larger value can include more time before or after the segment.

- **Snap to Episode Start/End Threshold (seconds)** (Default: 2.0)
  - Snaps a segment boundary to the episode start or end when it is within this distance. Set to 0 to turn this off.

## Intro Offsets

- **Intro Start Offset (seconds)** (Default: 0)
  - Lets this many seconds of the intro play before skipping begins.

- **Include start offset when snapping to episode start** (Default: Disabled)
  - Applies the Intro Start Offset even when the intro start is snapped to the beginning of the episode.

- **Intro End Offset (seconds)** (Default: 0)
  - Resumes playback this many seconds before the detected intro ends.

## First Episode Handling

- **First episode intro handling (per season)** (Default: Analyze first episode intros)
  - Choose to analyze first-episode intros, ignore them for every series, or ignore them only for anime.
  - Ignoring an intro prevents the segment from being returned to clients; it does not skip analysis.

## Anime Preview Generation

- **Set post-credits scene as preview for anime** (Default: Disabled)
  - When enabled and no preview was detected, creates a segment from the end of the last credits block to the end of the episode.
  - This option can also be set for a show or season in **Timestamps -> Manage**. The segment must meet the minimum preview duration.

## Silence Detection

- **Enable silence detection** (Default: Enabled)
  - Adjusts the detected introduction end to a nearby quiet point in the audio.

- **Noise tolerance** (Default: -50 dB, shown when silence detection is enabled)
  - Maximum audio level still counted as silence. A lower value requires quieter audio.

- **Minimum silence duration (seconds)** (Default: 0.33, shown when silence detection is enabled)
  - Minimum length of a quiet period before it can be used to adjust an intro end.
