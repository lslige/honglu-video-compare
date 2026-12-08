# Video Compare · Synchronized video workspace

[简体中文](README.md) · [English](README.en.md)

**One screen. Every detail in view.**

Video Compare is a free tool for reviewing videos on a shared timeline. Step through frames, compare two versions with a wipe, or highlight differences when checking edits, subtitles, and visual changes.

Videos are processed in your browser on your own device and are not uploaded to a server. No account is required. An official offline package is also available.

[Open Video Compare](https://lslige.github.io/video-sync-compare/) · [Download the offline package](https://github.com/lslige/video-sync-compare/releases/latest)

## Features

- **Synchronized viewing**: load 2–4 videos with shared playback controls. Layout adapts to video count, aspect ratios, and window width.
- **Three comparison modes**: view videos separately, drag a wipe divider between two sources, or highlight their RGB differences.
- **Frame stepping and offsets**: choose 1, 5, 10, or 30 frames per step; the default is 5. Drag the ruler or enter a frame offset to adjust one video independently.
- **Loops and bookmarks**: repeat the nearby 5 seconds with one click or choose your own range. Save the current position and add notes later.
- **Exports at a shared moment**: download a PNG contact sheet that preserves each video's aspect ratio, or export offsets, frame rates, loops, and bookmarks as JSON.
- **Audio, themes, and languages**: choose which video to listen to, switch between paper white and neutral charcoal, and use one of 11 interface languages.
- **Resume a comparison**: keep history in your local browser. Restoring it may require selecting the original files again or granting file access.

## Getting started

1. Open the [web app](https://lslige.github.io/video-sync-compare/), select your videos, or drag files into the window.
2. Press Play. If you need to align sources, adjust the offset below the relevant video; the other sources keep their offsets.
3. Choose a comparison mode, or use loops, bookmarks, and exports to inspect details.

For offline use, download the [latest release](https://github.com/lslige/video-sync-compare/releases/latest), extract the entire package, and open `index.html` in Chrome. Keep its `assets` directory and license files alongside it.

Keyboard shortcuts:

| Action | Shortcut |
| --- | --- |
| Play / pause | Space |
| Step back / forward one frame | ← / → |
| Jump back / forward one second | Shift + ← / → |
| Bookmark the current position | M |

## Privacy and compatibility

Videos, offsets, bookmarks, and history are processed or stored locally. The application does not upload videos. Opening the web app initially requires downloading its page resources; the official offline package runs without an internet connection.

The latest Chrome is recommended. Format support depends on your browser and device's decoding capabilities. Multiple 4K streams, high bitrates, and complex codecs may still be limited by your hardware.

Difference highlighting shows RGB differences; it is not a video-quality score. Browser time-based seeking cannot guarantee mathematically identical frame positions across codecs or variable-frame-rate sources. Importing exported JSON parameters is not currently supported.

## License and free use

Video Compare is **free-to-use proprietary software; its application development source is private**. This repository contains official browser runtime files, documentation, and release packages under the [Video Compare Free Use License](LICENSE).

Personal, educational, and internal organizational use, including internal commercial use, are permitted. Written permission from the author is required to reuse application source, publish modified software, run mirror websites or white-label services, or embed the software in another product. These software redistribution restrictions do not apply to your own videos, screenshots, or exported data.

Third-party fonts retain their original licenses; see [Third-party notices](THIRD_PARTY_NOTICES.md). The ability to inspect frontend runtime files in a browser is not an open-source grant.

## Feedback

Report problems or suggest improvements through [Issues](https://github.com/lslige/video-sync-compare/issues). Include your browser version, reproduction steps, and video specifications. Please avoid attaching private source media.

## Acknowledgments

Interaction references: [Vivict](https://github.com/vivictorg/vivict), [video-compare](https://github.com/pixop/video-compare), [video-compare-player](https://github.com/renningg/video-compare-player), and [Kinovea](https://github.com/Kinovea/Kinovea). The interface uses Instrument Sans.

Copyright © 2026 [lslige](https://github.com/lslige). All rights reserved.
