# P1-S13 — Graphics over time

> Phase 1 · First slices · Video slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S06](P1-S06-vector-layer-and-export.md), [P1-S10](P1-S10-sequence-render.md), and the findings of [P0-S04](../phase-0-experiments/P0-S04-spike-graphics-capture.md) |
| Needed by | [P1-S14](P1-S14-video-slice-end-to-end.md), [P2-S05](../phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md), [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Components | [Graphics](../../ideas/graphics/TECH.md), [frames and layout](../../ideas/frames/IDEA.md) |
| Size | L |

## Goal

A graphic that moves, an SVG or an HTML page with any code in it, becomes a clip on the timeline. It is captured picture by picture under a clock the product controls and baked into a transparent video that stands in for it. The compositor never sees a web page, only video.

## Scope

### Graphics clips

1. `graphic add <file> --at <time> --for <length>` copies the file, and the files beside it that it uses, into a new folder in `graphics/` and puts a graphics clip on the timeline.
2. The entry file is `.svg` or `.html`. The code is unrestricted: HTML, CSS, JavaScript, canvas, WebGL and libraries.
3. `graphic update <clip> <file>` replaces the code of an existing graphic.
4. A graphics clip has a frame like every other clip. The page is captured at its own size, the sequence's by default, and the compositor fits the result into the clip's frame. Moving the frame needs no new capture.

### Capture

5. Capture runs in headless Chromium, on a transparent background, at the sequence's frame rate, for the length of the clip.
6. The clock is controlled by the route [P0-S04](../phase-0-experiments/P0-S04-spike-graphics-capture.md) chose. The page's timers, animation frames and time functions advance only when the product says so, one picture at a time, so arbitrary scripts give the same pictures on every capture.
7. A graphic written in the frame-driven style exposes one function that draws the picture for a given time. The product calls it once per picture and does not touch the clock. The function's name and shape are fixed here; the helper that makes it pleasant to write comes in [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md).
8. Capture waits for fonts and images before the first picture.
9. Capture is sealed off from the app and from the person's files, as in [P1-S06](P1-S06-vector-layer-and-export.md). A graphic may load from the internet while it is captured; requests to the person's own machine and private network are blocked.

### Baking

10. The captured pictures are encoded to an HEVC-with-alpha file in `cache/`. The compositor treats it like any transparent video.
11. The bake is keyed by the content of the graphic's folder, the size, the frame rate and the length. When any of them changes, the graphic is baked again; otherwise the cached file is used.
12. Baking is a job with progress. Until it is done, the clip draws nothing and `timeline show` marks it as baking. `render` waits for open bakes.
13. Deleting `cache/` loses nothing: the next snapshot or render bakes again.

## Commands

| Command | Does |
|---|---|
| `graphic add <file> --at <time> --for <length> [--track]` | Creates a graphics clip from code |
| `graphic update <clip> <file>` | Replaces the code of a graphic |
| `graphic bake <clip>` | Bakes now, without waiting for a snapshot or render to ask |
| `graphic list` | Lists the graphics of the project |

## Not in this sprint

- Changing text by command, fonts kept in the project, missing-font flags, templates and parameters: [P2-S05](../phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md).
- The brand kit, the snippets, the time helper, and copies of what a graphic fetched: [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md).
- A live view of a graphic while it is edited, and the code editor: [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md).
- Captions: [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md).

## Done when

- [ ] The four test graphics of [P0-S04](../phase-0-experiments/P0-S04-spike-graphics-capture.md) (animated SVG, script-driven HTML, WebGL, frame-driven) each sit on a timeline and render with transparency.
- [ ] Baking the same graphic twice gives identical pictures.
- [ ] Changing one character of the SVG bakes it again; changing the clip's frame does not.
- [ ] A graphic longer than a few seconds bakes as a job that can be cancelled.
- [ ] After deleting `cache/`, a render gives the same result as before.
- [ ] A graphic that tries to reach `localhost` during capture is stopped, and one that loads a library from the internet works.

## Tests

- Golden frames from each test graphic at fixed times.
- A repeat test: two bakes, compared picture by picture.
- Tests of the sealing, as in [P1-S06](P1-S06-vector-layer-and-export.md).

## Open points

- **Decided in [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md), used here:** the capture engine and how the clock is controlled.
- **Decided 2026-12-11, built here:** unrestricted code, and loading from the internet during capture.
- **To settle here:** the name and shape of the frame-driven function. It is a public contract with every graphic an agent will ever write, so it is kept as small as possible: one function, time in, nothing out.
- **From [P0-S04](../phase-0-experiments/P0-S04-spike-graphics-capture.md):** if WebGL cannot be captured with transparency, WebGL graphics are documented as opaque, and the fourth done-check changes.

## Risks

- **Capture speed.** A long graphic at 60 pictures per second can take minutes to bake. Bakes are cached hard, the frame-driven style is faster, and [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) looks at baking only the part that changed.
- **Unrestricted code is the heaviest option.** The ideas documents say so. If [P0-S04](../phase-0-experiments/P0-S04-spike-graphics-capture.md) limited it, this sprint builds to that limit.
