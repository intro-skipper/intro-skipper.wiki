# Movies and Segment Types

## Movie Support

Intro Skipper supports detecting segments in movies as well as TV episodes.

### Movie Detection

Movies are queued as individual items and use the same segment model as episodes:

- **Detection:** Chapter, Chromaprint, credits/keyframe, and boundary-refinement analysis can be used for movies.
- **Credits Duration:** Movie credits use an extended maximum credits window of 900 seconds (15 minutes) by default.
- **Chromaprint:** A single movie cannot provide a recurring-audio comparison by itself; chapter and visual analysis can still work without duplicate files.

### Enable Movie Analysis

In plugin settings:

1. Go to **Analysis** section
2. Make sure **Automatically Analyze New Media** is enabled
3. Movies will be included in scheduled analysis by default

### Movie-Specific Limitations

- Chromaprint detection requires multiple movie files with identical audio to match segments
- Single movies without similar audio copies cannot be detected via chromaprint
- Chapter and black frame detection work on individual movies

## Segment Types

Intro Skipper detects five different types of segments in media files:

### 1. Introduction

**Description:** The opening sequence before the main content begins

**Typical Characteristics:**

- Found at or near the beginning of episodes
- Contains show logo, theme music, opening credits
- Common in TV series (anime, dramas, sitcoms)

**Detection Limits:**

- Located within first 25% of episode OR first 10 minutes (whichever is smaller)
- Duration: 15 seconds to 2 minutes

**Configuration:**

- Enable/disable in Analysis settings: **Analyze Introduction**
- Customize duration in: **Modify Segment Parameters**
- Min duration: 15-60 seconds (default: 15s)
- Max duration: 60-300 seconds (default: 120s/2 min)

### 2. Credits/Ending

**Description:** Closing credits that appear at the end of episodes

**Typical Characteristics:**

- Found near the end of episodes
- Contains cast/crew names scrolling
- Often followed by previews or next-episode teases

**Detection Limits:**

- Duration: 15 seconds to 5 minutes

**Movie-Specific:**

- Duration: up to 15 minutes (900 seconds)

**Configuration:**

- Enable/disable in Analysis settings: **Analyze Credits**
- Customize duration in: **Modify Segment Parameters**
- Min duration: 15-60 seconds (default: 15s)
- Max duration: 60-600 seconds (default: 450s/7.5 min)

### 3. Preview

**Description:** Brief preview or teaser of upcoming episodes/content

**Typical Characteristics:**

- Comes after credits or before next episode
- Shows clips from upcoming episodes ("Next time on...")
- Often labeled as "Preview" or "Coming Up"

**Detection Limits:**

- Duration: 15 seconds to 2 minutes

**Configuration:**

- Enable/disable in Analysis settings: **Analyze Preview**
- Customize duration in: **Modify Segment Parameters**
- Min duration: 15-60 seconds (default: 15s)
- Max duration: 60-300 seconds (default: 120s/2 min)

### 4. Recap

**Description:** Previously-aired footage providing context for the current episode

**Typical Characteristics:**

- Appears at the beginning (after intro) or midway through episode
- Recaps last episode's events ("Previously on...")
- Common in episodic dramas and anime

**Detection Limits:**

- Duration: 15 seconds to 2 minutes

**Configuration:**

- Enable/disable in Analysis settings: **Analyze Recap**
- Customize duration in: **Modify Segment Parameters**
- Min duration: 15-60 seconds (default: 15s)
- Max duration: 60-300 seconds (default: 120s/2 min)

### 5. Commercial

**Description:** Commercial/advertisement segments

**Detection:**

- Chapter-labelled commercial breaks are supported, and multiple commercial segments may be stored for one item.
- Duration: 15 seconds to 2 minutes by default.

**Note:** Most streaming sources (Netflix, Jellyfin) don't have commercials. This type is useful for:

- Archived broadcast recordings
- DVR recordings
- Educational content with embedded ads

**Configuration:**

- Enable/disable in Analysis settings: **Analyze Commercial**
- Customize duration in: **Modify Segment Parameters**
- Min duration: 15-60 seconds (default: 15s)
- Max duration: 60-300 seconds (default: 120s/2 min)

## Customizing Segment Detection

### Enable/Disable Individual Types

In **Plugin Settings → Analysis:**

- Check/uncheck individual segment types to enable or disable their detection
- Disabling segment types speeds up analysis

### Adjust Detection Duration

In **Plugin Settings → Analysis → Modify Segment Parameters:**

For each segment type, adjust:

- **Minimum Duration** - Segments shorter than this are ignored
- **Maximum Duration** - Segments longer than this are ignored

### Per-Episode Customization

In **Intro Skipper -> Timestamps**:

- Manually add, remove, or edit segments
- Change segment types for individual episodes
- Override automatic detection results

## Analysis Methods

Different detection methods work better for different segment types:

| Method | Best For | Limitations |
|--------|----------|-------------|
| **Chapter** | Properly-named chapters | Requires accurate chapter names |
| **Chromaprint** | Recurring audio (intros, credits) | Requires multiple files with same audio |
| **Black frame / keyframe visuals** | Rolling or card-style credits | CPU-intensive; visual content can be ambiguous |
| **Silence** | Boundary refinement | Does not identify a segment by itself |

## Tips for Better Detection

1. **Ensure Proper Tagging**
   - Tag movies as movies, episodes as episodes
   - Use consistent folder structures
   - Install TheTVDB plugin for metadata

2. **For Intros and Credits**
   - Enable Chromaprint for best accuracy with recurring audio
   - Use chapter detection if your files have named chapters
   - Adjust duration limits to match your content

3. **For Previews and Recaps**
   - These vary widely in placement and format
   - Manual editing in Timestamps may be needed
   - Consider disabling if causing false positives

4. **For Movies**
   - Chapter detection works best if chapters are properly marked
   - Chromaprint limited to movies with identical audio
   - Black frame detection can help identify distinct segments

5. **Performance**
   - Reducing enabled segment types speeds up analysis
   - Stricter duration limits reduce false positives
   - Chromaprint analysis takes the longest

## Editing and suppressing segments

Use **Intro Skipper -> Timestamps** to view segments by library, show, season, or movie. The editor can add, move, and delete user segments. Deleting an automatic segment suppresses it so a later analysis does not immediately recreate the same overlapping result; the segment can be restored from the editor when needed.

The item-level visibility toggle withholds automatic segments from Jellyfin without deleting the stored analysis. User-provided segments continue to sync, and re-enabling the item restores the automatic mirror without requiring a new scan.
