# P5-S02 — Curves and LUT files

> Phase 5 · Deeper editing · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md), and [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) for the colour pass |
| Needed by | [P7-S01](../phase-7-ai-first-editing/P7-S01-colour-matching.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md) |
| Size | M |

## Goal

Colour correction is complete as required: curves and LUT files join exposure, contrast, saturation and white balance in the one colour pass. Generated pieces rarely match each other, and a look applied to all of them is the quickest way to make them belong together.

## Scope

### Curves

1. A curve maps input brightness to output brightness through a handful of points. One curve for all channels together, and one each for red, green and blue.
2. `colour curve <target> [--channel rgb|r|g|b] "<x,y x,y …>"` sets a curve by its points. `colour curve <target> --reset` clears it.
3. The points are joined smoothly, in a way that never overshoots, and the curve is baked into a small lookup texture for the shader.
4. Curves run in the colour pass of [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md), after the four basic controls, in an order that is written down.

### LUT files

5. `.cube` files are read and loaded as 3D textures. One-dimensional `.cube` files are supported as well.
6. `lut import <file>` copies a LUT into the project as an asset. `lut list` shows the project's LUTs.
7. `colour lut <target> <lut> [--strength <0..1>]` applies one to a clip or a layer. The strength blends between the corrected and the uncorrected picture.
8. A LUT sits last in the colour pass by default, as a look on top of the correction. `--first` puts it at the start, for a LUT that converts from a camera's log format.
9. The product ships no LUTs. A file's licence is its owner's business.

### A look for many clips

10. `colour copy <from> <to…>` copies the whole correction of one clip to others.
11. `colour set --track <track>` and `colour lut --track <track>` apply a correction to everything on a track. `--sequence` applies it to the whole sequence, after everything is stacked.
12. A track or sequence correction is stored on the track or sequence, not copied onto each clip, so it can be changed in one place.

### Scopes

13. A person cannot grade by eye alone. A small scope beside the preview shows a histogram and a waveform of the picture under the playhead, worked out on the GPU.
14. `colour stats [--sequence] --at <time>` returns the same numbers for an agent: the brightness range and the average colour of the picture or of a clip. This is what an agent needs to bring two clips together.

### In the app

15. A curves editor in the inspector's colour section: points added by click, dragged, removed by dragging out; a channel switch; the histogram drawn behind the curve.
16. A LUT menu with the project's LUTs and "import…", and a strength slider.
17. A before-and-after split in the preview.
18. Corrections on a track are shown in the track's header; a correction on the sequence is in the sequence's settings.

### Layers of image documents

19. Curves and LUTs work on layers as they do on clips, because the colour pass is shared. This is colour control, which the image editor has, not a filter.

## Commands

| Command | Does |
|---|---|
| `colour curve <target> [--channel] "<points>"` | Sets a curve |
| `lut import <file>`, `lut list` | Manage LUT files |
| `colour lut <target> <lut> [--strength] [--first]` | Applies a LUT |
| `colour copy <from> <to…>` | Copies a correction |
| `colour … --track <track> \| --sequence` | A correction for many clips |
| `colour stats --at <time>` | Brightness range and average colour |

## Not in this sprint

- Matching colour between clips automatically: [P7-S01](../phase-7-ai-first-editing/P7-S01-colour-matching.md). `colour stats` and `colour copy` are its building blocks.
- HDR and wider colour spaces. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items). Everything here is standard dynamic range, 8-bit.
- Colour wheels and secondary corrections by colour range. Not asked for.

## Done when

- [ ] An S-shaped curve raises contrast as the same curve does in another editor, within a small tolerance.
- [ ] A `.cube` file gives the same picture as a reference application for the same file.
- [ ] A LUT at half strength lies between the two pictures.
- [ ] A correction on a track changes every clip on it, and changing it once changes them all.
- [ ] Curves and LUTs look the same in preview and export.
- [ ] `colour stats` returns numbers that let an agent tell a warm clip from a cool one.
- [ ] A clip without curves or LUTs costs no more to draw than before.

## Tests

- Golden frames for a set of curves and for two reference LUTs.
- Unit tests of the curve through its points: monotone, no overshoot.
- A parser test with `.cube` files of both kinds and with broken ones.

## Open points

- **Decided 2026-12-11:** curves and LUT files are required, after the first version.
- **Proposed in the ideas documents, built here:** one WGSL pass with curves; `.cube` LUT files as 3D textures.
- **Proposed by this plan:** corrections on a track and on a sequence; the scope and `colour stats`.

## Risks

- **8-bit banding.** Strong curves on 8-bit pictures show steps in smooth gradients. The pass works in floating point inside the shader, which helps; more depth than that is not planned.
