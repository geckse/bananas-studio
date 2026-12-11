# P0-S07 — Spike 13: Blockout to video

> Phase 0 · Experiments · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P0-S02](P0-S02-spike-nano-banana-api.md) (dressing a frame), [P0-S05](P0-S05-spike-key-colour-video.md) (the Higgsfield API) |
| Needed by | [P0-S08](P0-S08-findings-and-decisions.md), [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P2-S13](../phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md), [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Components | [3D scenes and directed video](../../ideas/scenes-and-directed-video/TECH.md), [AI providers](../../ideas/ai-providers/TECH.md) |
| Size | L |

## Question

Does a video model follow a rough grey 3D render closely enough to direct a shot? And can Blender produce that render in the background on a Mac, started by another program? Directed video is a key part of the product and stands or falls with the first question. The plan to use Blender itself (Q30) rests on the second.

## Method

### Block

1. Write a Blender Python script that builds a scene from nothing: a room of boxes, one mannequin that walks from the door to a table, and a camera that moves in an arc around the table over six seconds.
2. Run it with Blender in background mode from the terminal, and save the `.blend` file.
3. Write the second script the product would ship: it replaces every material with flat grey and sets a plain light.
4. Render the shot at 720p with each engine: EEVEE, Workbench, and Cycles with few samples. Time each.
5. Render one version in which the mannequin has its own flat colour, to test the idea of tagging objects with elements.

### Dress

6. Take the first picture of the grey render. Have Nano Banana 3 turn it into the finished look, with a character reference and the instruction to keep composition and poses.

### Drive

7. Send the grey render as motion reference and the dressed picture as the start to Seedance 2.5 and to Kling O3, through Higgsfield.
8. Send the mannequin's walk alone, with a character image, to Kling 3.0 Motion Control.
9. Repeat step 7 once with a more detailed render, to test the report that detail confuses the model.

## What to record

**About Blender:**

- The command-line options that work for running a script and rendering in the background. They are from memory so far.
- Where the executable sits inside the macOS application, and how to find an installed Blender and its version.
- Whether EEVEE and Workbench render without a window on a Mac, and whether a logged-in user is enough. Render time per engine.
- Whether a file from a newer Blender opens in 5.2 LTS.
- How much of the scene script an agent could plausibly write, and what a template would have to provide.
- The mannequin: which free one was used, and its licence as read from the source.

**About following:**

- Per model: how closely the camera path, the positions and the timing are kept. Judged by eye side by side, and by one or two measured points (where the camera is at 3 seconds, when the mannequin reaches the table).
- Whether a result comes back mirrored.
- Whether the detailed render does worse than the plain one.
- Whether the coloured mannequin helps the prompt say who is who.
- How well the dressed picture keeps composition and poses.

**About the API:**

- How a video on the machine reaches the API.
- The limits on the reference video: length, size, format.
- The price charged per shot, per model.
- Which settings the performance model takes (orientation, original sound).

## What it decides

| Decision | Used in |
|---|---|
| Whether directed video is built as planned | [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) to [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Q30: Blender itself as the 3D engine | [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| The render engine for the grey preview | [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| The directed and performance rows of the video shortlist | [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Whether element tags with flat colours are built | [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| How detailed the grey render should be | [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |

## Outputs

- A report in `docs/spikes/` with the grey render and each result side by side.
- The two Blender scripts, kept under the GPL in a folder of their own.
- Recorded API answers in `fixtures/`.

## Done when

- [ ] The scene has been built by script and rendered in the background with each engine, and the times are in the report.
- [ ] A dressed first picture exists.
- [ ] Both directed models and the performance model have been run, and how well each follows is described.
- [ ] Every open fact about Blender and the API has an answer.
- [ ] The spend is recorded.

## If the answer is no

- **The fast engines do not render in the background.** Cycles with few samples is the fallback. If that is too slow to be used while working, the render runs through a short-lived Blender window instead.
- **The models follow the camera but not the figures.** Directed video is offered for camera moves, and performance transfer is left out until it works.
- **The models do not follow at all.** Scenes stay as a way to make a finished 3D picture (Q32) and as animatics, and directed video is taken out of phases 2 and 3 and planned again after version 1.0. This goes to the user, since 3D scenes were decided as a key part on 2026-12-11.

## Risks

- **Judging by eye.** "Follows well" is a judgement. The report shows the pictures, so the judgement can be checked.
- **Licences.** Scripts that use Blender's Python API must be GPL. The experiment keeps them apart from the start, the way the product will.
