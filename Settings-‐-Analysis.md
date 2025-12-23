This box includes all of the settings used to customize why and how a segment is identified as an intro, credits, recap, etc.

### Modify Analysis Parameters

This section allows fine-tuning the specific settings for how segments will be identified during analysis. This includes the specific values used to determine what is considered a valid segment (i.e. the percentage and runtime)

- Prefer Chromaprint Analysis
    - Skips using chapters for analysis to provide more accurate results, but at the cost of longer processing times.


- Ignore duration limits for chapters
    - Favors the length of the chapter over the duration settings to prevent discarding unusually long valid segments. 

### Silence Detection Options

This section allows configuring what is considered silence, such as the specific amount of noise allowed and length.

### Black Frame Detection Options

This section allows configuring what is considered a black frame, such as the amount of darkness and amount of the frame that contains it.

### Chapter Detection Options

This section allows modifying the regex (regular expression) values used to pick valid chapters.

### FFmpeg Process / Advanced

This section is primarily used for debugging and includes options to change the default FFmpeg configuration, including the number of parallel tasks and priority. It is not recommended to change these settings, unless instructed.