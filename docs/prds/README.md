# Bananas Studio — development plan

> **Status: plan (2026-12-11).** Nothing here is built. This folder turns [IDEA.md](../../IDEA.md), [TECH.md](../../TECH.md) and the component folders under [docs/ideas/](../ideas/README.md) into phases and sprints. The ideas documents say what the product is and why. The documents here say in which order it is built, in which steps, and when a step counts as done. Where the two disagree, the ideas documents win and the plan is corrected.

## How the plan is laid out

- **A phase** is one stage of the build order in [IDEA.md](../../IDEA.md), section 7. Phase 0 is stage 0, and so on up to phase 6. Phases 7 to 9 come after the build order. They hold what was picked from the items the ideas documents mark as "later", in a fixed order; what was not picked is listed with its reason under [What became of the "later" items](#what-became-of-the-later-items).
- **A sprint** is one PRD file. It is a unit of scope, not of calendar time: one coherent step that ends in something that can be shown and tested. Each sprint names the sprints it builds on, so nothing is planned on a part that does not exist yet.
- **An ID** such as [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) means phase 2, sprint 4. Within a phase the sprints are built in order unless the "builds on" line allows otherwise.
- **Size** is a rough guess at relative effort: S, M or L. It is there to show that sprints are not equal, and it is not an estimate in days.
- **Command names** are placeholders, as they are in the ideas documents. New names introduced here follow the same style and are just as open.

Every phase folder has a `README.md` with the goal of the phase, what must be true before it starts, what must be true before it ends, and the demo that closes it. [COVERAGE.md](COVERAGE.md) lists every planned feature, question, experiment and unchecked fact with the sprint that handles it.

## The phases

| Phase | Stage | Sprints | Result |
|---|---|---|---|
| [0 · Experiments](phase-0-experiments/README.md) | 0 | 8 | The biggest risks answered; the video shortlist confirmed or changed |
| [1 · First slices](phase-1-first-slices/README.md) | 1 | 14 | One layered image and one clip made end to end from the command line and by an agent |
| [2 · Full generation toolset](phase-2-generation-toolset/README.md) | 2 | 17 | Everything generated can be made and managed without the app |
| [3 · Desktop app](phase-3-desktop-app/README.md) | 3 | 14 | Image projects usable by hand first, then hand editing of video |
| [4 · Speech and own footage](phase-4-speech-and-footage/README.md) | 4 | 8 | Talking-head and explainer work; the first version |
| [5 · Deeper editing](phase-5-deeper-editing/README.md) | 5 | 4 | The harder forms of the required editing features |
| [6 · Multicam and effects](phase-6-multicam-and-effects/README.md) | 6 | 3 | Multicam with up to four angles; effects beyond keying |
| [7 · AI-first editing](phase-7-ai-first-editing/README.md) | none | 4 | Editing steps that only exist because models are part of the editor; body movement for puppets |
| [8 · Rounding out the editor](phase-8-rounding-out-the-editor/README.md) | none | 6 | The next step in frames, trimming, sound and mismatched material |
| [9 · Windows and Linux](phase-9-windows-and-linux/README.md) | none | 4 | The product on two more platforms, command line first |

**The first version is phases 1 to 4**, as decided in IDEA.md. With the experiments in front of it that is 61 sprints. Phases 5 and 6 complete the required editing features, another 7 sprints. Phases 7 to 9 add 14 more, which makes 82 sprints in all.

## All sprints

### Phase 0 · Experiments

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) | Repository foundation | A workspace, licences, CI and a place for experiments | nothing | S |
| [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) | Spike 5: Nano Banana 3 API shape | Every capability called once, answers recorded | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) | M |
| [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) | Spike 3: HEVC with alpha round trip | A transparent clip encoded, decoded, scrubbed and composited | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) | M |
| [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md) | Spike 2: Graphics capture | Three graphics captured exactly, twice, with transparency | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) | M |
| [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) | Spike 1: Key-colour video | Known which video models hold a solid background | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) | M |
| [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md) | Spike 14: Frames in a browser and in the compositor | Q35 answered on the camera-and-screen example | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md), [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md) | M |
| [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md) | Spike 13: Blockout to video | Known whether a grey 3D render directs a video model | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) | L |
| [P0-S08](phase-0-experiments/P0-S08-findings-and-decisions.md) | Findings and decisions | Ideas documents and this plan corrected by what was found | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) to [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md) | S |

