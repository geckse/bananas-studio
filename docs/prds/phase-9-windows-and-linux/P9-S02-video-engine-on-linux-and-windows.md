# P9-S02 — Video engine on Linux and Windows

> Phase 9 · Windows and Linux · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P9-S01](P9-S01-portability-and-working-format.md), with the decode and encode traits of [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Needed by | [P9-S03](P9-S03-matting-and-apple-only-features.md) |
| Components | [Media engine and export](../../ideas/media-engine/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/TECH.md), [scenes and directed video](../../ideas/scenes-and-directed-video/TECH.md), [speech and audio](../../ideas/speech-and-audio/TECH.md) |
| Size | L |

## Goal

Video works on Linux and on Windows from the command line: import, the working format, decoding into the compositor, rendering and export, with sound. The video slice, the directed slice and the agent test tasks pass there. No Apple framework is involved, and none of what is shipped breaks the licence rule.

## Scope

### Decoding

1. A second implementation of the decode trait of [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md), on the route the spike in [P9-S01](P9-S01-portability-and-working-format.md) chose.
2. It decodes the working format, the transparent working format and the proxies of [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md), and hands video frames to the compositor in the form the Apple implementation does.
3. Hardware decoding is used where the system offers it and falls back to software without a difference in the picture beyond the tolerance.
4. Seeking lands on the exact video frame. The test of [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) that steps through a clip and compares every picture runs on each platform.
5. Long footage is decoded as a stream and short clips are held in memory, as decided for macOS. The limits are measured again on the reference machines.

### Import

6. `asset import` turns any video into the working format on each platform. Footage with a variable frame rate, with rotation and with unusual pixel formats goes through the same test files as in [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) and [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md).
7. HDR footage is converted to standard dynamic range on import, as on macOS.
8. Transparent sources keep their transparency. If the rule from [P9-S01](P9-S01-portability-and-working-format.md) is conversion on arrival, a project from a Mac is converted here as a job, with progress and an estimate of time and size before it starts.

### Encoding and export

9. A second implementation of the encode trait: the working format, the transparent working format and the delivery formats.
10. Each platform offers the presets of [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) it can write with what may be shipped. `render --list-presets` shows the others as unavailable with the reason.
11. H.264 in an MP4 is what people expect to get. The route to it is checked first on each platform: the system's own encoder, a hardware encoder, or a permissively licensed one. An encoder under the GPL is not shipped.
12. Where a platform has no H.264 encoder that may be used, the `vertical`, `square` and `horizontal` presets write another widely played format there, and the command says which and why. The product does not silently hand over a file other than the one asked for.
13. Transparent export for the web (VP9 with alpha in WebM) and for other editors is offered where its encoder is available.
14. The AI label and the render report of [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) are written on every platform.
15. A file exported on Linux or Windows plays in the players named in [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md), and on a phone.

### Sound

16. The mixer is Rust and already portable. Sound output for playback uses the audio interface of each system; this sprint needs it only for the tests of the playback engine that run without a window.
17. AAC in MP4 and Opus in WebM are written as on macOS. The AAC encoder is one that may be shipped; which, is checked first.
18. The loudness step lands on −14 LUFS on every platform, within the tolerance of [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md).

### Everything that sits on video

19. Colour keying, the editing set of [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) and [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) apart from subject masks, transitions, speed, colour, curves and LUT files, masks and effects are shaders or core code. Their golden frames run on each platform.
20. Graphics over time ([P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md)) are captured and baked into the transparent working format of the platform.
21. Speech: transcription goes to the provider as on macOS; the speech track, cutting by text, captions and ducking are core code. Their tests run on each platform.
22. Generated video arrives from Higgsfield in a delivery format and is imported like any other file.

### Blender

23. Blender is found on Linux and on Windows: in the usual install places, on the `PATH`, and by a setting. A Blender installed through a sandboxed package system may not reach the project folder; `doctor` detects that and says what to do.
24. The scene tests of [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) to [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) run on each platform with the pinned Blender version.

### The slices and the agent tasks

25. The video slice of [P1-S14](../phase-1-first-slices/P1-S14-video-slice-end-to-end.md) runs on Linux and on Windows from the CLI and through MCP.
26. The directed slice of [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) runs on both.
27. The agent test tasks of [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md), and those added since, are run on Linux. A task that needs a feature not yet there is listed as skipped with the reason, and [P9-S03](P9-S03-matting-and-apple-only-features.md) clears the list.

### Golden frames

28. Decoders differ in how they turn stored colour into RGB. The compositor's golden frames use fixed pictures as input wherever a test is not about decoding. Tests that are about decoding compare against the same stored images with a tolerance measured per decoder and written down.
29. Colour is checked end to end: a test clip with known colour patches is imported, rendered and exported on each platform, and the patches are within tolerance in the result.

### Distribution of the CLI

30. The CLI preview for Linux and Windows can be published after this sprint: as an archive on the release page, with the helper programs or libraries it needs and their licence texts.
31. `doctor` on each platform checks the GPU, the decoders and encoders that were found, the headless browser, Blender and the keys, and says what each missing piece means.

## Commands

No new commands. `render --list-presets` shows what the platform can write. `doctor` reports the decoders and encoders found.

## Not in this sprint

- Matting, subject masks and the features that sit on Apple's frameworks: [P9-S03](P9-S03-matting-and-apple-only-features.md). Commands that need them report "not available on this platform".
- The app and playback in a window: [P9-S04](P9-S04-the-app-on-windows-and-linux.md).

## Done when

- [ ] The video slice and the directed slice run from the CLI and through MCP on Linux and on Windows.
- [ ] A transparent clip keeps its transparency through import, composite and export on both.
- [ ] A project with video made on a Mac opens and renders on both, and one made there opens and renders on the Mac.
- [ ] Every preset a platform lists writes a file that plays in the players it is meant for.
- [ ] The colour-patch test passes on three platforms.
- [ ] A half-hour recording imports, makes its proxy and renders on both.
- [ ] Nothing shipped is under a licence that rule 6 of the plan excludes, and the licence texts are in the archive.
- [ ] The agent test tasks pass on Linux, apart from those listed as skipped.

## Tests

- The decode and encode tests of [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) against the second implementation.
- The golden frames of every video feature, on each platform.
- Export tests that open each written file with an independent reader and check size, rate, length, sound and alpha.

## Open points

- **Proposed in the ideas documents:** decode and encode move to ffmpeg libraries or the platform's own APIs, behind the traits; linking the ffmpeg libraries was rejected for macOS and is to be looked at again for Windows and Linux.
- **Decided in [P9-S01](P9-S01-portability-and-working-format.md), used here:** the working format, the route for decoding and encoding, and the rule for moving projects.
- **Proposed by this plan:** presets shown as unavailable with a reason; no silent change of format; the colour-patch test; the CLI preview on both platforms.
- **Facts to check first:** which H.264 and AAC encoders may be shipped or are present on each system; whether hardware decoding can be used through the chosen route on common Linux drivers; which patents apply to the formats written.

## Risks

- **No H.264 on Linux.** A plain Linux system may have no encoder that the product may use. Then the default export there is another format, and the first thing a person notices on Linux is a difference from the Mac. The sprint says so in `doctor` and in the guide, and does not hide it.
- **Colour that differs by platform.** The same clip a shade off on another system would be reported as a bug by anyone who compares. The colour-patch test exists for this and gates the sprint.
