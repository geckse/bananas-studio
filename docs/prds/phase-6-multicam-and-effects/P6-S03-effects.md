# P6-S03 — Effects beyond keying

> Phase 6 · Multicam and effects · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md), and [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md) for the compositor |
| Needed by | nothing in the plan; the shadow of [P8-S01](../phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md) shares the blur pass with whichever of the two is built first |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | L |

## Goal

A clip can carry a stack of effects: blur, drop shadow, glow, vignette, grain, sharpen. Each is one small shader, and each looks the same in preview and export.

## Scope

### The stack

1. A clip has an ordered list of effects. Each effect has a kind, its settings, and an on-off switch.
2. The stack runs in the compositor as a chain of WGSL passes, at a fixed place among the other steps of a clip: after keying, colour and masks, before the clip is placed by its frame and blended. The order is written down in one place.
3. Effects that reach beyond the clip's own edge, such as shadow, glow and blur, get room to do so: the clip is drawn into a larger picture first.
4. Every setting of an effect can be keyframed with the easing module of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md).
5. An effect with nothing to do costs nothing: a clip without effects is drawn as before.

### The six effects

6. **Blur**: a radius. Gaussian, in two passes.
7. **Drop shadow**: offset, blur, colour, opacity. It follows the clip's transparency, so a cut-out subject or a title throws a shadow of its own shape.
8. **Glow**: threshold, radius, strength. Bright parts shine outward.
9. **Vignette**: amount, size, softness, roundness.
10. **Grain**: amount and size. The grain is worked out from the video frame number, so the same frame always has the same grain and an export repeats exactly.
11. **Sharpen**: amount and radius.

### Where effects apply

12. On clips of every kind: stills, video, graphics, scene renders, image documents placed on a timeline.
13. On a whole track or a whole sequence, the way colour corrections can be since [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md), or by this sprint if that one is not built yet.
14. Not on the layers of an image document. The image editor has no filters; that is decided. An image document placed on a timeline can carry effects as a clip.

### Light wrap

15. Keyed and matted subjects sit better on a new background when a little of the background's light spills over their edge. This small effect was left out of [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) and [P4-S06](../phase-4-speech-and-footage/P4-S06-green-screen-uploads.md) and is built here as a seventh effect, for clips with transparency.

### Commands

16. `effect add <clip> <kind> [setting=value …]`, `effect set`, `effect remove`, `effect move` for the order, `effect on|off`.
17. `effect list` shows the kinds with their settings, types, ranges and defaults. `effect show <clip>` shows a clip's stack.
18. `effect key <clip> <effect> --at <time> [--over] [--ease] setting=value …` keyframes a setting.
19. `effect copy <from> <to…>` copies a stack.

### In the app

20. An effects section in the inspector: the stack as a list that can be reordered by dragging, each effect with its settings, a switch, and keyframe diamonds as in [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md).
21. An effects tab in the library, with each effect shown on the clip under the playhead when pointed at. Dragging one onto a clip adds it.
22. A before-and-after switch for the whole stack.
23. Clips with effects carry a small sign on the timeline.

### Performance

24. Playback with effects is measured on the test sequences. Where a stack is too heavy to play, that stretch is rendered ahead in the background and played from the cache, with the timeline showing which stretches are ready.

## Commands

| Command | Does |
|---|---|
| `effect list`, `effect show <clip>` | The effects, and a clip's stack |
| `effect add\|set\|remove\|move\|on\|off <clip> …` | Changes a stack |
| `effect key <clip> <effect> --at <time> setting=value …` | Keyframes a setting |
| `effect copy <from> <to…>` | Copies a stack |

## Not in this sprint

- A shadow that follows the box of a frame, as CSS `box-shadow`: [P8-S01](../phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md). Effects written as CSS `filter` are not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Effects from plug-ins or third parties. Not planned: IDEA.md, section 8, leaves plug-ins without a decision.
- A project's own effect shaders. Custom transitions exist since [P5-S03](../phase-5-deeper-editing/P5-S03-more-transitions.md); custom effects follow the same shape if they are wanted, and are not built here.

## Done when

- [ ] Each of the six effects renders as its reference picture.
- [ ] Each looks the same in preview and export.
- [ ] A transparent title throws a drop shadow of its own shape.
- [ ] Grain is the same on the same video frame in two exports.
- [ ] A blur keyframed from sharp to soft changes smoothly.
- [ ] Changing the order of two effects changes the picture as expected.
- [ ] A clip without effects costs no more to draw than before.
- [ ] A keyed subject with light wrap sits visibly better on its background.

## Tests

- Golden frames for each effect at several settings, and for stacks of two and three.
- A test that grain depends on the frame number and nothing else.
- A timing test of playback with a heavy stack, with and without the cache.

## Open points

- **Decided 2026-12-11 (Q18, Q4):** effects beyond keying are required but not in the first version.
- **Proposed in the ideas documents, built here:** a stack of WGSL passes per clip; the first set of six.
- **Proposed by this plan:** effects on clips only, not on image layers; keyframed settings; light wrap as a seventh effect; rendering heavy stretches ahead.

## Risks

- **A stack that eats the frame budget.** Blur and glow at full size are costly. They are worked out at reduced size where the eye cannot tell, and the cache covers the rest.
