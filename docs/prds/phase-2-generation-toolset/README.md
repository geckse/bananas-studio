# Phase 2 — Full generation toolset

> Stage 2 of the build order ([IDEA.md](../../../IDEA.md), section 7). All phases and sprints: [plan overview](../README.md).

## Goal

Everything generated can be made and managed without the app. The slices of phase 1 proved one path each; this phase builds out the whole toolset on the command line and through MCP: the rest of what Nano Banana 3 offers, references and elements, takes, the brand kit and graphics templates, keyframes on frames, the three ways to put an image in motion, matting, formats and export, and 3D scenes with directed video. It ends with what an agent and a new user need: a guide, a setup that works, and a sample project.

## Sprints

| ID | Sprint | Side |
|---|---|---|
| [P2-S01](P2-S01-takes.md) | Takes | Both |
| [P2-S02](P2-S02-nano-banana-generating-and-layers.md) | Nano Banana 3 in full I: generating, layers, cut-outs, upscaling | Image |
| [P2-S03](P2-S03-nano-banana-editing-and-batch.md) | Nano Banana 3 in full II: edit chains, marks, large masks, presets, batch | Image |
| [P2-S04](P2-S04-references-and-elements.md) | References and elements | Image |
| [P2-S05](P2-S05-graphics-text-and-templates.md) | Graphics I: text, fonts, templates | Image |
| [P2-S06](P2-S06-graphics-brand-snippets-helper.md) | Graphics II: brand kit, snippets, time helper, capture hardening | Image |
| [P2-S07](P2-S07-image-export-and-labelling.md) | Image export in full and AI labelling | Image |
| [P2-S08](P2-S08-frames-and-keyframes.md) | Frames in full and keyframes | Video |
| [P2-S09](P2-S09-video-generation-toolset.md) | Video generation toolset: drafts and finals, whole frame, extend, loop | Video |
| [P2-S10](P2-S10-matting-and-subject-cut-out.md) | Matting and subject cut-out | Video |
| [P2-S11](P2-S11-sequences-and-video-export.md) | Sequences per format and video export | Video |
| [P2-S12](P2-S12-scenes-blender-bridge.md) | 3D scenes I: Blender bridge, build, render, look | Scenes |
| [P2-S13](P2-S13-scenes-on-the-timeline.md) | 3D scenes II: scene clips, shots on the timeline, finished render | Scenes |
| [P2-S14](P2-S14-scenes-dress-and-direct.md) | 3D scenes III: dress and direct | Scenes |
| [P2-S15](P2-S15-project-care.md) | Project care: status, clean, pack, upgrades | Both |
| [P2-S16](P2-S16-guide-and-agent-tasks.md) | Guide, skill pack and agent test tasks | Both |
| [P2-S17](P2-S17-setup-sample-distribution.md) | Setup, sample project and CLI distribution | Both |

Within the phase the image side is built first, as decided. The three scene sprints depend on little of the rest and can be built beside the video side.

## Before it starts

- Both slices of phase 1 run from the CLI and through MCP.
- The spike 8 report is written, and what it asks of command names is decided.

## The demos

**The directed slice** closes [P2-S14](P2-S14-scenes-dress-and-direct.md):

> Build a scene from a script → render it in grey → dress the first frame with Nano Banana 3 → generate the shot with the grey render as motion reference → place it on the timeline, with the grey render kept as a take.

**The poster flow** from the image editor's example flows, from the CLI, closes the image side at [P2-S07](P2-S07-image-export-and-labelling.md):

> Create an image project at 4:5 → generate and split → change the label inside a selection → swap the background layer → add the headline as a vector layer and fix its wording → upscale to 4K → export flat and as layers.

**The product ad** from the timeline's example flows closes the video side at [P2-S11](P2-S11-sequences-and-video-export.md):

> Product photos as an element → generate a scene around the product → split → animate the background → keep the product sharp with a scale keyframe → add a headline that animates in → export 9:16 and 1:1.

## Done when

- Every row of the Nano Banana 3 capability table has a command and a test against a recorded answer, or is marked as not planned with its reason.
- The three demos run from the CLI against recorded answers, and once each by hand against the live providers.
- The five agent test tasks of [P2-S16](P2-S16-guide-and-agent-tasks.md) pass.
- `bananas init --sample` followed by `bananas render` works on a clean machine without any key.
- The CLI installs through Homebrew.

## Experiments in this phase

| Spike | Experiment | Sprint |
|---|---|---|
| 6 | Reference fidelity | [P2-S04](P2-S04-references-and-elements.md) |
| 7 | Vision matting on generated clips | [P2-S10](P2-S10-matting-and-subject-cut-out.md) |

## Risks of the phase

- **Breadth.** Seventeen sprints across four components. The command set grows from about thirty commands to well over a hundred, and [P2-S16](P2-S16-guide-and-agent-tasks.md) is where it is checked as a whole.
- **Blender.** Scenes bring a large outside program with its own release rhythm. Everything else has to keep working without it, and [P2-S12](P2-S12-scenes-blender-bridge.md) tests exactly that.
- **The audience.** At the end of this phase the product is still a command-line tool with three keys. The CLI preview is for technical users; the release for everyone else is in phase 3.
