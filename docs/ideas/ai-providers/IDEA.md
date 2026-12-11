# AI providers — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

The calls to the generation models, made with the person's own keys: Nano Banana 3 for images, Higgsfield for video, ElevenLabs or OpenAI for speech to text. It also holds the shortlist of video models, the step that assembles a prompt, cost estimates and the spending guard, retries and cancelling.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md)
- **Used by:** [image editor](../image-editor/IDEA.md), [timeline and editing](../timeline-and-editing/IDEA.md), [references and elements](../references-and-elements/IDEA.md), [3D scenes and directed video](../scenes-and-directed-video/IDEA.md), [speech and audio](../speech-and-audio/IDEA.md)
- **Built in:** Stage 0 runs the Nano Banana 3 experiment (spike 5). Stage 1 needs image generation, layer split, edits and one video model. The rest follows in stage 2.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| Image model | Nano Banana 3, with everything it offers reachable: generation, editing by prompt and inside a mask, layer split, cut-outs, SVG generation, upscaling (see [image editor](../image-editor/IDEA.md)) |
| Video models | Higgsfield API, with a curated shortlist of tested models and a default per task, including models that follow a reference video |
| Payment | Bring your own keys (Gemini, Higgsfield, and ElevenLabs or OpenAI for speech). An image project needs only the Gemini key |

## Principles

- **Spending guard.** Generations cost real money on the person's keys. Show an estimate, allow a budget cap, ask above a threshold.
- **Async by default.** Video generation takes minutes. Clips appear as placeholders and fill in when the job finishes.

## Risks

- **Vendor risk.** Nano Banana 3 is days old; Higgsfield's docs contradict each other on endpoints and billing. The image editor is shaped around one model's abilities, so its menus change when the model does.
- **Cost surprises.** Video is billed per second, and an agent can queue a lot of it quickly.

## Questions, decided and open

- Q7. **Model choice.** Decided 2026-12-11: a curated shortlist of tested models with a default per task. Which models is Q23.
- Q23. **Which video models go on the shortlist?** Suggested 2026-12-11 and provisional until the key-colour experiment: Kling 2.5 for drafts, Kling 3.0 for finals, Higgsfield DoP for camera moves, Seedance 2.5 in reserve (see [TECH.md](TECH.md)).

## Facts to re-verify

- Nano Banana 3 (`gemini-nano-banana-3`) launched 2026-12-08. Paid tier only. Listed prices per image: $0.034 at 1K, $0.050 at 2K, $0.113 at 4K, $0.340 at 8K; half of that in batch. What a layer split costs was not found.
- Nano Banana 3, read again on 2026-12-11 for the image editor, from Google's API page, Google's announcement and one third-party article:
  - Settings per request: image size 1K (the default), 2K, 4K or 8K; an aspect ratio, of which no full list was found; a background that is opaque or transparent; a thinking level of minimal, medium (the default) or high; optional grounding in Google Search. Google's announcement describes 1K and 2K as generated directly and 4K and 8K as upscaled, which the API page does not say.
  - Editing: by prompt over several turns, each turn pointing at the previous one by an id; by a marked-up copy of the image sent after the clean one; and inside a hard mask. The mask is a black-and-white PNG of the same size as the image, white where pixels may change; the image must be at least 512 × 512 and at most 2K.
  - Layer split: 3 to 6 full-canvas PNG layers per request. The bottom layer is the complete background with the removed areas filled in. Steering is by naming items in the prompt; the highest thinking level is recommended. Not mentioned: a setting for the number or names of layers, names on the returned layers, splitting a layer again.
  - Cut-outs of one object, of several, or of the ones marked on the image. Reading depth, surfaces and object outlines is advertised without API details.
  - SVG: a task named `svg_layering` returns an editable SVG with live text and groups plus a flat PNG preview. It takes a text prompt only, works in a single turn and cannot use search. Layered SVG reportedly works only through the Gemini API directly, not through resellers.
  - Upscaling: a task named `upscale` to 2K, 4K or 8K. It takes an image and no text; a request with a prompt is rejected. 8K needs an input of at least 2K.
  - Widening an image for another shape is not documented. The announcement speaks only of adapting assets across channels and aspect ratios.
  - Reference images: up to 14 per request, stated only by the third-party article.
  - Every output carries a SynthID watermark and C2PA content credentials.
- Higgsfield API: self-serve, pay-as-you-go in US dollars (minimum top-up $5), 50+ image and video models (Seedance, Kling, Wan, MiniMax, LTX, PixVerse, Grok families and Higgsfield's own DoP). Video is priced per second (Kling 2.6 from $0.07/s), DoP per generation ($0.125). The API catalog differs from the web app. Sources disagree on host names and request format.
- Higgsfield prices found on 2026-12-11 conflict. Its own blog, about three months old, lists Kling 2.5 at $0.042/s, Kling 3.0 at $0.112/s, Seedance 2.5 at $0.074/s, LTX 2.5 Pro at $0.17/s, Wan 3.0 at $0.20/s and DoP at $0.125 per generation. Newer third-party figures put Seedance 2.5 at about $0.118/s at 480p and $0.65/s at 1080p. Which models accept a start and an end frame was not found.

## Sources

- [Gemini Nano Banana 3 — Gemini API docs](https://aistudio.google.com/docs/models/gemini-nano-banana-3)
- [Announcing Nano Banana 3 — Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3)
- [Nano Banana 3 in practice: layer decomposition, editable SVGs, hard masks and 8K](https://dev.to/codingcatdev/nano-banana-3-in-practice-layer-decomposition-editable-svgs-hard-masks-and-8k-on-the-gemini-2o1k)
- [Nano Banana 3 API: Layers, Transparent PNGs and Real Costs](https://dev.to/aditi_gupta_8d81622a592aa/nano-banana-3-api-layers-transparent-pngs-and-real-costs-dcd)
- [Nano Banana 3: plans, availability and API pricing](https://www.datastudios.org/post/google-nano-banana-3-layer-editing-api-0-034-per-image)
- [What is the Higgsfield API — help center](https://higgsfield.ai/creator-hub/help-center/integrations/what-is-the-higgsfield-api)
- [Higgsfield video guide — docs](https://docs.higgsfield.ai/guides/video)
- [Meet the Higgsfield API — Higgsfield blog](https://higgsfield.ai/blog/higgsfield-api)
- [AI video API pricing vs subscriptions — Higgsfield blog](https://higgsfield.ai/blog/ai-video-api-pricing-vs-subscriptions)
- [Higgsfield AI review: models, pricing, API](https://magichour.ai/blog/higgsfield-ai-review)
- [Video generation — Higgsfield API docs](https://docs.higgsfield.ai/docs/models/video-generation)
