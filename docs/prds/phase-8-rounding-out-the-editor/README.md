# Phase 8 — Rounding out the editor

> Comes after the build order of [IDEA.md](../../../IDEA.md), section 7, which ends with stage 6. This phase is a planning choice of this plan. All phases and sprints: [plan overview](../README.md).

## Goal

The first version took the simple form in four places on purpose, and the ideas documents say what the next step in each is. This phase takes those steps.

| Place | The first version has | This phase adds | Sprint |
|---|---|---|---|
| Frames | Position, fit, crop, round corners, opacity, blending | Borders, shadows and backgrounds on the box | [P8-S01](P8-S01-borders-shadows-backgrounds.md) |
| Frames | Each element placed alone | Groups that move together | [P8-S02](P8-S02-groups-of-frames.md) |
| Frames | `cover` crops around the middle, or where a person set it | A crop that follows the subject | [P8-S03](P8-S03-follow-the-subject.md) |
| Timeline handling | Move, trim, split, ripple delete | Roll, slip and slide; J and L cuts | [P8-S04](P8-S04-roll-slip-slide.md) |
| Sound | Mixing: volume, fades, ducking, loudness | Cleaning up a voice: noise removal, equaliser, compressor | [P8-S05](P8-S05-voice-clean-up.md) |
| Material that does not match | Plain scaling; repeated or dropped video frames | Upscaling and smooth frame-rate conversion | [P8-S06](P8-S06-upscaling-and-frame-rate-conversion.md) |

## Why these are in the plan

Each of them is named in the ideas documents as the next step of a component, and each serves one of the four outputs the product is for. A camera picture in a corner needs a border and a shadow to stand off the screen behind it. A name tag has to travel with its camera picture. A recording turned into a vertical clip must keep the face in view. A recording cut by hand needs fine trims. A voice recorded in an ordinary room needs the room taken out. And generated video arrives smaller than the sequence it is used in.

Decided 2026-12-11 on request: what is essential among the "later" items gets a phase with an order, and the rest is taken out of the plan. The full list of what was kept and what was not is in the [plan overview](../README.md).

## Sprints

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P8-S01](P8-S01-borders-shadows-backgrounds.md) | Borders, shadows and backgrounds on frames | Three more CSS properties on every frame | [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md) | M |
| [P8-S02](P8-S02-groups-of-frames.md) | Groups of frames | Elements that move, scale and fade as one; Q37 closed | [P8-S01](P8-S01-borders-shadows-backgrounds.md), [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md) | L |
| [P8-S03](P8-S03-follow-the-subject.md) | Follow the subject | A crop that keeps the face in view | [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md), [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md) | M |
| [P8-S04](P8-S04-roll-slip-slide.md) | Roll, slip and slide | The fine trims, and picture and sound cut apart | [P3-S09](../phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) | M |
| [P8-S05](P8-S05-voice-clean-up.md) | Voice clean-up | A voice without the room: noise removal, equaliser, compressor | [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) | L |
| [P8-S06](P8-S06-upscaling-and-frame-rate-conversion.md) | Upscaling and frame-rate conversion | Small or mismatched material made to fit properly | [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) | M |

The frame sprints come first because they change what a frame is, and [P8-S02](P8-S02-groups-of-frames.md) draws its group box with the properties of [P8-S01](P8-S01-borders-shadows-backgrounds.md). The other three are independent of each other and of the frame sprints.

## Before it starts

- Version 1.0 is out. [P8-S06](P8-S06-upscaling-and-frame-rate-conversion.md) also needs [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md), whose bindings to Apple's frame processing it shares.
- This phase does not need phase 6 or phase 7. It can be built before them if hand editing of own footage turns out to matter more than multicam.

## Done when

- A round camera picture has a border and a shadow, drawn as a browser draws them.
- A camera picture and its name tag move through a layout change as one.
- A 16:9 recording placed in a 9:16 sequence keeps the speaker's face in view without twitching.
- A cut is rolled, a clip slipped and slid, and the sound of a clip starts before its picture.
- A voice recorded in an ordinary room sounds clean after one command.
- A generated clip smaller than its sequence is visibly sharper after upscaling.
- Q37 has its answer in the ideas documents.

## Release

Each sprint can ship in a minor version by itself.

## Risks of the phase

- **Two ways to do one thing.** A shadow can come from the frame's `box-shadow` or from the drop-shadow effect of phase 6. They differ: one follows the box, the other the picture's transparency. The guide says which is for what, and each command says when the other is in use.
- **Features tied to one system version.** Following the subject, upscaling and frame-rate conversion use Apple frameworks, some of them from newer systems only. Each is offered where it can run and is absent elsewhere with a plain note. Phase 9 looks for replacements on other platforms.
