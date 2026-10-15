# Tracks Settings

The **Tracks** page groups audio stream selection and subtitle-based segment detection.

## Audio

These settings control which audio stream is used to create Chromaprint fingerprints.

- **Preferred stream audio language** (Default: Empty)
  - Prefer an audio stream with this language tag. Enter a language code such as `eng`. If no stream matches, the selection policy below is used.

- **Prefer highest audio channel count** (Default: Enabled)
  - When enabled, selects the matching stream with the most channels; ties go to the lowest stream index. When disabled, selects the lowest-index matching stream. If no language preference is set or matched, this applies across all audio streams.

- **Probe audio duration for credits** (Default: Disabled)
  - Uses ffprobe to read the first audio stream's duration for credits fingerprinting when the container runtime is longer than the audio. This can prevent an inflated runtime from causing credits to be missed.

Changing audio stream selection can require new Chromaprint fingerprints for affected media.

## Subtitle

Text subtitle cues can detect recaps and previews. The plugin can read embedded text subtitle streams and supported sidecar subtitle files; image-based subtitles are not matched as text.

- **Subtitle languages** (Default: Empty, which reads all languages)
  - Enter comma-separated language codes, such as `ger, eng`, to limit tagged tracks. Untagged embedded streams and sidecar files without a language in the file name are still read. A recap card may be translated even when the audio-language subtitle track omits it.

- **Recap regex for subtitles**
  - Matches text cues announcing a recap. The default recognizes common recap wording in English and several other languages.

- **Preview regex for subtitles**
  - Matches text cues announcing a preview. The default recognizes wording such as “here's the preview,” “now the preview,” and “next time.”

Subtitle recap and preview detection are enabled separately for each show or season under **Timestamps -> Manage**. A season without its own setting inherits the global default, which is disabled. Chapter matches take priority over subtitle matches for the same type. A subtitle recap starts at its matching cue; a subtitle preview continues from its matching cue to the end of the episode. The resulting segment must meet the applicable duration limits.
