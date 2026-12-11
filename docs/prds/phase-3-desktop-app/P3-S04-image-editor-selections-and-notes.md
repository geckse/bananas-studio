# P3-S04 — Image editor III: selections, notes, masked edits

> Phase 3 · Desktop app · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S03](P3-S03-image-editor-prompt-takes-ai.md), and [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md), [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) for the commands behind it |
| Needed by | [P3-S06](P3-S06-packaging-and-image-release.md) |
| Components | [Image editor and image projects](../../ideas/image-editor/TECH.md) |
| Size | L |

## Goal

An area is selected or marked by hand and changed by the model. A selection limits an edit strictly to its area; a note points at a region without a mask. These two are why an image needs a canvas with selections and not tracks and a playhead.

## Scope

### Selection tools

1. Four ways to select, chosen from a small tool bar over the canvas:

   | Tool | Does |
   |---|---|
   | Rectangle | Drags out a box |
   | Lasso | Draws a free outline |
   | Brush | Paints the area, with a size setting |
   | Click | Selects the object under the pointer |

2. The click selects through Apple Vision on the machine (`image select --at`, from [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md)). It costs nothing and answers at once.
3. Naming an object selects it through a Nano Banana 3 cut-out (`image select --object`, from [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md)). This costs a call; the estimate is on the button.
4. Selections are drawn in the interface and turned in Rust into a black-and-white PNG the size of the image. That file is exactly what the masked edit needs.
5. A selection can be added to and taken away from, with the usual modifier keys. It can be inverted, cleared with Escape, and feathered by a setting.
6. The selection is shown as a moving outline over the canvas, with the area outside dimmed on request.
7. A selection belongs to the document and the moment. It is not stored in the project unless saved by name, which makes it a mask asset that agents can refer to as well.

### Editing inside a selection

8. With a selection set, the prompt field says "inside the selection", and sending calls `image edit --mask`. Only that area changes.
9. With a layer selected as well, the edit acts on that layer inside the selection. Otherwise it acts on the picture.
10. Above 2K the edit goes through the cut, edit and paste route of [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md), with nothing for the person to do.
11. "Cut selection into a layer" lifts the selected area of a layer into a new layer, using the mask, with no model call.

### Notes

12. A note tool draws over the canvas: free strokes, arrows, circles and short texts. Notes are for pointing, not for painting.
13. With notes on the canvas, the prompt field says "following the marks", and sending calls `image edit --marks`. The strokes and texts are flattened onto a copy of the image, which is sent after the clean one.
14. Notes disappear after sending. They are never part of the picture, and they are kept with the take's origin record so it can be seen what was asked.
15. Notes can also mark the objects for a cut-out: "cut out the marked objects".

### Presets

16. The edit presets of [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) as entries in the prompt field's menu: "change the wording", "translate to …". Each opens a small form for its placeholders.

### Layer masks

17. A selection can be turned into the mask of a layer: "mask layer with selection". The layer's optional mask has been in the document file since [P1-S04](../phase-1-first-slices/P1-S04-image-documents.md). Rectangle and ellipse masks with soft edges and the mask's handles come with the shared mask code in [P3-S12](P3-S12-editing-colour-masks-keying.md); this sprint stores a selection as a mask and draws it.

## Not in this sprint

- Rectangle, ellipse and subject masks as editable shapes, and colour controls limited by a mask: [P3-S12](P3-S12-editing-colour-masks-keying.md).
- Pen paths: [P5-S04](../phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md).
- Brushes that paint pixels. Not planned (Q27).

## Done when

- [ ] Clicking the bottle selects the bottle, within a moment and without a charge.
- [ ] An edit sent with a selection changes pixels only inside it. A comparison of before and after outside the selection shows no difference.
- [ ] A lasso selection with a second area added and a third taken away gives the expected mask.
- [ ] A circle and the words "make this red" drawn on the canvas change the circled region.
- [ ] The marked copy that was sent can be seen on the take afterwards.
- [ ] On a 4K document a masked edit works, and no seam shows.
- [ ] "Translate to German" changes the text in the picture.
- [ ] A saved selection is listed by `bananas asset list` and accepted by `image edit --mask`.

## Tests

- Interface tests that draw each kind of selection and compare the mask file with an expected one.
- A pixel test: outside the mask, the picture is unchanged after a masked edit, against recorded answers.
- A test of the flattened notes copy.

## Open points

- **Proposed in the ideas documents, built here:** the four selection tools; the click through Apple Vision; notes flattened onto a copy.
- **Proposed by this plan:** saving a selection by name as a mask asset; "cut selection into a layer".
- **To settle here:** whether the click tool offers Vision's several instances, so a second click cycles through overlapping objects.

## Risks

- **The click selects the wrong thing.** Vision finds subjects, not every object. Where it fails, naming the object is the second way and the lasso the third. The tool bar makes all three one click apart.
