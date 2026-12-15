# Honglu Video Compare · Synchronized multi-video comparison

[简体中文](README.md) · [English](README.en.md)

By Honglu · [Creator website](https://honglu-mengyi-ai.pages.dev/)

**One screen. Every detail in view.**

Honglu Video Compare is a free tool for reviewing videos on a shared timeline. Step through frames, compare two versions with a wipe, or highlight differences when checking edits, subtitles, and visual changes.

Videos are processed in your browser on your own device and are not uploaded to a server. No account is required. An official offline package is also available.

[Open Honglu Video Compare](https://lslige.github.io/honglu-video-compare/) · [Download the offline package](https://github.com/lslige/honglu-video-compare/releases/latest)

## Features

- **Synchronized viewing**: load 2–4 videos with shared playback controls. Layout adapts to video count, aspect ratios, and window width.
- **Single-video playback**: click a video to play or pause it alone while the others stay paused. Audio follows automatically. The bottom play button restores synchronized playback without changing saved offsets.
- **Three comparison modes**: view videos separately, drag a wipe divider between two sources, or highlight their RGB differences.
- **Frame stepping and offsets**: choose 1, 5, 10, or 30 frames per step; the default is 5. Drag the ruler or use the pencil button to enter a frame offset. The ruler, input, and reset controls share one row, leaving more space for the video.
- **Loops and bookmarks**: repeat the nearby 5 seconds with one click or choose your own range. Save the current position and add notes later.
- **Screenshots at a shared moment**: copy the image directly or download a PNG contact sheet that preserves each video's aspect ratio, with file names and a master-time header. Press Esc to close the preview.
- **Audio, themes, and languages**: choose which video to listen to, switch between paper white and neutral charcoal, and use one of 11 interface languages.
- **Resume a comparison**: keep history in your local browser. Restoring it may require selecting the original files again or granting file access.

## Batch comparison CLI for agents

The web app reviews 2–4 videos together. The `tongping` CLI accepts any number of inputs, compares each alternative against a reference, or pages split images at up to 4 videos per group. It supports multiple timestamps, all three comparison modes, PNG / JSON artifacts, and a batch manifest.

Download `tongping-cli-0.1.2.tgz` from the [official release page](https://github.com/lslige/honglu-video-compare/releases/latest). Node.js 20+ and local Chrome / Chromium are required:

```bash
npm install -g ./tongping-cli-0.1.2.tgz
tongping --help
tongping schema --json
tongping plan --config jobs.json --json
tongping batch --config jobs.json --out ./results --jobs 2 --json
```

With `--json`, stdout contains one JSON object and progress goes to stderr. Concurrency defaults to 1 and accepts 1–4. Videos stay on your device, existing output is never overwritten, and invalid source times or decoding failures are recorded individually. Configuration examples and full instructions are included in the package. Verified on macOS Chrome; Windows/Linux are not yet tested.

## Getting started

1. Open the [web app](https://lslige.github.io/honglu-video-compare/), select your videos, or drag files into the window.
2. Press the bottom Play button to start all videos in sync, or click a video to play it alone. During single-video playback, the timeline and seek controls affect only that video. Press the bottom Play button to return to synchronized playback. Adjust the offset below a video when alignment is needed.
3. Choose a comparison mode, or use loops, bookmarks, and exports to inspect details.

For offline use, download the [latest release](https://github.com/lslige/honglu-video-compare/releases/latest), extract the entire package, and open `index.html` in Chrome. Keep its `assets` directory and license files alongside it.

Keyboard shortcuts:

| Action | Shortcut |
| --- | --- |
| Play / pause | Space |
| Play / pause one video | Click the video, or press Enter / Space while its frame is focused |
| Jump back / forward 5 seconds | ← / → |
| Jump back / forward one second | Shift + ← / → |
| Bookmark the current position | M |

## Privacy and compatibility

Videos, offsets, bookmarks, and history are processed or stored locally. The application does not upload videos. Opening the web app initially requires downloading its page resources; the official offline package runs without an internet connection.

The latest Chrome is recommended. Format support depends on your browser and device's decoding capabilities. Multiple 4K streams, high bitrates, and complex codecs may still be limited by your hardware.

Difference highlighting shows RGB differences; it is not a video-quality score. Browser time-based seeking cannot guarantee mathematically identical frame positions across codecs or variable-frame-rate sources. CLI JSON reports record parameters; importing them into the web app is not currently supported.

## License and free use

Honglu Video Compare is **free-to-use proprietary software; its application development source is private**. This repository contains official browser runtime files, documentation, and release packages under the [Honglu Video Compare Free Use License](LICENSE).

Personal, educational, and internal organizational use, including internal commercial use, are permitted. Written permission from the author is required to reuse application source, publish modified software, run mirror websites or white-label services, or embed the software in another product. These software redistribution restrictions do not apply to your own videos, screenshots, or exported data.

Third-party fonts retain their original licenses; see [Third-party notices](THIRD_PARTY_NOTICES.md). The ability to inspect frontend runtime files in a browser is not an open-source grant.

## Feedback

Report problems or suggest improvements through [Issues](https://github.com/lslige/honglu-video-compare/issues). Include your browser version, reproduction steps, and video specifications. Please avoid attaching private source media.

## Acknowledgments

Interaction references: [Vivict](https://github.com/vivictorg/vivict), [video-compare](https://github.com/pixop/video-compare), [video-compare-player](https://github.com/renningg/video-compare-player), and [Kinovea](https://github.com/Kinovea/Kinovea). The interface uses Instrument Sans.

Copyright © 2026 [Honglu (lslige)](https://github.com/lslige). All rights reserved.
