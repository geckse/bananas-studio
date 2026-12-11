# P3-S02 — Image editor I: canvas and layers

> Phase 3 · Desktop app · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S01](P3-S01-app-shell.md) |
| Needed by | [P3-S03](P3-S03-image-editor-prompt-takes-ai.md) |
| Components | [Image editor and image projects](../../ideas/image-editor/TECH.md), [frames and layout](../../ideas/frames/TECH.md), [desktop app](../../ideas/desktop-app/TECH.md) |
| Size | L |

## Goal

Layers are arranged by hand. The image editor shows an image document on a canvas, with its stack of layers beside it, and a layer can be moved, scaled, rotated and cropped by dragging. The editor has no renderer of its own: the picture comes from the compositor, and the handles are web elements on top.

## Scope

### The canvas

1. The image document is composited in Rust and shown in a `<canvas>`, by the transport [P3-S01](P3-S01-app-shell.md) chose. It is drawn at screen size while working, never at full size.
2. Zoom and pan: fit to window, 100%, zoom to the pointer, pan by dragging with the space bar held.
3. A checkerboard shows where the document is transparent.
4. The canvas follows every change within a moment, whether the change came from the app, the CLI or an agent.

### The layers panel

5. The stack of layers, top to bottom, each with a small picture, its name, and switches for visibility and lock.
6. Order is changed by dragging. Names are changed by double-click.
7. Opacity and blend mode of the selected layer.
8. A right-click menu: duplicate, remove, show only this one, and "fit frame to content".
9. Layers that are out of date carry a mark, and so do layers with a running job.
10. Several layers can be selected for the actions that make sense for several: hide, lock, remove, move together.

### Handles

11. The selected layer gets handles over the canvas: move by dragging, scale from the corners and edges, rotate from outside a corner. Each handle is an empty web element styled with the frame's own CSS, so it sits where the compositor drew the picture.
12. Dragging changes the CSS of the frame and sends it through `frame set`. While dragging, the canvas follows live; one undo step is written when the drag ends.
13. A crop mode: the box stays and the picture moves inside it (`object-position`), or the source is cut (`object-view-box`). Entered by double-click or a button, left with Escape.
14. Guides: the layer snaps to the canvas edges and centre and to the edges of other layers. Holding a key turns snapping off.
15. Arrow keys nudge. Shift constrains proportions and angles.
16. A click on the canvas selects the top layer that has a visible pixel there, not merely the top layer whose frame covers the point. Full-canvas layers make this necessary.

### The inspector

17. A frame section for the selected layer: position and size, rotation, fit, crop, corners, opacity, blend mode. Numbers can be typed.
18. The CSS text of the frame is shown and can be edited directly. A property that is not supported is refused with the same message the CLI gives.
19. A document section when nothing is selected: name, canvas size, and the actions "resize canvas" and "crop canvas".

### Documents

20. Tabs for the image documents of the project. A "+" opens the new-document dialog: a size or a shape, empty or from a prompt (the prompt arrives in [P3-S03](P3-S03-image-editor-prompt-takes-ai.md)).
21. Duplicate a document, also into another shape. Rename and remove.

### No pixel tools

22. There are no brushes, no retouching tools and no filters (Q27). Changing pixels is the model's job; the editor arranges, selects and asks.

## Not in this sprint

- The prompt field, takes and the AI buttons: [P3-S03](P3-S03-image-editor-prompt-takes-ai.md).
- Selections and notes: [P3-S04](P3-S04-image-editor-selections-and-notes.md).
- The library, references, brand, text editing in place and export: [P3-S05](P3-S05-image-editor-library-text-export.md).
- Colour controls and masks on layers: [P3-S12](P3-S12-editing-colour-masks-keying.md).
- Keyframes. An image has no time.

## Done when

- [ ] A split image opens with its layers in the panel in the right order.
- [ ] Dragging a layer moves it on the canvas at once, and `bananas frame show` in a terminal returns the new frame.
- [ ] One drag is one undo step.
- [ ] The handles sit exactly on the picture at every zoom level, for a rotated and cropped layer too.
- [ ] A click on the mug selects the mug layer, although the steam layer above it covers the whole canvas.
- [ ] Typing `display: flex` into the CSS field shows the list of supported properties.
- [ ] Reordering layers by dragging changes the picture and the document file.
- [ ] A document duplicated into another shape opens in a new tab.

## Tests

- Interface tests for selecting, dragging and reordering, checked against the document file.
- A test that handles and compositor agree: a handle's box, read from the page, matches `frame show` in pixels at several zoom levels.

## Open points

- **Q27, proposed, confirmed here:** no pixel tools in the image editor. If the user wants a brush after all, it is planned as a sprint of its own and not slipped in.
- **Proposed in the ideas documents, built here:** the canvas from the compositor, handles as web elements with the frame's CSS.
- **Chosen by this plan:** selecting by visible pixel. It needs a small core function that says which layer has a pixel at a point.

## Risks

- **Lag while dragging.** A drag goes to the core, through the compositor and back to the canvas. If that is felt, the handle moves at once as a web element and the picture follows a moment later; spike 4 says how much later.
