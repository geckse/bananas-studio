# P2-S07 — Image export in full and AI labelling

> Phase 2 · Full generation toolset · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S02](P2-S02-nano-banana-generating-and-layers.md), [P2-S05](P2-S05-graphics-text-and-templates.md) |
| Needed by | [P2-S11](P2-S11-sequences-and-video-export.md), [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Components | [Image editor and image projects](../../ideas/image-editor/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | M |

## Goal

An image document can be exported in every planned form, at any size up to 8K, and an export that contains generated material says so in its metadata. This closes the image side of phase 2: the poster flow runs from the command line from start to export.

## Scope

### Flat export

1. `image export <image> -o <file>` writes PNG, JPEG or WebP, chosen by the file ending or `--format`.
2. PNG and WebP with or without transparency. JPEG is always opaque; a document with a transparent background gets a background colour, white unless `--background` says otherwise.
3. `--size` exports at another size than the canvas. Raster layers are scaled; vector layers are captured again at the target size, so text stays sharp.
4. `--quality` for JPEG and WebP.
5. Hidden layers are left out. `--layer <layer>` exports one layer alone.

### Layered export

6. `--layers png` writes a folder of full-canvas PNGs with a small file listing order, names and frames. Decided 2026-12-11; no PSD.
7. `--layers svg` writes one layered SVG: raster layers embedded as images, each in a named group, vector layers kept as live SVG with their text editable.
8. In the layered SVG each layer's frame is written as the matching SVG placement, so the file looks like the document when opened elsewhere.
9. `image export <image> --layer <vector layer> -o <file.svg>` writes a vector layer as its own SVG file, with its fonts named.

### Large canvases

10. Documents are drawn at screen size while they are worked on and at full size on export.
11. Canvases up to 8K are drawn at full size. `wgpu`'s default texture limit is raised where the device allows it, as [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) measured. Where it does not, the picture is drawn in tiles and joined.
12. Memory is checked before an 8K export starts, and a clear error names what is missing.

### AI labelling

13. When a document contains generated material, the export carries the IPTC digital-source-type mark in its metadata. Whether it does is worked out from the origin records of the layers.
14. Nano Banana 3 marks its own outputs with SynthID and C2PA. A flattened export is a new file, so it is marked again.
15. `--report` writes a small JSON file next to the export that lists the generated assets and the models used.
16. A document made only of imported pictures and hand-written SVG is not marked.

### Presets

17. A "still" preset exists for both project kinds: a flat PNG at canvas size. It is the first entry of the preset list that [P2-S11](P2-S11-sequences-and-video-export.md) completes for video.

### The poster flow

18. A script runs the poster flow of the image editor's example flows from the CLI, against recorded answers: create at 4:5, generate, split, select the bottle and change its label inside the selection, swap the background layer, add a headline from a template and fix its wording, upscale to 4K, export once flat and once as layers.

## Commands

| Command | Does |
|---|---|
| `image export <image> -o <file> [--format] [--size] [--quality] [--transparent] [--background]` | Flat export as PNG, JPEG or WebP |
| `image export <image> --layers png\|svg -o <path>` | Layered export |
| `image export <image> --layer <layer> -o <file>` | One layer alone; a vector layer as SVG |
| `--report` on export commands | Writes the export report |

## Not in this sprint

- Signed content credentials with the `c2pa` crate. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Video export and its presets: [P2-S11](P2-S11-sequences-and-video-export.md).
- The export dialog in the app: [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md).

## Done when

- [ ] The same document exports as PNG, JPEG and WebP, and each opens in Preview.
- [ ] An export at twice the canvas size has sharp text from its vector layers.
- [ ] The layered SVG opens in a browser looking like the flat export, and its text can be edited in a vector editor.
- [ ] An 8K document exports at full size, or fails before starting with a clear reason.
- [ ] An export with a generated layer carries the IPTC mark; one without does not.
- [ ] The report lists every generated asset and its model.
- [ ] The poster flow script passes.

## Tests

- Round-trip tests of each format.
- Golden frames at 4K, and at 8K where the test machine allows.
- A metadata test that reads the mark back with an outside tool (`exiftool` through a test helper).
- The poster flow as an end-to-end test.

## Open points

- **Decided 2026-12-11:** layered SVG and a folder of PNGs; no PSD.
- **Proposed in the ideas documents, built here:** JPEG and WebP as further flat formats.
- **Decided (delegated), details to verify here:** the IPTC digital-source-type values, and which of them fits a composite of generated and other material. The value used is written into `PRIVACY.md` and the guide.
- **Fact to check:** `wgpu`'s texture limit on Apple silicon, from the [P0-S03](../phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) report.

## Risks

- **Marks that are lost.** Many platforms strip metadata on upload. The mark is what the product can do; the report is the record that stays with the person.
