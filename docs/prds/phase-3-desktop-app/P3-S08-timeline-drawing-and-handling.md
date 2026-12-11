# P3-S08 — Timeline I: drawing, tracks, clips, shortcuts

> Phase 3 · Desktop app · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S07](P3-S07-playback-engine.md) |
| Needed by | [P3-S09](P3-S09-timeline-snapping-markers-ai.md), [P3-S10](P3-S10-frames-in-the-app.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [desktop app](../../ideas/desktop-app/TECH.md) |
| Size | L |

## Goal

The timeline is on screen and clips are moved, trimmed and split by hand. It is drawn on a canvas of its own so that hundreds of clips and their waveforms stay smooth. Everything it does is one of the clip and track commands that have existed since phase 1.

## Scope

### Drawing

1. The timeline is drawn with custom Canvas 2D code, not with one web element per clip.
2. Visual tracks on top, audio tracks below. Higher visual tracks draw on top of lower ones in the picture, and the order on screen says so.
3. A clip shows its name, small pictures along its length for visual clips, and its waveform for audio clips, from the peak files of [P3-S07](P3-S07-playback-engine.md).
4. Clip kinds are told apart by colour and a small sign: image, video, graphics, scene, audio.
5. Marks on a clip: out of date, a running job, a draft take, baking, linked to an image document, longer than its source.
6. A time ruler in timecode, the playhead, and zoom from the whole sequence down to single video frames. Zoom follows the pointer; "fit" shows everything.
7. Scrolling in both directions, also while dragging near an edge.
8. It stays smooth with several hundred clips. A benchmark project is kept for this.

### Handling clips

9. Select by click, add to the selection with a modifier, select a range by dragging over empty space.
10. Move by dragging, along the track and to another track. Any visual track accepts any visual clip.
11. Trim by dragging an edge. A clip cannot be trimmed past the ends of its source, except where a still or a loop allows any length.
12. Split at the playhead, by a button and a key.
13. Delete leaves a gap. Ripple delete comes in [P3-S09](P3-S09-timeline-snapping-markers-ai.md).
14. Copy, cut and paste at the playhead; duplicate by dragging with a modifier.
15. Each action calls the matching core command and is one undo step. While dragging, the timeline shows a preview of the result, and the command is sent when the drag ends.

### Tracks

16. Add, remove and reorder tracks. A new track appears by itself when a clip is dragged above the top one.
17. Mute, lock and hide per track, as switches in the track's header. Mute silences an audio track, hide leaves a visual track out of the picture, lock keeps a track's clips from being changed.
18. These three are stored in the sequence through new core commands, so the CLI and agents have them too.

### From the library

19. The media tab of the library lists the project's assets and image documents with small pictures, takes counts and out-of-date marks. Files dropped from the file system are imported.
20. Dragging an item onto the timeline adds a clip where it is dropped.
21. An image document dropped on the timeline arrives as one clip. "Unpack layers" in its right-click menu turns it into one clip per layer.

### Tabs and the inspector

22. One tab per sequence. The preview, the timeline and the inspector follow the active tab.
23. The inspector shows the selected clip: name, kind, source, start and length, and its takes. The frame section arrives in [P3-S10](P3-S10-frames-in-the-app.md).

### Shortcuts

24. The usual ones: space to play and pause, J K L to shuttle, I and O to set an in and an out point, arrow keys to step, undo and redo, delete, split, zoom in and out, and jumping to the previous and next clip edge.
25. A shortcut list is reachable from the help menu.

## Commands

| Command | Does |
|---|---|
| `track mute\|unmute\|lock\|unlock\|hide\|show <track>` | The three switches of a track |

## Not in this sprint

- Snapping, markers and ripple delete: [P3-S09](P3-S09-timeline-snapping-markers-ai.md).
- Handles in the preview and keyframes on the timeline: [P3-S10](P3-S10-frames-in-the-app.md).
- Speed, transitions, colour and masks: [P3-S11](P3-S11-editing-speed-and-transitions.md) and [P3-S12](P3-S12-editing-colour-masks-keying.md).
- The speech track under the audio tracks: [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md).
- Roll, slip and slide edits: [P8-S04](../phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md). Nested sequences are not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Solo: [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md).

## Done when

- [ ] A sequence built by an agent through the CLI appears on the timeline as it should, with every clip in place.
- [ ] A clip moved, trimmed and split by hand gives the same sequence file as the three commands from the CLI would.
- [ ] One drag is one undo step, and undo from a terminal undoes it.
- [ ] A visual clip dragged between two tracks changes the stacking in the preview.
- [ ] A locked track refuses changes, a hidden one is not drawn, a muted one is not heard.
- [ ] The benchmark project with several hundred clips scrolls and zooms smoothly.
- [ ] Every shortcut in the list works.

## Tests

- Interface tests that perform each handling and compare the sequence file with the expected one.
- The benchmark project, with a frame-time measurement of the timeline's drawing.
- A test that a change from the CLI redraws only what changed.

## Open points

- **Q3, decided 2026-12-11:** untyped visual tracks.
- **Decided (delegated):** mute, lock and hide per track; the usual shortcuts.
- **Proposed in the ideas documents, built here:** custom Canvas 2D drawing.
- **To settle here:** what in and out points do before [P3-S09](P3-S09-timeline-snapping-markers-ai.md) and [P3-S14](P3-S14-sequences-export-wrap-up.md) use them. Proposed: they mark a range for playing in a loop now, and for ripple delete and export later.

## Risks

- **A canvas has no accessibility by itself.** A custom-drawn timeline is invisible to screen readers and keyboard users unless that is built. A keyboard path through clips and tracks is part of this sprint; a description for screen readers is noted for [P3-S14](P3-S14-sequences-export-wrap-up.md).
