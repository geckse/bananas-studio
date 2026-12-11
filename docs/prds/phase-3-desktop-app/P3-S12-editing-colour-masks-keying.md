# P3-S12 — Basic editing set II: colour, masks, keying, subject in front of text

> Phase 3 · Desktop app · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S10](P3-S10-frames-in-the-app.md), and [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md), [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) for keying and matting |
| Needed by | [P3-S14](P3-S14-sequences-export-wrap-up.md), [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md), [P5-S04](../phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md), [P6-S03](../phase-6-multicam-and-effects/P6-S03-effects.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [transparency](../../ideas/transparency/TECH.md), [image editor](../../ideas/image-editor/IDEA.md) |
| Size | L |

## Goal

The second half of the basic editing set: exposure, contrast, saturation and white balance; rectangle and ellipse masks; subject masks; and a subject in front of text in one step. Keying and matting get their controls in the app. The same code serves clips on a timeline and layers of an image document.

## Scope

### Colour correction

1. One WGSL pass in the compositor with four controls: exposure, contrast, saturation and white balance (temperature and tint).
2. `colour set <target> [--exposure] [--contrast] [--saturation] [--temperature] [--tint]` on a clip or a layer. `colour reset <target>` clears it.
3. The pass runs after the clip is decoded and before it is fitted into its frame, in a defined order with keying and masks that is written down.
4. A clip or layer without a correction costs nothing.
5. The pass is built so that curves and LUT files can join it in [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md) without changing its place.
6. Generated pieces rarely match each other; these four controls are how they are brought together by hand. Matching by itself comes in [P7-S01](../phase-7-ai-first-editing/P7-S01-colour-matching.md).

### Shape masks

7. A clip or a layer can have a mask that limits where it shows. Rectangle and ellipse are computed in the shader, each with position, size, rotation, round corners for the rectangle, a soft edge, and an invert switch.
8. `mask add <target> --rect|--ellipse <x,y,w,h> [--feather] [--invert]`, `mask set`, `mask remove`.
9. Mask positions are given in percent or pixels of the element's own picture, so a mask stays on its subject when the frame moves.
10. The layer's optional mask, in the document file since [P1-S04](../phase-1-first-slices/P1-S04-image-documents.md), is this mask. A selection stored as a mask in [P3-S04](P3-S04-image-editor-selections-and-notes.md) is the third kind: a picture used as a mask.

### Subject masks

11. A subject mask comes from matting ([P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md)), with no drawing by hand. `mask add <target> --subject` runs the matte if there is none and uses it as the mask.
12. For a still layer the subject mask is one picture from Vision; for a clip it is the baked matte.

### Colour inside a mask

13. A colour correction can be limited by a mask: `colour set <target> --within <mask>`. Brightening a face, or toning down a background, without touching the rest. This is the reason masks and colour are built together.

### Subject in front of text

14. One action does what the ideas documents describe. On any video clip, "Put text behind subject" cuts the subject out into a transparent clip directly above the original (`matte --above`) and puts the selected graphics clip, or a new one from a text template, on a track between them.
15. For a layered image the split already gave background and subject apart, and the action only moves the graphics clip between them.
16. The compositor needs no special case: background, graphic and subject are three ordinary clips in that order.

### Keying in the app

17. The keyer of [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md) gets its sliders in the inspector: key colour with a picker that takes it from the preview, tolerance, softness and spill removal. The preview follows while a slider moves.
18. A view switch shows the result over a checkerboard, or the matte alone in black and white.
19. The key check is a button; its result is shown in words with the contact sheet beside it.
20. "Cut out subject" (matting) is in the right-click menu since [P3-S09](P3-S09-timeline-snapping-markers-ai.md); here it gets its options: subject or person, which subject, and the flicker check.

### Blend modes

21. The blend modes of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) are a menu in the inspector, for clips and for layers.

### In the app

22. A colour section in the inspector with four sliders and a reset. A before-and-after switch.
23. Mask handles in the preview and on the image editor's canvas: the shape is dragged, sized and rotated like a frame, with a second outline for the soft edge.
24. A clip or layer with a correction, a mask or a key shows a small sign on the timeline or in the layers panel.

## Commands

| Command | Does |
|---|---|
| `colour set <target> [--exposure] [--contrast] [--saturation] [--temperature] [--tint] [--within <mask>]` | Colour correction on a clip or layer |
| `colour reset <target>` | Clears it |
| `mask add <target> --rect\|--ellipse … \| --subject \| --image <asset>` | Adds a mask |
| `mask set\|remove <target> <mask>` | Change or remove one |

## Not in this sprint

- Curves and LUT files: [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md).
- Pen masks, and one clip as the mask of another: [P5-S04](../phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md).
- Effects beyond keying (blur, shadow, glow): [P6-S03](../phase-6-multicam-and-effects/P6-S03-effects.md).
- Keying of uploaded green-screen footage with its extra care for long clips: [P4-S06](../phase-4-speech-and-footage/P4-S06-green-screen-uploads.md).
- Keyframes on colour values and on mask shapes. They are not asked for in the first version; where the easing and diamond code of [P3-S10](P3-S10-frames-in-the-app.md) makes them cheap, they are noted for phase 5.

## Done when

- [ ] Two generated clips that differ in warmth are brought together with the white balance control.
- [ ] A soft ellipse mask on a clip stays on its subject while the clip's frame is keyframed across the canvas.
- [ ] A face is brightened inside a subject mask, and the background is unchanged.
- [ ] "Put text behind subject" on a filmed clip gives three clips in the right order, and the title is behind the person.
- [ ] The keying sliders change the preview live, and the same settings give the same picture in the export.
- [ ] Every control works on a layer of an image document as it does on a clip.
- [ ] Each of these works from the CLI before its control exists.

## Tests

- Golden frames for each colour control at two values, and for each mask shape with a soft edge.
- A test that a mask keeps its place on the picture through a keyframed frame.
- A test that preview and export agree for a clip with colour, mask and key together.

## Open points

- **Decided 2026-12-11:** colour correction and masks are required, including a subject in front of text. **Decided (delegated):** the first version has the four colour controls and rectangle and ellipse masks.
- **Proposed in the ideas documents, built here:** one colour pass in WGSL; shape masks computed in the shader with soft edges; subject masks from matting.
- **Proposed by this plan:** masks given in the element's own picture; a colour correction limited by a mask.

## Risks

- **Order of operations.** Key, mask, colour, frame, blend: the order changes the picture. It is fixed once, written into the guide, and tested with a clip that has all of them.
