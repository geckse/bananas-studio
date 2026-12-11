# Bananas Studio — IDEA

> **Status: ideation only (2026-12-11).** Nothing here is built. This document holds what concerns the whole project; section 3 lists the project-wide decisions. Everything about a single component lives in that component's folder under [docs/ideas/](docs/ideas/README.md), and changes to a component are made there.

## 1. One-liner

A desktop editor for images and video where the raw material is generated instead of filmed. An image project is a layered image editor built around Nano Banana 3. A video project adds a timeline, where Higgsfield turns those images into video, and a rough 3D scene can direct how a shot moves. Everything the editor can do is also a command-line command that AI agents can call directly or through MCP.

## 2. The core idea

Most AI video tools hand back a finished, flat clip. If one thing in it is wrong, you re-roll the whole clip. Bananas Studio keeps every piece separate on a timeline, so each piece can be changed, regenerated or animated by itself.

The loop:

1. **Generate** an image with Nano Banana 3, or bring your own.
2. **Split** it into layers: background, subject, foreground objects, text. Each layer is a full-canvas transparent PNG, so the layers stack back into the original image.
3. **Animate** the layers that should move by sending them to a video model through Higgsfield. Layers that must stay sharp (a product, a logo) stay as stills and move with keyframes.
4. **Add graphics**: titles, lower thirds, overlays and illustrations as SVG/HTML animations on their own track.
5. **Arrange and fix by hand** on a normal timeline, then export.

An agent can do every step through the command line or MCP. A person can do or correct every step by hand.

Decided 2026-12-11: a project is either an image project or a video project. Steps 1 and 2, together with everything else Nano Banana 3 can do to an image, make up an image project ([image editor](docs/ideas/image-editor/IDEA.md)). A video project runs the whole loop, and any image in it opens in the same image editor.

Decided 2026-12-11: movement can be directed. A rough 3D scene with puppets and a camera shows how a shot should move, and the video model follows it instead of guessing from words ([3D scenes and directed video](docs/ideas/scenes-and-directed-video/IDEA.md)).

Decided 2026-12-11: every visual element sits in a frame. A frame is a box described in HTML and CSS terms: where the element is, how big it is, and how its picture is fitted and cropped inside (`object-fit: cover` and the like). Frames can be keyframed, so a camera picture can sit small in a corner, grow to the whole screen, and then share it with a screen recording, one third to two thirds. Agents set frames through the command line and MCP ([frames and layout](docs/ideas/frames/IDEA.md)).

## 3. Decided so far

Rows marked "delegated decision" were made by the assistant on request, favouring what is easy to build and important. They can be overturned like any other.

Decisions about a single component are listed in that component's IDEA.md (section 4).

| Topic | Decision |
|---|---|
| Name | Bananas Studio (decided 2026-12-11) |
| Project form | A feature-rich open source desktop project; no business model for now (decided 2026-12-11) |
| Audience | Solo creators and marketers |
| First-class outputs | Short social clips, ads and product videos, explainers and YouTube, stills and layered images |
| Editing model | Hand-editable throughout. Video projects are timeline-based; image projects are a canvas with a stack of layers and no timeline |
| Frames | Every visual element, clip or layer, sits in a frame described in HTML and CSS terms. Frames can be keyframed and are controlled through CLI and MCP (decided 2026-12-11) |
| Platform | macOS first, core kept portable for Windows/Linux later |
| First version | Stages 1 to 4 of the build order: CLI, MCP, the full generation toolset including 3D scenes and directed video, the desktop app with the image editor and the basic editing set, speech and own footage. Within each stage the image side is built first. Multicam, effects and the deeper editing features follow (delegated decision 2026-12-11, see section 7) |
| Licence | MIT or Apache 2.0, at the user's choice (delegated decision 2026-12-11) |
| Remaining topics | Privacy, open source housekeeping and the build order are decided in section 8. Agents, app layout, audio basics, export, disk use and setup are decided in their components (delegated decisions 2026-12-11) |

## 4. Components

The project is split into thirteen core components. Each has a folder under [docs/ideas/](docs/ideas/README.md) with an IDEA.md (what it is, what is decided, what is open) and a TECH.md (which tech for what). The overview there also shows what needs what, the build order by component, and where each question and experiment lives.

