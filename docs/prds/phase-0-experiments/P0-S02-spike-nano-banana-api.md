# P0-S02 — Spike 5: Nano Banana 3 API shape

> Phase 0 · Experiments · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P0-S01](P0-S01-repository-foundation.md) |
| Needed by | [P0-S05](P0-S05-spike-key-colour-video.md), [P0-S07](P0-S07-spike-blockout-to-video.md), [P0-S08](P0-S08-findings-and-decisions.md), [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) and every image sprint after it |
| Components | [AI providers](../../ideas/ai-providers/TECH.md), [image editor](../../ideas/image-editor/IDEA.md), [graphics](../../ideas/graphics/TECH.md) |
| Size | M |

## Question

What does Nano Banana 3 (`gemini-nano-banana-3`) really accept and return over REST, for every capability the image editor is built around? The plan so far was read from documentation that is three days old and partly from third parties. Nothing has been called.

## Method

Call each capability directly over REST with a small script in `spikes/`. Use one set of test pictures throughout: a product on a table, a person in a room, a poster with text. Save every request and answer.

| No. | Capability | Call |
|---|---|---|
| 1 | Generate | From text at 1K, 2K, 4K and 8K; several aspect ratios; opaque and transparent background; each thinking level; with and without search grounding |
| 2 | Edit over several turns | Three edits in a row, once with the conversation id and once by sending the current image each time |
| 3 | Edit with a marked-up copy | The clean image, then a copy with a circle, an arrow and a few words |
| 4 | Masked edit | A black-and-white mask at 1K and 2K; then the same above 2K to see what happens |
| 5 | Layer split | With and without a list of items to separate; at the highest thinking level; a second split on a returned layer |
| 6 | Cut-out | One object, several objects, objects marked on the image |
| 7 | `svg_layering` | A headline, a lower third, a small illustration |
| 8 | `upscale` | To 2K, 4K and 8K; on an opaque image and on a transparent layer; once with a prompt to see the rejection |
| 9 | Reference images | One, several, and more than fourteen |
| 10 | Batch | One small batch of generations |

Both documented endpoints are tried on the first three rows: the Interactions API and `generateContent`.

## What to record

**For every call:** the request as sent, the answer as received, time taken, price charged, and how it fails (wrong size, refused content, rate limit).

**The open facts, each with a plain answer:**

- Which endpoint covers everything? Do the two differ in parameter names only, or in abilities?
- Which aspect ratios exist? No full list was found.
- Is the bottom layer of a split really a complete, filled-in background? How good is the fill?
- Can a layer be split again?
- Do returned layers carry names? If not, in what order do they arrive?
- What does a layer split cost?
- Do masked edits work above 2K?
- Does upscaling keep transparency?
- Are 4K and 8K generated directly, or upscaled? Which gives the better picture?
- Does SVG text arrive as real text elements with named fonts? Does changing a word by hand keep the layout intact?
- Can an existing text SVG template be restyled and come back with its text still editable? The task is documented as taking a text prompt only.
- Can an image be widened for another format? This is not documented.
- How many reference images are accepted?
- How long does a conversation id stay valid?
- Does the batch API return results in the same shape, and at half the price?
- Is search grounding refused for SVG, as documented?

## What it decides

| Decision | Used in |
|---|---|
| The Gemini endpoint | [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |
| The request and answer shapes the client is written against | [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), [P2-S02](../phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md), [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| How layers are named after a split | [P1-S04](../phase-1-first-slices/P1-S04-image-documents.md) |
| Whether 4K and 8K are generated or upscaled by default | [P2-S02](../phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) |
| The route for masked edits above 2K: as planned (cut a region, edit, paste back) or simpler | [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| How a text template is restyled, or that it cannot be | [P2-S05](../phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Whether widening a background for another format is offered | [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| The limits and prices in the capability table | [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |

## Outputs

- A report in `docs/spikes/`.
- The first version of the capability parity table: every documented capability, whether it worked, and what the call looks like.
- Recorded answers in `fixtures/`, keys removed, one set per capability. They become the test data of [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md).

## Done when

- [ ] Every row of the method table has been called at least once and its request and answer are saved.
- [ ] Every open fact above has an answer, or the note "could not be found out" with what was tried.
- [ ] The endpoint is chosen.
- [ ] The spend is recorded.

## If the answer is no

A capability that does not work as documented stays in the parity table as a gap, and the sprint that planned on it is cut back in [P0-S08](P0-S08-findings-and-decisions.md). The layer split is the one capability the product cannot lose. If it fails or its background fill is poor, that goes to the user as a finding before phase 1 starts.

## Risks

- **A model that changes under the test.** It is days old. The report notes the date and any version string the API returns, and the recorded answers keep the tests of phase 1 stable when the live API moves.
