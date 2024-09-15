## Analysis
*These are the basic options for how intros / credits skipping should be handled*

#### Automatic Intro Scan
*Automatically scans newly added media to detect intros individually or by season*
#### Automatic Credits Scan
*Automatically scans newly added media to detect credits individually or by season*
#### Season 0
*Allows specials to be included or excluded from the analysis of show intros*
#### Parallelism
*Calculates the number of parallel (same time) analysis procedures to execute*
#### Library Filtering
*Allows selecting the specific libraries that will be analyzed by the plugin*

#### Audio Percentage
*The relative amount of audio in a show that should be analyzed*  
*In a 10 minute show, 10% would analyze the first minute*
#### Max Analysis Length
*The maximum amount of time from the start of a show to analyze*  
*Setting a value of 5 will analyze the first 5 minutes of the show*
#### Min Intro Length
*The minimum length of video necessary to be considered an intro*
#### Max Intro Length
*The maximum length before a video is no longer considered an intro* 
#### Min Credit Length
*The minimum length of video necessary to be considered credits*
#### Max Credit Length
*The maximum length before a video is no longer considered credits* 

### EDL Files
*Files used by some media players to determine skipped sections during playback*

### Silence Detection

### Process Configuration
#### Chromaprint Analysis
*Disabling this option skips chromaprint analysis and will not generate any fingerprint files*  
*This option should only be used for debugging or on systems where chromaprint is not possible*
#### Cache Fingerprints
*Disabling this option will not read from or write to the cache until this option is enabled*  
*This option should only be used for debugging or on systems where caching is not possible*
#### ffmpeg Priority
#### ffmpeg Threads
