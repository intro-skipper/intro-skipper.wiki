### Step 1: Install the plugin

*Note: It is highly recommended you install [TheTVDB](https://github.com/jellyfin/jellyfin-plugin-tvdb) from the default plugin catalog to provide unique identification of series, seasons, and individual episodes.*

1. Add this plugin repository to your server:  
```
https://manifest.intro-skipper.org/manifest.json
```
2. Install the Intro Skipper plugin from the General section
3. Restart Jellyfin
### Step 2: Verify the plugin
4. OPTIONAL (pre 10.10): Enable automatic skipping or skip button
    - 10.10 - See [Jellyfin Skip Options](https://github.com/intro-skipper/intro-skipper/wiki/Jellyfin-Skip-Options)
    - Pre-10.10
        1. Go to Dashboard -> Plugins -> Intro Skipper
        2. Check "Automatically skip intros" or "Show skip intro button" and click Save
5. Go to Dashboard -> Scheduled Tasks -> Click the play button for any one analysis
6. After a season has completed analyzing, play some episodes from it and observe the results
    1. Status updates are logged before analyzing each season of a show