# Image editor and image projects — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

Image projects and the editor for layered images. It covers the image document with its stack of layers, everything Nano Banana 3 offers (layer split above all), and the editor that fills the window of an image project and opens as a tab in a video project.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md), [AI providers](../ai-providers/IDEA.md), [media engine and export](../media-engine/IDEA.md), [references and elements](../references-and-elements/IDEA.md), [graphics](../graphics/IDEA.md), [frames and layout](../frames/IDEA.md)
- **Used by:** [timeline and editing](../timeline-and-editing/IDEA.md), [3D scenes and directed video](../scenes-and-directed-video/IDEA.md), [desktop app](../desktop-app/IDEA.md)
- **Built in:** The image slice in stage 1, from the command line. The rest of what Nano Banana 3 offers in stage 2. The editor itself is the first thing built in stage 3.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| Layered still export | Layered SVG and a folder of PNGs; no PSD (decided 2026-12-11) |

## Terms

- **Image document**: one layered image, made of a canvas size and a stack of layers. An image project holds only these; in a video project every image is one as well.
- **Layer**: one piece of an image document: a full-canvas transparent PNG, or an SVG. A layer split produces layers; they can also be generated, cut out or added by hand. On a timeline each layer can become a clip on its own track.

## Image projects and the image editor

Decided 2026-12-11. A project is created as an image project or as a video project.

| | Image project | Video project |
|---|---|---|
| Is about | Making images with Nano Banana 3 | Making video from images, footage and graphics |
| Main view | The image editor: a canvas with a stack of layers | The timeline |
| Holds | Image documents, references, brand | The same, plus sequences, video, audio and speech |
| Keys needed | Gemini | Gemini and Higgsfield; a speech key for transcripts |
| Exports | Flat images, transparent PNGs, layered images | Video, and everything an image project exports |

This replaces the earlier plan that a still is a timeline one frame long. That plan saved building a second editor, but masks, cut-outs and layers need a canvas with selections, not tracks and a playhead.

**One image editor in both kinds.** In an image project it fills the window. In a video project, right-clicking an image in the library or on the timeline offers "Open in image editor", and the image opens in a new tab next to the timeline. It is the same editor with the same commands in both places.

**Image document.** The thing the image editor works on:

- A canvas size and a stack of layers. A layer is a full-canvas transparent PNG, or an SVG with live text.
- Each layer has a name, visibility, a frame and optionally a mask. The frame holds position, size, rotation, fit, crop, opacity and blend mode ([frames and layout](../frames/IDEA.md), decided 2026-12-11). A layer that comes from a split starts with a frame covering the whole canvas.
- Each layer keeps its takes and its origin record ([project core](../project-core/IDEA.md)), and so does the document as a whole.
- Proposal: an image project can hold several image documents, shown as tabs and sharing the project's references and brand. Another format (4:5, 9:16) is another document, the way a video project has one sequence per format.

### Everything Nano Banana 3 offers

Decided 2026-12-11: an image project fully supports what the model offers, layering above all. Proposed rule to make that checkable: every documented capability of the model is a command and has a place in the image editor. The table below is the checklist, and a capability the model gains later gets a new row. It reflects the documentation as read on 2026-12-11; details are in [AI providers](../ai-providers/IDEA.md).

| Nano Banana 3 can | In the image editor | Limits and unknowns |
|---|---|---|
| Split an image into 3 to 6 layers | "Split into layers", optionally with a list of the items to separate. The bottom layer arrives as a complete background, filled in where objects were removed | Steered only through the prompt. Splitting a layer again and names for the returned layers are not documented |
| Cut out objects: one, several, or the ones marked on the image | "Cut out into a layer" by naming or clicking an object; the same cut-out also serves as a selection | |
| Generate onto a transparent background | "Add layer": a new object generated straight onto transparency and placed in the stack | |
| Edit strictly inside a mask | Select an area by rectangle, lasso, brush or a click on an object; only that area changes | Documented for images up to 2K only |
| Edit a region marked by a sketch or a note | Draw on the canvas (a circle, an arrow, a few words). The clean image and the marked copy are sent together | |
| Edit by prompt, turn after turn | A prompt field under the canvas acts on the selected layer or on the whole picture. Each edit adds a take, and the chain of edits is the history | The conversation is kept on Google's side; for how long was not found |
| Follow exact colour codes and font names | The brand kit's colours and fonts are filled into the prompt | |
| Generate from text at 1K, 2K, 4K or 8K in a chosen shape | A new image document, or a new layer, from a prompt | Sources disagree on whether 4K and 8K are generated directly or upscaled |
| Generate an SVG with live text and separate groups | "Add vector layer" from a prompt; its text is edited in place ([graphics](../graphics/IDEA.md)) | Takes a text prompt only, in one turn. Passing in an existing image or SVG is not documented |
| Upscale to 2K, 4K or 8K | "Upscale" on a document or a layer, usually the last step before export | Accepts no prompt. 8K needs an input of at least 2K. Whether transparency survives is unknown |
| Use reference images | Elements and references, exactly as in [references and elements](../references-and-elements/IDEA.md) | Up to 14 per request according to one third-party article |
| Render text inside a picture and translate it | Edit presets such as "change the wording" and "translate to …" | |
| Think longer on hard tasks, in three levels | An effort setting per generation; the layer split uses the highest | |
| Ground a generation in a web search | A switch on generate | Not available for SVG |
| Run requests as a batch at half price | "Generate later": many takes or variants queued at half the cost | |
| Read depth, surfaces and object outlines from an image | Not planned yet. Depth could later drive the keyframes-only motion of [timeline and editing](../timeline-and-editing/IDEA.md) | Advertised without API details |
| Take video as input | Not planned yet | What it does with video was not described |
| Mark its output as AI-generated (SynthID, C2PA) | Nothing to build for single images | A flattened export is a new file, so it has to be marked again ([media engine and export](../media-engine/IDEA.md)) |

