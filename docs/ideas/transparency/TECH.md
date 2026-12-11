# Transparency — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### Transparency

| For | Tech | Status | Why |
|---|---|---|---|
| Stills on transparency | Nano Banana 3's transparent background setting for new layers, its cut-outs for existing pictures | Decided (model), quality to check in spike 5 | Stills need no keying |
| Colour keying | WGSL shader in the compositor: key colour, tolerance, softness, spill removal | Proposed | A live clip effect, adjustable at any time |
| Matting without a key colour | Apple Vision (foreground instance mask, person segmentation) via `objc2-vision` or the `apple-vision` crate; result baked to an HEVC-with-alpha asset | Decided (Apple path), Proposed (crates) | Runs on the machine |
| Tracking a subject from the first frame | A video segmentation model seeded with the Nano Banana 3 cut-out | Spike | Could beat per-frame masks on flicker |
| Hosted fallback | Matting APIs (VEED on fal.ai, Bria) behind the provider trait | Later | When local quality is not enough |
| Matting on Windows/Linux | An ONNX model through `ort` | Later | Check model licences first |

## Choices that need a sentence more

**Keying is live, matting is baked.** Colour keying is cheap, so it is a clip effect with sliders. Matting runs a model per frame, so its result is stored as a new transparent asset with the original kept as its parent.

**A subject in front of text is plain stacking.** Matting produces the subject as its own transparent clip. Background, graphic and subject are then three ordinary clips in that order, and the compositor needs no special case.

## Spikes

- Spike 1. **Key-colour video.** Put a layer on a solid colour, run image-to-video on several Higgsfield models, check whether the background stays solid enough to key.
- Spike 7. **Vision matting on generated clips.** Judge edge quality and flicker; try seeding a tracker with the first-frame cut-out.
