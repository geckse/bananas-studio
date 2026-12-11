# P1-S03 — Provider layer and the Nano Banana 3 client

> Phase 1 · First slices · Foundations · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S02](P1-S02-assets-jobs-costs.md), and the findings of [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Needed by | [P1-S04](P1-S04-image-documents.md), [P1-S06](P1-S06-vector-layer-and-export.md), [P1-S11](P1-S11-higgsfield-and-animate.md) and every sprint that calls a model |
| Components | [AI providers](../../ideas/ai-providers/TECH.md) |
| Size | L |

## Goal

The core can call Nano Banana 3 for the four things the image slice needs: generate, edit by prompt, edit inside a mask, and split into layers. It does so through an interface that other providers will fit behind, with keys kept out of the project, with estimates, retries and cancelling, and with tests that spend nothing.

## Scope

### The provider layer

1. Three traits: `ImageProvider`, `VideoProvider` and `SpeechProvider`. Only the first gets an implementation here. The other two are declared so that the job and cost machinery is written once.
2. A capability and price table per model, shipped with the product as data: sizes, aspect ratios, the largest image for a masked edit, the number of reference images, and prices. It is filled from the report of [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md).
3. The table answers two questions before a call is made: can this model do what is asked, and what will it cost.
4. An HTTP client on `reqwest` with rustls.
5. Retries with backoff and jitter. A semaphore per provider keeps the number of calls at once inside the rate limit.
6. Every call runs under its job's cancellation token.
7. Provider errors are mapped to stable error codes: refused content, rate limit, bad key, out of credit, model changed.

### Keys

8. `bananas keys set gemini` stores a key in the macOS Keychain. An environment variable overrides it, for scripts and CI.
9. A key is never written into the project folder, never printed, and never part of `--json` or `--dry-run` output. Logs redact it.

### Nano Banana 3

Called directly over REST on the endpoint chosen in [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md).

10. **Generate**: a prompt and the per-call settings. Image size (`1K` to `8K`, default 2K), aspect ratio, background (`opaque` or `transparent`), thinking level (`minimal`, `medium`, `high`) and search grounding. All settings are stored with the asset.
11. **Edit by prompt**: an image and an instruction. Every edit sends the current image. The conversation id kept at Google is not relied on in this sprint.
12. **Masked edit**: an image and a black-and-white PNG of the same size, white where pixels may change. Images above the documented limit of 2K are refused here with a clear error; the route for larger images comes in [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md).
13. **Layer split**: an image and, optionally, the items to separate, named in the prompt. The highest thinking level is used. The answer is 3 to 6 full-canvas PNGs, the bottom one a complete background.
14. Every output is stored as an asset with its origin record.

### Prompt assembly

15. One step in the core builds the provider request from the instruction and the settings. The assembled request is stored with the asset and can be read back. In this sprint it carries the instruction only; element descriptions and reference images join in [P2-S04](../phase-2-generation-toolset/P2-S04-references-and-elements.md).

### Privacy

16. `PRIVACY.md` gets its first real lines: for each of the four calls, what leaves the machine (the prompt, the image, the mask) and where it goes.

## Commands

| Command | Does |
|---|---|
| `keys set <provider>` | Stores a key in the Keychain |
| `keys list` | Shows which providers have a key, never the key |
| `models list` | Shows the capability and price table |

The image commands that use the client are in [P1-S04](P1-S04-image-documents.md).

## Not in this sprint

- Cut-outs, `svg_layering`, upscaling, batch, edit chains by conversation id, marked-up copies: [P1-S06](P1-S06-vector-layer-and-export.md) (SVG), [P2-S02](../phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) and [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md).
- Higgsfield: [P1-S11](P1-S11-higgsfield-and-animate.md). Speech to text: [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md).
- Reference images in the request: [P2-S04](../phase-2-generation-toolset/P2-S04-references-and-elements.md).

## Done when

- [ ] Each of the four calls works against the recorded answers from [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md), and by hand against the live API.
- [ ] A split returns its layers as assets whose origin records name the parent image.
- [ ] A call above the threshold of the spending guard asks first.
- [ ] A cancelled call stops and leaves a cancelled job.
- [ ] A rate-limit answer is retried with backoff; a refused prompt is not.
- [ ] No test and no output contains a key.
- [ ] `models list` shows sizes, limits and prices as found in [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md).

## Tests

- A mock HTTP server (`wiremock`) replays the recorded answers. No test spends money.
- One test per error code.
- A live test suite behind a switch, run by hand with a small cap, to notice when the API moves.

## Open points

- **Decided in [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md), used here:** the endpoint.
- **Proposed in the ideas documents, built here:** direct REST, the three traits, the capability table, Keychain storage, the single prompt assembly step.
- **Facts to check against the [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) report before starting:** the list of aspect ratios, the price of a layer split, whether returned layers carry names.

## Risks

- **The API moves.** The model is days old. The recorded answers keep the tests steady, the live suite shows the drift, and the capability table is data that can be corrected without a new build of the logic.
