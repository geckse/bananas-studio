# Phase 9 — Windows and Linux

> Comes after the build order of [IDEA.md](../../../IDEA.md), section 7, which ends with stage 6. IDEA.md, section 3, decides "macOS first, core kept portable for Windows/Linux later"; [TECH.md](../../../TECH.md), section 5, names what changes. All phases and sprints: [plan overview](../README.md).

## Goal

The product runs on Windows and on Linux: first the command line and the MCP server, then the app. The core was kept portable from the first sprint on, so this phase replaces the parts that are Apple's and leaves the rest alone.

| Part | On macOS | On Windows and Linux | Sprint |
|---|---|---|---|
| Compositor | `wgpu` on Metal | `wgpu` on Direct3D 12 and Vulkan | [P9-S01](P9-S01-portability-and-working-format.md) |
| Keys | Keychain | The credential store of the system | [P9-S01](P9-S01-portability-and-working-format.md) |
| Transparent working format | HEVC with alpha | Decided by a spike | [P9-S01](P9-S01-portability-and-working-format.md) |
| Decode and encode | AVFoundation and VideoToolbox | ffmpeg libraries or the platform's own APIs | [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) |
| Graphics capture | Headless Chromium | The same | [P9-S01](P9-S01-portability-and-working-format.md) |
| 3D scenes | Blender in the background | The same | [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) |
| Matting and subject masks | Apple Vision | An ONNX model through `ort` | [P9-S03](P9-S03-matting-and-apple-only-features.md) |
| Features on Apple frameworks only | Smooth slow motion and others | Replaced, or absent with a plain note | [P9-S03](P9-S03-matting-and-apple-only-features.md) |
| App shell | Tauri on WKWebView | Tauri on WebView2 and WebKitGTK | [P9-S04](P9-S04-the-app-on-windows-and-linux.md) |

## Why this is in the plan, and why in this order

It is the one "later" item that IDEA.md itself decides on: macOS first, then the others. The product is open source, and the people who would contribute to it and the machines agents run on are often not Macs. An agent on a Linux machine that can make and export images and video through the CLI is useful before any window opens there, which is why the phase ends with the app and does not start with it.

Decided 2026-12-11 on request: what is essential among the "later" items gets a phase with an order. The phase is last because every sprint before it adds something to port, and porting a feature once is cheaper than porting it and then changing it.

## Sprints

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P9-S01](P9-S01-portability-and-working-format.md) | Portability groundwork and the working format | The image side works from CLI and MCP on Linux and Windows; the transparent working format is decided | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md) | L |
| [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) | Video engine on Linux and Windows | The video slice, the directed slice and the agent tasks pass from the CLI | [P9-S01](P9-S01-portability-and-working-format.md) | L |
| [P9-S03](P9-S03-matting-and-apple-only-features.md) | Matting and the Apple-only features elsewhere | Subject cut-out without Apple Vision; every other Apple-only feature replaced or plainly absent | [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) | L |
| [P9-S04](P9-S04-the-app-on-windows-and-linux.md) | The app on Windows and Linux | Installers, updates and the first release on both | [P9-S03](P9-S03-matting-and-apple-only-features.md) | L |

Each sprint builds on the one before it.

## Before it starts

- Version 1.0 is out on macOS. The phase can start any time after that. Features of phases 5 to 8 that exist when a sprint of this phase starts are ported by it; features built afterwards are built for three platforms from the start.
- The traits declared for this purpose are in place: providers in [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), decode and encode in [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md), matting in [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md).
- A Windows machine and a Linux machine are named as reference machines, as the reference Mac is.

## Done when

- The image slice, the video slice and the directed slice run from the CLI and through MCP on Windows and on Linux.
- A project made on one platform opens on the other two, with transparency intact.
- A subject is cut out of a clip without a key colour on all three platforms.
- `doctor` says on each platform which features are there and which are not.
- The app installs, updates and runs the flows done by hand on Windows and on Linux.
- The same golden frames pass on three platforms, within a stated tolerance.

## Release

The CLI for Linux and Windows can be released after [P9-S02](P9-S02-video-engine-on-linux-and-windows.md), as a preview, and after [P9-S03](P9-S03-matting-and-apple-only-features.md) in full. The app is released after [P9-S04](P9-S04-the-app-on-windows-and-linux.md).

## Risks of the phase

- **No transparent working format that fits everywhere.** HEVC with alpha may be readable only on Apple systems. The spike in [P9-S01](P9-S01-portability-and-working-format.md) decides between one format for all platforms and one per platform with conversion, before any video code is ported.
- **Licences of codecs.** The usual H.264 encoder outside Apple's frameworks is under the GPL and cannot be shipped. [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) finds what each platform can encode without it, and the presets say what is available.
- **Licences of models.** Many matting models have weights that may not be used commercially or redistributed. [P9-S03](P9-S03-matting-and-apple-only-features.md) checks code and weights before anything is built on a model.
- **Three platforms to keep green.** From [P9-S01](P9-S01-portability-and-working-format.md) on, every sprint is tested on three systems. CI time and the number of ways a test can fail both rise, and the rule that a red build blocks merging gets more expensive to keep. It is kept.
