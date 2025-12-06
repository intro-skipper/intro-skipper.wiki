### Step 1: Install the plugin

*Note: Installing [TheTVDB](https://github.com/jellyfin/jellyfin-plugin-tvdb) from the default plugin catalog is highly recommended to provide unique identification of series, seasons, and individual episodes.*

1. Add this plugin repository to your server:

In Jellyfin, go to http://localhost:8096/web/#/dashboard/plugins/repositories and add
```
https://intro-skipper.org/manifest.json
```
*If the Jellyfin server is not on your network, replace `localhost` with the server URL*

2. Install the Intro Skipper plugin from the `Intro-Skipper` section
3. Restart Jellyfin
### Step 2: Verify the plugin
4. Go to Dashboard -> Scheduled Tasks -> Click the play button for analysis (detection)
5. OPTIONAL: Enable an automatic or button skipping setting
    - See [Jellyfin Skip Options](https://github.com/intro-skipper/intro-skipper/wiki/Jellyfin-Skip-Options)
6. After a season has completed analyzing, play an episode(s)
    1. Status is logged before analyzing each season / movie
7. If you are sure a button was enabled, but it does not appear:
    1. Press CTRL (Win) / CMD (Mac) and F5 to reload cache
    2. Open Dashboard and force a segment database refresh
        1. Navigate to the `Scheduled Tasks`
        2. Scroll down to the `Library` section
        3. Run the `Media Segment Scan` task
8. Confirm that timestamps were saved during analysis
    1. Open the Intro Skipper plugin settings
    2. Scroll to Edit Timestamps & Fingerprints
    3. Select the show, season, and episodes