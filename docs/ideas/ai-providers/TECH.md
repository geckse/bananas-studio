# AI providers — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### Project and data

| For | Tech | Status | Why |
|---|---|---|---|
| API keys | macOS Keychain (`keyring`), or environment variables for scripts | Proposed | Keys never land in the project folder and are never returned to agents |

### AI providers

| For | Tech | Status | Why |
|---|---|---|---|
| HTTP client | `reqwest` (rustls) with `serde` | Proposed | Standard |
| Images, layer split, SVG | Nano Banana 3 (`gemini-nano-banana-3`) on the Gemini API, called directly over REST | Decided (model), Proposed (direct REST) | Layered SVG reportedly works only on the direct API, not through resellers |
| Nano Banana 3 settings | Per call: image size (`1K` to `8K`), aspect ratio, background (`opaque` or `transparent`), thinking level (`minimal`, `medium`, `high`), search grounding. Stored with the asset | Decided (full support, 2026-12-11), Proposed (mapping) | Every documented option is reachable from CLI, MCP and app |
| Nano Banana 3 tasks | Layer split and cut-outs are asked for in the prompt and come back as several images; `svg_layering` and `upscale` are tasks named in the image settings | To confirm in spike 5 | Read from the documentation, not yet called |
| Which Gemini endpoint | The Interactions API or `generateContent`; one of them for everything if possible | Spike | Both are documented with different parameter spellings; only the first keeps a conversation by id |
| Edits over several turns | Every edit sends the current image with the new instruction. The conversation id kept at Google (`previous_interaction_id`) is used only while it is still valid | Proposed | The project folder stays the truth; nothing depends on state kept elsewhere |
| Masked edits | The image and a mask PNG of the same size, white where pixels may change. For larger images: cut a region of at most 2K around the mask, edit it, and paste it back through the mask | Proposed (request), Spike (large images) | Masked edits are documented up to 2K only |
| Batch | The Gemini Batch API for queued takes at half price; the result arrives as an ordinary job | Proposed | Cheap variations when nobody is waiting |
| Video | Higgsfield API over REST: submit, poll, download | Decided | A local tool cannot receive webhooks, so polling with backoff |
| Video model shortlist | A small table of tested models with a default per task (draft, quality), shipped with the product | Decided (2026-12-11) | Keying behaviour and cost stay predictable |
| Drafts and finals | Generations use the draft model by default; a clip is finalised by adding a take from the quality model | Decided (delegated) | Most takes are thrown away, so they should be cheap |
| Getting a video to the provider | Not found yet: the Higgsfield pages read so far do not say how a file on the machine reaches the API | Spike 13 | Image-to-video raises the same question for images |
| Swapping providers | Rust traits (`ImageProvider`, `VideoProvider`, `SpeechProvider`) with a capability and price table per model | Proposed | Cost estimates before a job runs; the APIs are young |
| Prompt assembly | One step in the core that merges the instruction, element descriptions and reference images into the provider request; the assembled request is stored with the asset | Proposed | Prompts are built in one place, the same for CLI, MCP and app |
| Retries and limits | Backoff with jitter; a tokio semaphore per provider | Proposed | Respect rate limits |
| Cancelling | `CancellationToken` from `tokio-util`, one per job | Proposed | Stop spending when the person says stop |

Provisional video shortlist, suggested 2026-12-11. It stands until the key-colour experiment (spike 1): a model that cannot hold a solid background loses the per-layer work. Prices are from Higgsfield's own table, which newer third-party figures contradict.

| Slot | Model | Listed price | Used for |
|---|---|---|---|
| Draft | Kling 2.5 | $0.042 per second | Trying out motion cheaply; small motion inside a layer |
| Quality | Kling 3.0 | $0.112 per second | Final clips |
| Camera | Higgsfield DoP | $0.125 per generation | Whole-frame shots with camera moves |
| Reserve | Seedance 2.5 | $0.074 to $0.118 per second at 480p | Second candidate for the quality slot |
| Directed | Seedance 2.5, reference to video | $0.118 per second | A whole shot that follows the grey render of a scene |
| Directed, second candidate | Kling O3, video reference | $0.068 per second | The same at a lower price; it also takes a first and a last frame |
| Performance | Kling 3.0 Motion Control | not found | The movement of a person or puppet put onto one character image |

The last three rows were added the same day from Higgsfield's model index, with prices as listed there. They stand until the blockout-to-video experiment (spike 13).

### Packaging and quality

| For | Tech | Status | Why |
|---|---|---|---|
| Provider tests | Mock HTTP servers (`wiremock`) | Proposed | No spend in tests |

## Spikes

- Spike 5. **Nano Banana 3 API shape.** Call every capability listed in [image editor](../image-editor/IDEA.md) over REST: generation onto a transparent background, an edit over several turns, an edit with a marked-up copy, a masked edit, layer split, cut-out, `svg_layering` and upscale. Record request format, layer naming, cost and failure modes. Check that the bottom layer of a split is really filled in, whether a layer can be split again, whether masked edits work above 2K, whether upscaling keeps transparency, and whether 4K and 8K are generated directly. Check that SVG text arrives as real text elements with named fonts, and that editing a word keeps the layout intact. Check whether it can restyle an existing text SVG template and keep the text editable, and whether it can widen an image for another format.

## Later

Nothing is planned here. Hosted credits, a backend that proxies the providers behind the same provider traits, stood in this place and is out of scope (decided 2026-12-11): keys are the person's own and are used locally, through the CLI, the MCP server and the app.

## Facts to re-verify

- From memory, not checked: that Higgsfield's DoP model is the one built around camera-move presets.

## Sources

- [Meet the Higgsfield API — Higgsfield blog](https://higgsfield.ai/blog/higgsfield-api)