| Group | Component | Covers |
|---|---|---|
| Foundations | [Project core](docs/ideas/project-core/IDEA.md) | The project folder and its data model: project kinds, how each asset was made, takes, undo history, jobs |
|  | [AI providers](docs/ideas/ai-providers/IDEA.md) | The calls to Nano Banana 3, Higgsfield and speech to text; model shortlist, prompt assembly, spending guard |
|  | [Media engine and export](docs/ideas/media-engine/IDEA.md) | Decoding, the compositor, encoding, the working format, export |
|  | [Frames and layout](docs/ideas/frames/IDEA.md) | The box every visual element sits in: position, size, fit and crop, keyframes, named layouts |
| Features | [Image editor and image projects](docs/ideas/image-editor/IDEA.md) | Image projects, layered image documents, everything Nano Banana 3 offers |
|  | [Timeline and editing](docs/ideas/timeline-and-editing/IDEA.md) | Video projects: sequences, tracks, clips, keyframes, editing features, multicam |
|  | [References and elements](docs/ideas/references-and-elements/IDEA.md) | Named characters, products and looks, fed into prompts automatically |
|  | [Transparency](docs/ideas/transparency/IDEA.md) | Colour keying, matting, formats for transparent video |
|  | [Graphics](docs/ideas/graphics/IDEA.md) | Titles, captions and illustrations as SVG or HTML code; text, brand kit, snippets |
|  | [3D scenes and directed video](docs/ideas/scenes-and-directed-video/IDEA.md) | Rough 3D scenes in Blender that direct how a shot moves; motion references |
|  | [Speech and audio](docs/ideas/speech-and-audio/IDEA.md) | The speech track, cutting by text, captions, audio basics |
| Ways in | [CLI and MCP](docs/ideas/cli-and-mcp/IDEA.md) | The `bananas` command line and the same commands as MCP tools |
|  | [Desktop app](docs/ideas/desktop-app/IDEA.md) | The Tauri app for working by hand: layout, tabs, preview, AI buttons |

Terms, example flows, facts to re-verify and sources are kept with the components they belong to.

## 5. Technical direction

Only what follows from the decisions; details come later.

- **One Rust core, three front ends**: the core library holds the project model, the commands, the provider calls and the media pipeline. The CLI, the MCP server and the desktop app all sit on it.
- **Project as a folder**: one project is one folder of readable files, so it can be inspected, versioned and worked on from the command line.
- **Tauri UI**: image editor, timeline, preview, panels. The image editor is one component: the whole window in an image project, a tab in a video project.
- **Blender as the 3D engine** (proposed): a scene is a Blender file, rendered by Blender running in the background. The product has no 3D renderer of its own.
- **Media**: Apple frameworks on macOS for decode, encode and matting; ffmpeg as the portable base.
- **CSS as the language of placement** (proposed): a frame is written as CSS in project files, commands and the app. The compositor draws a fixed list of CSS properties itself; a browser draws only graphics. Whether a browser should draw everything instead is open ([frames and layout](docs/ideas/frames/IDEA.md), Q35).
- **Providers behind an interface**: Nano Banana 3 and Higgsfield are the first two, not the only possible ones. Both are young and their APIs will change.

Details are in [TECH.md](TECH.md) and in each component's TECH.md.

## 6. Tensions and risks

- **Audience against setup.** Solo creators and marketers are the target, but a CLI-first product with bring-your-own-keys for three services is technical. Buttons for common AI actions make the app useful without an agent, yet the first versions will exist as a command-line tool only. Expect technical creators to be the real first audience. An image project softens this: it needs one key and no video model.
- **Scope.** Four first-class outputs on top of a timeline editor is a lot. Playback, sync, caching and export are hard on their own, before any AI. The required features in [timeline and editing](docs/ideas/timeline-and-editing/IDEA.md) (speed, colour, transitions, multicam, masks, effects) are those of a full editor, and multicam brings long uploaded footage, which the engine must handle differently from short generated clips.

Risks that belong to one component are listed with it.

## 7. Build order and first version

Delegated decision 2026-12-11, ordered so that easy and important things come first.