### What the editor does without the model

Moving, scaling, rotating and cropping layers through their frames; reordering, hiding and naming them; opacity and blend modes; cropping and resizing the canvas; the basic colour controls and the rectangle, ellipse and subject masks of [timeline and editing](../timeline-and-editing/IDEA.md); editing the text of vector layers; drawing selections and notes for the model.

Proposal: no brushes, retouching tools or filters. Changing pixels is the model's job. The editor arranges, selects and asks. This keeps the image editor small, and it lets the same code that draws a video frame draw an image document.

**Text.** Text that should stay editable is a vector layer ([graphics](../graphics/IDEA.md)). Text that belongs to the picture itself, such as a shop sign or the label on a bottle, is rendered by the model and changed by a prompt.

### Between image and video

- In a video project every image is an image document. On the timeline it sits as one clip, or unpacked with each layer as a clip on its own track. Unpacked, every clip takes over the frame of its layer.
- Proposal: the clips point at the document instead of holding a copy. An edit made in the image editor tab shows on the timeline at once, and a video generated from a layer that has since changed is marked out of date, the same way as after a reference change ([references and elements](../references-and-elements/IDEA.md)).
- Proposal: "Send frame to image editor" turns any frame of the timeline into a new image document, to repair it or to start a new shot from it.
- Proposal: an image project can be upgraded to a video project in one step. A video project holds everything an image project holds plus sequences, so nothing is lost. There is no way back.

### Export

A flat PNG at a chosen size, with or without transparency; the layers as a layered SVG or as a folder of PNGs (decided 2026-12-11; PSD export is not needed); a vector layer as an SVG file. Proposal: JPEG and WebP as further flat formats.

## Layer split

- Nano Banana 3 splits one image into 3 to 6 full-canvas PNG layers in a single request. Full-canvas means no alignment work: stacked in order, they make the picture whole again.
- The layers of one image stay together as an image document. Splitting, changing and managing them happens in the image editor, in both project kinds.
- Regenerating one layer (new background, different product colour) leaves the others untouched. This is the main advantage over flat clips.

Found 2026-12-11 in the model's documentation: the split is steered through the prompt, by naming the items to separate; there is no setting for the number or the names of the layers. The bottom layer comes back as a complete background, filled in where objects were removed. Still unknown: whether a layer can be split again, whether the layers come back with names, and how good the filled-in background is.

## Example flows

**Poster (image project).** Create an image project at 4:5. Generate the poster and split it into layers. Click the bottle to select it and change its label inside that selection. Swap the background layer. Add the headline as a vector layer and fix its wording by typing. Upscale to 4K, then export once flat and once as layers.

**Fixing an image from the timeline (video project).** The mug in a product ad has the wrong colour. Right-click its clip and choose "Open in image editor"; the layered image opens in a new tab. Change the mug layer by prompt and pick the best take. Back on the timeline the still is already updated, and the clip that was animated from the old mug is marked out of date.

## Risks

- **Two editors.** An image editor beside a timeline editor is more to build and to keep consistent. It stays affordable only if the image editor does no pixel work of its own and shares layers, drawing code and commands with the video side.

## Questions, decided and open

- Q12. **Layered still export.** Decided 2026-12-11: layered SVG and a folder of PNGs. PSD export is not needed.
- Q26. **How many images in an image project?** Proposed: several image documents, shown as tabs, sharing references and brand.
- Q27. **Does the image editor get pixel tools of its own (brush, clone, heal, filters)?** Proposed: no. Pixels are changed by the model; the editor arranges, selects and asks.
- Q28. **Is an image on the timeline linked to its image document, or a copy of it?** Proposed: linked, so an edit in the image editor tab shows on the timeline at once.