### Phase 1 · First slices

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) | Core skeleton: project folder, commands, history, CLI | `bananas init`, undo and redo on an empty project | [P0-S08](phase-0-experiments/P0-S08-findings-and-decisions.md) | L |
| [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) | Assets, origin records, jobs and costs | Files enter the project with their origin; long work runs as jobs | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) | M |
| [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) | Provider layer and the Nano Banana 3 client | Generate, edit, masked edit and split against recorded and live answers | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) | L |
| [P1-S04](phase-1-first-slices/P1-S04-image-documents.md) | Image documents and the first image commands | A generated image, split into layers, with one layer and one masked area changed | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) | M |
| [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) | Compositor and frames in their smallest form | An image document drawn by the GPU, every layer in its frame; `snapshot` | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md) | L |
| [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) | Vector layer, first export, image slice from the CLI | The image slice runs as a row of commands | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) | M |
| [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) | MCP server and the image slice through MCP | The same slice done by an agent through two MCP clients | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) | M |
| [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) | Video projects: sequences, tracks, clips | A video project with image clips on a timeline | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) | M |
| [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) | Video in the engine: import, working format, decode, encode | Any video becomes the working format and decodes into the compositor | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) | L |
| [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md) | Sequences over time: snapshot, contact sheet, render | A sequence rendered to an MP4 | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md), [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) | M |
| [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md) | Higgsfield client and animating a layer | One layer comes back as a video clip in place | [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md) | L |
| [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md) | Colour keying | The animated layer is transparent again | [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md) | M |
| [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) | Graphics over time | An animated SVG title baked and placed on the timeline | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md) | L |
| [P1-S14](phase-1-first-slices/P1-S14-video-slice-end-to-end.md) | Video slice end to end, CLI and MCP | The video slice runs from the CLI and through MCP | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md), [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md), [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) | M |

### Phase 2 · Full generation toolset

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) | Takes | Regenerating never overwrites; takes can be compared and switched | [P1-S14](phase-1-first-slices/P1-S14-video-slice-end-to-end.md) | M |
| [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | Nano Banana 3 in full I: generating, layers, cut-outs, upscaling | Every way to make and arrange layers is a command | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) | L |
| [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) | Nano Banana 3 in full II: edit chains, marks, large masks, presets, batch | Every way to change an image is a command; the parity table is complete | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | L |
| [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) | References and elements | Named elements feed prompts; changed references mark results out of date | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) | L |
| [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) | Graphics I: text, fonts, templates | Text in a graphic is changed by command; templates are filled by parameters | [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md), [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) | M |
| [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) | Graphics II: brand kit, snippets, time helper, capture hardening | Graphics pick up the brand; snippets ship; captures repeat offline | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md), [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) | L |
| [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) | Image export in full and AI labelling | Every image export format, sized, labelled and reported | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md), [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) | M |
| [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) | Frames in full and keyframes | The whole first property list, keyframes with easing, browser agreement tests | [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md) | L |
| [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) | Video generation toolset: drafts and finals, whole frame, extend, loop | All three ways to put a layered image in motion work from the CLI | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) | L |
| [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) | Matting and subject cut-out | A subject cut out of any clip without a key colour | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) | L |
| [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) | Sequences per format and video export | One project, several formats, every export preset | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) | L |
| [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) | 3D scenes I: Blender bridge, build, render, look | A scene built by script, rendered grey, looked at | [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md) | L |
| [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) | 3D scenes II: scene clips, shots on the timeline, finished render | A film cut in grey on the timeline | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md), [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) | M |
| [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) | 3D scenes III: dress and direct | The directed slice runs end to end | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md), [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) | L |
| [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) | Project care: status, clean, pack, upgrades | Projects stay small, movable and openable by later versions | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) | M |
| [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) | Guide, skill pack and agent test tasks | An agent can learn the product and finish five whole jobs | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) to [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) | L |
| [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) | Setup, sample project and CLI distribution | A first run that works without a key; the CLI installs through Homebrew | [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) | M |

