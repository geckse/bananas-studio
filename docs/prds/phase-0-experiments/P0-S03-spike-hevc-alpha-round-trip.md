# P0-S03 — Spike 3: HEVC with alpha round trip

> Phase 0 · Experiments · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P0-S01](P0-S01-repository-foundation.md) |
| Needed by | [P0-S06](P0-S06-spike-frames-browser-vs-compositor.md), [P0-S08](P0-S08-findings-and-decisions.md), [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md), [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Components | [Media engine and export](../../ideas/media-engine/TECH.md), [transparency](../../ideas/transparency/IDEA.md) |
| Size | M |

## Question

Can a transparent clip be encoded, decoded, scrubbed and composited through Apple's frameworks from Rust (`objc2`) and drawn by `wgpu`, with clean edges and at a speed that suits editing? The working format, baked graphics, matted clips and scene renders all rest on this.

## Method

A small program in `spikes/`, run from the terminal with no window.

1. **Encode.** Write a short clip with real transparency (a soft-edged shape moving over nothing) to HEVC with alpha through AVAssetWriter, at a constant frame rate and with a short keyframe interval. Write the same clip to ProRes 4444.
2. **Decode.** Read both back through AVFoundation and VideoToolbox, and bring the video frames into `wgpu` textures on Metal.
3. **Scrub.** Jump to arbitrary times, forwards and backwards, and fetch the video frame for each.
4. **Composite.** Draw the clip over a still background in a WGSL shader with premultiplied alpha, and read the result back to a PNG.
5. **Round trip.** Compare what went in with what came out, in colour and in alpha.

## What to record

- Whether each step works through the `objc2` framework crates, and what had to be written by hand.
- Edge quality: is there a dark or bright fringe on soft edges? Is the alpha premultiplied or straight at each stage, and where is it converted?
- Colour: does a known colour come back as the same colour (Rec. 709 / sRGB, 8-bit)?
- Scrubbing: time to fetch an arbitrary video frame, for keyframe intervals of several lengths. This sets the keyframe interval of the working format.
- Whether a decoded video frame reaches the GPU without being copied through main memory, and what a copy costs if it does not.
- Encode and decode speed at 1080 × 1920.
- File size of HEVC with alpha against ProRes 4444.
- Whether everything runs without a window and without a logged-in display session, which the CLI needs.
- Two facts that are cheap to check here: the largest texture `wgpu` allows on Apple silicon by default and when asked for more (the image editor needs 8K), and whether every video frame that comes back is the one that was asked for.

## What it decides

| Decision | Used in |
|---|---|
| HEVC with alpha as the working format for transparent video, or ProRes 4444 in its place | [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| The keyframe interval of the working format | [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Where alpha is premultiplied | [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md), [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| How decoded video frames reach `wgpu` | [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Whether 8K canvases need tiles | [P2-S07](../phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |

## Outputs

- A report in `docs/spikes/`.
- A transparent test clip and its expected composite, kept as the first golden frame.
- The decode and encode code, kept as a starting point for [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md).

## Done when

- [ ] A transparent clip has gone through encode, decode, scrub and composite, and the composite is free of fringes.
- [ ] The numbers above are in the report.
- [ ] The working format for transparent video is named.

## If the answer is no

- If HEVC with alpha cannot be written or read cleanly from Rust: ProRes 4444 becomes the transparent working format. Files grow, and nothing else changes.
- If the `objc2` path as a whole is too rough: the ffmpeg helper does the conversion on import, and only decode stays on Apple's frameworks. This is slower and is noted as a cost in [P0-S08](P0-S08-findings-and-decisions.md).

## Risks

- **Bindings.** The `objc2` framework crates may lack parts of AVFoundation that the alpha path needs. The report lists what had to be written by hand, so [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) can be sized.
