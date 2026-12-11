# P9-S01 — Portability groundwork and the working format

> Phase 9 · Windows and Linux · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md), with the traits of [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) and [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| Needed by | [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) |
| Components | [Project core](../../ideas/project-core/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md), [CLI and MCP](../../ideas/cli-and-mcp/TECH.md), [AI providers](../../ideas/ai-providers/TECH.md) |
| Size | L |

## Goal

The workspace builds and its tests pass on Linux and on Windows. Everything that does not touch video works there from the CLI and through MCP, which means the whole image side. A spike decides the transparent working format for platforms without Apple's frameworks, and with it the rule by which a project moves between platforms.

## Scope

### Building on three platforms

1. CI gains a Linux and a Windows runner. Build, unit tests and lints run on all three for every change, and a red build on any of them blocks merging.
2. Everything that calls an Apple framework sits behind the traits made for it and is compiled only on macOS. Where a trait has no implementation yet on a platform, the command that needs it fails with one stable error code, "not available on this platform", and names the feature.
3. A table in the core lists every platform-bound feature with its state per platform. `doctor`, the guide and the error message all read from it.
4. Minimum systems are proposed and written down: Windows 11 on x64, and a current Linux on x64 with a working Vulkan driver. ARM builds of either are left until someone asks.

### Files and processes

5. An audit of everything the core does with the file system, with a test for each point:
   - path separators, and paths stored in project files always with forward slashes and always relative;
   - names that differ only in case, which are two files on Linux and one elsewhere;
   - names Windows reserves or refuses, and its limit on path length;
   - the form of accented characters in file names, which macOS stores differently from the others;
   - writing a file by replacing it in one step, which behaves differently on Windows while another process has the file open;
   - line endings in the text files of a project, fixed to one form.
6. A project folder copied from one platform to another opens without a repair step. A test project is carried through all three in CI.
7. The lock file of [P1-S01](../phase-1-first-slices/P1-S01-core-skeleton.md) works on all three, including the case where the process that held it has died.
8. The detached worker that carries on a job after the CLI has exited ([P1-S02](../phase-1-first-slices/P1-S02-assets-jobs-costs.md)) is started in the way each platform needs, survives the closing of the terminal, and can be cancelled.
9. Watching the project folder through `notify` ([P3-S01](../phase-3-desktop-app/P3-S01-app-shell.md)) is checked on each platform: that a change by the CLI reaches a watcher, and how long it takes.
10. Places for settings, caches and downloaded helpers follow each platform's convention.

### Keys

11. `keys set` stores a key in the credential store of the system: Windows Credential Manager, and the Secret Service on Linux.
12. On a Linux machine without such a service, which is the usual case on a server, keys come from environment variables only. The product writes no key into a plain file, and `keys set` says so and names the variable.

### Compositor and graphics

13. The compositor runs through `wgpu` on Direct3D 12 and on Vulkan. The golden frames of the image side are run on both.
14. Small differences between GPU back ends are expected. A tolerance is fixed by measurement, per test class, and is no wider than the one between the compositor and Chromium from [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md). A difference beyond it is a bug.
15. CI has no GPU. The tests run on a software renderer there, and a run on real hardware of each platform is part of the release checklist.
16. Graphics capture uses headless Chromium at the pinned version on all three. `doctor --fix` fetches it for the platform.
17. Fonts differ between systems. A graphic that names a system font gives another picture elsewhere, so the capture warns when a graphic uses a font that is not in the project or the brand kit, on every platform.

### The image side, end to end

18. The image slice of [P1-S06](../phase-1-first-slices/P1-S06-vector-layer-and-export.md) runs on Linux and on Windows from the CLI, and through MCP as in [P1-S07](../phase-1-first-slices/P1-S07-mcp-server.md), against recorded answers and once against the live API.
19. The commands of [P2-S02](../phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) to [P2-S07](../phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) and [P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md) pass their tests on all three. Subject selection by a click is the exception: it needs Apple Vision and reports "not available on this platform" until [P9-S03](P9-S03-matting-and-apple-only-features.md).
20. The CLI is built as a download for Linux and for Windows. It is not announced yet.

### Spike: a transparent working format everywhere

21. The question: in which format are transparent clips kept on platforms that cannot use Apple's encoder and decoder? The working format on macOS is HEVC with alpha.
22. Candidates are measured on the same test clips as in [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md): HEVC with alpha where a platform can read it at all, VP9 with alpha, ProRes 4444, a lossless codec with alpha, and any newer codec with alpha that the tools support by then.
23. For each: whether it can be decoded and encoded with what may be shipped under rule 6 of the plan, how exact the alpha is, how fast a clip scrubs, how fast it encodes, how large it is, and whether hardware helps.
24. The spike also decides the route for all decoding and encoding in [P9-S02](P9-S02-video-engine-on-linux-and-windows.md): ffmpeg libraries in an LGPL build linked into the product, the helper program only, or the platform's own APIs. TECH.md names the first and the last; the media engine documents rejected linking for macOS and say to look again here.
25. It decides the rule for moving a project between platforms, between three options:
    - one working format on every platform, which changes macOS too;
    - every platform reads all the formats and writes the one it encodes best;
    - working files are converted once when a project arrives from another platform, as a job, from the files that are there.
26. The result is written into the ideas documents, and [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) is corrected by it before it starts.

## Commands

No new commands. `doctor` reports the platform and the state of each platform-bound feature. `keys set` uses the store of the system.

## Not in this sprint

- Video on Linux and Windows: [P9-S02](P9-S02-video-engine-on-linux-and-windows.md).
- Matting and subject selection there: [P9-S03](P9-S03-matting-and-apple-only-features.md).
- The app there: [P9-S04](P9-S04-the-app-on-windows-and-linux.md).

## Done when

- [ ] CI is green on three platforms.
- [ ] The image slice runs from the CLI and through MCP on Linux and on Windows.
- [ ] The image-side golden frames pass on all three within the stated tolerance.
- [ ] A project made on a Mac is opened on Linux and on Windows, changed there, and opened on the Mac again.
- [ ] A job started without `--wait` finishes after the terminal is closed, on each platform.
- [ ] A key is stored and read on Windows and on a Linux desktop; on a Linux server the product says to use the variable.
- [ ] The spike's report names the working format, the route for decoding and encoding, and the rule for moving projects.
- [ ] A command that needs an Apple framework fails with the one error code and names the feature.

## Tests

- The file-system audit as tests that run on all three platforms.
- The carried project: written on one platform in CI, stored as an artefact, opened on the other two.
- The image-side golden frames on each GPU back end and on the software renderer.

## Open points

- **Decided:** macOS first, the core kept portable (IDEA.md, section 3).
- **Proposed in the ideas documents:** `wgpu` already runs on the other platforms; decode and encode move to ffmpeg libraries or the platform's own APIs; graphics capture already uses headless Chromium; the traits are where these plug in.
- **Proposed by this plan:** the CLI and the image side first; the table of platform-bound features; keys from the environment where no store exists; the three options for moving projects.
- **Facts to check first:** which systems can decode HEVC with alpha outside Apple's frameworks; which codecs with alpha the LGPL build of ffmpeg decodes and encodes; which browser engine plays which transparent format, which matters again for the app in [P9-S04](P9-S04-the-app-on-windows-and-linux.md); how `notify` behaves on each platform and on network drives.

## Risks

- **Apple code outside the traits.** Three phases of work on one platform leave calls in places nobody planned. The first build on Linux finds them. Each is moved behind a trait, not worked around with a condition at the place of the call.
- **A working format per platform.** If no single format fits, projects carry files another platform cannot read, and option three becomes necessary, with its conversion job. That costs time on first opening, and the product says so before it starts.