### Phase 3 · Desktop app

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) | App shell | A window that opens a project and follows changes made outside it | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) | L |
| [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) | Image editor I: canvas and layers | Layers arranged by hand | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) | L |
| [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) | Image editor II: prompt, takes, AI buttons, jobs and spend | Images generated and changed from the app | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) | L |
| [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) | Image editor III: selections, notes, masked edits | An area selected or marked by hand and changed by the model | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) | L |
| [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) | Image editor IV: library, references, brand, text in place, export | The poster flow done by hand from start to export | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) | L |
| [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) | Packaging and the image-project release | A signed, notarised app that updates itself | [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md), [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) | M |
| [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) | Playback engine and preview | A sequence plays with sound in the app | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) | L |
| [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) | Timeline I: drawing, tracks, clips, shortcuts | Clips moved, trimmed and split by hand | [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) | L |
| [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) | Timeline II: snapping, markers, ripple delete, takes, AI actions | The timeline handling of the first version, with AI actions on clips | [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) | L |
| [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) | Frames in the app: handles, inspector, keyframes | Frames dragged and keyframed in the preview | [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) | L |
| [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) | Basic editing set I: speed and transitions | Constant speed, reverse, freeze frame, cross-dissolve, dip to colour | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) | L |
| [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) | Basic editing set II: colour, masks, keying, subject in front of text | Colour controls, shape and subject masks, keying sliders | [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) | L |
| [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) | Graphics and scenes in the app | Graphics edited in place; the scene view with "Open in Blender" | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) | L |
| [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) | Sequences, export and the video side made whole | The product-ad flow done by hand from start to export | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md), [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md), [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) | M |

### Phase 4 · Speech and own footage

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) | Long footage: import, linking, proxies, streamed decode | A half-hour recording imports and plays | [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) | L |
| [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) | Audio basics: volume, fades, solo, loudness | A mix with fades that exports at −14 LUFS | [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) | M |
| [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) | Speech track and transcription | Words with timings on a track under their clip | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md), [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) | L |
| [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md) | Cutting by text and filler removal | Deleting words cuts picture and sound | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) | L |
| [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) | Captions and music under speech | Captions from the words; music lowered under speech | [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md) | M |
| [P4-S06](phase-4-speech-and-footage/P4-S06-green-screen-uploads.md) | Green-screen keying of uploaded footage | A person shot on green placed over a generated background | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) | M |
| [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) | Layouts | Camera and screen arranged and rearranged by named layouts | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) | L |
| [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | First version release | Version 1.0 | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) to [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) | M |

### Phase 5 · Deeper editing

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) | Speed ramps and smooth slow motion | Speed that changes over a clip; computed in-between frames | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | L |
| [P5-S02](phase-5-deeper-editing/P5-S02-curves-and-luts.md) | Curves and LUT files | Curves and `.cube` files in the colour pass | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | M |
| [P5-S03](phase-5-deeper-editing/P5-S03-more-transitions.md) | More transitions | Wipe, push, zoom and the gl-transitions collection | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | M |
| [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md) | Pen masks and clip as mask | Free shapes as masks; one clip masking another | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | L |

### Phase 6 · Multicam and effects

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md) | Multicam I: groups and sync by sound | Up to four recordings lined up by their sound | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | L |
| [P6-S02](phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) | Multicam II: grid view and cutting between angles | Four angles side by side, cut by switching | [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md) | L |
| [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md) | Effects beyond keying | Blur, drop shadow, glow, vignette, grain, sharpen | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | L |

### Phase 7 · AI-first editing

