# P5-S01 — Speed ramps and smooth slow motion

> Phase 5 · Deeper editing · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md), and [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) for the time map |
| Needed by | [P8-S06](../phase-8-rounding-out-the-editor/P8-S06-upscaling-and-frame-rate-conversion.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | L |

## Goal

Speed can change over the length of a clip, and slowed material can be smooth. Generated clips are only seconds long; computed in-between frames are a way to stretch them that costs no generation. The sprint starts with spike 9.

## Scope

### Spike 9: smooth slow motion

1. Run a generated clip through the frame-rate conversion of Apple's VTFrameProcessor from Rust, and judge the in-between frames: on slow camera moves, on fast motion, on fine detail such as hair and water.
2. Check that it can be called through `objc2-video-toolbox` at all, how fast it runs, and what it does with transparent clips.
3. The report says for which material the result is usable, and at which slow-down it breaks.

### Speed ramps

4. The time map of a clip, constant since [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md), can be keyframed: `clip speed <clip> <factor> --at <time> [--over <duration>] [--ease <easing>]`.
5. It uses the easing module of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) and the two-entry form for `--over`, like frames and volume.
6. The clip's length follows from the ramp. `--keep-length` holds the length and lets the last keyframe absorb the difference.
7. Reverse and freeze frame stay special cases of the same map: a ramp can pass through zero and hold, or go below zero and run backwards.
8. Sound follows the ramp with its pitch kept, by the time stretch of [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md). Where the speed changes fast, the stretch is worked out in small pieces. Below and above the speeds at which stretched sound is still usable, the sound is muted, and the command says so.
9. `clip speed <clip> --show` returns the keyframes and, for any timeline time, the source time.

### Smooth slow motion

10. `clip smooth <clip>` computes in-between frames for the slowed parts of a clip, with VTFrameProcessor's frame-rate conversion, on the machine.
11. The result is baked to a new asset in the working format, with the original as its parent. The clip points at the bake; its time map is adjusted so the timing on the timeline does not change.
12. It is a job with progress and costs no money.
13. When the clip's speed is changed afterwards, the bake is out of date by the marking of [P2-S01](../phase-2-generation-toolset/P2-S01-takes.md) and is made anew on request.
14. It needs macOS 15.4 or later. On an older system the command refuses with the reason, and the clip plays with repeated frames as before.
15. For transparent clips, colour and alpha are handled the way spike 9 found to work, or the command refuses for them.
16. `clip smooth <clip> --off` goes back to repeated frames.

### In the app

17. A speed line across the clip on the timeline, like the volume line: dragging a segment changes its speed, keyframes are diamonds as in [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md), with the same easing picker.
18. The clip stretches and shrinks as the ramp is edited, and the clips after it follow or not, by the ripple setting.
19. A "smooth" switch in the inspector's speed section, with a note where the system is too old.
20. The source time under the playhead is shown beside the timeline time.

## Commands

| Command | Does |
|---|---|
| `clip speed <clip> <factor> --at <time> [--over] [--ease] [--keep-length]` | A speed keyframe |
| `clip speed <clip> --show`, `clip speed <clip> --unkey --at <time>` | Read and remove speed keyframes |
| `clip smooth <clip> [--off]` | Computed in-between frames, baked |

## Not in this sprint

- Smooth conversion between frame rates for material that does not match the sequence, and smarter upscaling: [P8-S06](../phase-8-rounding-out-the-editor/P8-S06-upscaling-and-frame-rate-conversion.md).
- Slow motion by a video model.

## Done when

- [ ] The spike 9 report is written.
- [ ] A clip ramps from normal speed to a quarter and back, and every video frame shows the right source frame, checked with burnt-in numbers.
- [ ] The ramp looks the same in preview and export.
- [ ] A voice through a gentle ramp keeps its pitch.
- [ ] A generated clip slowed to half speed with `clip smooth` shows no repeated frames, on the material spike 9 called usable.
- [ ] On macOS 14 the smooth switch explains why it is off.
- [ ] Changing the speed after smoothing marks the bake out of date.

## Tests

- The frame-number test through keyframed time maps, including maps that hold and reverse.
- Golden frames of a smoothed clip, on the systems that have the feature.
- A sound test of a stretched tone through a ramp.

## Open points

- **Decided 2026-12-11:** speed ramps and smooth slow motion are required, after the first version.
- **Proposed in the ideas documents, built here:** a keyframed time map; in-between frames from VTFrameProcessor, baked to a new asset.
- **Facts to check in spike 9:** that VTFrameProcessor offers frame-rate conversion from macOS 15.4, and that it can be called from Rust.

## Risks

- **In-between frames that smear.** Computed frames fail on fast or complex motion. The report says where; the product offers the switch and does not turn it on by itself.
