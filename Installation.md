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


### Code Signing Certificate

The IntroSkipper.dll is signed with the following code signing certificate (since 2026 v1.10.11.13):

```
      S/N: 5D14E786F564C7D4951C2C1A
   Issuer: CN=GlobalSign GCC R45 CodeSigning CA 2020, O=GlobalSign nv-sa, C=BE
  Subject: CN=SignPath Foundation, O=SignPath Foundation, L=Lewes, S=Delaware, C=US
 sha2_fpr: 63:99:AF:53:23:D0:DF:F1:27:93:0B:E5:3B:41:E9:E8:FE:40:86:50:6D:7B:5C:E4:8E:03:28:99:4B:4B:57:8B
 sha1_fpr: 67:4A:71:8C:26:37:40:C6:48:08:21:FC:4B:17:78:E3:E5:65:F8:97
   certid: CBB80DF2827296FFBC6E4B1FF4F45FA11D5B8451.5D14E786F564C7D4951C2C1A
  keygrip: 5FF5E33344CFAB88EF280C816D360403CA302E40
notBefore: 2025-12-22 16:45:49
 notAfter: 2027-09-07 19:23:55
```