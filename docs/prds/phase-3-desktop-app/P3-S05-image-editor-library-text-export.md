# P3-S05 — Image editor IV: library, references, brand, text in place, export

> Phase 3 · Desktop app · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S03](P3-S03-image-editor-prompt-takes-ai.md), and [P2-S04](../phase-2-generation-toolset/P2-S04-references-and-elements.md) to [P2-S07](../phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) for the commands behind it |
| Needed by | [P3-S06](P3-S06-packaging-and-image-release.md) |
| Components | [Desktop app](../../ideas/desktop-app/TECH.md), [references and elements](../../ideas/references-and-elements/IDEA.md), [graphics](../../ideas/graphics/TECH.md), [image editor](../../ideas/image-editor/IDEA.md) |
| Size | L |

## Goal

The image editor is whole. The library holds everything that is not on the canvas, references are dropped in from the file system, the brand is set in one place, text on a vector layer is fixed by typing, and the document is exported. With this the poster flow is done by hand from start to export.

## Scope

### The library

1. The library panel of an image project has three tabs: images, references and brand.
2. **Images**: the documents of the project and the imported pictures, as small pictures. Dragging a picture onto the canvas adds it as a layer. Files dropped from the file system are imported.
3. Things with takes show a count, and things out of date show a mark.

### References

4. The references tab lists the elements with their kind, their description and their reference pictures. The primary reference is marked.
5. A new element is made with a name, a kind and a description. Alternative names and the switch "applies to every generation" are in its detail view.
6. Files are dragged in from the file system and dropped on an element. Tauri's drag-and-drop events deliver the paths, and the files are copied into the project.
7. Anything in the project can become a reference: "use as reference" in the right-click menu of a layer, a take or a document.
8. "Replace reference" creates a new version. The old version stays visible in the element's history.
9. After a reference changed, a banner says what happened and how much is affected: "@Mia changed. 3 layers are out of date." It offers "regenerate", with the cost of all of them, for the selected ones or for all. Nothing regenerates by itself.
10. Where an element is used can be seen from the element: the layers and documents made with it.

### Brand

11. The brand tab holds the logo, the colours with their names, and the fonts with their roles. Each can be added, changed and removed. It writes the `brand/` folder through the commands of [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md).
12. A change shows at once in every vector layer that uses a brand property.
13. Font files are added here. Fonts that a vector layer names and the project lacks are listed with a "match to…" action.

### Text in place

14. A click on a line of text of a vector layer puts a cursor into it, over the canvas. The line is retyped there; the artwork around it stays untouched.
15. Font, size and colour of the selected text are in the inspector. The brand's fonts and colours are offered first.
16. Line breaks are typed with Return and written as one `<tspan>` per line.
17. Leaving the text writes the change through `graphic text set`. The layer is captured again, and the canvas shows the result.
18. Text that is not real text (outlines, or text drawn on a canvas) cannot be clicked into. If the graphic exposes it as a parameter, the inspector shows the parameter's field instead.
19. Text that belongs to the picture itself, such as a shop sign, is changed by a prompt, through the "change the wording" preset.

### The code of a vector layer

20. "Edit code" opens the SVG in a code editor (CodeMirror 6) in a tab, beside a live view in a sandboxed `<iframe>` that has no access to the app's functions. Saving writes the file and captures the layer again.

### Templates

21. "Add vector layer" offers the shipped text templates and the project's own templates, each with a form for its parameters.

### Export

22. An export dialog: flat or as layers; PNG, JPEG or WebP; size; transparency; quality; and the report. It shows whether the file will be marked as AI-generated, and why.
23. The layered forms: a folder of PNGs, or a layered SVG. A vector layer can be exported alone as SVG.
24. The last export settings are remembered per document.

## Not in this sprint

- The media and graphics tabs of the library in a video project: [P3-S08](P3-S08-timeline-drawing-and-handling.md) and [P3-S13](P3-S13-graphics-and-scenes-in-the-app.md).
- Text editing in place over the video preview: [P3-S13](P3-S13-graphics-and-scenes-in-the-app.md).
- Scenes in the library: [P3-S13](P3-S13-graphics-and-scenes-in-the-app.md).

## Done when

- [ ] The poster flow is done by hand, start to export, by someone who did not build it.
- [ ] Product photos dragged from the Finder onto an element become its references.
- [ ] After a reference is replaced, the banner counts the right layers, and "regenerate" shows the cost before anything is spent.
- [ ] A headline is retyped on the canvas, with a line break, and nothing else in the SVG changed.
- [ ] Changing a brand colour changes the headline that uses it.
- [ ] The live view of the code editor cannot reach the app's functions, proved by a graphic that tries.
- [ ] The export dialog writes each format, and the mark is present exactly when the dialog said it would be.

## Tests

- Interface tests for drag and drop of references, replacing a reference, and the banner.
- A test of text editing in place against the SVG file.
- A sandbox test for the live view.

## Open points

- **Decided 2026-12-11:** a dedicated area for references; regeneration offered, never automatic; text edited in place.
- **Proposed in the ideas documents, built here:** Tauri drag-and-drop; CodeMirror 6; the sandboxed iframe.
- **Fact to check here:** that an iframe in the Tauri webview has no access to app functions. It depends on configuration and must be tested, not assumed.

## Risks

- **Text editing over a captured picture.** The cursor is a web element over a picture drawn by the compositor, so the two can be a pixel apart. The text is edited in a web element that uses the same font and placement as the SVG, and the picture beneath is hidden while typing.
