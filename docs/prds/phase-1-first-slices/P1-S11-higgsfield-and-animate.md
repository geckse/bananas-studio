# P1-S11 — Higgsfield client and animating a layer

> Phase 1 · First slices · Video slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S10](P1-S10-sequence-render.md), and the findings of [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) |
| Needed by | [P1-S12](P1-S12-colour-keying.md), [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md), [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Components | [AI providers](../../ideas/ai-providers/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [transparency](../../ideas/transparency/IDEA.md) |
| Size | L |

## Goal

A still layer on the timeline is sent to a video model and comes back as a video clip in the same place. This is the central move of the product: an image layer turns into a video in place, and the stacking order does not change. The clip comes back on a solid colour; making it transparent again is [P1-S12](P1-S12-colour-keying.md).

## Scope

### The Higgsfield client

1. An implementation of `VideoProvider` on the Higgsfield API over REST, with the host, request format and authentication that [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) found to work.
2. Submit, poll, download. A local tool cannot receive webhooks, so the client polls with backoff.
3. The start image reaches the API by the route [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) found.
4. `keys set higgsfield` stores the key like the Gemini key.
5. The provider's own id for the work is written into the job file as soon as it is known, so a job can be picked up again after a restart without paying twice.
6. Errors are mapped to the stable codes of [P1-S03](P1-S03-provider-layer-nano-banana-client.md), with "out of credit" among them.

### The shortlist, first form

7. The capability and price table gets its video rows: for each shortlisted model the lengths, sizes, shapes and frame rate it delivers, and its price, as measured in [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md).
8. Two slots are filled here: draft and quality. Generations use the draft model by default.
9. Cost is estimated from length and price per second before the job starts. Video is where the spending guard matters most.

### Animating a layer

10. `video animate <clip> --prompt "<motion>" [--model draft|quality] [--length <time>] [--wait]` works on an image clip that shows one layer.
11. The layer is drawn alone on a solid key colour. The colour is picked from green, magenta and blue as the one furthest from the layer's own colours, by the rule [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) confirmed. The colour is written into the origin record.
12. The picture is requested in the sequence's shape, at the largest size the model offers up to the sequence size.
13. While the job runs, the clip keeps showing the still and carries a placeholder mark.
14. When the video arrives it is converted to the working format and becomes the clip's active take. The still stays as its first take. The clip keeps its track, start, frame and name; its kind changes from image to video.
15. If the video is shorter than the clip, the clip is shortened to it; if longer, the clip keeps its length and shows the beginning. The rule is written into the help text.
16. The job can be cancelled. A failed job leaves the clip as it was.

### Privacy

17. `PRIVACY.md` gets the line for this command: the layer on its key colour and the prompt go to Higgsfield.

## Commands

| Command | Does |
|---|---|
| `keys set higgsfield` | Stores the Higgsfield key |
| `video animate <clip> --prompt "<motion>" [--model] [--length] [--wait]` | Turns one layer into a video clip in place |
| `models list` | Now also shows the video models with slots and prices |

## Not in this sprint

- Keying the result: [P1-S12](P1-S12-colour-keying.md).
- Animating the whole frame, extending a clip, looping, finalising with the quality model, several takes at once, the camera slot: [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md).
- Following a motion reference: [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md).
- Sound that comes back with a generated video. It is kept in the file and ignored until [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md).

## Done when

- [ ] `video animate` on a layer clip returns a job id at once, and the clip is a video clip when the job is done.
- [ ] The clip is on the same track at the same time with the same frame as before.
- [ ] The still is kept, and one `undo` brings it back as the active take.
- [ ] The estimate shown before the job matches what was charged, within what [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) found the price lists to be worth.
- [ ] A job interrupted by killing the worker is finished by `job wait` without a second charge.
- [ ] `--dry-run` shows the picture that would be sent and the cost, and sends nothing.

## Tests

- A mock server replays the recorded answers of [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md): submit, several polls, the download.
- A test for each failure: refused, out of credit, timeout while polling.
- A test of the key-colour rule on layers with known colours.
- One live run by hand, with the draft model.

## Open points

- **Q23, provisional:** the draft and quality models are those [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md) confirmed. The table is data and can change without a new build of the logic.
- **Proposed in the ideas documents, built here:** drafts by default, polling with backoff, the key colour picked per layer.
- **From [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md):** if no model holds a solid background, this sprint animates the layer on its own colour all the same, and [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) (matting) takes the place of [P1-S12](P1-S12-colour-keying.md).

## Risks

- **Paying twice.** A job that is submitted, lost and submitted again costs double. Writing the provider's id into the job file before anything else is the guard, and the kill test checks it.
- **Drift against the still.** The subject may move or change size in the video's first frame compared with the layer it came from. [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) measured how much; if it is visible, the guide ([P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md)) recommends a cross-fade from still to video or a regeneration.