The four sprints do not depend on each other. They are listed by cost and by how much each rests on things outside the product.

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P7-S01](phase-7-ai-first-editing/P7-S01-colour-matching.md) | Colour matching | Clips brought to the colour of a reference clip by one command | [P5-S02](phase-5-deeper-editing/P5-S02-curves-and-luts.md) | M |
| [P7-S02](phase-7-ai-first-editing/P7-S02-generated-transitions.md) | Generated transitions | A generated piece that joins two clips | [P5-S03](phase-5-deeper-editing/P5-S03-more-transitions.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) | M |
| [P7-S03](phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md) | Speakers and angle picking | Who speaks when, and a multicam cut that follows the speaker | [P6-S02](phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md), [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) | M |
| [P7-S04](phase-7-ai-first-editing/P7-S04-puppets-that-move.md) | Puppets that move | Body movement for puppets, from a library and from acted footage; Q33 closed | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md), [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) | L |

### Phase 8 · Rounding out the editor

The two frame sprints come first and in order. The other four are independent. This phase needs neither phase 6 nor phase 7 and can be built before them.

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P8-S01](phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md) | Borders, shadows and backgrounds on frames | Three more CSS properties on every frame | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) | M |
| [P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md) | Groups of frames | Elements that move, scale and fade as one; Q37 closed | [P8-S01](phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md), [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) | L |
| [P8-S03](phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md) | Follow the subject | A crop that keeps the face in view, for one recording in several formats | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md), [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) | M |
| [P8-S04](phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md) | Roll, slip and slide | The fine trims, and picture and sound cut apart | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) | M |
| [P8-S05](phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) | Voice clean-up | A voice without the room: noise removal, equaliser, compressor | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) | L |
| [P8-S06](phase-8-rounding-out-the-editor/P8-S06-upscaling-and-frame-rate-conversion.md) | Upscaling and frame-rate conversion | Small or mismatched material made to fit properly | [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) | M |

### Phase 9 · Windows and Linux

Each sprint builds on the one before it.

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P9-S01](phase-9-windows-and-linux/P9-S01-portability-and-working-format.md) | Portability groundwork and the working format | The image side works from CLI and MCP on Linux and Windows; the transparent working format is decided | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | L |
| [P9-S02](phase-9-windows-and-linux/P9-S02-video-engine-on-linux-and-windows.md) | Video engine on Linux and Windows | The video slice, the directed slice and the agent tasks pass from the CLI | [P9-S01](phase-9-windows-and-linux/P9-S01-portability-and-working-format.md) | L |
| [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md) | Matting and the Apple-only features elsewhere | Subject cut-out without Apple Vision; every other Apple-only feature replaced or plainly absent | [P9-S02](phase-9-windows-and-linux/P9-S02-video-engine-on-linux-and-windows.md) | L |
| [P9-S04](phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md) | The app on Windows and Linux | Installers, updates and the first release on both | [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md) | L |

## The path through

