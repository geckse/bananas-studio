# Frames and layout — IDEA

> One of the core components of Bananas Studio, added on 2026-12-11 after the split into components. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

The box that every visual element sits in. A frame says where an element is on the canvas, how big it is, how its picture is fitted and cropped inside the box, and how the box looks. Each of these can change over time through keyframes, which is how the arrangement on screen changes during a video. The component covers the frame, its keyframes, named layouts, and the commands that control them.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md), [media engine and export](../media-engine/IDEA.md)
- **Used by:** [image editor](../image-editor/IDEA.md), [timeline and editing](../timeline-and-editing/IDEA.md), [graphics](../graphics/IDEA.md), [desktop app](../desktop-app/IDEA.md)
- **Built in:** Stage 0 runs the experiment on who draws a frame (spike 14). From stage 1 every layer and every clip has a frame, with fit and crop. Keyframes on frames from the command line in stage 2, handles in the app in stage 3, layouts in stage 4 together with own footage. This staging is a proposal.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| Frames | Every visual element has a frame: every clip on a timeline and every layer of an image document. Nothing is placed any other way (decided 2026-12-11) |
| Keyframes | A frame can be keyframed, so an element can pass from one place and shape to another: from a small picture in the corner to the whole screen, or into a split of one third camera and two thirds screen (decided 2026-12-11) |
| HTML and CSS | A frame is described in HTML and CSS terms. Fit and crop work as they do in CSS, `object-fit: cover` included (decided 2026-12-11) |
| Control | Frames are set and keyframed through CLI and MCP, like everything else (decided 2026-12-11) |

How far "HTML and CSS" goes is the one large open point: whether CSS is the language and our compositor draws it, or whether a real browser draws the picture. It is Q35 below, with a proposal.

## Terms

- **Frame**: the box of one visual element. In this component the plain word always means this box. A single picture of a video is called a *video frame* or a *snapshot* wherever the two could be mixed up; "frame rate", "first frame" and "whole frame" keep their usual meaning.
- **Fit**: how a picture is placed in a box of another shape. Shown whole with empty space beside it (`contain`), filling the box with the overhang cut off (`cover`), or stretched (`fill`).
- **Layout**: a named arrangement of frames on the canvas, such as "camera in the corner" or "split".

## Every element has a frame

| Element | Its frame |
|---|---|
| Image, video, graphics and scene clips on a timeline | A box on the canvas of the sequence |
| Layers of an image document | A box on the canvas of the document |
| An image document placed on a timeline as one clip | One frame for the whole document; its layers keep their own frames inside it |
| Audio clips | None |

A new frame covers the whole canvas and shows its picture whole. So nothing changes for what the plan already had: the full-canvas layers of a split still stack back into the original picture, and material in another shape is still scaled to fit.

The frame replaces the earlier list of clip and layer properties (position, scale, rotation, crop, opacity, blend mode). All of them are still there, as parts of the frame.

## What a frame holds

Three groups, each a handful of CSS properties.

| Group | Says | Written as |
|---|---|---|
| The box | Where the element is, how big, and how it is turned | `left`, `top`, `right`, `bottom`, `inset`, `width`, `height`, `aspect-ratio`, `rotate`, `scale`, `translate` |
| The picture in the box | How it is fitted and which part of it shows | `object-fit`, `object-position`, `object-view-box` |
| The look of the box | Corners, transparency, mixing with what lies beneath | `border-radius`, `opacity`, `mix-blend-mode`; later borders, shadows and more |

Sizes and positions are best given in percent of the canvas, so an arrangement carries over to another format. Pixels work too. What lies on top of what stays a matter of track and layer order, not of the frame.

**Cropping has three levels.**

- `object-fit: cover` fills the box and cuts off what hangs over. There is nothing else to set.
- `object-position` says which part survives the cut, for example to keep a face that sits left of centre.
- `object-view-box` cuts a region out of the source before anything else happens. This is the crop in the classic sense, and it does not depend on the box.

**Two things can move.** The box can move across the canvas, and the picture can move inside the box. A camera picture travelling from the corner to full screen is the first. Zooming in on the part of a screen recording that is being talked about, while its box stays where it is, is the second. The earlier model of position, scale and crop mixed the two.

## Keyframes

Every part of a frame that is a number can be keyframed, each keyframe with an easing.

- A keyframe names only what changes.
- With `cover`, the picture is cropped anew on every video frame while the box changes shape. This is all a layout change needs; there is no transition code behind it.
- Two boxes blend smoothly however they were written, for example one given by its right and bottom edge and one that covers the canvas.
- Parts that are a choice and not a number, such as the fit and the blend mode, switch at once.
- In an image document frames have no keyframes, because an image has no time.

A layout change is not a transition. A transition ([timeline and editing](../timeline-and-editing/IDEA.md)) mixes two clips where one replaces the other. In a layout change every element stays on screen and the frames move.

## Layouts

Proposal. A layout is a named arrangement with slots, and elements are put into its slots.

| Layout | Arrangement |
|---|---|
| Full | One element on the whole canvas |
| Corner | One element on the whole canvas, a second one small in a corner, round or with rounded corners |
| Split | Two elements side by side: one third and two thirds, or half and half |
| Stack | Two elements one above the other, for vertical formats |
| Grid | Up to four elements in equal cells |

