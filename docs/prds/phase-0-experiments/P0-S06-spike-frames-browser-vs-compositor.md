# P0-S06 — Spike 14: Frames in a browser and in the compositor

> Phase 0 · Experiments · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P0-S03](P0-S03-spike-hevc-alpha-round-trip.md) (the `wgpu` set-up), [P0-S04](P0-S04-spike-graphics-capture.md) (the capture set-up) |
| Needed by | [P0-S08](P0-S08-findings-and-decisions.md), [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md), [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Components | [Frames and layout](../../ideas/frames/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | M |

## Question

Q35: who draws a frame? HTML and CSS as the basis of a frame is decided. Open is whether the compositor draws a fixed list of CSS properties itself, or whether each sequence is a real web page that a browser draws, video included. The answer settles what the compositor has to be.

## Method

Build the camera-and-screen example twice, ten seconds long, at 1920 × 1080:

- A screen recording fills the canvas.
- A camera clip sits in a round frame in the bottom right corner (`object-fit: cover`, `border-radius: 50%`).
- The camera's frame grows to the whole canvas over 0.6 seconds while its corners straighten.
- Both then move into a split: the camera in the left third, cropped around the face, the screen in the right two thirds.
- The picture inside the screen's frame zooms in on one region (`object-view-box`) and back out.

**Version A, a browser draws everything.** One web page with two video elements and the frames as CSS with Web Animations keyframes, captured picture by picture in headless Chromium with the set-up of [P0-S04](P0-S04-spike-graphics-capture.md).

**Version B, the compositor draws.** The same frames parsed from CSS text, worked out to boxes by plain arithmetic and drawn through `wgpu` with the set-up of [P0-S03](P0-S03-spike-hevc-alpha-round-trip.md): a rectangle with a transform, fit and crop as texture coordinates, round corners as a distance function in the shader.

Both versions write numbered pictures. The two source clips have their video-frame number burnt into the picture.

## What to record

- **Agreement.** The two versions compared picture by picture, with close-ups at round corners and crop edges. The largest difference, and where.
- **Exactness.** For each picture, whether the video frame shown is the one that belongs to that time, read from the burnt-in number. In the browser this is the known weak point.
- **Speed.** Time per picture in both versions.
- **Effort.** How much code each version took, and what the browser gave for free that the compositor had to build.
- **What breaks in the browser version** with the working format: can Chromium play HEVC with alpha at all? What stands in for it?
- **What the compositor version cannot say** that an agent would reach for: flexbox, shadows, a blur behind a box.
- Whether blending a box given by `right` and `bottom` into `inset: 0` gives the same path in both versions.
- The parser: whether `cssparser` or `lightningcss` reads these declarations without a parser of our own.

## What it decides

| Decision | Used in |
|---|---|
| Q35: the compositor draws frames, or a browser draws the sequence | [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md) and everything on the media engine |
| The CSS parser crate | [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| The tolerance of the browser agreement tests, and the first of those tests | [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| How keyframes blend a box | [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |

## Outputs

- A report in `docs/spikes/` with the two versions side by side.
- The first agreement tests: for each property used, a picture from Chromium and a picture from the compositor.
- A recommendation on Q35 for the user. The decision itself is taken in [P0-S08](P0-S08-findings-and-decisions.md).

## Done when

- [ ] Both versions render the whole example.
- [ ] Agreement, exactness and speed are measured and in the report.
- [ ] The report gives a recommendation on Q35 with its reasons.

## If the answer is no

The proposal is that the compositor draws. If the experiment speaks for the browser instead (pictures are exact, speed is fine, and the compositor version is far more work), the consequence is large: the native compositor, the working format, long footage, multicam and colour work were all planned on it. Phases 1 to 3 are then planned again before [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md) starts. A middle result is also possible: the compositor draws, and the list of supported properties is made longer or shorter than proposed.

## Risks

- **A small example flatters the browser.** Ten seconds of two clips say little about long footage or four multicam angles. The report states what the example does not cover.
