# Transparency — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

How video gets a transparent background: colour keying, matting without a key colour, and the formats that carry transparency through the project and out of it. Still layers are already transparent; this component is about moving pictures.

## How it fits

- **Needs:** [media engine and export](../media-engine/IDEA.md), [AI providers](../ai-providers/IDEA.md)
- **Used by:** [timeline and editing](../timeline-and-editing/IDEA.md), [graphics](../graphics/IDEA.md), [3D scenes and directed video](../scenes-and-directed-video/IDEA.md)
- **Built in:** Stage 0 runs the key-colour experiment (spike 1). Keying one layer is part of the video slice in stage 1. Cutting out a subject comes in stage 2, keying of uploaded green-screen footage in stage 4.

## Decided so far

| Topic | Decision |
|---|---|
| Transparency | Colour keying and real alpha (PNG layers, transparent video), done on the machine where possible |

## Transparency

Three places need transparency: still layers (solved: PNG layers from the split, and Nano Banana 3 can also generate straight onto a transparent background), generated video, and uploaded footage.

**Can Higgsfield return transparent video?** Not that could be confirmed. Its web "Video Background Remover" outputs an MP4 on a black background. A marketing page for its "AI Video Background Changer" claims WebM/MOV export with an alpha channel, but no API documentation backs that up. The models in its API catalog output opaque video. Plan as if the answer is no and treat it as a bonus if the API turns out to support it.

So transparency is produced on the machine. Routes, in order of preference:

| Route | How | Good for | Weak at |
|---|---|---|---|
| Key colour | Put the layer on a solid colour, generate the video, remove the colour locally | Generated layers, classic green-screen uploads | Hair, smoke, glass; models that change or shade the background |
| Matting (no key colour) | A segmentation model finds the subject in each frame and produces a mask | Any footage, including uploads shot without a green screen | Flicker between frames, fine edges |
| Hosted matting | An API returns alpha video (VEED via fal.ai, Bria) | Fallback when local quality is not enough | Extra cost, extra key, upload time |
| Native RGBA generation | Models that generate colour and alpha together (Wan-Alpha, TransPixar) | The clean long-term answer | Research-grade today, not found in Higgsfield's catalog |

Ideas to test:

- **Pick the key colour per layer.** The app knows the layer's colours before generation, so it can choose the colour furthest from them (green, magenta, blue) instead of always green.
- **Use the PNG layer as a head start.** Nano Banana 3 gives an exact cut-out of the subject for the first frame. That mask can seed a tracking model that follows the subject through the rest of the clip.
- **Quality gate.** After keying, check automatically whether the background stayed solid. If not, fall back to matting or regenerate.

**Apple SDKs (macOS first makes these the main path):**

- *Vision*: subject masks per frame (foreground instance mask, macOS 14 and later) and person segmentation. The mask has a fixed resolution and must be scaled to the frame.
- *VideoToolbox / AVFoundation*: encode and decode HEVC with alpha with hardware acceleration, plus ProRes 4444.
- *Core Image / Metal*: colour keying and compositing on the GPU.
- A Rust crate `apple-vision` exists as a starting point for bindings.

**Formats:**

| Use | Format |
|---|---|
| Still layers | PNG |
| Transparent video inside the project | HEVC with alpha (or ProRes 4444) |
| Transparent export for the web | WebM (VP9 with alpha) |
| Transparent export for other editors | ProRes 4444 MOV |
| Import | All of the above, plus PNG sequences |

## Risks

- **Key-colour generation is fragile.** Video models may shade, shift or replace the solid background.

## Facts to re-verify

- Higgsfield transparent video: unconfirmed for the API.
- Apple Vision foreground instance masks: macOS 14 and later, fixed mask resolution.

## Sources

- [Higgsfield Video Background Remover](https://higgsfield.ai/apps/video-background-remover)
- [Higgsfield AI Video Background Changer](https://higgsfield.ai/ai-video-background-changer)
- [VEED video background removal on fal.ai](https://fal.ai/models/veed/video-background-removal)
- [Bria video background removal](https://runware.ai/docs/models/bria-video-background-removal)
- [Wan-Alpha model card](https://huggingface.co/htdong/Wan-Alpha)
- [TransPixar paper](https://arxiv.org/abs/2501.03006)
- [Apple: Using HEVC video with alpha](https://developer.apple.com/documentation/avfoundation/using-hevc-video-with-alpha)
- [Apple: Applying visual effects to foreground subjects](https://developer.apple.com/documentation/vision/applying-visual-effects-to-foreground-subjects)
- [apple-vision Rust crate](https://docs.rs/apple-vision/latest/apple_vision/segmentation/)