```
 Phase 0   repo ─▶ spike 5 ─▶ spike 1 ─▶ spike 13 ─┐
                ├▶ spike 3 ─┬▶ spike 14 ───────────┼▶ findings and decisions
                └▶ spike 2 ─┘                      ┘

 Phase 1   core ─▶ assets, jobs ─▶ Nano Banana 3 ─▶ image documents ─▶ compositor, frames
                        │                                                   │
                        │                              vector layer, export ┤   IMAGE SLICE
                        │                              MCP server ◀─────────┘
                        │                                                   │
                        └▶ video engine ─▶ render ◀── video project model ◀─┘
                                             │
                             Higgsfield ◀────┼────▶ graphics over time
                             keying ◀────────┘              │
                                   └────────▶ VIDEO SLICE ◀─┘

 Phase 2   takes ─▶ Nano Banana 3 in full ─▶ references ─▶ graphics ─▶ image export     (image side)
           frames and keyframes ─▶ video toolset ─▶ matting ─▶ formats and video export  (video side)
           Blender bridge ─▶ scene clips ─▶ dress and direct                             (DIRECTED SLICE)
           project care ─▶ guide and agent tasks ─▶ setup, sample, Homebrew              (CLI PREVIEW)

 Phase 3   shell ─▶ image editor I to IV ─▶ packaging                                    (IMAGE RELEASE)
              └──▶ playback ─▶ timeline I, II ─▶ frames ─▶ editing set ─▶ graphics, scenes ─▶ wrap-up

 Phase 4   long footage ─▶ audio ─▶ speech ─▶ cut by text ─▶ captions ─▶ green screen ─▶ layouts
                                                                                         (VERSION 1.0)
 Phase 5   speed ramps · curves and LUTs · transitions · pen masks
 Phase 6   multicam · effects
 Phase 7   colour matching · generated transitions · speakers and angles · puppets that move
 Phase 8   borders and shadows ─▶ groups · follow the subject · fine trims · voice clean-up · upscaling
 Phase 9   portability, image side ─▶ video engine ─▶ matting and the rest ─▶ the app   (WINDOWS, LINUX)
```

## Rules for every sprint

These hold for every PRD and are not repeated in each one. A sprint is done when its own "Done when" list is ticked and all of these hold.

1. **CLI first.** A feature exists once it is a core command with a CLI subcommand and a test. The MCP tool is generated from the command, and the app calls the command. No front end holds logic of its own.
2. **Every command** has `--json` output, stable error codes, a help text, and a check that it applies to the project kind. A command that changes the project is recorded in the history with its reverse. A command that spends money or changes the project has `--dry-run`.
3. **Provider calls** go through the provider traits, show an estimate first, obey the spending guard and can be cancelled. Tests run against recorded answers and never spend money. A command that sends data to a provider has its line in `PRIVACY.md`.
4. **Pixels are tested by golden frames.** A fixed project is rendered and compared against stored images. A CSS property on a frame is also compared against headless Chromium.
5. **Files are typed.** Everything written to the project folder comes from the Rust types that also produce the schemas. Once a version has been released, a change to a file's shape raises the format version and brings an upgrade step with it.
6. **Dependencies fit the licence.** Everything shipped fits MIT or Apache 2.0, with ffmpeg as a separate LGPL helper and the Blender scripts as the GPL exception.
7. **The guide stays current.** From [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) on, a new command or a new rule for agents is added to the guide text in the same sprint.
8. **The parity table stays current.** A sprint that touches a Nano Banana 3 capability updates the table that lists each capability with its command and test.
9. **Proposals are closed where they are tested.** When a sprint confirms or overturns something the ideas documents mark as proposed, the ideas document is updated in that sprint.
10. **A demo script.** Each sprint leaves a script or a written row of steps that someone else can run to see the result.

## What the plan builds on

The ideas documents mark many choices as proposed. The plan builds on them as if they held, and names the sprint that confirms or overturns each one. The full list is in [COVERAGE.md](COVERAGE.md); these are the ones that would move the most.

| Proposal | Tested or confirmed in | If it falls |
|---|---|---|
| Q35: the compositor draws frames, a browser draws only graphics | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md), [P0-S08](phase-0-experiments/P0-S08-findings-and-decisions.md) | The media engine, frames and timeline sprints of phases 1 to 3 are planned again before [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) starts |
| Key-colour video holds a solid background on at least one model | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) | The per-layer route runs on matting; [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) moves into phase 1 in place of [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md) |
| Headless Chromium captures unrestricted graphics exactly | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md) | WKWebView snapshots, or graphics limited to the frame-driven style; [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) and [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) change |
| HEVC with alpha works through `objc2` and `wgpu` | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) | ProRes 4444 as the transparent working format; [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) changes |
| Q30: Blender itself is the 3D engine, run in the background | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md) | Slow renders through Cycles, or an own view on glTF; [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) to [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) are planned again |
| A video model follows a grey render | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md) | Directed video shrinks to what is followed (camera only), or is taken out of phases 2 and 3 and planned again after version 1.0 |
| Nano Banana 3 behaves as documented | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), [P1-S04](phase-1-first-slices/P1-S04-image-documents.md), [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) and [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) are cut to what the API does; the parity table shows the gaps |
| Q28: a clip is linked to its image document | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) | Copies with an explicit update step |
| Q26, Q27: several documents per image project; no pixel tools | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md), [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) | More tabs or more tools in the image editor sprints |
| Q31, Q32: a scene is a fifth clip kind and can be the final picture | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) | Scene renders become ordinary video clips |
| Q36: layouts are CSS files that write keyframes | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) | Layouts stay recipes in the guide |

