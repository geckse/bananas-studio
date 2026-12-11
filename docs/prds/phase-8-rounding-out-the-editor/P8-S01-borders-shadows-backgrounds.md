# P8-S01 — Borders, shadows and backgrounds on frames

> Phase 8 · Rounding out the editor · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) for frames and keyframes, [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md) for frames in the app |
| Needed by | [P8-S02](P8-S02-groups-of-frames.md) |
| Components | [Frames and layout](../../ideas/frames/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | M |

## Goal

A frame understands three more CSS properties: `border`, `box-shadow` and `background-color`. A camera picture in a corner can then have a ring around it and a shadow beneath it, written in the language agents already know, and drawn as a browser would draw it.

## Scope

### The properties

1. `background-color`: a colour behind the element's picture, inside its box and its corner radius. It shows where `contain` leaves bars and where the picture is transparent.
2. `border`: the shorthand, and `border-width` and `border-color` by themselves. Style `solid` only; other styles are refused with the reason. One width for all four sides.
3. The border is drawn inside the box, as with `box-sizing: border-box`, so adding a border never moves or resizes an element. This differs from the CSS default and is written down beside the other starting values of [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md).
4. The picture is fitted into the box inside the border, and the corner radius of the picture follows the inner edge, as in CSS.
5. `box-shadow`: offset, blur, spread and colour; several shadows in one declaration; `inset`. A shadow follows the box and its corner radius, not the transparency of the picture.
6. A shadow reaches beyond the box. It is drawn beneath its own element and above everything on lower tracks or layers.
7. `opacity` on the frame fades picture, border, background and shadow together, as in CSS.

### Where they apply

8. On clips of every visual kind and on layers of image documents.
9. They are drawn after the clip's own steps. Keying, colour, masks and the effects of [P6-S03](../phase-6-multicam-and-effects/P6-S03-effects.md) shape the picture; the frame then places it and adds background, border and shadow.

### Keyframes

10. All three can be keyframed with the easing of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md). Colours blend as colours. Border width blends as a length. Shadows blend entry by entry when both sides have the same number of entries and the same `inset`; otherwise the value switches at the halfway point, as in a browser.

### Agreement with the browser

11. The comparison of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) is extended: each property alone, and combined with `border-radius`, `rotate`, `opacity` and each fit, is drawn by the compositor and by headless Chromium, and the pictures agree within the tolerance fixed in [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md).
12. The blur of a shadow follows the definition in the CSS specification, not the look of one browser version.

### Commands, checker, guide

13. No new commands. `frame set`, `frame key` and `frame show` accept the three properties.
14. The checker still refuses everything outside the list, and the list in its message is three entries longer. `filter` and `clip-path` keep their pointer to the colour, effect and mask commands.
15. The guide's chapter on frames gains them, with the corner camera as the example, and says what each kind of shadow is for: `box-shadow` for a box, the drop-shadow effect of [P6-S03](../phase-6-multicam-and-effects/P6-S03-effects.md) for a cut-out shape.

### In the app

16. The inspector's frame section of [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md) gains a background colour, a border with width and colour, and a shadow editor with offset, blur, spread and colour. Each has a keyframe button.
17. The handles in the preview carry the same CSS and so show border and shadow where the compositor draws them.
18. The CSS text of the frame stays editable as text, and both views stay in step.
19. The layouts of [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md) can set the three properties per slot. The shipped "corner" layout gains a variant with a ring and a shadow.

## Commands

No new commands. The frame commands accept `background-color`, `border`, `border-width`, `border-color` and `box-shadow`.

## Not in this sprint

- `filter` and `clip-path` on frames. Not planned: they would be a second way to reach colour correction, effects and masks, which have their own commands. See the [plan overview](../README.md#what-became-of-the-later-items).
- Border styles other than solid, a different border per side, `outline`, gradients, `backdrop-filter`.

## Done when

- [ ] Each property is drawn as Chromium draws it, within the tolerance, alone and combined.
- [ ] A round camera picture has a ring and a soft shadow at every size, and neither moves the picture.
- [ ] A shadow keyframed from none to soft appears smoothly.
- [ ] A bar left by `contain` shows the background colour.
- [ ] A layer in an image document takes the same three properties.
- [ ] The checker names a property outside the list and offers the list.
- [ ] A frame without any of the three costs no more to draw than before.

## Tests

- The browser comparison for every new property and the combinations named above.
- Golden frames of keyframed values at several moments.
- Parser tests for every accepted form and for the refusals.

## Open points

- **Proposed in the ideas documents:** `border`, `box-shadow`, `background-color` among the properties for later, each one more shader pass with an exact definition to build against.
- **Proposed by this plan:** the border drawn inside the box; shadows per layout slot.
- **Decided 2026-12-11 (delegated):** `filter` and `clip-path` are not planned.

## Risks

- **Shadow blur that does not match.** A wide soft shadow is where a compositor and a browser differ most visibly. The comparison is run at small and at large blur, and the tolerance is not raised to make it pass.
