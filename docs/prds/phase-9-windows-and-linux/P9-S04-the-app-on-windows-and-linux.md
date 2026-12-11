# P9-S04 — The app on Windows and Linux

> Phase 9 · Windows and Linux · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P9-S03](P9-S03-matting-and-apple-only-features.md), with the app of phases 3 and 4 and the packaging of [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Needed by | nothing in the plan |
| Components | [Desktop app](../../ideas/desktop-app/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md), [frames and layout](../../ideas/frames/TECH.md) |
| Size | L |

## Goal

The desktop app runs on Windows and on Linux, installs like any program there, updates itself, and does by hand what it does on a Mac. With this sprint the product is released on three platforms.

## Scope

### The shell on two more webviews

1. Tauri runs the same interface on WebView2 on Windows and on WebKitGTK on Linux. The interface code stays one code base; a difference is handled in one place and not by a copy.
2. Every screen is gone through on both engines: layout, fonts, scrolling, focus, drag and drop, and text input.
3. The timeline and the image canvas are drawn by the app's own code on a `<canvas>` and are measured again on both: the benchmark project of [P3-S08](../phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) must scroll and zoom smoothly.
4. The oldest version of each webview that is supported is fixed and written down. On Windows the installer brings WebView2 where it is missing. On Linux the package names the WebKitGTK version it needs.
5. Linux is checked on the two common display systems, with fractional scaling.

### Preview and playback

6. The benchmark kept from spike 4 in [P3-S01](../phase-3-desktop-app/P3-S01-app-shell.md) is run on both platforms: frame rate and delay of the preview at 720p and 1080p, over the transport chosen for macOS and over the fallback.
7. The transport is chosen per platform from the measurement. If neither reaches smooth playback at 1080p on a platform, the preview runs at 720p there, and the app says so in its settings.
8. Playback with sound ([P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md)) holds picture and sound together on both. The test that measures the offset runs on each reference machine.
9. Scrubbing, the multicam grid of [P6-S02](../phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) if it exists by then, and the two-up trim view of [P8-S04](../phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md) if it exists by then, are measured in the same way.

### Frames and graphics in a different engine

10. The handles of [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md) carry the frame's CSS and rely on the webview placing a box where the compositor draws the picture. The comparison is run again in WebView2 and in WebKitGTK, for every property the frame accepts.
11. The live view of a graphic ([P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md)) is drawn by the webview, the baked clip by headless Chromium. Where the two differ on a platform, the baked clip is right, and the live view carries a note.
12. Text edited in place ([P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md), [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md)) is checked with the project's fonts on both.

### What belongs to the system

13. Menus, and shortcuts with Ctrl where the Mac uses Cmd. The shortcut table of [P3-S08](../phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) gains a column per platform, and no shortcut collides with one of the system.
14. Opening and saving through the system's dialogs. Dragging files in from the file manager. Double-clicking a project folder's file opens the app.
15. One window per project, through the single-instance plugin and the lock file, as on macOS.
16. "Open in Blender" ([P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md)) starts the Blender that `doctor` found.
17. The key screen stores keys in the credential store of [P9-S01](P9-S01-portability-and-working-format.md). On a Linux desktop without one, it explains the environment variable and offers nothing else.
18. Notifications when a long job ends, through the system's own.

### Features that are not there

19. A button for a feature that is absent on the platform is not shown. Where a person would look for it, such as "smooth" beside the speed control, a short line says it is not available on this system.
20. The first-run screen reads `doctor --json`, as on macOS, and shows the downloads the platform needs: the headless browser and the models of [P9-S03](P9-S03-matting-and-apple-only-features.md), each with its size.

### Packaging

21. Windows: an installer made by Tauri's bundler, signed. The signing certificate is bought in the name the product is published under; the kind of certificate is checked first, because it decides whether Windows warns on the first download.
22. Linux: an AppImage and a `.deb` package. Other package formats are left to people who maintain them.
23. The bundle holds the `bananas` binary, the helper programs or libraries of [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) and all licence texts, as on macOS.
24. The updater of [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md) works on both: the app checks the release page, says what changed and installs on request. Updates are signed. On Linux the `.deb` is updated by the system's package tools and the app only says that a new version exists.
25. The CLI is installed from the app by one action, as on macOS, and is offered by itself through a package source that is usual on each platform. Which ones, is decided here.
26. Releases for all three platforms are built by CI from one tagged commit and attached to the same release.

### Release

27. The hand flows are done on each platform by someone who did not build them: the poster flow of [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md), the product-ad flow of [P3-S14](../phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) and the talking-head flow of [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md).
28. The release checklist of [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md) is worked through again for what is new: licence texts of the libraries and models now shipped or fetched, `PRIVACY.md` with the model downloads and the update check, and no provider logos.
29. The first release on Windows and Linux is marked as a preview until two weeks of reports have been read and the worst are fixed. The mark is then removed in a minor version.
30. `README` and the guide say which platforms are supported, with which minimum systems, and which features are missing where.

## Commands

No new commands.

## Not in this sprint

- A native preview layer behind the webview on any platform. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Flatpak, Snap and the Microsoft Store. A sandbox there has the same trouble with helper programs as the Mac App Store.
- ARM builds for Windows and Linux.

## Done when

- [ ] The app installs from the signed installer on a clean Windows machine, and from the AppImage and the `.deb` on a clean Linux machine.
- [ ] The three hand flows are completed on each platform.
- [ ] A twenty-second sequence with four visual tracks and two audio tracks plays without dropped video frames at preview size on each reference machine, with sound in step.
- [ ] The frame handles sit on the picture in both webviews, for every property.
- [ ] A change made by the CLI appears in the open window on both.
- [ ] The app updates itself from one version to the next on Windows and from an AppImage on Linux.
- [ ] No button leads to "not available on this platform".
- [ ] One tagged commit produces the releases for three platforms.

## Tests

- The interface tests of phase 3 on both webviews in CI, as far as CI can open a window; the rest on the reference machines before a release.
- The preview benchmark and the sound-offset test on each reference machine.
- An install, update and uninstall test per package.

## Open points

- **Decided:** Tauri 2 as the shell; GitHub Releases with signed builds; no telemetry, no account, no server of ours.
- **Proposed by this plan:** the package formats; the preview mark on the first release; hiding absent features in the interface; the transport chosen per platform.
- **Facts to check first:** which webview versions are on the minimum systems and what they lack; whether Tauri's updater covers each package format; what a Windows signing certificate costs and requires; how the preview transport performs in WebView2 and in WebKitGTK; which browser engine plays which transparent format, if the app shows video through the webview anywhere.

## Risks

- **WebKitGTK is the weakest of the three engines.** It is the likeliest place for slow canvas drawing and missing features. If the timeline or the preview cannot be made smooth there, the Linux app ships later than the Windows app, and the CLI and MCP server remain the way to use the product on Linux until then.
- **Signing on Windows.** Without a certificate that Windows trusts, the first download shows a warning that many people will not click through. The cost and the identity it needs are a decision for the person who publishes the product, and it is raised before the sprint starts.