| Stage | What gets built | Result |
|---|---|---|
| 0. Experiments | The experiments the first slices depend on: Nano Banana 3 API shape (every capability listed with the [image editor](docs/ideas/image-editor/IDEA.md)), key-colour video, graphics capture, transparent video round trip. Also blockout to video, because directed video stands or falls with it, and frames drawn by a browser and by the compositor, because that settles what the compositor has to be (proposed) | The biggest risks answered; the video shortlist confirmed or changed |
| 1. First slices | The image slice, then the video slice, both described below | One layered image and one clip made end to end from the command line and by an agent |
| 2. Full generation toolset | The rest of what Nano Banana 3 offers ([image editor](docs/ideas/image-editor/IDEA.md)), [3D scenes and directed video](docs/ideas/scenes-and-directed-video/IDEA.md), references and elements, takes, keyframes on frames, brand kit, snippets and text templates, subject cut-out, sequences per format, image export, guide and skill pack, setup commands, sample project | Everything generated can be made and managed without the app |
| 3. Desktop app | First the image editor: canvas, layers, selections, prompt field, takes, library, AI buttons, text editing in place. Then the video side: tabs, timeline with snapping, markers and ripple delete, preview, frames with handles and keyframes, the scene view with "Open in Blender", the basic editing set | Image projects usable by hand first, then hand editing of video, both on a working core |
| 4. Speech and own footage | Import of long recordings, speech track, cutting by text, filler removal, captions, audio basics, green-screen keying of uploads, layouts for camera and screen | Talking-head and explainer work |
| 5. Deeper editing | Speed ramps and smooth slow motion, curves and LUT files, more transitions, pen masks, one clip as the mask of another | |
| 6. Multicam and effects | Multicam with up to four angles; effects beyond keying | |

**The first version is stages 1 to 4.** Every required editing feature is in it in its easy form, called the basic editing set above: constant speed, reverse and freeze frame; cross-dissolve and dip to colour; exposure, contrast, saturation and white balance; rectangle and ellipse masks; a subject in front of text. The harder forms come in stage 5.

Delegated decision 2026-12-11: within each stage the image side is built first. It is the easier half, since it needs no timeline, no video engine and no second provider, and the video side stands on it. A release for image projects alone becomes possible as soon as the image editor of stage 3 works.

Not in the first version: multicam, speed ramps, smooth slow motion, curves and LUT files, further transitions, pen masks, effects beyond keying, generated transitions, automatic colour matching, Remotion compositions, Windows and Linux, recording, a 3D view inside the app.

### The first slices

Because the product is CLI first, the smallest things that prove the idea need no desktop app. Each slice is a row of CLI commands on one project folder, then the same through MCP.

The image slice comes first:

> Create an image project → generate an image → split it into layers → change one layer by prompt and one area inside a mask → add an SVG headline → export flat and as layers.

It needs the project folder, the Nano Banana 3 calls, the drawing of one frame and the command set, and nothing else: no timeline, no video model, no playback.

The video slice builds on it:

> Create a video project → generate and split an image as above → animate one layer and key it → add an SVG title → render a 9:16 clip.

It adds the parts that are new on the video side (layers on a timeline, the transparency pipeline, graphics capture over time) and skips everything that is not (audio and speech, multi-format, templates, uploads, and the classic editing features of [timeline and editing](docs/ideas/timeline-and-editing/IDEA.md)). The desktop app comes after both, on a core that already works.

The directed slice follows in stage 2:

> Build a scene from a script → render it in grey → dress the first frame with Nano Banana 3 → generate the shot with the grey render as motion reference → place it on the timeline, with the grey render kept as a take.

## 8. Project-wide questions and decisions

Question numbers count across the whole project. The questions that belong to a component are answered there; the [overview](docs/ideas/README.md#where-each-question-lives) says where each one lives.

- Q13. **Later business model.** Decided 2026-12-11: none for now. Bananas Studio is a feature-rich open source desktop project.
- Q14. **Name.** Decided 2026-12-11: Bananas Studio.
- Q24. **Which open source licence?** Delegated decision 2026-12-11: MIT or Apache 2.0, at the user's choice. This is the Rust convention and puts the fewest obstacles in the way of adoption. It also lets others build closed products on the code; a copyleft licence would be the choice if that should be prevented.

### Decisions on the remaining topics

Delegated decisions, made 2026-12-11 by the assistant on request, favouring what is easy to build and important. Any of them can be overturned.

| Topic | Decision |
|---|---|
| Build order and first version | Six stages after the experiments; the first version is stages 1 to 4, with the image side first within each stage (section 7) |
| Privacy, terms and name | No telemetry, no account, no server of ours. Data leaves the machine only to the providers the person set up, and only when a command needs it; a privacy note states what goes where. Each person uses the providers under their own account and terms. The name stays. Before the first public release: a trademark check on the name and a read of the providers' terms. No provider logos are used |
| Open source housekeeping | Licence: MIT or Apache 2.0 (Q24). Contributions with a sign-off line instead of a contributor agreement. Releases on GitHub as signed and notarised macOS builds, the CLI also through Homebrew. The project file carries a format version, and older projects are upgraded when opened |

Left for later without a decision: recording from screen, camera or microphone; third-party providers and plug-ins; several people working on one project; translated captions.
