# Accessible Video Editor

A video editor built for screen reader users. Every action works with a keyboard shortcut, and every action is spoken through a status line. It runs in the browser (Chrome or Edge) on a computer, and it can be installed as an app from the browser (Install app / Add to home screen) on a computer or a phone.

**Use it here:** https://kirantavare.github.io/video-editor/

## What it can do

- Add video, photo and audio files; photos become a slideshow with a per-photo duration
- Cut, trim and split clips; reorder and remove clips on the timeline
- Undo (Ctrl+Z) and redo (Ctrl+Y)
- Per-clip speed (0.25x-4x), volume, rotate (90/180/270) and horizontal flip
- Text overlays: text, size, position, colour, start and end time
- Crossfade transitions between clips; video fades from/to black; audio fades in/out
- Background music with its own volume; original sound volume and mute
- Fit (black bars) or Fill (crop) mode for mixed portrait and landscape clips
- Aspect ratio: auto, 16:9, 9:16 or 1:1; quality: 480p, 720p or 1080p
- Save the project to a file and open it again later (media files link back by name)
- Export to MP4 and download

## Privacy

All processing happens on your own computer. Your media files are never uploaded anywhere. The first export downloads the editing engine (about 30 MB) once; after that it is cached.

## Keyboard shortcuts

Press `?` in the app for the full list. Highlights: A add media, T timeline, C clip settings, P play/pause, B set start, E set end, S split, R rotate, F flip, U mute, M music, X export, D download, Ctrl+Z undo, Ctrl+Y redo.

## Technical notes

- Single-page app: `index.html`, no build step
- Video processing: [ffmpeg.wasm](https://ffmpegwasm.netlify.app/) 0.12 (single-thread core, so no special headers are needed), loaded from the jsDelivr CDN at export time
- Installable as a PWA (`manifest.json` + `sw.js`); the app shell works offline, the engine loads from the CDN cache
- `ffmpeg.js` and `814.ffmpeg.js` are the ffmpeg.wasm 0.12.10 UMD wrapper, hosted locally so its worker loads same-origin
