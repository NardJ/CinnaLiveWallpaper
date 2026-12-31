# Live Wallpaper for Linux Mint Cinnamon

A configurable **video wallpaper** for **Linux Mint Cinnamon on X11**, with an integrated Cinnamon panel applet, a favorites library, optional offline downloads, and a static poster frame for the native desktop background.

The app runs video behind the desktop icons using **MPV and xwinwrap**. It is designed to work alongside **Nemo Desktop**: Live Wallpaper marks its wallpaper window so Nemo can continue managing desktop icons and the right-click menu.

**Release:** v91.9 + **Fast Applet Startup** + **Seamless Login**. This archive is the **complete source distribution** for new installations and existing installations. It contains the settings program, Nemo integration, login helper, Cinnamon panel applet, installer, icons and dependency setup scripts. No previously published ZIP is required.

**Faster Cinnamon login:** the panel applet no longer launches a synchronous Python status process when Cinnamon initializes; its menu still refreshes the status when opened. On the tested Linux Mint desktop the applet loaded in **7–29 ms**, versus **hundreds of milliseconds** before the hotfix. Results vary by system.

**Seamless video startup:** with **Start last video on login** enabled, the application waits for Cinnamon and Nemo, gives the X11 desktop an additional **6 seconds** to settle, starts the video surface invisible and reveals it only once MPV video output is initialized. This prevents the black flash between the saved poster and the video. The user confirmed the transition works on Linux Mint Cinnamon / NVIDIA X11. Interactive **Apply** and `--restore` remain immediate and unchanged.

## Features

- **Stream favorites:** save, rename, select and remove video URLs; see which favorite is playing.
- **Playback preferences per favorite:** internet streaming or a one-time download, preferred stream quality, and maximum allowed download duration.
- **Looping downloaded video:** when a video fits within the configured maximum length, the **entire** file is saved and looped. The maximum length is an eligibility limit; it does not trim the video.
- **Download quality choices:** 720p, 1080p, 1440p or Best, subject to availability from the source.
- **Video duration:** display local file durations and cached online metadata in the Favorites list. Missing online durations may stay unknown if the service blocks metadata access.
- **Preview and poster:** show a preview and optionally sync the static Cinnamon wallpaper to the selected stream's first frame.
- **Playback controls:** optional audio, volume, brightness, contrast, aspect/fit controls, fullscreen behavior, hardware decoding and YouTube browser-cookie access.
- **Login startup:** optionally restore the last playing video after Cinnamon/Nemo are ready, without briefly showing a black video overlay (X11 only).
- **Cinnamon panel integration:** use the applet to open settings and stop the video without replacing Nemo Desktop.
- **Offline download management:** keep multiple saved resolutions, inspect them individually, remove selected copies, or explicitly **Remove all**.

## Manage downloads (v91.9)

In **Settings → Playback → Download short video once**, the line **Saved** reports the **number of locally stored video copies** and the **total disk space consumed by the download cache**. This includes all saved resolutions, not only the active favorite. Cache size can also include the small metadata files and any incomplete download data.

Choose **Remove downloads** to open the manager. Each row represents an individual cache entry, with:

| Column | Meaning |
| --- | --- |
| Video | Favorite name, or the title from stored metadata |
| Quality | The saved quality preference when identifiable; otherwise source/file information or *Unknown* |
| Duration | Duration known from local metadata or `ffprobe`; `—` when unavailable |
| Size | Disk space used by this cached copy and its metadata |
| Status | Saved or incomplete download |

Select any rows using their checkboxes and choose **Remove selected**. The separate **Remove all** button clears the complete download cache. **Both actions ask for confirmation**. If the selection includes the currently playing downloaded video, the manager warns that playback will be stopped before deletion. Removing a downloaded copy **does not remove its favorite or URL**. Downloads are never removed merely because you change stream quality: older resolutions remain available until you delete them.

Downloads are stored at:

```text
~/.local/share/live-wallpaper/videos/
```

Each video URL / quality combination has its own hashed directory. A missing favorite does not automatically delete the corresponding download. The manager includes orphaned cached entries, although their original quality may be unknown if the sidecar metadata is missing.

## Requirements

- Linux Mint Cinnamon on **X11** (the X11 wallpaper-window technique is not intended for Wayland sessions).
- Python 3 and PyGObject/GTK 3 (`python3-gi`, `gir1.2-gtk-3.0`).
- `mpv`, `xwinwrap`, and `ffmpeg`/`ffprobe`.
- `yt-dlp` for downloading hosted videos or extracting metadata; a compatible JavaScript runtime such as Deno may be required by some websites.
- A Cinnamon/Nemo desktop and a working graphics driver; NVIDIA driver changes can require a **reboot** before MPV GPU rendering works again.

YouTube and other hosting sites can restrict or block downloads. Live Wallpaper does not guarantee access or circumvent site permissions. Only download media you are allowed to use.

## Install from this complete GitHub release

Unzip the release and run its installer under the target user's desktop account:

```bash
unzip -o live-wallpaper-v91.9-github-seamless-complete.zip
cd LiveWallpaper-v91.9-GitHub
bash install.sh
```

The installer checks dependencies with `setup-dependencies.sh` (this may use `apt` and download user-local tools). If all dependencies are already present and you do not want that step, run `LW_SKIP_DEPENDENCIES=1 bash install.sh` instead.