## Planning choices made here

The ideas documents fix the stages and what belongs to each. Where they leave the order or the cut open, this plan chose. These choices are the plan's own and can be overturned.

| Choice | Why |
|---|---|
| Frames in phase 1 cover the box, fit, crop and opacity. Rotation, scale, translation, round corners and blend modes come with keyframes in [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) | Stage 1 asks for frames "in their smallest form". The first slices need no more |
| The files carry a list of takes from [P1-S04](phase-1-first-slices/P1-S04-image-documents.md) on, with one entry. The take commands come in [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) | Takes are a stage 2 feature, but adding them later would change every file |
| A job started without `--wait` is carried on by a detached worker process ([P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md)) | The ideas documents say a command returns a job id at once, and do not say who finishes the work after the CLI has exited |
| An image document has a source picture with takes, and layers that remember which source they were split from ([P1-S04](phase-1-first-slices/P1-S04-image-documents.md)) | It makes "switching the take of a split image marks its layers out of date" work with the origin record alone |
| Commands that produce a mask file (`image select`) exist for agents ([P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md), [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md)) | The ideas documents describe selections in the app only; an agent needs the same |
| Plain sound, playback and mixdown, comes with the playback engine in [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md). Renders in phases 1 and 2 are silent | A timeline cannot be judged without sound. Volume keyframes, fades, solo, ducking and loudness stay in phase 4 as decided |
| Video export presets, transparent export and AI labelling of video are in [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) | The ideas documents give them no stage; "everything generated can be made without the app" needs them |
| The basic editing set is built command first inside phase 3 ([P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md), [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md)) | Stage 3 lists it, and the CLI-first rule still holds |
| Track mute, lock and hide are in [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md); solo is in [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) | The first is listed under timeline handling, the second under audio basics |
| Effects ([P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md)) apply to clips, not to the layers of an image document | Q27 proposes no filters in the image editor |
| The order of the required editing features (the open half of Q4) is: basic set in phase 3, then [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) to [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md), then phase 6 | Follows the build order of IDEA.md |
| Three points at which something can be released: the CLI after [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md), the app for image projects after [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md), version 1.0 after [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | IDEA.md allows an image-only release; the CLI preview is this plan's addition |
| The "later" items are either planned in phases 7 to 9 or not planned at all | A drawer of unordered sprints is not a plan. The selection is in the next section |
| The command line and MCP server come to Linux and Windows before the app does ([P9-S01](phase-9-windows-and-linux/P9-S01-portability-and-working-format.md) to [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md), then [P9-S04](phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md)) | Agents and contributors are often not on a Mac, and the CLI is useful there without a window |

Two places where the ideas documents disagree with each other were found while planning. They are settled in the sprint named:

- **Layouts in image projects.** The command groups say layouts are for video projects only; the example "before and after" in frames and layout uses a split in an image project. [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) proposes that a layout can be applied to an image document without a time, which sets frames directly.
- **The name of the additive blend mode.** The blend list names "add", which is not a value of CSS `mix-blend-mode`; CSS calls it `plus-lighter`. [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) decides which name the frame accepts.

## What became of the "later" items

The ideas documents mark some thirty things as "later" and give them no order. Decided 2026-12-11, delegated on request: the essential ones are planned as phases 7 to 9, and the rest are not planned. "Essential" was read as: it serves one of the outputs the product is for, it is not already reachable another way, and it does not rest on something outside the product that does not exist yet. Any line of this selection can be overturned, and the ideas documents still list every item.

### Planned

| Item | Named in | Sprint |
|---|---|---|
| Automatic colour matching | Timeline and editing, AI-first ideas | [P7-S01](phase-7-ai-first-editing/P7-S01-colour-matching.md) |
| Generated transitions, and smoothing a jump cut with one | Timeline and editing, AI-first ideas | [P7-S02](phase-7-ai-first-editing/P7-S02-generated-transitions.md) |
| An agent picks the multicam angle from who is speaking | Timeline and editing, AI-first ideas | [P7-S03](phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md) |
| Puppet movement generated from text or taken from footage (Q33) | 3D scenes and directed video | [P7-S04](phase-7-ai-first-editing/P7-S04-puppets-that-move.md) |
| `border`, `box-shadow` and `background-color` on frames | Frames and layout | [P8-S01](phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md) |
| Frames inside frames: groups that move together (Q37) | Frames and layout | [P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md) |
| Follow the subject | Frames and layout | [P8-S03](phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md) |
| Roll, slip and slide edits | Timeline and editing, desktop app | [P8-S04](phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md) |
| Equaliser, compressor, noise removal | Speech and audio | [P8-S05](phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) |
| Smarter upscaling and smooth frame-rate conversion | Media engine, timeline and editing | [P8-S06](phase-8-rounding-out-the-editor/P8-S06-upscaling-and-frame-rate-conversion.md) |
| Windows and Linux | IDEA.md, section 3; TECH.md, section 5 | [P9-S01](phase-9-windows-and-linux/P9-S01-portability-and-working-format.md) to [P9-S04](phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md) |
| Matting on Windows and Linux with an ONNX model | Transparency | [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md) |

### Not planned

Nothing in the plan builds these or depends on them. Each line says why, and what would bring the item back.

| Item | Named in | Why it is not planned | What would bring it back |
|---|---|---|---|
| `filter` and `clip-path` on frames | Frames and layout | They would be a second way to reach colour correction, effects and masks, which have commands and controls of their own ([P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md), [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md), [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md)). Two ways to blur one clip, stacked in an order nobody sees, are worse than one | Agents that keep writing `filter` into frames in the test tasks, in spite of the checker's message |
| Graphics that read frames | Frames and layout | Its one named case, a name tag that follows its camera picture, is done by groups ([P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md)) | A case a group cannot cover |
| A sequence written out as a web page | Frames and layout | It is none of the outputs the product is for, and it needs a player and a video format per browser | Someone who needs an interactive result |
| Nested sequences | Timeline and editing | They touch rendering, undo and out-of-date marking at once. At the lengths the product is for, multicam clips ([P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md)), image documents as clips ([P1-S08](phase-1-first-slices/P1-S08-video-project-model.md)) and groups ([P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md)) cover what nesting is used for | Projects long enough that one part is reused in several sequences |
| Depth-driven motion | Timeline and editing, AI-first ideas | It rests on reading depth from an image, for which no API is documented. Layers that slide at different speeds ([P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md)) already give the effect | A documented depth capability of the image model |
| Reading depth, surfaces and outlines from an image | Image editor ("not planned yet") | Advertised without API details | The same |
| HDR and wider colour | Media engine | Everything generated is standard dynamic range, and so are the outputs the product is for. HDR through decode, compositor, preview and export would rebuild the colour path. HDR footage is converted on import ([P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md)) | Providers that deliver HDR video, or a platform that asks for it |
| Hand-off as OpenTimelineIO or Final Cut XML | Media engine | A hand-off file carries the cuts and none of what makes a project here: frames, graphics, takes, keying. Finished clips, transparent ones included, are handed over as files ([P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md)) | People who finish in another editor and ask for it |
| Signed content credentials | Media engine | A signature is only worth something with a certificate behind it, and a key shipped inside an open-source program is not one. Exports are labelled in their metadata ([P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md)) | A usual way to sign with a certificate of the person's own, or a legal duty |
| Matting by a provider's API | Transparency | It sends footage away and costs money for what the machine does itself ([P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md)), through a provider the person would need another key for | Local matting that fails the test set of [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| A seeded tracker as a step of its own | Transparency | Spike 7 inside [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) decides it: built there if it helps, and otherwise not at all | Nothing; the spike settles it |
| Models that generate transparency | Transparency | There is nothing to build until a provider offers one. When one does, it is a line in the capability table ([P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md)) and an option of the video commands, not a sprint | A provider with a documented transparent output |
| Remotion compositions as a graphics source | Graphics | It needs a second runtime and a licence that is not open source. A Remotion render is a video file and can be imported today ([P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md)) | Confirmation that Remotion renders with transparency, and a person who asks |
| A look-around view of a scene in the app | 3D scenes and directed video | The grey video already shows and plays a scene, and "Open in Blender" ([P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md)) is one click away | Scenes that are used by people who will not install Blender |
| Depth and outline passes from a scene | 3D scenes and directed video | No shortlisted video model is documented to take them | A shortlisted model that takes them; it would show in the capability table of [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Props generated as 3D models from an image | 3D scenes and directed video | It needs a fourth kind of provider, and a grey box is enough to direct a shot | Props that must be recognisable in the grey render |
| A native Metal layer for the preview | Desktop app | It is the fallback of spike 4 and nothing else. If the canvas route fails there, [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) plans it as an extra sprint before [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md); if the route holds, it is not needed | Spike 4 failing, or real-time preview at full size becoming a need |
| Speech on the machine | Speech and audio | Cutting by text needs the filler words, which the usual local model drops, and the licence of the variant that keeps them is unchecked. The speech providers already sit behind one trait ([P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md)) | A local model that keeps fillers and has a fitting licence; it would then be a third implementation of the trait |
| Hosted credits | AI providers | Decided against on 2026-12-11: keys are the person's own and are used locally | A change of that decision |

Four things were left without a decision in IDEA.md, section 8, and stay so: recording from screen, camera or microphone; third-party providers and plug-ins; several people working on one project; translated captions. [COVERAGE.md](COVERAGE.md) says what a decision on each would need.

## Releases

| Point | After | What ships |
|---|---|---|
| CLI preview | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) | The `bananas` binary through Homebrew and as a download. For technical users and agents. Optional |
| Image-project release | [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) | The signed and notarised app with image projects. Video projects stay behind a switch until phase 3 ends |
| Version 1.0 | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | Stages 1 to 4: both project kinds, speech and own footage |
| Minor versions | Any sprint of phases 5 to 8 | Each sprint of these phases can ship by itself: the deeper editing features, multicam and effects, AI-first editing, and the rounded-out editor |
| CLI on Linux and Windows | [P9-S02](phase-9-windows-and-linux/P9-S02-video-engine-on-linux-and-windows.md) as a preview, [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md) in full | The `bananas` binary and the MCP server on two more platforms |
| The app on Windows and Linux | [P9-S04](phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md) | Signed installers and updates on both, marked as a preview at first |

Before the first public release, whichever of these it is: a trademark check on the name, a read of the providers' terms, no provider logos, and a complete `PRIVACY.md`. [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) and [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) each carry this checklist.

## The shape of a PRD

Every sprint file has the same parts:

| Part | Holds |
|---|---|
| Header | Phase, what it builds on, what needs it, the components it touches, size |
| Goal | The outcome in a few sentences |
| Scope | Numbered requirements, grouped by topic |
| Commands | The commands the sprint adds, where it adds any |
| Not in this sprint | What a reader might expect here, and where it is instead |
| Done when | The checks that close the sprint |
| Tests | What is tested and how |
| Open points | Proposals relied on, questions to settle, facts to check first |
| Risks | What can go wrong and what happens then |

Experiments in phase 0 use a shorter form: question, method, what to record, what it decides, done when.
