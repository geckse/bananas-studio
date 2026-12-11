# P3-S10 — Frames in the app: handles, inspector, keyframes

> Phase 3 · Desktop app · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S08](P3-S08-timeline-drawing-and-handling.md), and [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) for the commands behind it |
| Needed by | [P3-S12](P3-S12-editing-colour-masks-keying.md), [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md), [P8-S01](../phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md), [P8-S02](../phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md), [P8-S03](../phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md) |
| Components | [Frames and layout](../../ideas/frames/TECH.md), [desktop app](../../ideas/desktop-app/TECH.md) |
| Size | L |

## Goal

Frames are dragged and keyframed in the preview. A camera picture is pulled from the corner to the whole screen by hand, at two moments, and the app writes the two keyframes. The handles of the image editor are reused; what is new is time.

## Scope

### Handles in the preview

1. The selected clip gets handles over the preview: move, scale, rotate. They are the handles of [P3-S02](P3-S02-image-editor-canvas-and-layers.md), empty web elements that carry the frame's own CSS at the playhead's time, so they sit where the compositor drew the picture.
2. A crop mode with its two forms, as in the image editor: the picture moves inside the box, or the source is cut.
3. Corner handles for round corners.
4. Guides and snapping to the canvas edges and centre, to thirds, and to the edges of other clips' frames at that moment.
5. A click in the preview selects the top clip with a visible pixel there, and selects it on the timeline as well.
6. While the sequence plays, handles are hidden.

### The inspector's frame section

7. For the selected clip: the box (position, size, rotation), the fit, the crop, the corners, opacity and blend mode. Numbers can be typed, in percent or pixels.
8. The CSS text of the frame is shown and can be edited directly, with the same refusal as the CLI for what is not supported.
9. Every value that can be keyframed has a keyframe button beside it. The button shows whether there is a keyframe at the playhead, and steps to the previous and next one.

### Keyframes by hand

10. With keyframing switched on for a property, changing it at the playhead writes a keyframe there. With it off, changing it changes the whole clip.
11. Dragging a handle at a time where the frame is keyframed writes or changes the keyframe at that time, for the properties the drag touched and no others.
12. "Change over…" is the hand version of `--over`: pick a duration, then drag, and two keyframes are written.
13. Each keyframe has an easing, picked from the CSS easing names with a small curve drawn beside each. A custom cubic bezier can be dragged.
14. All of it goes through `frame key` and `frame unkey`.

### Keyframes on the timeline

15. A clip with keyframes shows them as small diamonds along its lower edge. A selected clip can be opened to one row per keyframed property.
16. Diamonds can be dragged in time, copied, and deleted. Several can be selected and moved together.
17. The playhead snaps to keyframes.

### Two things that move

18. The interface keeps the two apart that the frame keeps apart: the box across the canvas, and the picture inside the box. A push-in on a screen recording is done in crop mode with keyframes, and its box does not move.
19. Motion by keyframes only, the first of the three ways, is done here by hand: unpack a layered image, and give its layers different movements.

### Outlines

20. A switch draws the outline and name of every frame over the preview, as `snapshot --outlines` does, to see an arrangement at a glance.

## Not in this sprint

- The layout picker: [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md).
- Mask handles: [P3-S12](P3-S12-editing-colour-masks-keying.md).
- Borders, shadows and backgrounds: [P8-S01](../phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md). Groups: [P8-S02](../phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md). Following the subject: [P8-S03](../phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md).
- Keyframes for volume and speed: [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md) and [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md). The diamonds and the easing picker built here are reused there.

## Done when

- [ ] The camera-and-screen example is built by hand: a round camera picture in the corner, grown to full screen over half a second, then both into a split.
- [ ] The frames and keyframes written by hand equal what the commands of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) would have written, as read with `frame show`.
- [ ] A drag at a keyframed moment changes only the properties it touched.
- [ ] A keyframe dragged along the timeline changes the timing in the preview.
- [ ] The handles sit on the picture at every moment of an eased change, for rotated and round-cornered frames too.
- [ ] A push-in inside a fixed box works in crop mode.
- [ ] One drag is one undo step.

## Tests

- Interface tests that drag handles at two times and compare the keyframes with expected ones.
- The agreement test of [P3-S02](P3-S02-image-editor-canvas-and-layers.md) between handle and compositor, now at several moments of a keyframed change.

## Open points

- **Proposed in the ideas documents, built here:** handles as web elements with the frame's CSS; the inspector's frame section with a keyframe button on each value and the CSS text editable.
- **Fact noted in the ideas documents:** `object-view-box` is not supported in WebKit. The handles show boxes only, so the app's webview does not need it.
- **To settle here:** whether keyframing is on by default once a clip has any keyframe. Proposed: yes, per property.

## Risks

- **Keyframes written by accident.** A drag with keyframing on changes one moment, not the clip, and people forget which mode they are in. The keyframe button is lit, the handles change colour, and a drag that writes a keyframe says so in a short notice.
