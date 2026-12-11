# P1-S08 — Video projects: sequences, tracks, clips

> Phase 1 · First slices · Video slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S05](P1-S05-compositor-and-frames.md) |
| Needed by | [P1-S10](P1-S10-sequence-render.md) and every timeline sprint after it |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [image editor](../../ideas/image-editor/IDEA.md), [frames and layout](../../ideas/frames/IDEA.md) |
| Size | M |

## Goal

A video project has a sequence with tracks and clips. An image document can be put on the timeline whole or unpacked into its layers, and the picture at any time can be drawn. Only stills are on the timeline so far; video clips join in [P1-S10](P1-S10-sequence-render.md).

## Scope

### Sequences and tracks

1. `bananas init <name> --kind video --format 9:16` creates a video project with a first sequence.
2. One JSON file per sequence in `sequences/`: an id, a name, a size, a frame rate, its tracks and their clips.
3. Sizes: 1080 × 1920, 1080 × 1080, 1920 × 1080. Frame rate: 24 pictures per second by default, or 25, 30 or 60. The default is confirmed against what [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) found the video models deliver.
4. Tracks are ordered, and higher tracks draw on top of lower ones. Visual tracks are untyped: any visual track accepts image, video and graphics clips. Audio tracks are a second group.
5. `track add`, `track remove` and `track move`.

### Clips

6. A clip has an id, a name, a kind, a track, a start and a length in ticks, a source, a start point inside the source, and, if it is visual, a frame.
7. The clip has a kind, the track does not. The kinds are image, video, graphics and audio. Video, graphics and audio clips are accepted into the file here and get their behaviour in later sprints.
8. Like a layer, a clip carries its list of takes from the start, with one entry.
9. `clip add`, `clip move`, `clip trim`, `clip split` and `clip remove`. Each is undoable.
10. `frame set` and `frame show` work on clips as they do on layers. A new clip's frame covers the canvas of the sequence and shows its picture whole.

### Images on the timeline

11. In a video project every image is an image document. `clip add <image> --at <time> --for <length>` puts a document on a track as one clip, shown flattened.
12. A document placed as one clip has one frame for the whole document. Its layers keep their own frames inside it. This is the one place where a frame holds other frames (Q37).
13. `clip unpack <clip>` replaces that clip with one clip per layer, each on its own track in stack order, each taking over the frame of its layer.
14. The clips point at the document or at one of its layers. Nothing is copied (Q28). An edit to the document shows on the timeline the next time it is drawn.

### Seeing

15. `timeline show [--sequence <name>]` reads the timeline: tracks, clips, times, sources and frames. As JSON for programs and as a compact text table for agents.
16. `snapshot --sequence <name> --at <time>` draws the sequence at one moment. With stills only, this needs nothing beyond [P1-S05](P1-S05-compositor-and-frames.md).

### Project kinds

17. Sequence, track and clip commands refuse in an image project with the stable error from [P1-S01](P1-S01-core-skeleton.md).

## Commands

| Command | Does |
|---|---|
| `init <name> --kind video --format 9:16\|1:1\|16:9 [--fps]` | A video project with a first sequence |
| `track add\|remove\|move` | Manage tracks |
| `clip add <source> --at <time> --for <length> [--track]` | Puts an image document, a layer or an asset on a track |
| `clip move\|trim\|split\|remove <clip>` | Edit clips |
| `clip unpack <clip>` | Turns a document clip into one clip per layer |
| `timeline show` | Reads the timeline |
| `snapshot --sequence <name> --at <time>` | A small picture of the sequence at one moment |

## Not in this sprint

- Video clips that play: [P1-S09](P1-S09-video-in-the-engine.md) and [P1-S10](P1-S10-sequence-render.md).
- Several sequences and duplicating one into another format: [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md).
- Markers, ripple delete, mute, lock and hide per track: [P3-S08](../phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) and [P3-S09](../phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md).
- Keyframes on frames: [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md).
- Audio of any kind: [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md).

## Done when

- [ ] A video project is created with a sequence in each of the three formats.
- [ ] An image document placed on the timeline appears in `snapshot` at the right time and not before or after.
- [ ] After `clip unpack`, the snapshot is the same picture as before.
- [ ] Editing a layer of the document with `image edit` changes the next snapshot of the sequence, with no further command.
- [ ] A clip moved, trimmed and split comes back exactly with three undos.
- [ ] `timeline show` lists everything needed to rebuild the timeline by hand.
- [ ] `clip add` in an image project fails with its stable error.

## Tests

- Snapshot tests of the sequence file after each command.
- Golden frames of a sequence with stacked image clips, before and after unpacking.
- A test that stacking order follows track order.

## Open points

- **Q28, proposed, confirmed here:** a clip is linked to its image document, not a copy of it.
- **Q37, proposed, confirmed here in its small form:** frames inside a frame exist only for a document placed as one clip.
- **From [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md):** the frame rate default.
- **To settle here:** whether an unpacked clip can be packed again. Proposed: no command for it; `undo` covers the common case.

## Risks

- **Linked clips and undo.** An edit in the document changes what a clip shows without touching the sequence file. Undo must still bring the picture back, which it does, because the edit itself is in the history. The test above checks it.
