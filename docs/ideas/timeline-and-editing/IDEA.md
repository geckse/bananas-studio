# Timeline and editing — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

The heart of a video project: sequences, tracks, clips and their properties, keyframes, the classic editing features, the ways to put a layered image in motion, and multicam.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md), [media engine and export](../media-engine/IDEA.md), [AI providers](../ai-providers/IDEA.md), [transparency](../transparency/IDEA.md), [image editor](../image-editor/IDEA.md), [frames and layout](../frames/IDEA.md)
- **Used by:** [speech and audio](../speech-and-audio/IDEA.md), [graphics](../graphics/IDEA.md), [3D scenes and directed video](../scenes-and-directed-video/IDEA.md), [desktop app](../desktop-app/IDEA.md)
- **Built in:** The video slice in stage 1, from the command line. The timeline in the app in stage 3, with the basic editing set. Deeper editing in stage 5, multicam and effects in stage 6.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| Timeline clip kinds | Image, video, audio, graphics. Any visual track accepts any visual clip (decided 2026-12-11) |
| Frames | Every visual clip sits in a frame. Position, size, rotation, fit, crop, opacity and blend mode are parts of that frame and can be keyframed ([frames and layout](../frames/IDEA.md), decided 2026-12-11) |
| Classic editing | Required: speed changes, colour correction, transitions and multicam (up to four angles, synced by sound); crop, rotation and blend modes as clip properties; masks, including a subject in front of text. Effects beyond keying are wanted but come after the first version (decided 2026-12-11) |
| Formats | One sequence per format (9:16, 1:1, 16:9), sharing the project's assets (decided 2026-12-11) |
| Motion | Three ways to put a layered image in motion, picked per shot: keyframes only, per layer, whole frame (delegated decision 2026-12-11) |
| Sizes and length | One size and frame rate per sequence, plain scaling, looping and extending for length (delegated decision 2026-12-11) |

## Terms

- **Track**: one row of the timeline. Higher tracks draw on top of lower ones.
- **Clip**: one item on a track, with a start, a length and, if it is visual, a frame: the box it sits in, with position, size, rotation, fit, crop, opacity and blend mode, which can change over time through keyframes ([frames and layout](../frames/IDEA.md)).
- **Sequence**: one timeline with its own format. A project can hold several.

## Video projects

This document describes video projects. Image projects have no timeline; their editor is described in [image editor](../image-editor/IDEA.md).

## The four clip kinds

| Kind | Holds | Comes from |
|---|---|---|
| Image | Stills, including transparent PNG layers | Nano Banana 3 (generate, edit, split), uploads |
| Video | Clips with or without transparency | Higgsfield, uploads, keyed or matted footage |
| Graphics | SVG and HTML animations kept as code, always on a transparent background | Nano Banana 3 SVG output, code written by the agent, saved templates |
| Audio | Voice, music, sound effects | Uploads and audio that comes with generated video; no audio generation for now |

Decided 2026-12-11: the *clip* has a kind, the visual *tracks* do not. Any visual track accepts image, video and graphics clips. Reason: the central move is turning an image layer into a video in place. If tracks were typed, that clip would have to jump to another track and the stacking order would break.

Proposed 2026-12-11: a fifth kind, scene. A scene clip holds a 3D scene and shows its grey render ([3D scenes and directed video](../scenes-and-directed-video/IDEA.md)).

## Clip properties

Decided 2026-12-11: every visual clip has a frame, and the frame holds what used to be a list of clip properties ([frames and layout](../frames/IDEA.md)). The frame is a box on the canvas with a position, a size and a rotation. It says how the clip's picture is fitted and cropped inside the box, and it carries opacity and a blend mode (how the clip mixes with what lies beneath: normal, multiply, screen, overlay and so on). All of these except the fit and the blend mode can change over time with keyframes.

A change of layout, such as a camera picture growing from a corner to the whole screen, is keyframes on frames. It is not a transition in the sense of the table below, where one clip replaces another.

## Required editing features

Decided 2026-12-11. The last column holds ideas that have not been checked against the providers.

| Feature | Means here | AI-first idea |
|---|---|---|
| Speed changes | Constant speed, reverse, freeze frame, speed ramps | Smooth slow motion with computed in-between frames, to stretch generated clips that are only seconds long |
| Colour correction | Exposure, contrast, saturation, white balance, curves, LUT files | Match colour between clips automatically, since generated pieces rarely match each other |
| Transitions | Cross-dissolve, dip to colour, wipe, push, zoom | A generated transition: a video model receives the last frame of one clip and the first frame of the next |
| Multicam | Up to four recordings of the same moment, synced by their sound, viewed side by side, cut by switching angle | An agent picks the angle, for example by who is speaking |
| Masks | Shape masks (rectangle, ellipse, pen) with soft edges; subject masks; one clip used as the mask of another | Subject masks come from matting ([transparency](../transparency/IDEA.md)), with no drawing by hand |
| Effects beyond keying | Not in the first version (decided 2026-12-11). A likely first set later: blur, drop shadow, glow, vignette, grain, sharpen | |

## Subject in front of text

Text that sits behind a person and in front of the background needs the subject as its own clip.

