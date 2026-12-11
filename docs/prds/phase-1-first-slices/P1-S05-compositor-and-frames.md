# P1-S05 — Compositor and frames in their smallest form

> Phase 1 · First slices · Image slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S04](P1-S04-image-documents.md), and the findings of [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) and [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md) |
| Needed by | [P1-S06](P1-S06-vector-layer-and-export.md), [P1-S08](P1-S08-video-project-model.md), [P1-S10](P1-S10-sequence-render.md) |
| Components | [Media engine and export](../../ideas/media-engine/TECH.md), [frames and layout](../../ideas/frames/TECH.md) |
| Size | L |

## Goal

An image document is drawn by the GPU into one picture, with every layer placed by its frame. The same compositor will later draw video, the preview and the export. A frame can be set and read back as CSS, and an agent can ask for a small picture of the result.

This sprint assumes Q35 was decided as proposed: the compositor draws frames.

## Scope

### The compositor

1. A compositor on `wgpu` (Metal on macOS) with shaders in WGSL. It runs without a window, so the CLI can use it.
2. It draws an image document as a single picture: the layers from bottom to top, each drawn into its frame.
3. Colour is standard dynamic range, sRGB, 8-bit, with premultiplied alpha, converted where [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) found it right.
4. It draws at any size: the canvas size for export, a smaller size for a quick look.
5. Pixel work runs on dedicated threads and talks to the rest of the core through channels, so it never blocks waiting work.

### Frames, smallest form

6. A frame is CSS declarations as plain text, read with the parser crate chosen in [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md).
7. Supported in this sprint:

   | Group | Properties |
   |---|---|
   | The box | `left`, `top`, `right`, `bottom`, `inset`, `width`, `height`, `aspect-ratio` |
   | The picture in the box | `object-fit` (`contain`, `cover`, `fill`), `object-position`, `object-view-box` |
   | The look | `opacity` |

8. Units are percent of the canvas and `px` in canvas pixels.
9. The starting values are `inset: 0; object-fit: contain`. This differs from CSS, where `object-fit` starts as `fill`, and the difference is written into the help text.
10. Anything else is refused with an error that lists the supported properties. This includes the rest of the first property list, which arrives in [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md).
11. Working out a frame is plain arithmetic: percent of the canvas, `aspect-ratio`, then the fit rectangle. The source is first cut down to its view box. `contain` scales by the smaller of the two ratios between box and source, `cover` by the larger, and `object-position` spreads the difference. Cropping is a matter of texture coordinates and never touches pixels.
12. A new frame covers the whole canvas and shows its picture whole, so the layers of a split stack back into the original picture without any frame being set.

### Commands

13. `frame set <image> --layer <layer> "<css>"` replaces the frame of a layer. It is undoable.
14. `frame show <image> --layer <layer>` returns the frame as CSS and the worked-out box in canvas pixels, as JSON.
15. `snapshot <image> [-o file.jpg] [--size <n>]` draws the document at a small size and writes a JPEG. This is how an agent sees.

## Commands

| Command | Does |
|---|---|
| `frame set <target> "<css>"` | Sets the frame of a layer (clips from [P1-S08](P1-S08-video-project-model.md)) |
| `frame show <target>` | Returns the frame and its box in pixels |
| `snapshot <image> [-o <file>] [--size <n>]` | A small picture of the document |

## Not in this sprint

- `rotate`, `scale`, `translate`, `transform-origin`, `border-radius` and `mix-blend-mode`: [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md).
- Keyframes: [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md). Layouts: [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md).
- Outlines of the frames in a snapshot: [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md).
- Video: [P1-S09](P1-S09-video-in-the-engine.md) and [P1-S10](P1-S10-sequence-render.md).
- Vector layers. A vector layer is skipped with a warning until [P1-S06](P1-S06-vector-layer-and-export.md).
- Canvases of 4K and 8K: [P2-S07](../phase-2-generation-toolset/P2-S07-image-export-and-labelling.md).

## Done when

- [ ] The layers of a split, drawn with untouched frames, match the source picture within a small tolerance.
- [ ] `frame set` with `width: 40%; right: 5%; bottom: 5%; aspect-ratio: 1; object-fit: cover` puts a layer where a browser would put it.
- [ ] `object-view-box` crops the source before fitting.
- [ ] `frame set` with `display: flex` fails and lists what is supported.
- [ ] `frame show` returns the same box the compositor drew.
- [ ] `snapshot` works from a terminal with no window open.

## Tests

- Golden frames: a fixed project is drawn and compared against stored images. They run where [P0-S01](../phase-0-experiments/P0-S01-repository-foundation.md) decided.
- For each supported property, the agreement test started in [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md): the same CSS drawn by headless Chromium and by the compositor, compared within the tolerance found there.
- Unit tests for the frame arithmetic, with boxes given in different ways that must come out equal.

## Open points

- **Decided in [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md), used here:** Q35 and the CSS parser crate.
- **Proposed in the ideas documents, built here:** the starting values, the units, the refusal with a list.
- **Chosen by this plan:** which properties count as the smallest form. See "Planning choices" in the [plan overview](../README.md).

## Risks

- **Two renderers that disagree.** Graphics will come from a browser and frames from the compositor, and both claim CSS. The agreement tests exist from the first property on, so a difference shows when a property is added and not when a user finds it.
