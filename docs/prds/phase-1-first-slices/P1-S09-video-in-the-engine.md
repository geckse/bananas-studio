# P1-S09 — Video in the engine: import, working format, decode, encode

> Phase 1 · First slices · Video slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S02](P1-S02-assets-jobs-costs.md), and the findings of [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) |
| Needed by | [P1-S10](P1-S10-sequence-render.md), [P1-S11](P1-S11-higgsfield-and-animate.md), [P1-S13](P1-S13-graphics-over-time.md) |
| Components | [Media engine and export](../../ideas/media-engine/TECH.md), [transparency](../../ideas/transparency/IDEA.md) |
| Size | L |

## Goal

Any short video that enters a project is turned into one known working format, and the engine can fetch any video frame of it as a GPU texture. The engine can also write that format. Everything that later produces video (generation, graphics, matting, scenes) lands in this one format.

## Scope

### Decode

1. Decoding through AVFoundation and VideoToolbox, reached from Rust with the `objc2` framework crates, with hardware acceleration.
2. HEVC and HEVC with alpha are decoded. A decoded video frame becomes a `wgpu` texture by the route [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) found best.
3. Any video frame can be fetched by its time, forwards or backwards. The frame returned is the one that belongs to that time, never a neighbour.
4. Decoded frames of short clips are kept in memory at preview size, in a cache with a size limit. Generated clips are only seconds long, so this is cheap.

### Encode

5. Encoding through AVAssetWriter: HEVC and HEVC with alpha here. H.264 for delivery comes with the render in [P1-S10](P1-S10-sequence-render.md).
6. Encoding runs as a job with progress and can be cancelled.

### The working format

7. On import, every video is converted to the working format: HEVC (with alpha where the source has it), a constant frame rate, a short keyframe interval as measured in [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md), in standard dynamic range.
8. A source with a variable frame rate comes out constant.
9. The working-format file is the asset. Its origin record names what it was converted from.
10. Stills stay PNG.

### Import

11. `asset import <file>` now accepts video. The file is inspected with `ffprobe`, converted as a job, and stored.
12. Formats Apple's frameworks do not read go through the `ffmpeg` helper first. `ffmpeg` and `ffprobe` are separate helper programs in an LGPL build. In this sprint they are found on the machine or downloaded at a pinned version; bundling them comes in [P2-S17](../phase-2-generation-toolset/P2-S17-setup-sample-distribution.md).
13. Import of a transparent source (HEVC with alpha, ProRes 4444) keeps its transparency.

### Threads

14. Decode, conversion and encode run on dedicated threads and talk to the waiting side through channels.

## Commands

| Command | Does |
|---|---|
| `asset import <file>` | Now also converts a video to the working format |
| `asset show <asset>` | Now also reports length, frame rate, size and whether it has alpha |

## Not in this sprint

- Video clips drawn in a sequence, and rendering to a file: [P1-S10](P1-S10-sequence-render.md).
- Long footage: proxy files, streamed decoding, linking in place of copying: [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md). Until then, importing a long file works but is slow and memory-hungry, and a warning says so.
- Transparent WebM, ProRes export, PNG sequences as import: [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md).
- Sound. An imported video's sound is kept in the file and ignored until [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md).

## Done when

- [ ] A phone clip with a variable frame rate, a ProRes 4444 clip with alpha and an H.264 MP4 each import and come out in the working format.
- [ ] For a clip with burnt-in frame numbers, every video frame asked for by time is the right one, forwards and backwards.
- [ ] A transparent clip keeps clean edges through import and decode.
- [ ] Fetching a video frame out of order takes no longer than [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) measured.
- [ ] An import can be cancelled and leaves nothing behind.
- [ ] The cache stays under its limit when many clips are read.

## Tests

- A set of small test clips, one per case above, checked in.
- A test that reads every video frame of a numbered clip in random order and compares the number.
- A round-trip test of colour and alpha, taken over from [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md).

## Open points

- **Decided in [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md), used here:** the transparent working format and the keyframe interval.
- **Proposed in the ideas documents, built here:** convert on import, the in-memory frame cache for short clips, `ffmpeg` as a helper program.
- **To settle here:** whether the untouched original is kept beside the working-format file. Proposed: kept for uploads until `clean` ([P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md)) is asked to remove it, and not kept for generated clips, since the provider's file adds nothing.

## Risks

- **Hand-written bindings.** If [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) showed gaps in the `objc2` crates, the missing calls are written here. The size of this sprint depends on that report.