- **Generated images**: the layer split already delivers background and subject separately. The graphics clip goes on a track between them.
- **Any video**: one action cuts the subject out into a transparent clip directly above the original (matting, [transparency](../transparency/IDEA.md)). The graphics clip goes in between.

## Sequences and formats

Decided 2026-12-11. Each output format (9:16, 1:1, 16:9) is its own sequence with its own timeline. Sequences share the project's assets, elements and graphics. To make another format, a sequence is duplicated and adjusted; later timing changes do not carry over.

## Sizes, frame rate and clip length

Delegated decision 2026-12-11.

- Each sequence has one size and one frame rate. Sizes: 1080 × 1920, 1080 × 1080 or 1920 × 1080. Frame rate: 24 per second by default, because most video models deliver that (to be confirmed in the experiments); 25, 30 and 60 can be chosen.
- Material in another size is scaled to fit its frame, shown whole unless the frame's fit says otherwise. Material at another frame rate is matched by repeating or dropping frames. Smarter upscaling and smooth frame-rate conversion come after the first version.
- Images are generated at 2K by default, so a still can be pushed in on without blurring. 4K and 8K on request.
- Video is requested in the sequence's shape, at the largest size the model offers up to the sequence size.
- A video model returns a few seconds per generation. There are three ways to fill more time: keyframes on a still (any length, free), looping a clip back and forth (suits water, clouds, steam), and extending (a new generation that starts from the last frame of the clip before it).
- Work starts on the cheap draft model. A clip is finalised by adding a take from the quality model.
- For another format, a background could be widened by Nano Banana 3 instead of being cropped. The model's pages promise adapting an image to other shapes but document no way of widening one, so this has to be tested.

## Three ways to put a layered image in motion

Delegated decision 2026-12-11.

| Way | What happens | Good for | Price paid |
|---|---|---|---|
| Keyframes only | Nothing is generated. Layers slide and scale at different speeds, which reads as a camera move | Slow push-ins, pans and depth on a still; products and logos that must stay sharp | Nothing inside a layer moves |
| Per layer | Each chosen layer goes to the video model alone and comes back as its own transparent clip | Life inside a layer: water, steam, hair, clouds, a blinking face. Layers stay separate, so one can still be swapped or have text placed behind it | Layers know nothing of each other: no shared camera, no contact, no matching shadows |
| Whole frame | The layers are flattened into one picture and animated as one clip | Real camera moves and anything where layers touch: a hand lifting the mug, a person walking through the room | The result is flat. The layers are gone; a subject can be cut out again by matting, the rest cannot |

Rule: the person or agent picks the way per shot; the product does not choose by itself. As a guide, camera movement or contact between layers means whole frame; motion inside one layer means per layer; a sharp subject with a sense of depth means keyframes. The ways combine, for example a generated background layer under a keyframed product. Keyframes-only motion is keyframes on the layers' frames ([frames and layout](../frames/IDEA.md)).

For a shot whose movement is planned beforehand there is a further route: block it as a 3D scene and let the video model follow that ([3D scenes and directed video](../scenes-and-directed-video/IDEA.md)). The result is a whole-frame clip.

## Further decisions

| Topic | Decision |
|---|---|
| Resolution, frame rate and clip length | One size and frame rate per sequence, plain scaling, looping and extending for length |

## Example flows

**Product ad, 9:16.** Drop the product photos into References as an element. The agent generates a scene around the product, splits it into background, product and foreground props, animates the background with a slow push-in, keeps the product as a sharp still with a gentle scale keyframe, adds an SVG headline that animates in, and exports 9:16 and 1:1.

## Risks

- **Layers animated separately can drift apart.** No shared camera, lighting or perspective across layers. Works for subtle motion, breaks with camera moves.

## Questions, decided and open

- Q3. **Typed or untyped tracks?** Decided 2026-12-11: untyped. Any visual track accepts any visual clip.
- Q4. **How much classic editing?** Decided 2026-12-11: speed changes, colour correction, transitions, multicam, masks, effects, crop, rotation and blend modes are all required. Still open: the order they are built in.
- Q8. **Whole frame or layers?** Delegated decision 2026-12-11: three ways (keyframes only, per layer, whole frame), picked per shot by the person or agent.
- Q10. **Multi-format.** Decided 2026-12-11: one sequence per format, sharing the project's assets.
- Q18. **Effects starter set.** Decided 2026-12-11: no effects beyond keying in the first version.
- Q19. **Multicam scope.** Decided 2026-12-11: at most four angles for now, synced by sound; no timecode.

## Facts to re-verify

- Smooth slow motion: Apple's VTFrameProcessor (macOS 15.4 and later) offers frame-rate conversion on the machine.
- Generated transitions need a video model that accepts a start and an end frame. Higgsfield's API lists a first-and-last-frame mode for Kling O3 and Kling Omni; not tested.

## Sources

- [Apple: VTFrameProcessor](https://developer.apple.com/documentation/videotoolbox/vtframeprocessor)
- [Apple WWDC25: machine-learning video effects in Video Toolbox](https://developer.apple.com/videos/play/wwdc2025/300/)