For **existing installations**, the installer makes timestamped backups of application source, the applet and launcher, without deleting favorites, cache or configuration. It does **not** forcibly stop MPV, restart Cinnamon, or overwrite your current XDG startup preference. New applet code is loaded after the **next login/reboot**. The Settings Python application is updated immediately for subsequent launches. Close any open Settings window before installing.

For this consolidated release, always prefer `install.sh`. The legacy `upgrade-ui.sh` updates the Settings program only; it does **not** install the fast applet or the seamless-login visibility helper.

After installation, look for Live Wallpaper in the Cinnamon panel or launch `~/.local/bin/live-wallpaper --show`. If the panel icon was not already added, add the **Live Wallpaper** applet through Cinnamon's Applets settings. No changes to Nemo's desktop icon management are needed.

## Typical use

1. Open Live Wallpaper Settings from the Cinnamon panel applet.
2. Paste a URL into **Add favorite URL** and add it to Favorites.
3. Select the favorite and choose **Stream from internet** or **Download short video once**.
4. For download mode, choose a preferred quality and a maximum video duration (1–60 minutes).
5. Click **Apply**. The selected favorite and its Playback settings are saved; any necessary new download is attempted.
6. Use **Remove downloads** to selectively free disk space without losing favorites.

**Note:** the duration limit is not a cut-off. A 12-minute video with a 15-minute limit downloads its full 12 minutes and loops after the end. Changing only the maximum limit does not cause a fully downloaded video to be downloaded again.

## Troubleshooting

Diagnostics:

```bash
~/.local/bin/live-wallpaper --diagnostics
```

Inspect running players and the stream log:

```bash
pgrep -af 'xwinwrap|mpv'
tail -n 40 ~/.config/live-wallpaper/stream.log
```

Stop Live Wallpaper and reveal the regular Cinnamon wallpaper:

```bash
~/.local/bin/live-wallpaper --stop
```

If videos turn black **immediately after a graphics-driver update**, reboot before changing MPV settings. A running older NVIDIA kernel module can conflict with newly installed OpenGL/EGL/Vulkan libraries. A black desktop does not necessarily mean a video file or favorite was deleted.

### Login poster-to-video transition

Enable **Start last video on login** in Advanced settings to start the saved video after Cinnamon and Nemo are ready. The login helper waits an additional **six seconds** for the X11 compositor to settle, then launches the xwinwrap surface with zero opacity and reveals that same verified window after MPV reports initialized video output. The static Cinnamon poster remains visible during preparation. This logic applies **only to login autostart**; the Apply button and manual restore are not delayed.

Check the login log:

```bash
tail -n 25 ~/.config/live-wallpaper/autostart.log
```

A successful first attempt records `Video visible after hidden startup (attempt 1)`. If the window cannot be verified/revealed, the helper cleans up its own failed playback to preserve the static poster instead of leaving an invisible player. The transition relies on X11 compositor support for `_NET_WM_WINDOW_OPACITY` and does not apply to Wayland.

## Application data

| Path | Contents |
| --- | --- |
| `~/LiveWallpaper/` | Installed application and supporting Python files, including `login_wallpaper_visibility.py` |
| `~/.config/live-wallpaper/config.json` | Favorites, playback and other settings |
| `~/.config/live-wallpaper/duration-cache.json` | Cached metadata for online durations |
| `~/.config/live-wallpaper/stream.log` | Player and streaming diagnostics |
| `~/.local/share/live-wallpaper/videos/` | Downloaded video copies and metadata |
| `~/.local/share/live-wallpaper-backups/` | Source backups created during updates |

## Design and safety notes

The full application uses an X11 wallpaper surface behind Nemo's icons. It does not need to disable Nemo Desktop. Applying an unchanged favorite should avoid unnecessary MPV restarts. New downloads do not overwrite or automatically delete earlier saved qualities. The **Remove downloads** dialog only deletes cached video copies after an explicit selection and confirmation; **Remove all** is a distinct, explicitly confirmed action.

This project is maintained as a Linux Mint Cinnamon desktop utility. Hardware rendering, GTK layout, browser access and media-hosting behavior depend on the user's actual desktop environment and should be tested there after updates.

## Release contents and source code

- `live_wallpaper.py`: Settings, favorites, playback, download manager, diagnostics.
- `autostart_restore.py`: login helper, honors **Start last video on login** and performs the six-second X11 settle and seamless restore.
- `login_wallpaper_visibility.py`: verifies the specific xwinwrap/MPV window from this login before revealing it.
- `live-wallpaper@nard/`: Cinnamon applet (fast-start patch), metadata, icon assets.
- `poster_background.py` and `nemo_desktop_bridge.py`: static poster and Nemo compatibility.
- `dependency_support.py`, `setup-dependencies.sh`, `web_capture.py`: supporting utilities.
- `install.sh`, `upgrade-ui.sh`: full installer and historical UI-only updater.
- `tests/`: non-GTK regression tests for Download Manager, applet and seamless-login transition.

The repository should contain these **extracted source files**; the ZIP itself is suitable as a **GitHub Releases asset**. The archive intentionally contains no user settings, favorites, browser cookies, downloaded videos or personal metadata.
