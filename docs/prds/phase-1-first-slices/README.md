# Phase 1 — First slices

> Stage 1 of the build order ([IDEA.md](../../../IDEA.md), section 7). All phases and sprints: [plan overview](../README.md).

## Goal

The smallest things that prove the idea, built without a desktop app. First the image slice, then the video slice. Each is a row of CLI commands on one project folder, and then the same through MCP.

The foundations are built here in their smallest form: the project folder, the command layer with its history, jobs, the provider calls, the compositor, frames, and the two ways in for agents.

## Sprints

| ID | Sprint | Part of |
|---|---|---|
| [P1-S01](P1-S01-core-skeleton.md) | Core skeleton: project folder, commands, history, CLI | Foundations |
| [P1-S02](P1-S02-assets-jobs-costs.md) | Assets, origin records, jobs and costs | Foundations |
| [P1-S03](P1-S03-provider-layer-nano-banana-client.md) | Provider layer and the Nano Banana 3 client | Foundations |
| [P1-S04](P1-S04-image-documents.md) | Image documents and the first image commands | Image slice |
| [P1-S05](P1-S05-compositor-and-frames.md) | Compositor and frames in their smallest form | Image slice |
| [P1-S06](P1-S06-vector-layer-and-export.md) | Vector layer, first export, image slice from the CLI | Image slice |
| [P1-S07](P1-S07-mcp-server.md) | MCP server and the image slice through MCP | Image slice |
| [P1-S08](P1-S08-video-project-model.md) | Video projects: sequences, tracks, clips | Video slice |
| [P1-S09](P1-S09-video-in-the-engine.md) | Video in the engine: import, working format, decode, encode | Video slice |
| [P1-S10](P1-S10-sequence-render.md) | Sequences over time: snapshot, contact sheet, render | Video slice |
| [P1-S11](P1-S11-higgsfield-and-animate.md) | Higgsfield client and animating a layer | Video slice |
| [P1-S12](P1-S12-colour-keying.md) | Colour keying | Video slice |
| [P1-S13](P1-S13-graphics-over-time.md) | Graphics over time | Video slice |
| [P1-S14](P1-S14-video-slice-end-to-end.md) | Video slice end to end, CLI and MCP | Video slice |

[P1-S09](P1-S09-video-in-the-engine.md) needs only the asset store and can be built beside the image slice.

## Before it starts

- Phase 0 is closed: the decisions of [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md) are taken and the documents match them.
- The recorded provider answers are in `fixtures/`.

## The two demos

**The image slice** closes [P1-S06](P1-S06-vector-layer-and-export.md) from the CLI and [P1-S07](P1-S07-mcp-server.md) through MCP:

> Create an image project → generate an image → split it into layers → change one layer by prompt and one area inside a mask → add an SVG headline → export flat and as layers.

**The video slice** closes [P1-S14](P1-S14-video-slice-end-to-end.md):

> Create a video project → generate and split an image as above → animate one layer and key it → add an SVG title → render a 9:16 clip.

## Done when

- Both slices run from the CLI as a script, against recorded provider answers in CI and against the live providers by hand.
- Both slices have been done by an agent through `bananas mcp`, from two different MCP clients (spike 8).
- Every change made on the way can be undone, and an agent's batch of changes is one undo step.
- A killed command leaves no half-written file, and a job that was running can be picked up again.

## Left out on purpose

The slices skip everything that is not new: audio and speech, several formats, templates, uploads of own footage, the classic editing features, takes as commands, references, and the app. Each comes in a later phase. Renders in this phase have no sound.

## Risks of the phase

- **Foundations that are too small.** "Smallest form" must not mean a file shape that phase 2 has to break. [P1-S01](P1-S01-core-skeleton.md) and [P1-S04](P1-S04-image-documents.md) therefore fix the shapes that later features need (takes, origin records, frames), even where the commands come later.
- **The slices pass, the product does not.** A slice is one path. [P1-S14](P1-S14-video-slice-end-to-end.md) adds the checks a single happy path does not give: two writers on one folder, a killed job, a wrong project kind.
