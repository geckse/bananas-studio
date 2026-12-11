# P3-S07 — Playback engine and preview

> Phase 3 · Desktop app · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S01](P3-S01-app-shell.md), and [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md), [P1-S10](../phase-1-first-slices/P1-S10-sequence-render.md) for the engine |
| Needed by | [P3-S08](P3-S08-timeline-drawing-and-handling.md), [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md), [P8-S04](../phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md) |
| Components | [Media engine and export](../../ideas/media-engine/TECH.md), [speech and audio](../../ideas/speech-and-audio/TECH.md), [desktop app](../../ideas/desktop-app/TECH.md) |
| Size | L |

## Goal

A sequence plays in the app, with sound, in step. Until now the engine drew single pictures and rendered files; here it plays in real time. Plain sound comes with it: clips are heard, mixed, and written into exports. The finer audio controls stay in phase 4.

## Scope

### Playback in the core

1. A playback engine in the core, used by the app: play, pause, stop, seek, and play a range in a loop.
2. Shuttle with J, K and L: backwards, stop, forwards, with repeated presses going faster.
3. Stepping one video frame forwards and backwards.
4. The audio clock sets the timing, and the picture follows the sound. When the machine cannot keep up, video frames are dropped and sound is not. This hides small hitches.
5. Pictures are composited at preview size, ahead of the playhead, from the frame cache of [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md). Seeking shows the right video frame at once and fills the cache from there.
6. Baked graphics and scene renders play as the videos they are. A clip that is still baking or rendering shows a placeholder and does not stop playback.

### The preview in the app

7. The preview shows the playing sequence in a `<canvas>`, through the transport chosen in [P3-S01](P3-S01-app-shell.md).
8. Transport controls under the preview: play and pause, step, jump to start and end, loop, and the time as timecode and as a video-frame number.
9. A scrub bar. Dragging it shows the right picture at the pointer without a delay that is felt.
10. Zoom of the preview: fit, 100%, and a size setting for speed against sharpness.
11. A small readout for dropped video frames, off by default.

### Plain sound

12. Audio clips work: an audio file is imported, placed on an audio track, moved, trimmed and split like any clip.
13. Sound that belongs to a video clip, whether uploaded or returned by a video model, plays with it. It can be detached into an audio clip of its own that stays linked in time.
14. Decoding through AVFoundation. Mixing in Rust: the tracks are summed at their plain level, resampled with `rubato` where sample rates differ.
15. Playback through `cpal`.
16. Track mute works for audio tracks here. Volume, fades and solo come in [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md).
17. Waveforms: peak files are computed on import and kept in `cache/`, ready for the timeline to draw.

### Sound in exports

18. `render` now writes sound: AAC in MP4 and MOV, and Opus in WebM through the `ffmpeg` helper. The presets of [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) become "H.264 MP4 with AAC" as decided.
19. A sequence without any sound gets a silent track or none, by preset.
20. Sound and picture are in step in the file, to the sample.

### Commands

21. Audio clips use the clip commands that exist. `clip detach-audio <clip>` and `asset import` for audio files are the additions.
22. Playback itself has no CLI command. Live preview is the one thing only the app does.

## Commands

| Command | Does |
|---|---|
| `asset import <audio file>` | Imports sound, with its peak file |
| `clip add <audio asset> --at <time> [--track]` | Places an audio clip |
| `clip detach-audio <clip>` | Makes the sound of a video clip a linked audio clip |
| `render …` | Now writes sound |

## Not in this sprint

- Volume with keyframes, fades, solo, music lowered under speech, loudness on export: [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md) and [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md).
- Sound at changed speed: [P3-S11](P3-S11-editing-speed-and-transitions.md).
- The timeline that shows the waveforms: [P3-S08](P3-S08-timeline-drawing-and-handling.md).
- Long footage. Playback here is for short clips held in memory; proxies and streamed decoding come in [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md).
- A native Metal layer for full-resolution preview. Not planned, unless spike 4 in [P3-S01](P3-S01-app-shell.md) fails; see the [plan overview](../README.md#what-became-of-the-later-items).

## Done when

- [ ] A twenty-second sequence with four visual tracks, a transparent clip, a baked graphic and two audio tracks plays without dropped video frames at preview size on the reference Mac.
- [ ] Picture and sound stay in step over five minutes of looping, checked with a test clip that flashes and clicks together.
- [ ] Scrubbing shows the right video frame under the pointer.
- [ ] J, K and L behave as in other editors.
- [ ] A rendered MP4 has sound, in step with the picture.
- [ ] A video generated with sound is heard, and its sound can be detached.
- [ ] While a graphic is baking, the rest of the sequence plays.

## Tests

- The flash-and-click clip, played and rendered, with the offset measured.
- A benchmark sequence whose dropped-frame count is recorded on each run.
- A render test that reads the sound back and compares it with the source.

## Open points

- **Proposed in the ideas documents, built here:** `cpal` with the audio clock as master; the mixer in Rust; `rubato`; peak files.
- **Placed here by this plan:** plain sound. The build order puts audio basics in stage 4; a timeline cannot be judged without sound, so the plain path comes now and the controls stay where they were decided.
- **From [P3-S01](P3-S01-app-shell.md):** the transport and the preview size that plays smoothly.

## Risks

- **This is the hard part of an editor.** Playback, sync and caching are hard before any AI. If the own engine stalls here, [media engine TECH](../../ideas/media-engine/TECH.md) names what to look at again: GStreamer Editing Services, or AVFoundation's composition engine at the price of portability.
- **Preview and export disagree.** They cannot, as long as both use the one compositor. The comparison test of [P1-S10](../phase-1-first-slices/P1-S10-sequence-render.md) is run again here on a playing sequence.
