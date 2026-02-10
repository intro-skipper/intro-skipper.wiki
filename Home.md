<div align="center">
    <p>
        <img alt="Plugin Banner" src="https://github.com/user-attachments/assets/49f29d61-179a-41d7-93da-7b8f00021fe2" />
    </p>
    <p>
        Analyzes the audio of television episodes to detect and skip over intros.
    </p>
</div>

## System requirements

* Jellyfin 10.11.6 (or newer)
* Jellyfin's [fork](https://github.com/jellyfin/jellyfin-ffmpeg) of `ffmpeg` must be installed, version `7.1.1-7` or newer
  * `jellyfin/jellyfin` 10.11.z container: preinstalled
  * `linuxserver/jellyfin` 10.11.z container: preinstalled
  * Debian Linux based native installs: provided by the `jellyfin-ffmpeg7` package
  * MacOS native installs: [build ffmpeg with chromaprint support](https://github.com/intro-skipper/intro-skipper/wiki/Custom-FFMPEG-(MacOS))
  * Gentoo Linux native installs: enable `xarblu-overlay` and install `media-video/jellyfin-ffmpeg`

## Optional: File Transformation plugin

Some web UI features (for example, adjusting the skip-button timeout) require the File Transformation plugin. If it's not installed, Intro Skipper will still work, but those enhancements won't be applied.

Plugin repo: <https://github.com/IAmParadox27/jellyfin-plugin-file-transformation>

**Easiest way to install:**

* Add this repository to your Jellyfin server: `https://www.iamparadox.dev/jellyfin/plugins/manifest.json`
* Find "File Transformation" in the Catalog and install it

## Limitations

* SyncPlay is not (yet) compatible with any method of skipping due to the nature of how the clients are synced.

## Detection parameters

The plugin can detect multiple types of segments in media files:

### Introductions

* Located within the first 25% of an episode or the first 10 minutes, whichever is smaller
* Between 15 seconds and 2 minutes long

### Credits (Endings)

* Detected between 15 seconds and 5 minutes long

### Previews

* Detected between 15 seconds and 2 minutes long

### Recaps

* Detected between 15 seconds and 2 minutes long

### Commercials

* Detected between 15 seconds and 2 minutes long

### Movies

* Can be detected if they are less than 15 minutes long
* Have separate settings for credit detection (up to 15 minutes by default)

**Note:** These parameters can be configured in the plugin settings under `Modify Segment Parameters`

See [Movies and Segment Types](https://github.com/intro-skipper/intro-skipper/wiki/Movies-and-Segment-Types) for detailed information about each segment type and movie detection.

## Detection types

### Chapter

Detection is done using chapter markers placed in the file by the encoder. In many cases, these chapters are named and allow using the predefined start and end points in place of processing the video. This is the fastest method, but relies on files to contain meaningful chapter names.

### Chromaprint

Chromaprint is an FFmpeg extension that allows comparing audio between files to find matching segments. By comparing multiple files, recurring audio clips can be detected and processed to find likely matches for intros, credits, and other common uses of specific audio clips.

A more detailed explanation can be found at <https://oxygene.sk/2011/01/how-does-chromaprint-work/>

### Black frame

The blackframe filter in FFmpeg is a video filter that detects black (or nearly black) frames within a video stream. This filter itself doesn't directly relate to decoding, whether hardware or software. but rather to the analysis of video frames for a specific characteristic (in this case, black frames). All the processing is always done by the CPU.

### Silence

Silence detection is exactly as it sounds. It detects an extended period of complete (or near complete) silence. This means there is no dialog or music.

## Analysis

The methods explained above are what are used in analysis, but the analysis itself is a bit more complex. One of the frequent questions is why it seems like the plugin completes *too fast* when analysis is run manually. This is actually because some of the information that needs to be collected is already there.

Chromaprint is the slowest analysis method, but also has the most room for subsequent (future) optimization. The actual process is to create  markers, called fingerprints, from the audio of each episode. These fingerprints are then compared to determine a span of audio that is repeated across multiple files. This span of audio is recorded as start and end points that are called the timestamps.

When you change settings, the timestamps and how they are determined are what changes. As long as the media file itself remains the same, fingerprints from past analysis are still valid. This means that even if you change how a timestamp is identified, you skip chromaprint and save all of that time.

The process of analysis becoming Media Segments runs in a single direction. Since timestamps are the result of analysis, editing timestamps will only replace the existing results with your own values. These values will not improve analysis, but will not be recreated unless the cache is cleared for the edited items (or no cache exists, such as recaps and previews). These values are then used to generate Media Segments.

Media Segments are essentially identical to timestamps, but stored in a different database. Media Segments are overwritten by timestamps, so a routine scan could overwrite any changes performed directly to Media Segments. This means that the item needs to be excluded from scans or the timestamp should be edited.

The processing time to convert a timestamp into a segment is just the time it takes for the server to retrieve the data from the plugin and record it locally. Editing timestamps instead of segments will have no significant performance impact.
