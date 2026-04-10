#### No intros detected or all timestamps 0

- Check if you have timestamps that need to be converted to segments.
- Open the Dashboard (under Administration)
- Select Intro Skipper from the menu or open the plugin settings
- Select the Timestamps tab and expand a few shows

*If you had timestamps, but they are not being skipped, click this Details button*
<details>
<br />

- Open the general tab of Intro Skipper settings
- Enable "Regenerate All Media Segments on Next Run"
- Click the save button in the bottom right
- Open Scheduled Tasks in the Dashboard menu (very bottom)
- Find "Detect and Analyze Media Segments" under Intro Skipper
- Click the play button on the far right of the box
- Wait for the task to complete before verifying the segments
</details>

*If timestamps were missing or unusual / incorrect values, click this Details button*
<details>
<br />

- If the videos contain chapters, try adjusting the regex under "Chapter Detection Options" for the chapter names
- If most videos do not have chapters, enable "Prefer Chromaprint Analysis" in the Analysis tab
- If only specific seasons (or shows) are missing chapters, open the Timestamps tab
  - Select a show and season without chapters
  - Click the manage button in the top right
  - Select the "Chromaprint" option under INTRO
  - Click the "Save Analyzer Overrides" button to save
  - Click the "Scan Season" button to apply the changes
</details>

---

#### SQLite Error

The Plugin Database is broken. Restore it by following these steps:

- Stop Jellyfin
- Go to `config\data\introskipper` in your Jellyfin data folder and delete `introskipper.db`
- Restart Jellyfin
- Open IntroSkipper Settings and enable `Regenerate All Media Segments on Next Run`
- Run the `Detect and Analyze Media Segments` task from Dashboard

---

#### Plugin not shown in Catalog

Make sure to update to the newest minor version for your Jellyfin major version.

The first two numbers are the major version and the third number is the minor version

*Example: Jellyfin 10.9.11 is the newest Jellyfin 10.9*

---

#### Status NotSupported

You have installed a plugin version that doesn't work with your Jellyfin version. For example, you can't use Jellyfin version `10.9` with Intro Skipper version `0.1.18.0`.

---

#### Scheduled tasks fail instantly

- Verify that Intro Skipper can detect ffmpeg with Chromaprint
  - Dashboard -> Plugins -> Intro Skipper -> Support Bundle Info
- Verify that ffmpeg is installed and detected by jellyfin
  - Dashboard -> Playback -> FFmpeg path
- Verify that Chromaprint is enabled in ffmpeg (`--enable-chromaprint`)

---

#### Issue with Tizen (but not browser)

Try updating to a newer Tizen build using <https://github.com/jeppevinkel/jellyfin-tizen-builds>

---

## Obsolete troubleshooting

<details>
<summary>Incompatible with current Jellyfin versions</summary>

#### Two buttons in Jellyfin Media Player

Update to the lastest version of Jellyfin Media Player.

#### Skip button is not visible

- Verify you have successfully completed the scheduled task at least once
- Clear your browser or client cache and reload the Jellyfin server webpage
- Try the steps listed in the [verification](https://github.com/intro-skipper/intro-skipper/wiki/Installation#step-2-verify-the-plugin) section of the main install guide

<ul>

#### Official Jellyfin Docker

<details>
<br />

The container is being run as a non-root user while having been built as a root user, causing the web files to be owned by root. To solve this, you can remove any lines like `User: 1000:1000`, etc. from the Jellyfin Docker Compose file.
</details>

#### LinuxServer Docker Container

<details>
<br />

Set an environment variable `DOCKER_MODS=ghcr.io/intro-skipper/intro-skipper-docker-mod` to ensure the permissions are set correctly for the skip button:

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

</details>

#### Unraid

<details>
<br />

Run the following command, replacing <container_name> with the name of your container, and then restart the container:

```sh
sudo docker exec -d <container_name> chmod 666 /usr/share/jellyfin/web/index.html
```

</details>

#### Proxmox

<details>
<br />

Run the following command and then restart the container:

```sh
chown jellyfin /usr/share/jellyfin/web/index.html
```

</details>

#### Hotio Docker Container

<details>
<br />

Temporary Fix (After Each Update):

Run the following command, replacing <container_name> with the name of your container, and then restart the container:

```sh
docker exec -d <container_name> chown hotio /usr/share/jellyfin/web/index.html
```

Once completed, restart the container.

Permanent Fix (Using Docker Compose):

Open your docker-compose.yml file.
Under the section for your Jellyfin container, add the following line:

```sh
command: chown hotio /usr/share/jellyfin/web/index.html
```

Save your changes and restart the container.

See the [Hotio Docker Container Issue](https://github.com/intro-skipper/intro-skipper/issues/198#issuecomment-2169737803) for more details.
</details>

#### Ubuntu/Debian

<details>
<br />

Run the following command to fix the permissions on `index.html`:

```sh
sudo dpkg-statoverride --update --add jellyfin root 0644 /usr/share/jellyfin/web/index.html
```

Note: This is a persistent change that will also be applied to Jellyfin updates.
</details>

#### Windows

<details>
<br />

Locate `index.html` in `C:\Program Files\Jellyfin\Server\jellyfin-web` and add or modify your user in the folder permissions to have Full Control. After making this change, restart Jellyfin.
</details>

#### NixOS

<details>
<br />

Please refer to the [official NixOS wiki](https://wiki.nixos.org/wiki/Jellyfin#Intro_Skipper_plugin)
</details>

#### Install from distro repositories

<details>
<br />

The jellyfin-server will execute as `jellyfin` user while the web files will be owned by `root`, `www-data`, etc. This can <i>likely</i> be fixed by adding the `jellyfin` user (or whichever user executes the jellyfin server) to the same group that owns the jellyfin-web folders. **You should only do this if they are owned by a group other than root**.
</details>

#### Official Android app

<details>
<br />

The [Android TV client](https://github.com/jellyfin/jellyfin-android) currently requires using the default web player to display any button in any Jellyfin version.

For Jellyfin 10.9 and older servers, this may require clearing app cache after installing the plugin or enabling the injected button. Alternatively, you may enable automatic skipping for the client or the entire server. External player support may vary and cannot be addressed through the plugin.
</details>

#### Official Android TV app

<details>
<br />

The [Android TV client](https://github.com/jellyfin/jellyfin-androidtv/releases) supports the skip button for Jellyfin 10.10+.

For Jellyfin 10.9 servers, you may either install [our modified client](https://github.com/intro-skipper/jellyfin-androidtv/releases) or enable automatic skipping for the client or the entire server.
</details>

#### Tizen TV

<details>
<br />

**Requires a TV released in 2019 or later.**

*Note: The `-intros` version is no longer compatible with Intro Skipper for Jellyfin 10.10+*

Install the latest `10.10.z` release from <https://github.com/jeppevinkel/jellyfin-tizen-builds>
</details>
</ul>

#### Auto skip is not working

As of Jellyfin 10.10, auto skip is a client setting. See [Jellyfin Skip Options](https://github.com/intro-skipper/intro-skipper/wiki/Jellyfin-Skip-Options).

Server-side auto skip (and the 10.9 or below skip button) won't work if you can't see these buttons in the dashboard for your client. See [Issue 168](https://github.com/intro-skipper/intro-skipper/issues/168).

![Player Bar](https://github.com/user-attachments/assets/9ad5d2c4-38cb-425b-a5b2-5d0e4148629b)

Clients known to not support auto skipping include Kodi, Roku, and some third-party iOS clients. These clients may still support alternative skip methods.

</details>
