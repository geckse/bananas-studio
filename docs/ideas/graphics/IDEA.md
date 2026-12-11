# Graphics — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

Graphics clips: titles, lower thirds, captions and illustrations kept as SVG or HTML code on a transparent background. It covers how such code is captured into frames, all text on screen, the brand kit, and the templates and animated snippets that ship with the product.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md), [media engine and export](../media-engine/IDEA.md), [AI providers](../ai-providers/IDEA.md)
- **Used by:** [image editor](../image-editor/IDEA.md), [timeline and editing](../timeline-and-editing/IDEA.md), [speech and audio](../speech-and-audio/IDEA.md)
- **Built in:** Stage 0 runs the capture experiment (spike 2). An SVG headline is part of both first slices in stage 1. Brand kit, snippets and templates in stage 2. Editing text in place in stage 3.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| Text | No separate text tool. All text is SVG on the graphics track: Nano Banana 3 generates the SVG, the editor edits its text. A title can also start from a simple text SVG template that ships with the product and be restyled by Nano Banana 3 (decided 2026-12-11) |
| Graphics code | Unrestricted: any HTML, CSS and JavaScript, including canvas, WebGL and libraries, and it may load from the internet while it is captured (decided 2026-12-11) |
| Brand kit | In the first version: logo, colours and fonts that every graphic picks up, plus a starter library of animated HTML snippets (decided 2026-12-11) |
| Graphics authoring | Frame-driven style recommended, with a small helper of our own; neither GSAP nor Remotion shipped (delegated decision 2026-12-11) |

## Graphics track

A graphics clip is a small web page with a transparent background. Decided 2026-12-11: its code is unrestricted. SVG, HTML, CSS, JavaScript, canvas, WebGL and animation libraries are all allowed. It is kept as code, so it can be re-rendered at any size and changed at any time.

Where graphics come from:

- **Nano Banana 3 SVG output.** It returns an editable SVG with live text and separate groups. Each group can be animated on its own, which makes this the vector version of the layer split.
- **An agent writes code.** The product has no language model of its own. The agent writes the animation and hands it over as files through the CLI or MCP.
- **Templates.** A graphic can declare parameters (name, title, colours, duration). Saved once, it becomes a reusable lower third or title card and the base of a brand kit.

What it covers: title screens, lower thirds, captions, callouts, animated illustrations, logo stings, progress bars, charts.

**Brand kit and snippets.** Decided 2026-12-11: the brand kit is part of the first version. A brand holds logo, colours and fonts, and every graphic picks them up without being edited. The product also ships a starter library of animated snippets: small animated HTML pieces such as a lower third, a call-to-action button, a notification, a counter or a progress bar. They take on the brand's fonts and colours and are filled in through parameters. A brand lives in its project like every other element; to reuse it elsewhere, its folder is copied.

**Text.** Decided 2026-12-11: there is no separate text tool. All text on screen is SVG on the graphics track. The intended path: Nano Banana 3 generates the SVG, and the editor changes its text in place. Click a line in the preview, retype it, change font, size or colour; the artwork around it stays untouched. Agents change text with the same command. This works wherever the text is real text (SVG or HTML). A graphic that draws its text itself, for example on a canvas, exposes it as a parameter instead.

A title does not have to start with a generation. Decided 2026-12-11: the product ships simple text SVG templates, which cost nothing and work offline, and Nano Banana 3 can restyle one afterwards. How the restyling works is open: the model's SVG task is documented as taking a text prompt only.

**Frames.** Decided 2026-12-11: a graphics clip has a frame like every other element ([frames and layout](../frames/IDEA.md)). Its picture is the captured page, fitted into the frame the way a video would be. A new graphics clip covers the whole canvas, which is what this document assumed so far. HTML and CSS now do two jobs in the product: inside a graphic they are unrestricted code drawn by a browser, and around every element they describe its frame.

**How unrestricted code still scrubs and exports.** Scripts that run on their own clock produce different frames on every run. So the app takes over the clock while it captures a graphic: timers and animation frames in the page advance only when the app says so, one frame at a time. The captured frames become a transparent video that stands in for the graphic on the timeline, which makes scrubbing exact.

- Changing a graphic means capturing it again; complex ones take a moment.
- The code is written by an agent, so it runs sealed off from the app and from the person's files.
- A graphic may load libraries and other files from the internet while it is captured (decided 2026-12-11). Proposal: keep a copy of everything it fetched, so later captures give the same result and work offline, and block addresses on the person's own machine and network.

**Recommended way to write a graphic.** Delegated decision 2026-12-11. Code stays unrestricted, but the guide for agents recommends the frame-driven style that Remotion made popular: the graphic has one function that draws the picture for a given time, and the app calls it for each frame. Such graphics capture exactly, need no clock tricks and can be scrubbed live while editing. The product ships a small helper of its own for this (easing, springs, mapping time to values). Neither GSAP nor Remotion is shipped with the product, because of their licences; people may use either in their own graphics. Rendering a person's existing Remotion composition onto the timeline is a later option.

Prior art to study: Remotion, Motion Canvas, Lottie, Rive.

## Example flows

**Explainer.** From a script, the agent builds a title card, lower thirds and animated SVG illustrations on the graphics track, and generates b-roll. The person records themselves in front of a green screen; the editor keys the footage locally and places it over a generated background.

## Risks

- **Unrestricted graphics code.** Capture has to control the clock of arbitrary scripts, record canvas and WebGL with transparency, and keep agent-written code away from the person's files. This is the heaviest of the options and unproven. Loading from the internet during capture adds results that can change from one capture to the next.

## Questions, decided and open

- Q6. **Graphics contract.** Decided 2026-12-11: unrestricted HTML, CSS and JavaScript.
- Q11. **Brand kit.** Decided 2026-12-11: in the first version, together with a starter library of animated HTML snippets.
- Q20. **Text without a generation.** Decided 2026-12-11: a title can start from a simple text SVG template that ships with the product, and Nano Banana 3 can restyle it. Found afterwards: the model's SVG task is documented as taking a text prompt only, so how the restyling works is open.
- Q22. **Graphics and the network.** Decided 2026-12-11: yes, a graphic may load from the internet while it is captured. Still a proposal: keep copies of what it fetched and block local addresses.

## Facts to re-verify

- Remotion's licence is source-available: free for individuals and for companies of up to three people, paid above that. Whether it may be redistributed inside another product was not confirmed. GSAP's licence prohibits use in tools for building animations that compete with Webflow.
- Restyling a text SVG template with Nano Banana 3: the SVG task is documented as taking a text prompt only. Whether an existing SVG can be handed to the model some other way and come back with its text still editable was not found.

## Sources

- [Remotion licence](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)
- [Remotion licence FAQ](https://www.remotion.dev/docs/license/faq)
- [Remotion agent skills](https://www.remotion.dev/skills)
- [GSAP standard licence](https://gsap.com/community/standard-license/)
