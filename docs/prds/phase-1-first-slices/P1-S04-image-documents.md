# P1-S04 — Image documents and the first image commands

> Phase 1 · First slices · Image slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S03](P1-S03-provider-layer-nano-banana-client.md) |
| Needed by | [P1-S05](P1-S05-compositor-and-frames.md), [P1-S06](P1-S06-vector-layer-and-export.md), [P1-S08](P1-S08-video-project-model.md) |
| Components | [Image editor and image projects](../../ideas/image-editor/IDEA.md), [project core](../../ideas/project-core/IDEA.md) |
| Size | M |

## Goal

The image document exists: a canvas size and a stack of layers, kept as one file. An image can be generated into a document, split into layers, and changed, one layer by prompt and one area inside a mask. Nothing is drawn yet; the commands work on files and the result can be read back.

## Scope

### The image document

1. One JSON file per image document in `images/`: an id, a name, the canvas size, and the stack of layers from bottom to top.
2. A layer has an id, a name, a kind (raster or vector), its takes with the active one named, a frame, a visibility switch, a lock switch and a place for an optional mask. A raster layer is a full-canvas transparent PNG.
3. The frame of a new layer is `inset: 0; object-fit: contain`, stored as CSS text. Nothing reads it before [P1-S05](P1-S05-compositor-and-frames.md).
4. Each layer keeps a list of takes from the start, with one entry. So does the document's source picture (see 6). The commands that list, add and switch takes come in [P2-S01](../phase-2-generation-toolset/P2-S01-takes.md); the file shape does not change then.
5. The layers' pixels are ordinary assets. The document only points at them.

### The source picture

6. A document has a source picture: the flat image it was generated as or made from. Layers that come from a split remember which source they were split from, through their origin records.
7. Changing the whole picture by prompt produces a new source picture. Layers split from the old one are then out of date. In this sprint that is recorded and shown by `image show`; marking and regenerating are built in [P2-S01](../phase-2-generation-toolset/P2-S01-takes.md) and [P2-S04](../phase-2-generation-toolset/P2-S04-references-and-elements.md).

### Commands

8. `image generate "<prompt>"` creates a new document from a generation. Size defaults to 2K. `--shape`, `--background`, `--effort` and `--search` pass the model's settings through. In an image project created with `--size`, that shape is the default.
9. `image split <image> [--separate "mug, steam, table"]` replaces the single layer with the returned layers. The bottom layer is named `background`. The others are named from the list of items where one was given and it can be matched, and numbered otherwise, as [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) found.
10. `image edit <image> --layer <layer> "<instruction>"` sends that layer and puts the result in its place as a new take. The other layers are untouched. This is the main advantage over flat clips and is tested as such.
11. `image edit <image> --mask <file.png> "<instruction>"` changes only the white area of the mask. With `--layer` it acts on that layer, without it on the source picture. The mask must match the image in size.
12. `image edit <image> "<instruction>"` without a layer or a mask changes the whole picture.
13. `image list` and `image show <image>` read documents back: canvas, layers in order, names, visibility, what each layer was made from, and which layers are out of date.
14. Every one of these is a job with an estimate, a placeholder on its target, and an undo.
15. All image commands work in both project kinds.

## Commands

| Command | Does |
|---|---|
| `image generate "<prompt>" [--size] [--shape] [--background] [--effort] [--search]` | A new image document from a generation |
| `image split <image> [--separate "<items>"]` | Splits the picture into layers |
| `image edit <image> [--layer <layer>] [--mask <file>] "<instruction>"` | Changes the picture, one layer, or the area inside a mask |
| `image list`, `image show <image>` | Read image documents |

## Not in this sprint

- Drawing a document: [P1-S05](P1-S05-compositor-and-frames.md).
- Vector layers and export: [P1-S06](P1-S06-vector-layer-and-export.md).
- Adding, reordering, renaming, hiding and removing layers by command; several documents handled as a set; cut-outs; upscaling: [P2-S02](../phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md).
- Edit chains, marked-up copies, masks above 2K, presets, batch: [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md).
- Take commands: [P2-S01](../phase-2-generation-toolset/P2-S01-takes.md). Until then an older take can only be brought back with `undo`.

## Done when

- [ ] `image generate` leaves a document with one layer whose asset has a complete origin record.
- [ ] `image split` leaves 3 to 6 layers, the bottom one named `background`, each pointing back at the source picture.
- [ ] `image edit --layer` changes one layer and leaves the assets of all others as they were.
- [ ] `image edit --mask` with a mask of the wrong size fails before anything is sent.
- [ ] After an edit of the whole picture, `image show` reports the split layers as out of date.
- [ ] Each command can be undone, and the old asset is still in the project.
- [ ] `--dry-run` shows the cost and the request without sending it.

## Tests

- Snapshot tests of the document file after each command, against recorded answers.
- A test that an edit of one layer leaves the hashes of the other layers unchanged.

## Open points

- **Proposed by this plan:** the source picture with its own takes, and layers that remember their source. It follows from two lines of the ideas documents: "each layer keeps its takes … and so does the document as a whole", and "switching the take of an image that was split marks its layers as out of date". To confirm here.
- **Proposed in the ideas documents, built here:** one JSON file per document, layers as ordinary assets.
- **From [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md):** how returned layers are named and ordered; whether a layer can be split again. If it can, `image split --layer` is added in [P2-S02](../phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md).

## Risks

- **A split that changes the picture.** If the stacked layers do not give back the original image, the core idea suffers. [P1-S05](P1-S05-compositor-and-frames.md) can show it; this sprint already stores the source picture so the two can be compared.
