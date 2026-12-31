# Live Wallpaper 0.91.10 – Playback Performance Improvements

This release reduces resource usage during normal wallpaper playback while preserving video quality, smooth motion and the existing startup experience.

## Performance improvements

- Reduced extra NVIDIA NVDEC decoder buffers from six to two for cached videos.
- Disabled unnecessary mpv on-screen controls for cached videos.
- Disabled unused keyboard and mouse input handling for cached videos.
- Suppressed unnecessary on-screen messages for cached videos.

## Performance comparison

Tests ran on Linux Mint Cinnamon with an NVIDIA GeForce RTX 3060, playing a locally cached 3840 × 2026 video at 60 FPS.

| Metric | Previous version | 0.91.10 |
|---|---:|---:|
| CPU usage, single core | 15.71% | 14.44% |
| System memory (PSS) | 409 MiB | 403 MiB |
| Video memory (VRAM) | 1,096 MiB | 952 MiB |
| Video decoder utilization | 16% | 16% |
| Frame rate | 60 FPS | 60 FPS |

**Video memory consumption decreased by 144 MiB (13.1%).**

The CPU figures compare one baseline sample with the average of three short samples after the update. Results may vary depending on hardware, video format and system workload.

## Preserved functionality

- Original video resolution and frame rate.
- NVIDIA hardware decoding.
- Existing image scaling and rendering filters.
- Audio playback and volume controls.
- Hidden video initialization to prevent black screens during login.
- Existing preferences, downloaded videos and favorites.

## Installation improvements

- Updated the installation script.
- Included all required application source files.
- Updated the installation documentation.

## Compatibility

- Linux Mint Cinnamon
- X11
- Python 3 and GTK 3
- mpv and xwinwrap

## Testing

No dropped frames were observed during the final playback tests. Additional rendering and audio optimizations were evaluated and excluded to prioritize playback stability and image quality.

---

**Existing users can upgrade while retaining their current settings.**
