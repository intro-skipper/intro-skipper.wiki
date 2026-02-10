These are **optional** suggestions to improve your experience with Intro Skipper

### Kodi Segments

[Install the EDL plugin](https://github.com/intro-skipper/intro-skipper/wiki/Tips-and-Tricks) to convert segments and use Kodi in *native mode*

## Obsolete tips and tricks

<details>
<summary>Incompatible with current Jellyfin versions</summary>

### Clean up credits UI

**This tip is automated and no longer necessary after 10.10.1**

*Removes a conflicting popup to skip based on remaining time*

- Open the “Settings” page under the “User” heading
- Select “Playback” and disable “Show next video info during playback”
  - Don’t forget to save your settings before leaving

*This is a user setting and will need to be enabled for each user*

### Edit individual timestamps

 **This tip has been replaced with Segment Editor after 10.10**

*This allows manually editing the intro / credits timestamp for a single episode*

- Open the series and select the season containing the episode
- Click the 3 dots at the far right of the episode to edit
![3 dot menu](https://github.com/user-attachments/assets/948a1ffa-dc39-4ec1-94ff-de9fc01a0007)
- Select “Edit metadata” from the popup menu that appears
![Edit metadata](https://github.com/user-attachments/assets/b6ab02de-37b8-418e-b621-62ef287c9b50)
- Scroll to the bottom of the page and edit as desired
![Intro Skipper](https://github.com/user-attachments/assets/16f30e01-5eb8-40ef-b22a-3cbc53f22571)
- Don’t forget to save the metadata to apply your changes

### Quick start scan

**This trick is no longer available or necessary after 10.8**

*This is a trick to get intro skipping up and running ASAP*

- In the plugin settings, open the “Process Configuration” section
- Uncheck “Chromaprint analysis” and save your settings
- Open the “Scheduled Tasks” menu and run “Detect Intros”
  - Wait for the task to complete before proceeding
- Return to the plugin settings and enable “Chromaprint analysis”
  - Don’t forget to save your settings before leaving

</details>
