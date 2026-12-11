# Media engine and export — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

Everything that turns clips into pixels and files: decoding, the compositor that stacks clips into one frame, encoding, the working format, and export with its presets and AI labelling. One compositor serves the preview, the export, the frames an agent looks at and the canvas of the image editor. It places every element by its frame ([frames and layout](../frames/IDEA.md)).

## How it fits

- **Needs:** [project core](../project-core/IDEA.md)
- **Used by:** [frames and layout](../frames/IDEA.md), [image editor](../image-editor/IDEA.md), [timeline and editing](../timeline-and-editing/IDEA.md), [transparency](../transparency/IDEA.md), [graphics](../graphics/IDEA.md), [3D scenes and directed video](../scenes-and-directed-video/IDEA.md), [desktop app](../desktop-app/IDEA.md)
- **Built in:** Stage 0 runs the transparent video round trip (spike 3). Stage 1 needs one drawn frame for the image slice, then a rendered clip for the video slice. Long footage arrives with stage 4.

## Further decisions

| Topic | Decision |
|---|---|
| Export presets and labelling | Presets per format, not per platform: vertical, square and horizontal as MP4, plus transparent and still. When a sequence or an image document contains generated material, the export is marked as AI-generated in its metadata, and a small report lists the models used. Signed content credentials come later |

## Facts to re-verify

- From memory, not checked: that most video models deliver 24 frames per second, that −14 LUFS is the level the large platforms play at, and the IPTC digital-source-type mark for AI-generated media and which platforms read it.
