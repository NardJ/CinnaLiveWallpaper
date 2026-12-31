# Live Wallpaper v91.9 — Consolidated GitHub release

This release consolidates the full v91.9 application with its **Download Manager**, **Fast Applet Startup** and **Seamless Login** hotfixes. Users do not need to apply earlier hotfix ZIPs.

## Included improvements

- Manage downloaded video copies individually, with an explicit Remove all command.
- Store playback mode, quality and maximum eligible download duration per favorite.
- Display known video durations and cache successful metadata lookups.
- Avoid synchronous Python status queries during Cinnamon applet construction; query live status when the panel menu opens.
- When automatic login playback is enabled, settle X11 for six seconds, start xwinwrap invisible, then reveal the verified video window once MPV initializes output. Preserve the native Cinnamon poster during the transition.
- Leave manual playback, MPV decode and existing downloads/preferences untouched.

**Verified by the user:** the login transition from native poster to video works without a black flash on Linux Mint Cinnamon (X11) using an NVIDIA GPU.

**Install:** extract the ZIP and run `bash install.sh`. The existing configuration, favorites, videos, posters, Cinnamon applet placement and autostart preference are retained. The installer stores timestamped source backups under `~/.local/share/live-wallpaper-backups/`.

**Notes:** This X11 implementation is not compatible with Wayland. The 6-second login settle is intentionally retained for reliability. New graphics driver installations may require a reboot.
