---
layout: ../../layouts/AfterglowPage.astro
title: Afterglow Support
description: Help for Afterglow, the CRT video player for iPhone and iPad.
---

Afterglow plays the video files on your iPhone and iPad with real-time CRT and scanline effects that make lower-resolution video look better on modern screens. Old TV shows, anime and DVD rips were made for the soft glow of a tube television; Afterglow draws them the way a CRT would, with scanlines, phosphor masks and a gentle glow, live on your device's GPU as the video plays.

There is no account, no ads and no tracking, and Afterglow doesn't connect to the internet. See the [privacy policy](/afterglow/privacy/).

## Adding videos

- **Files app:** open the Files app, go to On My iPhone (or iPad) › Afterglow, and copy or move videos into it. They appear in Afterglow under "On My iPhone" (or "On My iPad").
- **AirDrop:** AirDrop a video file to your iPhone or iPad and choose Afterglow when asked which app to open it with. If a video goes to Photos instead, save it to Files first, then add it as above.
- **From a computer:** connect your device to a Mac and select it in Finder (or use the Apple Devices app on Windows). Under Files, drag videos onto Afterglow.
- **A whole folder:** tap "Add a Folder" to add a folder from iCloud Drive, On My iPhone/iPad, or a USB drive or SSD. Videos play from where they are and nothing is copied.

If your library is empty, "Try a Sample Video" on the start screen plays a short clip included with the app.

## FAQ

### Which formats does Afterglow play?

MKV, MP4, MOV, M4V, WebM, AVI, MPEG-TS, M2TS, WMV, FLV and MPEG files, with hardware-accelerated decoding including 10-bit HEVC. Subtitles: SRT and ASS (shown as plain text), and DVD and Blu-ray picture subtitles. Files with several audio tracks are supported, and your language choice is remembered.

### Why won't an MKV file play?

MKV is a container: it can hold video, audio and subtitles in many different formats. If Afterglow says "Can't Play This Video", the usual reasons are:

- **The file is damaged or incomplete**, for example a download that didn't finish.
- **The video inside is encoded in a format your device can't decode.** The file opens, but the picture can't be shown.

If the video plays but one audio track is marked "(can't play)", choose a different audio track. If the problem continues, please email me the details (see Contact below).

### How do the CRT effects and Adjust controls work?

While a video plays, tap it to show the controls, then tap the effect button at the top right (it shows the current effect's name). Effects are grouped, for example CRT, Signal and Retro Media. In the same menu, "Adjust …" opens sliders for the chosen effect, such as line spacing, mask strength, glow and curvature. "Reset to Preset" puts them back.

Your choice carries on to the next video, or can be remembered separately for each series folder.

### Are there keyboard shortcuts on iPad?

Yes, with a hardware keyboard connected. The full list is in Settings › Keyboard Shortcuts. The main ones while playing:

| Key | Action |
|---|---|
| Space | Play/Pause |
| ← / → | Back / Forward 10 seconds |
| Shift ← / Shift → | Back / Forward 30 seconds |
| [ / ] | Slower / Faster |
| \\ | Normal speed |
| S / Shift S | Next / Previous effect |
| C | Next subtitle track |
| A | Next audio track |
| F | Next picture fit |
| Return | Show/Hide controls |
| P / N | Previous / Next video |
| Esc | Close the player |

In a folder, ⌘F searches.

## Contact

Questions, problems or feedback: **Shamthosh.Developer@outlook.com**

## Open-source components

Afterglow includes the following open-source software. The full licence texts are in the app under Settings › About › Licences.

### Video decoding libraries

These come from the [FFmpegBuild](https://github.com/superuser404notfound/FFmpegBuild) package, version [3.8.0](https://github.com/superuser404notfound/FFmpegBuild/tree/3.8.0), which also contains the patches and build script used to build them.

| Component | Version in the app | Licence | Source |
|---|---|---|---|
| FFmpeg (libavcodec, libavformat, libavutil, libswresample, libswscale, libavfilter) | n8.1.3 | LGPL 2.1 or later | [ffmpeg-8.1.3.tar.xz](https://ffmpeg.org/releases/ffmpeg-8.1.3.tar.xz) · [git tag n8.1.3](https://git.ffmpeg.org/gitweb/ffmpeg.git/tag/refs/tags/n8.1.3) |
| dav1d | 1.5.4 | BSD 2-Clause | [dav1d 1.5.4](https://code.videolan.org/videolan/dav1d/-/tags/1.5.4) |
| libzvbi | 0.2.45 | LGPL 2.0 or later, used under LGPL 2.1 (one file, `ure.c`, under MIT) | [zvbi v0.2.45](https://github.com/zapping-vbi/zvbi/releases/tag/v0.2.45) |
| zimg | 3.0.6 | WTFPL | [zimg release-3.0.6](https://github.com/sekrit-twc/zimg/releases/tag/release-3.0.6) |
| FFmpegBuild package | 3.8.0 | LGPL 2.1 | [FFmpegBuild 3.8.0](https://github.com/superuser404notfound/FFmpegBuild/tree/3.8.0) |

FFmpeg is built as LGPL only (without the GPL or version 3 options), and FFmpeg and libzvbi are used under the [GNU Lesser General Public License, version 2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). They are linked as separate dynamic frameworks.

**Source code on request:** if you would like the source code or build scripts for these components, as used in Afterglow, email me at Shamthosh.Developer@outlook.com and I will send them to you.

### Shaders

Several of Afterglow's effects are hand-ports to Metal of open-source shaders, most of them from the [libretro slang-shaders](https://github.com/libretro/slang-shaders) collection:

- **crt-beans** by Andrew Duffey (MIT)
- **Cathode-Retro** by DeadlyRedCube, as ported to slang by hunterk ([upstream](https://github.com/DeadlyRedCube/Cathode-Retro), MIT)
- **CRT-Yah** by Jezze, based on Hyllian's CRT shader (MIT)
- **VHS and CRT monitor effect** from Godot Shaders (CC0)
- **film noise** by hunterk (public domain)
