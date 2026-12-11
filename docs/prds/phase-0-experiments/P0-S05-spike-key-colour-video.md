# P0-S05 — Spike 1: Key-colour video

> Phase 0 · Experiments · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P0-S02](P0-S02-spike-nano-banana-api.md) (for the test layers) |
| Needed by | [P0-S07](P0-S07-spike-blockout-to-video.md), [P0-S08](P0-S08-findings-and-decisions.md), [P1-S11](../phase-1-first-slices/P1-S11-higgsfield-and-animate.md), [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md) |
| Components | [Transparency](../../ideas/transparency/TECH.md), [AI providers](../../ideas/ai-providers/TECH.md) |
| Size | M |

## Question

If a layer is put on a solid colour and sent through image-to-video, does the background stay solid enough to be keyed out? And on which models? The per-layer way of putting an image in motion stands or falls with this. The experiment is also the first real contact with the Higgsfield API, whose documentation contradicts itself.

## Method

1. **Reach the API.** Find the working host, the request format and the way to authenticate. Find out how an image on the machine reaches the API: an upload call, a URL, or data in the request.
2. **Prepare layers.** Take three layers from the splits of [P0-S02](P0-S02-spike-nano-banana-api.md): one with hard edges (a mug), one with soft edges (steam or hair), one with colours close to green. Put each on a solid colour.
3. **Generate.** Send each through image-to-video on the shortlisted models: Kling 2.5, Kling 3.0, Higgsfield DoP and Seedance 2.5. Use a prompt that asks for small motion inside the layer and an unchanged background.
4. **Vary the colour.** Repeat one layer per model on green, magenta and blue, and once on the colour furthest from the layer's own colours.
5. **Key.** Remove the colour with a simple keyer (the ffmpeg helper is enough here) and lay the result over a checkerboard and over the original background layer.
6. **Measure.** For each clip, work out how much of the area that should be background stays within a tolerance of the key colour, on every video frame.

## What to record

**About keying:**

- Per model and colour: does the background stay solid, get shaded, drift in colour, or get replaced by scenery?
- Does the picked colour (furthest from the layer) do better than plain green?
- How do hard edges, soft edges and near-green colours come out after keying?
- A number that separates usable clips from unusable ones. It becomes the threshold of the quality gate.
- Does the subject drift or change size against the still it came from?

**About the API, each a plain answer:**

- Host names, request format and authentication that work.
- How a file on the machine reaches the API.
- The frame rate, sizes, shapes and lengths each model delivers. The plan assumes 24 pictures per second.
- The price really charged per clip, against the two price lists that disagree.
- Whether sound comes back with the video.
- Which models accept a start and an end frame.
- How a job is polled, how long it takes, how it fails and whether it can be cancelled.
- Whether any API model returns transparent video. This is planned as "no" and would be a bonus.
- Whether DoP is the model built around camera-move presets, which is so far from memory only.

## What it decides

| Decision | Used in |
|---|---|
| Whether the per-layer route is built on keying | [P1-S11](../phase-1-first-slices/P1-S11-higgsfield-and-animate.md), [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md) |
| The video shortlist for draft and quality (Q23) | [P1-S11](../phase-1-first-slices/P1-S11-higgsfield-and-animate.md), [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| The threshold of the quality gate | [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md) |
| The rule for picking the key colour | [P1-S11](../phase-1-first-slices/P1-S11-higgsfield-and-animate.md) |
| The sequence frame rate default | [P1-S08](../phase-1-first-slices/P1-S08-video-project-model.md) |
| The shape of the Higgsfield client | [P1-S11](../phase-1-first-slices/P1-S11-higgsfield-and-animate.md) |

## Outputs

- A report in `docs/spikes/` with a table of model against colour against layer.
- Recorded API answers in `fixtures/`, keys removed.
- The keyed clips, kept as test material for [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md).

## Done when

- [ ] Every shortlisted model has been run on all three layers on at least one colour, and one layer on all colours.
- [ ] Each open fact about the API has an answer.
- [ ] The report says, per model, whether it can be used for the per-layer route.
- [ ] The spend is recorded.

## If the answer is no

If no model holds a solid background, the per-layer route runs on matting without a key colour. Vision matting (spike 7) is then run now instead of in phase 2, and [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) takes the place of [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md) in the video slice. If matting on generated clips is poor as well, the per-layer route is dropped from the first version, and the video slice animates the whole frame. That is a change to the core idea and goes to the user.

## Risks

- **Cost.** Four models, three layers and several colours add up at per-second prices. Clips are kept at the shortest length each model offers, and the full colour sweep runs on one layer only.
