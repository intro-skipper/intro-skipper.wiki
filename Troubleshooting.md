#### Scheduled tasks fail instantly
- Verify that Intro Skipper can detect ffmpeg with Chromaprint
    - Dashboard -> Plugins -> Intro Skipper -> Support Bundle Info
- Verify that ffmpeg is installed and detected by jellyfin
    - Dashboard -> Playback -> FFmpeg path
- Verify that Chromaprint is enabled in ffmpeg (`--enable-chromaprint`)

#### Skip button is not visible
- Verify you have successfully completed the scheduled task at least once
- Clear your browser or client cache and reload the Jellyfin server webpage
- Fix any permission mismatches between the web folder and Jellyfin server

    - **Official Jellyfin Docker:** The container is being run as a non-root user while having been built as a root user, causing the web files to be owned by root. To solve this, you can remove any lines like `User: 1000:1000`, etc. from the Jellyfin Docker Compose file.

    - **LinuxServer Docker Container:** Set an environment variable `DOCKER_MODS=ghcr.io/intro-skipper/intro-skipper-docker-mod` to ensure the permissions are set correctly for the skip button:
    
        ```yaml
        services:
          jellyfin:
            image: lscr.io/linuxserver/jellyfin:latest
            container_name: jellyfin
            environment:
              - PUID=1000
              - PGID=1000
              - TZ=Etc/UTC
              - DOCKER_MODS=ghcr.io/intro-skipper/intro-skipper-docker-mod
        ```

    - **Hotio Docker Container:** For the Hotio Docker Container, you can find the detailed solution to permission issues in the linked GitHub discussion: [Hotio Docker Container Issue Solution](https://github.com/intro-skipper/intro-skipper/issues/198#issuecomment-2169737803).

    - **Ubuntu/Debian:**
      Run the following command to fix the permissions on `index.html`:
      
        ```sh
        sudo dpkg-statoverride --update --add jellyfin root 0644 /usr/share/jellyfin/web/index.html
        ```
      Note: This is a persistent change that will also be applied to Jellyfin updates.

    - **Windows:** Locate `index.html` in `C:\Program Files\Jellyfin\Server\jellyfin-web` and add or modify your user in the folder permissions to have Full Control. After making this change, restart Jellyfin.

    - **NixOS:** Please refer to the [official NixOS wiki](https://wiki.nixos.org/wiki/Jellyfin#Intro_Skipper_plugin)

    * <b>Install from distro repositories -</b> the jellyfin-server will execute as `jellyfin` user while the web files will be owned by `root`, `www-data`, etc. This can <i>likely</i> be fixed by adding the `jellyfin` user (or whichever user executes the jellyfin server) to the same group that owns the jellyfin-web folders. **You should only do this if they are owned by a group other than root**.

- The official Android app requires using the default web player to display a button and may require clearing the app cache after installing the plugin or enabling the button. Auto skip is supported by the web and internal players. External player support may vary and cannot be addressed through the plugin.

- The official Android **TV** app does not support the skip button. For this app, you will need to use the autoskip option. Please note that there is currently an [issue](https://github.com/intro-skipper/intro-skipper/issues/168) with autoskip not working because the client never receives a seek command from Jellyfin.