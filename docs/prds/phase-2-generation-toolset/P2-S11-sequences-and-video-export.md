# P2-S11 — Sequences per format and video export

> Phase 2 · Full generation toolset · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S08](P2-S08-frames-and-keyframes.md), [P2-S09](P2-S09-video-generation-toolset.md), and [P2-S07](P2-S07-image-export-and-labelling.md) for labelling |
| Needed by | [P2-S16](P2-S16-guide-and-agent-tasks.md), [P3-S14](../phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md), [P8-S03](../phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [media engine and export](../../ideas/media-engine/TECH.md), [transparency](../../ideas/transparency/IDEA.md) |
| Size | L |

## Goal

One project delivers several formats. Each output format is its own sequence, sharing the project's assets, and each can be exported through a preset. Transparent video can be exported for the web and for other editors, and an export that contains generated material is labelled. This closes the video side of phase 2: the product ad runs from the command line to a 9:16 and a 1:1 file.

## Scope

### Sequences per format

1. A project holds several sequences. `sequence new --format 9:16|1:1|16:9 [--fps]`, `sequence list`, `sequence show`, `sequence rename`, `sequence remove`.
2. `sequence duplicate <sequence> --format <format>` copies a sequence into another format. Sequences share the project's assets, elements and graphics. Later timing changes in one do not carry over to the other.
3. In the copy, frames given in percent keep their meaning. Frames given in pixels are converted to percent on the way, and the command reports which were.
4. Graphics clips are baked again at the new size from the same code.
5. Every command that takes a sequence falls back to the only sequence when there is one, and asks for `--sequence` when there are several.

### Fitting a picture to another shape

6. After duplication a full-canvas background no longer fills the canvas. The command reports each clip that leaves empty space and names the two ways out: `object-fit: cover`, which crops, or widening.
7. `image widen <image> --shape <shape>` asks Nano Banana 3 to extend a picture for another shape. It is built only if [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) found a way that works; the model's pages promise adapting an image to other shapes and document no way of widening one. If it was not found, the row stays in the parity table as "not available" and cropping is the answer.

### Export presets

Presets are per format, not per platform.

8. `render --preset vertical|square|horizontal` writes H.264 in an MP4 at the sequence's size. The preset is checked against the sequence's format, and a mismatch is an error.
9. `--codec hevc` writes HEVC in the same container.
10. `--preset transparent` writes HEVC with alpha in a MOV. `--codec prores4444` writes ProRes 4444 for other editors.
11. `--preset transparent-web` writes WebM with VP9 and alpha through the `ffmpeg` helper.
12. `--preset still --at <time>` writes one video frame as a PNG.
13. `render --list-presets` shows them.
14. The files have no sound until [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md) adds the AAC track.

### Import to match

15. `asset import` accepts everything the export writes: HEVC with alpha, ProRes 4444 and WebM with alpha, each converted to the working format.
16. A folder or a numbered run of PNGs is imported as one transparent clip, with `--fps`.

### AI labelling

17. When a sequence contains generated material, the export carries the IPTC digital-source-type mark in its metadata, worked out from the origin records as in [P2-S07](P2-S07-image-export-and-labelling.md).
18. `--report` writes the JSON file that lists the generated assets and the models used.

### The product ad

19. A script runs the product ad of the timeline's example flows from the CLI, against recorded answers: product photos as an element, a scene generated around the product, split into background, product and props, the background animated, the product kept sharp with a scale keyframe, a headline that animates in, exported in 9:16 and 1:1.

## Commands

| Command | Does |
|---|---|
| `sequence new\|list\|show\|rename\|remove` | Manage sequences |
| `sequence duplicate <sequence> --format <format>` | Another format from an existing sequence |
| `image widen <image> --shape <shape>` | Extends a picture for another shape, if the model can |
| `render [--sequence] --preset <name> [--codec] [--range] [--report] -o <file>` | Exports through a preset |
| `render --list-presets` | Lists the presets |
| `asset import <folder of PNGs> --fps <n>` | Imports a PNG sequence |

## Not in this sprint

- Sound in exports: [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md). Loudness: [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md).
- Signed content credentials. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Hand-off to other editors as OpenTimelineIO or Final Cut XML. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Layouts that describe each format differently: [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md).
- The export dialog: [P3-S14](../phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md).

## Done when

- [ ] A 9:16 sequence duplicated to 1:1 has every clip in the same relative place, and the report names what needs attention.
- [ ] Each preset writes a file that opens in the player it is meant for: MP4 in QuickTime, the transparent MOV in QuickTime with its alpha, WebM in Chrome with its alpha, ProRes 4444 in an editor.
- [ ] A transparent export imported again and laid over a background matches the original composite.
- [ ] A PNG sequence imports as one clip at the right length.
- [ ] An export with generated material carries the mark, and the report lists the models.
- [ ] The product ad script passes and writes two files.

## Tests

- Round-trip tests for each transparent format.
- Golden frames of a duplicated sequence in each format.
- A metadata test for the mark in MP4 and MOV.
- The product ad as an end-to-end test.

## Open points

- **Q10, decided 2026-12-11:** one sequence per format, sharing the project's assets.
- **Decided (delegated):** presets per format; labelling and the report.
- **Placed here by this plan:** the export presets and transparent export, which the ideas documents give no stage.
- **Facts to check here:** where the IPTC mark goes in MP4 and MOV metadata, and which platforms read it; whether VP9 with alpha through `ffmpeg` keeps clean edges from premultiplied sources.

## Risks

- **Duplication is a fork.** After duplicating, the two sequences drift apart with every edit. That is decided, and the command says so when it runs. The cheap habit is to duplicate late.
