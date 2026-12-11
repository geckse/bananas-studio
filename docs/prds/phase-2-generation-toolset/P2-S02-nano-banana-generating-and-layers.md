# P2-S02 — Nano Banana 3 in full I: generating, layers, cut-outs, upscaling

> Phase 2 · Full generation toolset · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S01](P2-S01-takes.md) |
| Needed by | [P2-S03](P2-S03-nano-banana-editing-and-batch.md), [P2-S07](P2-S07-image-export-and-labelling.md) |
| Components | [Image editor and image projects](../../ideas/image-editor/IDEA.md), [AI providers](../../ideas/ai-providers/TECH.md), [frames and layout](../../ideas/frames/IDEA.md) |
| Size | L |

## Goal

Every way to make a layer and to arrange layers is a command. The rule from the image editor is that each documented capability of the model is a command; this sprint covers the capabilities that produce pictures and layers, and the layer handling that needs no model at all. The capabilities that change an existing picture follow in [P2-S03](P2-S03-nano-banana-editing-and-batch.md).

## Scope

### Generating

1. `image generate` can make a new document or, with `--into <image>`, a new layer in an existing one.
2. Sizes 1K, 2K, 4K and 8K. 2K stays the default. 4K and 8K are reached the way [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) found better: generated directly, or generated at 2K and upscaled.
3. Every shape the model offers, by name (`4:5`, `9:16`, …). The list is the one [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) recorded.
4. The effort setting maps to the model's thinking level: `minimal`, `medium`, `high`.
5. `--search` grounds a generation in a web search. It is refused for SVG.
6. `image layer add <image> "<prompt>"` generates an object straight onto a transparent background and places it on top of the stack.

### Cut-outs

7. `image cutout <image> "<object>"` cuts one named object out into a new layer.
8. Several objects in one call, each into its own layer.
9. `image cutout <image> --marks <file.png>` cuts out the objects marked on a copy of the image.
10. `image cutout … --as-mask -o <file.png>` writes the cut-out as a black-and-white mask and adds no layer. The same cut-out thus serves as a selection for a masked edit.
11. If [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) found that a layer can be split again, `image split <image> --layer <layer>` does so.

### Upscaling

12. `image upscale <image> [--layer <layer>] --to 2K|4K|8K` upscales a document or one layer. The result is a take.
13. The task takes no prompt. 8K needs an input of at least 2K; a smaller input is refused before the call.
14. Whether transparency survives is taken from [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md). If it does not, a transparent layer is upscaled on a flat colour and its alpha is upscaled apart and put back, or the command refuses for transparent layers; whichever [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) supports.
15. The help text says that upscaling comes last, because masked edits are documented up to 2K only.

### Several documents

16. A project holds several image documents (Q26). `image new --size <w>x<h> | --shape <shape>` makes an empty one.
17. `image duplicate <image> [--shape <shape>]` copies a document, for a variant or for another format. In the new shape the layers keep their frames in percent.
18. `image rename` and `image remove`.

### Layers without the model

19. `image layer list`, `move` (reorder), `rename`, `show`, `hide`, `lock`, `unlock`, `duplicate`, `remove`.
20. `image layer add <image> --file <picture>` adds an imported picture as a layer.
21. Moving, scaling and cropping a layer is `frame set`, as built in [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md).
22. `frame fit <image> --layer <layer>` shrinks the frame of a full-canvas layer to its visible pixels without moving them, so the frame of the mug layer is the mug and not the canvas.
23. `image canvas resize` and `image canvas crop` change the canvas. Layers keep their place in pixels on a crop and their share in percent on a resize.

### Parity table

24. Each capability touched here gets its row in the parity table completed: the command and the test against a recorded answer.

## Commands

| Command | Does |
|---|---|
| `image generate "<prompt>" [--into <image>] [--size] [--shape] [--effort] [--search] [--background]` | A new document or a new layer |
| `image layer add <image> "<prompt>" \| --file <picture>` | A generated or imported layer on transparency |
| `image cutout <image> "<object>[, <object>…]" \| --marks <file> [--as-mask -o <file>]` | Cuts objects out into layers or a mask |
| `image upscale <image> [--layer] --to 2K\|4K\|8K` | Upscales a document or a layer |
| `image new`, `image duplicate`, `image rename`, `image remove` | Manage documents |
| `image layer list\|move\|rename\|show\|hide\|lock\|unlock\|duplicate\|remove` | Manage layers |
| `frame fit <image> --layer <layer>` | Fits a frame to the layer's visible pixels |
| `image canvas resize\|crop` | Changes the canvas |

## Not in this sprint

- Edit chains, marked-up copies, large masked edits, edit presets, batch: [P2-S03](P2-S03-nano-banana-editing-and-batch.md).
- References in a generation: [P2-S04](P2-S04-references-and-elements.md).
- Rotation, scale, round corners and blend modes on a layer's frame: [P2-S08](P2-S08-frames-and-keyframes.md).
- Colour controls and masks on layers: [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md).
- Drawing canvases of 4K and 8K at full size: [P2-S07](P2-S07-image-export-and-labelling.md). Until then, large documents are stored correctly and drawn at 2K.

## Done when

- [ ] A layer generated onto transparency stacks cleanly over a background.
- [ ] A cut-out of one object, of three objects, and of marked objects each give the expected layers.
- [ ] `--as-mask` gives a mask that [P1-S04](../phase-1-first-slices/P1-S04-image-documents.md)'s masked edit accepts.
- [ ] Upscaling a 1K image to 8K is refused with the reason; upscaling a 2K image to 8K works.
- [ ] A document duplicated into another shape shows its layers in the same relative places.
- [ ] `frame fit` changes the frame and not one pixel of the snapshot.
- [ ] Every layer command can be undone.
- [ ] The parity table has a command and a passing test for every row this sprint covers.

## Tests

- Tests against recorded answers for each model call.
- Golden frames before and after `frame fit`, canvas crop and canvas resize.
- Snapshot tests of documents after the layer commands.

## Open points

- **Q26, proposed, confirmed here:** several image documents per image project, sharing references and brand.
- **Decided (delegated):** 2K by default; 4K and 8K on request.
- **Proposed in the ideas documents, built here:** "fit frame to content".
- **Not planned, as in the ideas documents:** reading depth, surfaces and outlines; video as input. Both stay in the parity table marked as such.

## Risks

- **Cut-out quality.** A cut-out serves as a layer and as a selection. If its edges are poor, both suffer. The recorded answers from [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) show what to expect; the fallback for selections is Apple Vision on the machine ([P2-S10](P2-S10-matting-and-subject-cut-out.md)).
