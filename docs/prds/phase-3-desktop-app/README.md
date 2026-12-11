# Phase 3 — Desktop app

> Stage 3 of the build order ([IDEA.md](../../../IDEA.md), section 7). All phases and sprints: [plan overview](../README.md).

## Goal

The app for working by hand, on a core that already works from the command line. First the image editor, so that image projects are usable by hand and can be released by themselves. Then the video side: playback, the timeline, frames with handles, the basic editing set, and the views for graphics and scenes.

The app adds no abilities of its own. Every action is a core command, so whatever a person does an agent can do, and the other way round. Live preview is the one thing only the app does.

## Sprints

| ID | Sprint | Side |
|---|---|---|
| [P3-S01](P3-S01-app-shell.md) | App shell | Both |
| [P3-S02](P3-S02-image-editor-canvas-and-layers.md) | Image editor I: canvas and layers | Image |
| [P3-S03](P3-S03-image-editor-prompt-takes-ai.md) | Image editor II: prompt, takes, AI buttons, jobs and spend | Image |
| [P3-S04](P3-S04-image-editor-selections-and-notes.md) | Image editor III: selections, notes, masked edits | Image |
| [P3-S05](P3-S05-image-editor-library-text-export.md) | Image editor IV: library, references, brand, text in place, export | Image |
| [P3-S06](P3-S06-packaging-and-image-release.md) | Packaging and the image-project release | Image |
| [P3-S07](P3-S07-playback-engine.md) | Playback engine and preview | Video |
| [P3-S08](P3-S08-timeline-drawing-and-handling.md) | Timeline I: drawing, tracks, clips, shortcuts | Video |
| [P3-S09](P3-S09-timeline-snapping-markers-ai.md) | Timeline II: snapping, markers, ripple delete, takes, AI actions | Video |
| [P3-S10](P3-S10-frames-in-the-app.md) | Frames in the app: handles, inspector, keyframes | Video |
| [P3-S11](P3-S11-editing-speed-and-transitions.md) | Basic editing set I: speed and transitions | Video |
| [P3-S12](P3-S12-editing-colour-masks-keying.md) | Basic editing set II: colour, masks, keying, subject in front of text | Video |
| [P3-S13](P3-S13-graphics-and-scenes-in-the-app.md) | Graphics and scenes in the app | Video |
| [P3-S14](P3-S14-sequences-export-wrap-up.md) | Sequences, export and the video side made whole | Video |

[P3-S07](P3-S07-playback-engine.md) needs only the shell and can be started while the image editor is being built.

## Before it starts

- Phase 2 is closed: every generation feature is a command with a test.
- The five agent test tasks pass.

## The layout

Decided (delegated): a conventional layout, so nothing has to be learned. Tabs on top, library left, preview centre, inspector right, timeline below, jobs and spend in a status bar. The image editor adds a layers panel above the inspector and has a prompt and takes strip in place of the timeline. The sketches are in [desktop app TECH](../../ideas/desktop-app/TECH.md).

[The mock](../../ideas/desktop-app/mock/editor.html) is a click-through picture of this layout: one HTML file, opened straight in a browser. It is the visual reference for this phase. It shows some proposals as if they were settled; where a sprint of this plan says otherwise, the sprint holds. None of the mock is product code.

## The demos

**The poster flow by hand** closes the image side at [P3-S05](P3-S05-image-editor-library-text-export.md):

> Create an image project at 4:5. Generate the poster and split it into layers. Click the bottle to select it and change its label inside that selection. Swap the background layer. Add the headline as a vector layer and fix its wording by typing. Upscale to 4K, then export once flat and once as layers.

**Fixing an image from the timeline** closes [P3-S09](P3-S09-timeline-snapping-markers-ai.md):

> The mug in a product ad has the wrong colour. Right-click its clip and choose "Open in image editor"; the layered image opens in a new tab. Change the mug layer by prompt and pick the best take. Back on the timeline the still is already updated, and the clip that was animated from the old mug is marked out of date.

**The product ad by hand** closes the phase at [P3-S14](P3-S14-sequences-export-wrap-up.md).

## Done when

- Everything the app does is in the history and can be undone from the CLI, and everything an agent does through the CLI or MCP shows up in the open app.
- The three demos have been done by hand by someone who did not build them.
- The signed and notarised app installs on a clean Mac and updates itself.
- A sequence plays in the preview with sound, in step.
- The basic editing set works: constant speed, reverse and freeze frame; cross-dissolve and dip to colour; exposure, contrast, saturation and white balance; rectangle and ellipse masks; a subject in front of text.

## Experiments in this phase

| Spike | Experiment | Sprint |
|---|---|---|
| 4 | Preview transport | [P3-S01](P3-S01-app-shell.md) |
| 12 | Shared folder | [P3-S01](P3-S01-app-shell.md) |

## Risks of the phase

- **Two editors.** An image editor beside a timeline editor is more to build and to keep consistent. It stays affordable only if the image editor does no pixel work of its own and shares layers, drawing code and commands with the video side.
- **Logic creeping into the app.** Every time the interface needs something the core cannot do, the command is added to the core first. A check in review: no feature without a command.
- **Playback.** Playback, sync and caching are hard on their own, before any AI. [P3-S07](P3-S07-playback-engine.md) is the sprint where the engine either holds or the alternatives in [media engine TECH](../../ideas/media-engine/TECH.md) are looked at again.
