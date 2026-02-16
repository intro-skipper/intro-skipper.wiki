This box includes all of the settings used to customize why and how a segment is identified as an intro, credits, recap, etc.

### Modify Analysis Parameters

This section allows fine-tuning the specific settings for how segments will be identified during analysis. This includes the specific values used to determine what is considered a valid segment (i.e. the percentage and runtime)

- Prefer Chromaprint Analysis
  - Skips using chapters for analysis to provide more accurate results, but at the cost of longer processing times.

- Ignore duration limits for chapters
  - Favors the length of the chapter over the duration settings to prevent discarding unusually long valid segments.

### Detection Adjustment Options

This section allows configuring silence detection, such as the specific amount of noise allowed and length, and other specialized options.

- Enable silence detection
  - Attempts to use extended periods of silence to determine common breaks typically placed after intros or before credits.

- Enable keyframe snapping
  - Favors internal video markers that allow for a smoother transition when skipping from one point to another.

- Segment Offset Adjustment
  - Allows setting a predetermined amount of a segment that will still play when skipping based on number of seconds.

- Ignore intros for first episode of a season
  - Allows the first intro of a season to be played by preventing retrieval of the segment data. By allowing the file to still be analyzed, this does not add extra requirements or introduce new limitations.

### Black Frame Detection Options

This section allows configuring what is considered a black frame, such as the amount of darkness and amount of the frame that contains it.

- Use alternative black frame analyzer (experimental)
  - Uses a newer method of blackframe detection that may improve results, but has not been tested as thoroughly.

- Use chapter markers for credits detection
  - Attempts to combine black frame detection with chapter markers to better avoid false positive results.

### Chapter Detection Options

This section allows modifying the regex (regular expression) values used to pick valid chapters.

All regex defaults begin with `(^|\s)` and end with `(?!\sEnd)` and `(\s|$)` or `(\s|:|$)`

- Introductions
  - `(Intro|Introduction|OP|Opening)`

- Credits
  - `(Credits?|ED|Ending|Outro)`

- Preview
  - `(Preview|PV|Sneak\s?Peek|Coming\s?(Up|Soon)|Next\s+(time|on|episode)|Extra|Teaser|Trailer)`

- Recaps
  - `(Re?cap|Sum{1,2}ary|Prev(ious(ly)?)?|(Last|Earlier)(\s\w+)?|Catch[ -]up)`

- Commercials
  - `(Ad(vert(isement)?)?|Commercial)`

### FFmpeg Process / Advanced

This section is primarily used for debugging and includes options to change the default FFmpeg configuration, including the number of parallel tasks and priority. It is not recommended to change these settings, unless instructed.
