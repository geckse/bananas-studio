# P2-S05 — Graphics I: text, fonts, templates

> Phase 2 · Full generation toolset · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md), [P2-S01](P2-S01-takes.md) |
| Needed by | [P2-S06](P2-S06-graphics-brand-snippets-helper.md), [P2-S07](P2-S07-image-export-and-labelling.md), [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md), [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| Components | [Graphics](../../ideas/graphics/IDEA.md) |
| Size | M |

## Goal

There is no separate text tool: all text on screen is real text inside a graphic. This sprint makes that text changeable by command, makes fonts dependable, and makes a graphic reusable by giving it parameters. A title can start from a plain template that ships with the product, without a generation and offline.

## Scope

### Text that can be addressed

1. When an SVG enters the project, from the model or from a file, every text element and every group gets a stable id if it has none. Graphics that entered in phase 1 are prepared the first time they are touched.
2. `graphic text list <graphic>` returns every piece of text with its id, its content, its font, size and colour.
3. `graphic text set <graphic> <id> "<new text>"` changes a piece of text. `--font`, `--size` and `--colour` change how it looks. The artwork around it stays untouched.
4. The change is written into the SVG file in Rust with an XML library (`quick-xml`). CLI, MCP and later the app use this one command.
5. SVG text does not wrap by itself. Text with line breaks is written with each line as its own `<tspan>`, placed by the font's line height.
6. The same commands work on real text in an HTML graphic, addressed by the id of its element.
7. A graphic that draws its text itself, on a canvas for example, exposes the text as a parameter instead (see below).
8. Changing text changes the file, which triggers a new bake or a new captured picture, as built in [P1-S06](../phase-1-first-slices/P1-S06-vector-layer-and-export.md) and [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md).
9. The commands work on vector layers of image documents and on graphics clips alike.

### Fonts

10. Font files are stored in the project, so the same text looks the same on every machine. `font add <file>` and `font list`.
11. Capture makes the project's fonts available to the page and waits for `document.fonts.ready`.
12. Font names in a generated SVG are matched to the font files in the project. A name with no file is flagged: in `graphic text list`, in `image show`, and in `timeline show`.
13. `font match <name> <font>` tells the project which stored font stands in for a name.

### Parameters and templates

14. A graphic can declare parameters in a parameter file in its folder: name, type (text, number, colour, duration, picture), a default and a short description.
15. Parameters reach the page as CSS custom properties and as a small data object, so SVG, CSS and scripts can all use them.
16. `graphic params <graphic>` lists them. `graphic fill <graphic> name="Mia Berg" title="Barista"` sets them, and the graphic is captured again.
17. `graphic template save <graphic> <name>` saves a graphic with its parameters as a template in the project. `graphic template list` shows the project's templates and the ones that ship with the product.
18. `graphic add --template <name> [param=value …] --at <time> --for <length>` makes a new graphic from a template.

### Text templates

19. The product ships a small set of plain text SVG templates: a headline, a headline with a subline, a lower third, a centred caption line. They cost nothing and work offline.
20. `image layer add <image> --template headline text="Slow mornings"` and the same for a graphics clip.
21. Restyling a template with Nano Banana 3 is built the way [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) found possible. The SVG task is documented as taking a text prompt only. If an existing SVG cannot be handed in, restyling means: describe the template's text and layout in the prompt, generate a new SVG, and carry the wording over. If that keeps too little, restyling is not offered and the parity table says why.

## Commands

| Command | Does |
|---|---|
| `graphic text list <graphic>` | Lists the text of a graphic |
| `graphic text set <graphic> <id> "<text>" [--font] [--size] [--colour]` | Changes a piece of text |
| `font add <file>`, `font list`, `font match <name> <font>` | Manage the project's fonts |
| `graphic params <graphic>`, `graphic fill <graphic> key=value …` | Read and set parameters |
| `graphic template save\|list` | Manage templates |
| `graphic add --template <name> …`, `image layer add … --template <name> …` | A graphic or vector layer from a template |
| `graphic restyle <graphic> "<look>"` | Restyles with the model, if [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) allows |

## Not in this sprint

- The brand's colours and fonts flowing into every graphic; the animated snippets; the time helper: [P2-S06](P2-S06-graphics-brand-snippets-helper.md).
- Editing text in place over the canvas or the preview: [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) and [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md).
- Captions from speech: [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md).

## Done when

- [ ] A headline generated by the model has its wording changed by command, and nothing else in the SVG differs.
- [ ] A two-line text keeps its line spacing after one line is retyped.
- [ ] A generated SVG that names a font the project lacks is flagged, and `font match` clears the flag.
- [ ] A lower third saved as a template is filled with a name and a title in one command.
- [ ] A headline from a shipped template is on a vector layer with no model call and no network.
- [ ] Each text change bakes the graphic again and can be undone.

## Tests

- Snapshot tests of SVG files before and after text changes: only the intended nodes differ.
- Golden frames of text with line breaks and of a filled template.
- A test that the same text gives the same picture on a machine without the font installed system-wide.

## Open points

- **Decided 2026-12-11:** no separate text tool; text templates ship with the product; the model can restyle one.
- **Open since then:** how restyling works. Settled here from the [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) report.
- **Proposed in the ideas documents, built here:** stable ids on import, `quick-xml`, one `<tspan>` per line, fonts stored in the project.

## Risks

- **Generated SVG is messy.** Text may arrive as outlines, or split letter by letter. [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) shows how often. Text that is not real text cannot be edited; the command says so, and the way out is a new generation or a template.