- Applying a layout at a point in time, over a chosen duration, writes ordinary keyframes onto the frames involved. They can be changed by hand afterwards like any others.
- A slot can bring its own fit: a camera fills its slot, a screen recording is shown whole.
- One layout can describe each format differently. A split that stands side by side in 16:9 becomes a stack in 9:16.
- The product ships the starter set above. A layout is a small CSS file, so an agent or a person can add more to a project.

## What frames mean for the other components

- **Image editor.** Moving, scaling, rotating and cropping a layer changes its frame. Proposal: "fit frame to content" shrinks the frame of a full-canvas layer to its visible pixels without moving them, so the frame of the mug layer is the mug and not the canvas.
- **Keyframes-only motion.** The first of the three ways to put a layered image in motion ([timeline and editing](../timeline-and-editing/IDEA.md)) is keyframes on the layers' frames. A slow push-in can also be a zoom of the picture inside a frame that stays put.
- **Graphics.** A graphics clip is a frame whose picture is a captured web page ([graphics](../graphics/IDEA.md)). HTML and CSS therefore do two jobs: inside a graphic they are unrestricted code, and around every element they describe its frame. Proposal for later: a graphic can ask where other elements are, so a name tag stays under the camera picture while that moves.
- **Formats.** Frames given in percent survive the duplication of a sequence into another format; layouts do the rest.
- **Own footage.** Camera and screen recordings are imported ([speech and audio](../speech-and-audio/IDEA.md)). Recording inside the product is still left for later.

## Control from CLI and MCP

Decided 2026-12-11: an agent controls frames like everything else. The commands, the same in CLI and MCP (shape proposed, names are placeholders):

| Command | Does |
|---|---|
| Set a frame | Takes CSS text for a clip or a layer |
| Add a keyframe | Takes a time, an optional duration, CSS text for what changes, and an easing |
| Read a frame | Returns the frame and its keyframes, or the worked-out box at a given time in pixels |
| Remove a keyframe | |
| List, apply and save layouts | Applying takes a time, a duration and which element goes into which slot |

The values are CSS text, which agents already write well. A snapshot can be rendered with all frames outlined and named, so an agent can check an arrangement at a glance.

```
bananas frame set camera "right: 48px; bottom: 48px; width: 22%; aspect-ratio: 1; border-radius: 50%; object-fit: cover"
bananas frame key camera --at 40s --over 0.6s "inset: 0; border-radius: 0"
bananas layout apply split --at 55s --over 0.5s left=camera right=screen
```

## Example flows

**Screen recording with camera (video project).** Import a screen recording and a camera recording of the same talk. The screen fills the canvas, and the camera sits in a round frame in the bottom right corner. For a personal aside the camera's frame grows to the whole canvas over half a second while its corners straighten. Then both move into a split: the camera in the left third, cropped around the face, the screen in the right two thirds. While a detail is explained, the picture inside the screen's frame zooms in on that part of the recording and back out. This is a handful of commands from an agent, or some dragging of handles by hand, and nothing is rendered again.

**Before and after (image or video project).** Two takes of a product shot go into the two halves of a split. Each fills its half and is cropped around the product.

## Risks

- **CSS raises expectations.** Calling it CSS invites all of CSS. If the compositor draws frames (Q35), only a fixed list of properties works at first, and an agent that reaches for `display: flex` or a blur behind the box gets an error. The list has to be short enough to build and long enough not to frustrate.
- **Two renderers have to agree.** With the same proposal, graphics come from a browser and frames from the compositor, and both claim to follow CSS. Differences at rounded corners and crop edges would show. Tests against a real browser are meant to catch them.
- **One word, two meanings.** "Frame" now names the box of an element and, as before, one picture of a video. The command that renders a picture is renamed to `snapshot` in the sketches ([CLI and MCP](../cli-and-mcp/TECH.md)).

## Questions, decided and open

- Q35. **Who draws a frame: our compositor, or a real browser?** HTML and CSS as the basis is decided; how far that goes is not. Proposed: CSS is the language of a frame wherever it appears (project files, CLI, MCP, app), and the compositor draws a fixed list of CSS properties itself. A real browser draws only what is a web page anyway, the graphics clips. The alternative makes each sequence a real web page and lets a browser draw everything, video included, as Remotion and HyperFrames do. That gives all of CSS at once and puts frames, graphics and text into one page. It costs the native engine planned so far: exact video frames, transparent video, long footage, multicam and colour work are all harder in a browser, and preview and export would run in two different browser engines. Spike 14 compares the two on the camera-and-screen example. Details in [TECH.md](TECH.md).
- Q36. **Are layouts something of their own, or only keyframes?** Proposed: named layouts exist, as small CSS files with slots. Applying one writes ordinary keyframes, so nothing new has to be drawn or stored.
- Q37. **Can a frame hold other frames?** Proposed: only where it already happens, in an image document placed on a timeline as one clip. General groups, such as a camera picture that carries its name tag along, come later.

## Facts to re-verify

- `object-view-box` works in Chromium-based browsers and not in Safari or Firefox, according to caniuse and an open Mozilla bug (read 2026-12-11). This matters only if a browser draws the picture; the compositor would implement the property itself.
- Remotion and HyperFrames both render video by driving a headless browser frame by frame. What was found about how they handle video inside the page is listed in [TECH.md](TECH.md).

## Sources

- [MDN: object-view-box](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/object-view-box)
- [caniuse: object-view-box](https://caniuse.com/mdn-css_properties_object-view-box)
- [HyperFrames on GitHub](https://github.com/heygen-com/hyperframes)
- [Remotion: OffthreadVideo](https://www.remotion.dev/docs/offthreadvideo)
