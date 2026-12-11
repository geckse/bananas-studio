# P4-S02 — Audio basics: volume, fades, solo, loudness

> Phase 4 · Speech and own footage · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md) |
| Needed by | [P4-S03](P4-S03-speech-track.md), [P4-S05](P4-S05-captions-and-ducking.md), [P6-S01](../phase-6-multicam-and-effects/P6-S01-multicam-sync.md), [P8-S05](../phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) |
| Components | [Speech and audio](../../ideas/speech-and-audio/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | M |

## Goal

Sound can be shaped. Plain sound has played since [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md); this sprint adds the audio basics as decided: volume with keyframes, fades, mute and solo, and a final mix that is brought to the level the large platforms play at.

## Scope

### Volume

1. Every audio clip, and every video clip with sound, has a volume in decibels. `audio volume <clip> <dB>`.
2. Volume can be keyframed: `audio volume <clip> <dB> --at <time> [--over <duration>] [--ease <easing>]`. It uses the easing module of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) and the same two-entry form for `--over`.
3. `audio unkey <clip> --at <time>` removes a keyframe; `audio show <clip>` returns the volume and its keyframes.
4. A track has a volume as well, applied after its clips.

### Fades

5. `audio fade <clip> --in <duration>` and `--out <duration>`. A fade is stored as a property of the clip, not as keyframes, so trimming the clip keeps the fade at its edge.
6. A fade has a curve: linear, or equal power, which is the default.

### Mute and solo

7. Track mute exists since [P3-S08](../phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md). Solo joins it: `track solo <track>`. With any track soloed, only soloed tracks are heard.
8. Solo is a monitoring aid. Whether it affects the export is a setting; by default the export ignores solo and says so when a track is soloed.
9. A single clip can be muted without touching its track.

### The mixer

10. The mixer of [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md) gains clip volume with keyframes, fades, track volume, and a master level. Its order is fixed and written down.
11. Mixing is the same code for playback and export. A test compares the two.
12. Levels are worked out in floating point, so nothing clips before the final stage.

### Loudness

13. On export, the final mix is measured with the `ebur128` crate and brought to −14 LUFS with one gain change. Peaks are kept under −1 dB; where the gain change would push them over, a limiter holds them.
14. `render --loudness <LUFS>` picks another target, and `--loudness off` leaves the mix as it is.
15. The export report says what was measured and what was changed.
16. `audio measure [--sequence]` reports the loudness of a sequence without exporting.

### In the app

17. A volume line across each audio clip on the timeline. Dragging it changes the clip's volume; clicking it with a modifier adds a keyframe, shown and edited like the diamonds of [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md).
18. Fade handles at the corners of each audio clip, dragged inwards.
19. Mute and solo switches in each audio track's header, and a volume control for the track.
20. A level meter for the master output beside the preview, with a mark at the peak limit.
21. Volume, fades and the keyframes of the selected clip in the inspector.

## Commands

| Command | Does |
|---|---|
| `audio volume <clip\|track> <dB> [--at] [--over] [--ease]` | Sets or keyframes a volume |
| `audio fade <clip> [--in <duration>] [--out <duration>] [--curve]` | Fades |
| `audio unkey <clip> --at <time>`, `audio show <clip>` | Remove a keyframe, read the settings |
| `track solo\|unsolo <track>`, `clip mute\|unmute <clip>` | Monitoring |
| `audio measure [--sequence]` | Reports loudness |
| `render … --loudness <LUFS>\|off` | Sets the target of the export |

## Not in this sprint

- Music lowered under speech: [P4-S05](P4-S05-captions-and-ducking.md), since it needs the word timings.
- Equaliser, compressor and noise removal: [P8-S05](../phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md).
- Generated voiceover, music or sound effects. Not chosen; other audio comes from files.

## Done when

- [ ] A music clip fades in over two seconds, drops by 12 dB at a keyframe and fades out, in the preview and in the export alike.
- [ ] Trimming a clip keeps its fade at the new edge.
- [ ] With one track soloed only that track is heard, and the export still holds all of them.
- [ ] An export measures −14 LUFS within a small tolerance, with no peak above −1 dB.
- [ ] A very quiet and a very loud sequence both arrive at the target without clipping.
- [ ] Every one of these works from the CLI before its control exists.

## Tests

- Mixer tests with made-up tones: levels after volume, fades and keyframes are the expected numbers.
- A loudness test on reference material with a known measurement.
- The comparison of playback mix and export mix.

## Open points

- **Decided (delegated):** volume with keyframes, fades, mute and solo; the final mix brought to −14 LUFS on export with peaks under −1 dB.
- **Facts to check here:** the `ebur128` crate; that −14 LUFS is the level the large platforms play at.
- **Proposed by this plan:** fades stored as properties of a clip and not as keyframes; solo ignored by the export unless set otherwise.

## Risks

- **One gain change is not mastering.** A mix with a loud peak and a quiet body ends up quiet. The limiter helps a little; a compressor is the real answer and comes in [P8-S05](../phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md). The report shows the numbers, so the cause can be seen.
