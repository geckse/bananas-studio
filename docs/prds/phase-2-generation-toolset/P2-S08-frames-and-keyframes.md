# P2-S08 — Frames in full and keyframes

> Phase 2 · Full generation toolset · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S10](../phase-1-first-slices/P1-S10-sequence-render.md), and the findings of [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md) |
| Needed by | [P2-S09](P2-S09-video-generation-toolset.md), [P2-S11](P2-S11-sequences-and-video-export.md), [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md), [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md), [P8-S01](../phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md), [P8-S02](../phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md), [P8-S03](../phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md) |
| Components | [Frames and layout](../../ideas/frames/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | L |

## Goal

The frame is complete as proposed for the first version: every property of the first list is drawn, and every part of a frame that is a number can be keyframed with an easing. A camera picture can go from a round frame in the corner to the whole screen through two commands. The claim "it is CSS" is kept true by tests against a real browser.

## Scope

### The rest of the first property list

1. `rotate`, `scale`, `translate` and `transform-origin` on the box.
2. `border-radius`, drawn as a distance function in the shader, in pixels and in percent, with `50%` giving a circle or an ellipse.
3. `mix-blend-mode`: normal, multiply, screen, overlay, soft light, and the additive mode. The frame accepts the CSS names. For the additive mode the list in the ideas documents says "add", which CSS calls `plus-lighter`; this sprint decides which spelling is accepted and documents it.
4. Blend modes need the picture beneath the clip as an input to the shader. The compositor is extended to draw into an intermediate target where a blend mode asks for it, and only then.
5. With these, the full first list is supported. Box: `left`, `top`, `right`, `bottom`, `inset`, `width`, `height`, `aspect-ratio`, `rotate`, `scale`, `translate`, `transform-origin`. Picture: `object-fit`, `object-position`, `object-view-box`. Look: `border-radius`, `opacity`, `mix-blend-mode`.
6. Anything else is still refused with the list. `border`, `box-shadow` and `background-color` are named in the error as "not yet" until [P8-S01](../phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md) adds them. `filter` and `clip-path` are refused with a pointer to the command that does the same: colour, an effect or a mask.
7. All of this applies to layers of image documents as well.

### Keyframes

8. A visual clip carries a list of keyframes: a time in ticks, the declarations that change, and an easing. The shape follows the keyframes of the Web Animations API.
9. A keyframe names only what changes. Properties it does not name keep running from their own earlier keyframes.
10. Keyframe times are stored relative to the start of the clip, so moving a clip carries its keyframes along. Commands take times on the sequence.
11. Blending follows CSS for each property. Lengths, percentages, radii, opacity and angles blend as numbers. `object-fit` and `mix-blend-mode` switch at once.
12. A box is worked out to pixels before it is blended. A box given by `right` and `bottom` can therefore pass into `inset: 0`.
13. With `cover`, the picture is cropped anew on every video frame while the box changes shape. There is no transition code behind a change of layout.
14. Two things can move apart from each other: the box across the canvas, and the picture inside the box through `object-position` and `object-view-box`.
15. Layers of image documents have no keyframes. `frame key` on a layer refuses with a clear error.

### Easing

16. The CSS easing functions: `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier()`, `steps()`, and `linear()` with many points for springs.
17. The easing code is one module in the core. Volume keyframes ([P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md)) and speed keyframes ([P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md)) will use the same one.

### Commands

18. `frame key <clip> --at <time> "<css>" [--ease <easing>]` adds a keyframe.
19. With `--over <duration>` the command writes two entries: one that holds the current values at the start and one with the new values at the end. "At 40 s, over 0.6 s, become this" is one command.
20. `frame unkey <clip> --at <time> [--property <name>]` removes a keyframe or one property of it.
21. `frame show <clip>` returns the frame and its keyframes. With `--at <time>` it also returns the worked-out box at that moment in pixels, and the part of the source that shows.
22. `snapshot --outlines` draws the outline and the name of every frame into the picture, so an arrangement can be checked at a glance.

### Motion by keyframes only

23. The first of the three ways to put a layered image in motion needs nothing more: an unpacked document whose layers slide and scale at different speeds. A recipe and a test cover it, together with the slow push-in as a zoom of the picture inside a frame that stays put.

## Commands

| Command | Does |
|---|---|
| `frame key <clip> --at <time> [--over <duration>] "<css>" [--ease <easing>]` | Adds a keyframe |
| `frame unkey <clip> --at <time> [--property <name>]` | Removes a keyframe |
| `frame show <clip> [--at <time>]` | The frame, its keyframes, and the box at a moment |
| `snapshot … --outlines` | Draws and names every frame in the picture |

## Not in this sprint

- Layouts: [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md).
- Handles in the preview and the keyframe buttons of the inspector: [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md).
- `border`, `box-shadow` and `background-color`: [P8-S01](../phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md). `filter` and `clip-path` are not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Groups of frames that move together: [P8-S02](../phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md).

## Done when

- [ ] The camera-and-screen example of [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md) is built with `frame set` and `frame key` alone and renders as it did in the experiment.
- [ ] A frame given by `right`, `bottom` and `width` blends smoothly into `inset: 0`.
- [ ] `border-radius: 50%` on a square box is a circle, with a clean edge at every size.
- [ ] Each blend mode matches a browser's result for the same two pictures.
- [ ] `frame show --at` returns the box the compositor draws at that moment.
- [ ] Moving a clip moves its keyframes with it.
- [ ] `frame key` on a layer of an image document is refused.
- [ ] `snapshot --outlines` names every frame.

## Tests

- **Agreement with browsers.** For each supported property, and for each property at three moments of a keyframed change, one picture from headless Chromium and one from the compositor, compared within the tolerance set in [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md).
- Golden frames of the camera-and-screen example.
- Unit tests of the easing functions against known values.
- A test that the blend-mode path costs nothing when no clip uses a blend mode.

## Open points

- **Decided 2026-12-11:** frames can be keyframed, and are controlled through CLI and MCP.
- **Proposed in the ideas documents, built here:** the property list, the Web Animations shape, blending per CSS, the two entries for `--over`.
- **Proposed by this plan:** keyframe times stored relative to the clip.
- **To decide here:** the accepted name of the additive blend mode.

## Risks

- **CSS raises expectations.** An agent that reaches for `display: flex` or a blur behind the box gets an error. The error lists what works and what is planned, and the guide ([P2-S16](P2-S16-guide-and-agent-tasks.md)) states the list up front.
- **Blend modes and speed.** An intermediate target per blended clip costs GPU time. The test above keeps the common case free; the cost of the rare case is measured and written down.
