# Chapter Detection Settings

Chapter detection uses regular expressions to identify segment types from chapter names in media files. This is useful for files that have properly named chapters.

## Chapter Source and Options

The **Chapters** page includes **Use embedded chapters for analysis** (Default: Disabled). When disabled, the plugin uses the chapters Jellyfin provides. When enabled, it reads chapter markers from the media file itself. This can ignore chapters added to Jellyfin by other plugins and may take longer because the file must be probed. Changing this setting queues affected media for analysis again.

**Ignore duration limits for chapters** lets chapter-detected segments extend to the chapter end when other duration limits would cut them short. **Enhance chapter credits** combines recognized credits chapters with black-frame and Chromaprint results, which can extend credits or find additional blocks. Credits reflect this setting after the next scan.

## Introduction Chapter Pattern

**Default Pattern:** `(^|\s)(Intro|Introduction|OP|Opening)(?![\s:]+End)(\s|:|$)`

Matches chapter names containing:

- "Intro" or "Introduction"
- "OP" (Opening - common in anime)

Examples that match: "Intro", "Opening Theme", "OP1", "Opening OP01".

## Credits/Ending Chapter Pattern

**Default Pattern:** `(^|\s)(Credits?|ED|Ending|Outro)(?![\s:]+End)(\s|:|$)`

Matches "Credits" or "Credit", "ED", "Ending", or "Outro".

## Preview Chapter Pattern

**Default Pattern:** `(^|\s)(Preview|PV|Sneak\s?Peek|Coming\s?(Up|Soon)|Next\s+(time|on|episode)|Extra|Teaser|Trailer)(?![\s:]+End)(\s|:|$)`

Matches names such as "Preview", "PV", "Sneak Peek", "Coming Up", "Next time", "Extra", "Teaser", or "Trailer".

## Recap Chapter Pattern

**Default Pattern:** `(^|\s)(Re?cap|Sum{1,2}ary|Prev(ious(ly)?)?|(Last|Earlier)(\s\w+)?|Catch[ -]up)(?![\s:]+End)(\s|:|$)`

Matches "Recap", "Cap", "Summary", "Previously", "Last [episode]", "Earlier [time]", or "Catch-up".

## Commercial Chapter Pattern

**Default Pattern:** `(^|\s)(Ad(vert(isement)?)?|Commercial|Intermission)(?![\s:]+End)(\s|:|$)`

Matches "Ad", "Advertisement", "Commercial", or "Intermission".

## Customizing Patterns

1. Open the Intro Skipper plugin settings and select the **Chapters** page.
2. Edit the pattern for the chapter type.
3. Use **Reset to default** to restore the original pattern.
4. Save settings. A chapter match is used during the next analysis of affected media.

### Pattern Syntax

- `^` = start of string
- `$` = end of string
- `\s` = whitespace
- `|` = OR operator
- `()` = grouping
- `(?![\s:]+End)` = excludes chapter names ending with " End" or ": End" (for example, "Intro End Screen")

Matching is case-insensitive. The plugin can also recognize known SponsorBlock chapter labels when **Enable SponsorBlock chapter detection** is enabled.

### Testing Changes

Save the new patterns and scan a test episode or season. A targeted scan reuses valid cached fingerprints. Use the **Erase** options on **Timestamps -> Manage** only when you also intend to remove stored results or cached data; user-created segments are kept, and deletion locks can be removed separately.

## Tips for Better Detection

- Keep patterns simple and specific to your library.
- Test patterns with sample episodes first.
- Use the **Timestamps** page to verify detections.
