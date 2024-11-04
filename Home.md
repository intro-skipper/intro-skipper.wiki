<div align="center">
    <p>
        <img alt="Plugin Banner" src="https://raw.githubusercontent.com/intro-skipper/intro-skipper/master/images/logo.png" />
    </p>
    <p>
        Analyzes the audio of television episodes to detect and skip over intros.
    </p>
</div>

## System requirements

* The latest Jellyfin 10.x [release](https://repo.jellyfin.org/)
* Jellyfin's [fork](https://github.com/jellyfin/jellyfin-ffmpeg) of `ffmpeg` must be installed
  * `jellyfin/jellyfin` 10.x.z container: preinstalled
  * `linuxserver/jellyfin` 10.x.z container: preinstalled
  * Windows / Linux native installs: provided by the [`jellyfin-ffmpeg`](https://repo.jellyfin.org/?path=/ffmpeg) package
    * 10.10 => jellyfin-ffmpeg7
    * 10.9 => jellyfin-ffmpeg6
    * 10.8 => jellyfin-ffmpeg5
  * MacOS native installs: [build ffmpeg](https://github.com/intro-skipper/intro-skipper/wiki/Custom-FFMPEG-(MacOS)) with chromaprint support
    * 10.10 (macOS 12+) => [jellyfin-ffmpeg7](https://repo.jellyfin.org/?path=/ffmpeg/macos/latest-7.x)
    * 10.9 (macOS 12+) => [jellyfin-ffmpeg6](https://repo.jellyfin.org/?path=/ffmpeg/macos/latest-6.x)

## Limitations

* SyncPlay is not (yet) compatible with any method of skipping due to the nature of how the clients are synced. 

## Detection parameters

Show introductions will be detected if they are:

* Located within the first 25% of an episode or the first 10 minutes, whichever is smaller
* Between 15 seconds and 2 minutes long

Ending credits will be detected if they are between 15 seconds and 5 minutes long

Movies (10.9+) will be detected if they are less than 15 minutes long

These parameters can be configured in the plugin settings under `Modify Segment Parameters`

## Detection types

* ### Chapter
* Detection is done using chapter markers placed in the file by the encoder. In many cases, these chapters are named and allow using the predefined start and end points in place of processing the video. This is the fastest method, but relies on files to contain meaningful chapter names.

* ### Chromaprint
* Chromaprint is an FFmpeg extension that allows comparing audio between files to find matching segments. By comparing multiple files, recurring audio clips can be detected and processed to find likely matches for intros, credits, and other common uses of specific audio clips.

* ### Black frame
* The blackframe filter in FFmpeg is a video filter that detects black (or nearly black) frames within a video stream. This filter itself doesn't directly relate to decoding, whether hardware or software. but rather to the analysis of video frames for a specific characteristic (in this case, black frames). All the processing is always done by the CPU.

* ### Silence
* Silence detection is exactly as it sounds. It detects an extended period of complete (or near complete) silence. This means there is no dialog or music.