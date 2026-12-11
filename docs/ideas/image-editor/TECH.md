# Image editor and image projects — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### User interface

| For | Tech | Status | Why |
|---|---|---|---|
| Image editor canvas | The image document composited in Rust and shown in a `<canvas>`, like the preview; layer handles, selections and notes are web elements on top | Proposed | No second renderer |
| Layers panel | Order by dragging; name, visibility, lock, opacity and blend mode per layer; the takes of the selected layer | Proposed | |
| Selections | Rectangle, lasso and brush drawn in the UI and turned in Rust into a black-and-white PNG the size of the image. A click selects an object through Apple Vision on the machine; naming an object selects it through a Nano Banana 3 cut-out | Proposed | The masked edit needs exactly this file, and the local click costs nothing |
| Notes for region edits | Strokes and short texts drawn over the canvas and flattened onto a copy of the image, which is sent after the clean image | Proposed | The documented way to point at a region without a mask |
| Prompt field of the image editor | One field under the canvas that sends an edit for the selected layer, the selection or the whole picture; every result is a take | Proposed | It talks to the image model only; the product still has no chat |

The image editor, which is the whole window of an image project and one tab of a video project:

```
┌─────────────────────────────────────────────────────────┐
│ Tabs       poster 4:5 │ story 9:16 │ +                  │
├────────────┬──────────────────────────────┬─────────────┤
│ Library    │                              │ Layers      │
│  Images    │           Canvas             │  headline   │
│  References│                              │  steam      │
│  Brand     │                              │  mug        │
│            │                              │  background │
├────────────┴──────────────────────────────┼─────────────┤
│ Prompt     for the picture or a layer     │ Inspector   │
│ Takes      of the selected layer          │  properties │
├───────────────────────────────────────────┴─────────────┤
│ Status     running jobs · spend in this project         │
└─────────────────────────────────────────────────────────┘
```

### Project and data

| For | Tech | Status | Why |
|---|---|---|---|
| Image documents | One JSON file per image document in `images/`: the canvas size and the stack of layers, each with its asset, name, frame ([frames and layout](../frames/TECH.md)), visibility and optional mask. The layers' pixels are ordinary assets | Proposed | A split image stays one thing that can be opened, edited and exported |
| Images on the timeline | A clip points at an image document, shown flattened, or at one of its layers; nothing is copied | Proposed | An edit in the image editor tab shows on the timeline at once, and videos made from a changed layer are marked out of date through the origin record |

### CLI and MCP

| For | Tech | Status | Why |
|---|---|---|---|
| Image commands | One subcommand per Nano Banana 3 capability (generate, edit, masked edit, split, cut out, SVG, upscale) and the layer handling of an image document; the same in both project kinds | Decided (full support, 2026-12-11), Proposed (shape) | Everything the model offers is reachable by agents and scripts |
| Capability parity | A table in the repository lists every documented Nano Banana 3 capability with its command and its test against recorded answers | Proposed | Makes "fully supported" checkable and shows the gaps when the model changes |

### Media engine

| For | Tech | Status | Why |
|---|---|---|---|
| Image size | 2K by default; 4K and 8K on request, generated directly or reached with the upscale task, whichever spike 5 shows to be better | Decided (delegated) | Room to push in on a still without blur, at low cost. Masked edits are documented up to 2K, so upscaling comes last |
| Image documents | Drawn by the compositor as a single frame at canvas size. A vector layer is one captured frame from the graphics path ([graphics](../graphics/TECH.md)) | Proposed | A title looks the same in an image and in a video |
| Large canvases | Drawn at screen size while editing and at full size on export; `wgpu`'s default texture size limit has to be raised for 8K | Proposed, limit to verify | |

### Export

| For | Tech | Status |
|---|---|---|
| Image documents | Flat PNG via `image`, with or without transparency (JPEG and WebP proposed); layered export as a folder of PNGs and as layered SVG, with raster layers embedded as images and vector layers kept as live SVG | Decided (formats), Proposed (tech) |

## Choices that need a sentence more

**One image editor, two homes.** The image editor is one UI component and one set of core commands working on an image document. An image project shows it as the whole window; a video project opens it as a tab. It has no renderer of its own: an image document is a stack of layers, drawn by the same code that draws a video frame. The editor's own work ends at arranging layers and producing selections and notes. Every change to pixels is a call to the model, recorded as a take.

## Alternatives considered

| Option | What it offers | Why not now |
|---|---|---|
| A still as a timeline one frame long | No second editor to build | Replaced on 2026-12-11 by image projects. Masks, cut-outs and layers need a canvas with selections, not tracks and a playhead. |

## Facts to re-verify

- From memory, not checked: that `wgpu` limits textures to 8192 pixels per side by default and that Apple silicon allows more.
