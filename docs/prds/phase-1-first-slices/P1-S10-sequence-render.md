# P1-S10 — Sequences over time: snapshot, contact sheet, render

> Phase 1 · First slices · Video slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S08](P1-S08-video-project-model.md), [P1-S09](P1-S09-video-in-the-engine.md) |
| Needed by | [P1-S11](P1-S11-higgsfield-and-animate.md), [P1-S13](P1-S13-graphics-over-time.md), [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Components | [Media engine and export](../../ideas/media-engine/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [CLI and MCP](../../ideas/cli-and-mcp/TECH.md) |
| Size | M |

## Goal

Video clips sit on the timeline and are drawn by the same compositor as stills. A sequence can be looked at as a single picture or a contact sheet, and rendered to an MP4. From here on an agent can see what a sequence does over time.

## Scope

### Video clips in the compositor

1. A video clip on a track is drawn into its frame like any other clip. For each video frame of the sequence, the compositor asks each clip for the source frame that belongs to that time.
2. Material that does not match the sequence is fitted into its frame, shown whole by default. A different frame rate is matched by repeating or dropping video frames.
3. A clip can start inside its source and be shorter than it. A clip longer than its source holds the last video frame and is flagged in `timeline show`.
4. Transparent video is stacked with premultiplied alpha, with clean edges.

### Seeing

5. `snapshot --sequence <name> --at <time>` now draws video clips too.
6. `snapshot --sequence <name> --sheet [--every <time> | --count <n>]` writes a contact sheet: several moments of the sequence in one picture, each with its time written under it.
7. Both are small JPEGs by default and come back as image results over MCP.

### Render

8. `render --sequence <name> -o <file.mp4>` renders the whole sequence at its own size and frame rate to H.264 in an MP4, through AVAssetWriter.
9. Render is a job: it reports progress, can be cancelled, and can be waited for.
10. Rendering reads full-quality assets, never the preview-size cache.
11. The same sequence rendered twice gives the same pictures.
12. `--range <from>..<to>` renders a part.
13. Render does not change the project and is not recorded for undo.
14. The file has no sound in this phase.

### One compositor

15. Snapshot, contact sheet and render use the same code and differ only in size. This is checked by comparing a snapshot, scaled up, with the matching video frame of the render.

## Commands

| Command | Does |
|---|---|
| `clip add <asset> --at <time> [--for <length>] [--from <time>]` | Now also places a video asset |
| `snapshot --sequence <name> --at <time>` | One picture of the sequence |
| `snapshot --sequence <name> --sheet` | A contact sheet over time |
| `render --sequence <name> -o <file> [--range]` | Renders the sequence to an MP4 |

## Not in this sprint

- Export presets, HEVC delivery, transparent export, AI labelling and the export report: [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md).
- Sound in the render: [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md).
- Speed, reverse, looping: [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md) (loop) and [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md).
- Playing a sequence live: [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md).

## Done when

- [ ] A sequence with a still background, a transparent video clip above it and a second video clip in another shape renders to an MP4 that plays in QuickTime.
- [ ] Every video frame of the render shows the right source frame, checked with clips that have burnt-in numbers.
- [ ] A 30-per-second clip in a 24-per-second sequence plays at the right speed.
- [ ] A snapshot at a given time matches that video frame of the render.
- [ ] Two renders of the same sequence are identical picture by picture.
- [ ] A render can be cancelled half way and leaves no broken file.

## Tests

- Golden frames taken from a rendered test sequence at fixed times.
- The frame-number test of [P1-S09](P1-S09-video-in-the-engine.md), now through the whole compositor.
- A comparison of snapshot and render.

## Open points

- **Proposed in the ideas documents, built here:** one compositor for preview, export and the frames an agent looks at; fitting and frame-rate matching without an extra processing step.
- **To settle here:** render speed. The first measurement of pictures per second at 1080 × 1920 is written down, as the baseline for later work.

## Risks

- **Frame exactness at clip edges.** Off-by-one errors where a clip starts, ends or meets another are the classic fault of a timeline engine. Ticks and the numbered test clips exist to catch them here.
