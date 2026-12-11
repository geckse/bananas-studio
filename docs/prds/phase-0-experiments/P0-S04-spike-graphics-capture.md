# P0-S04 — Spike 2: Graphics capture

> Phase 0 · Experiments · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P0-S01](P0-S01-repository-foundation.md) |
| Needed by | [P0-S06](P0-S06-spike-frames-browser-vs-compositor.md), [P0-S08](P0-S08-findings-and-decisions.md), [P1-S06](../phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md) |
| Components | [Graphics](../../ideas/graphics/TECH.md) |
| Size | M |

## Question

Can unrestricted graphics code be captured into exact, repeatable, transparent pictures by headless Chromium under a clock that the product controls? The graphics track, all text on screen and the vector layers of the image editor rest on this.

## Method

A small program in `spikes/` that drives `chrome-headless-shell` over its debugging protocol.

Three graphics are captured, each at 1080 × 1920 and 24 pictures per second for three seconds:

| Graphic | Why this one |
|---|---|
| An animated SVG with text in a web font | The common case: a title from Nano Banana 3 |
| An HTML animation driven by script, using timers and animation frames | Code that runs on its own clock |
| A WebGL scene | The hardest thing to record with transparency |

Each is captured twice, and the two runs are compared picture by picture.

A fourth graphic is written in the frame-driven style: one function that draws the picture for a given time, called once per picture. It is captured without touching the clock.

## What to record

- Whether two runs give identical pictures, for each graphic. Where they differ, by how much and why.
- Whether the background is really transparent, for SVG, HTML, canvas and WebGL. Whether the alpha comes out premultiplied or straight.
- Speed: pictures per second captured, for each graphic.
- How the clock is controlled: Chromium's virtual time, or replacing the page's timers and time functions by script. Which of the two holds for code that uses libraries.
- Whether capture waits correctly for fonts (`document.fonts.ready`) and for images.
- The frame-driven graphic: is it exact with no clock control at all, and how much faster is it?
- Sealing: can the page be kept from reading files outside its own folder? Can requests to the person's own machine and private network be blocked while requests to the internet pass?
- The unchecked facts: that `chromiumoxide` can do all of this, and that `chrome-headless-shell` is a separate download that can be pinned to a version. Its size.
- A first look at one static SVG captured as a single picture, which is what a vector layer in an image document needs.

## What it decides

| Decision | Used in |
|---|---|
| Headless Chromium as the capture engine, or WKWebView snapshots in its place | [P1-S06](../phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md) |
| How the clock is controlled | [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md) |
| How the browser is obtained and pinned | [P1-S06](../phase-1-first-slices/P1-S06-vector-layer-and-export.md) |
| How the page is sealed off | [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md), [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| What the guide says about writing graphics | [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md), [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) |

## Outputs

- A report in `docs/spikes/`.
- The four test graphics, kept as fixtures for [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md).
- The capture set-up, reused by [P0-S06](P0-S06-spike-frames-browser-vs-compositor.md).

## Done when

- [ ] All three graphics have been captured twice with transparency, and the comparison is in the report.
- [ ] The frame-driven graphic has been captured and timed.
- [ ] The report names the capture engine and the way the clock is controlled.

## If the answer is no

- If scripts on their own clock cannot be made repeatable: graphics on the timeline are limited to the frame-driven style and to declarative animation (SVG, CSS). Unrestricted code stays allowed inside that contract. This goes to the user in [P0-S08](P0-S08-findings-and-decisions.md), because unrestricted code is a decision of 2026-12-11.
- If WebGL cannot be captured with transparency: WebGL graphics are captured on a key colour, or are documented as opaque only.
- If headless Chromium fails altogether: WKWebView snapshots are tested. They need a running app, which breaks CLI first for graphics.

## Risks

- **Speed.** Capturing picture by picture may be slow enough that changing a word in a title is felt as a wait. The numbers decide how much the frame-driven style is pushed in the guide.
