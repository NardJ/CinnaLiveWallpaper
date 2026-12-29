# Live Wallpaper for Linux Mint Cinnamon

A configurable **video wallpaper** for **Linux Mint Cinnamon on X11**, with an integrated Cinnamon panel applet, a favorites library, optional offline downloads, and a static poster frame for the native desktop background.

The app runs video behind the desktop icons using **MPV and xwinwrap**. It is designed to work alongside **Nemo Desktop**: Live Wallpaper marks its wallpaper window so Nemo can continue managing desktop icons and the right-click menu.

> **Current UI release: v91.9.** The accompanying ZIP is a **safe UI-only update for an existing v91.8 installation**, not a standalone first-time installer. A complete installation also requires the supporting files, Cinnamon applet and launch script from the main project distribution.

## Features

- **Stream favorites:** save, rename, select and remove video URLs; see which favorite is playing.
- **Playback preferences per favorite:** internet streaming or a one-time download, preferred stream quality, and maximum allowed download duration.
- **Looping downloaded video:** when a video fits within the configured maximum length, the **entire** file is saved and looped. The maximum length is an eligibility limit; it does not trim the video.
- **Download quality choices:** 720p, 1080p, 1440p or Best, subject to availability from the source.
- **Video duration:** display local file durations and cached online metadata in the Favorites list. Missing online durations may stay unknown if the service blocks metadata access.
- **Preview and poster:** show a preview and optionally sync the static Cinnamon wallpaper to the selected stream's first frame.
- **Playback controls:** optional audio, volume, brightness, contrast, aspect/fit controls, fullscreen behavior, hardware decoding and YouTube browser-cookie access.
- **Login startup:** optionally restore the last playing video on login.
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

## Installation and updates

**Existing v91.8 installation → v91.9:** close the Settings window; the currently playing video can stay running.

```bash
cd ~/Downloads
unzip -o live-wallpaper-v91.9-download-manager.zip
cd LiveWallpaper-v91.9-download-manager
bash upgrade-ui.sh
```

This update verifies the exact source revision and replaces **only** `~/LiveWallpaper/live_wallpaper.py`. A timestamped backup of that file is created under:

```text
~/.local/share/live-wallpaper-backups/ui-v91.9/
```

Existing favorites, settings, videos, Cinnamon applet, login helper and Nemo integration are left alone. If the local source has been modified, the installer refuses to overwrite it.

**Fresh installation:** use the complete project distribution, which includes `install.sh`, `setup-dependencies.sh`, `dependency_support.py`, `poster_background.py`, `nemo_desktop_bridge.py`, and `live-wallpaper@nard/`. Run the full installer from that distribution before applying a version-specific UI-only update. Do not run `upgrade-ui.sh` against an unrelated or older source version.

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

## Application data

| Path | Contents |
| --- | --- |
| `~/LiveWallpaper/` | Installed application and supporting Python files |
| `~/.config/live-wallpaper/config.json` | Favorites, playback and other settings |
| `~/.config/live-wallpaper/duration-cache.json` | Cached metadata for online durations |
| `~/.config/live-wallpaper/stream.log` | Player and streaming diagnostics |
| `~/.local/share/live-wallpaper/videos/` | Downloaded video copies and metadata |
| `~/.local/share/live-wallpaper-backups/` | Source backups created during updates |

## Design and safety notes

The full application uses an X11 wallpaper surface behind Nemo's icons. It does not need to disable Nemo Desktop. Applying an unchanged favorite should avoid unnecessary MPV restarts. New downloads do not overwrite or automatically delete earlier saved qualities. The **Remove downloads** dialog only deletes cached video copies after an explicit selection and confirmation; **Remove all** is a distinct, explicitly confirmed action.

This project is maintained as a Linux Mint Cinnamon desktop utility. Hardware rendering, GTK layout, browser access and media-hosting behavior depend on the user's actual desktop environment and should be tested there after updates.
