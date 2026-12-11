# Frames and layout — TECH

> One of the core components of Bananas Studio, added on 2026-12-11 after the split into components. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### The frame

| For | Tech | Status | Why |
|---|---|---|---|
| Language of a frame | CSS declarations as plain text, the way they stand in a stylesheet: `right: 48px; bottom: 48px; width: 22%; aspect-ratio: 1; border-radius: 50%; object-fit: cover` | Decided (HTML and CSS as the basis, 2026-12-11), Proposed (form) | Agents and web people know it already; there is no vocabulary of our own to teach |
| Who draws it | The compositor. The box becomes a rectangle with a transform, fit and crop become texture coordinates, rounded corners a distance function in the shader; opacity and blending as planned | Proposed (Q35) | The one compositor stays the only renderer, and every video frame stays exact |
| Properties, first version | Box: `left`, `top`, `right`, `bottom`, `inset`, `width`, `height`, `aspect-ratio`, `rotate`, `scale`, `translate`, `transform-origin`. Picture: `object-fit`, `object-position`, `object-view-box`. Look: `border-radius`, `opacity`, `mix-blend-mode` | Proposed | Everything clips and layers needed before, plus fit and round corners |
| Properties, later | `border`, `box-shadow`, `background-color`, `filter`, `clip-path` | Later | Each is one more shader pass with an exact definition to build against |
| Anything else | Refused, with an error that lists the supported properties | Proposed | An agent learns the limits from its first wrong call |
| Units | Percent of the canvas the element sits in, and `px` in canvas pixels | Proposed | Percent survives a change of format |
| Starting values | `inset: 0; object-fit: contain`. This differs from CSS, where `object-fit` starts as `fill` | Proposed | Nothing is cut off or stretched until someone asks for it |
| Reading the CSS | An existing CSS parser crate (`cssparser` from Servo, or `lightningcss`) | Proposed, from memory | No parser of our own |
| Working out one frame | Plain arithmetic: percent of the canvas, `aspect-ratio`, the fit rectangle | Proposed | Needs no layout engine |

### Keyframes

| For | Tech | Status | Why |
|---|---|---|---|
| Keyframes | Per element a list of entries: a time in ticks, the declarations that change, an easing. Modelled on the keyframes of the Web Animations API | Proposed | The same shape an agent would write for a web page |
| Blending | As CSS defines it for each property. Lengths, percentages, radii, opacity and angles blend as numbers; `object-fit` and `mix-blend-mode` switch at once. A box is worked out to pixels before it is blended, so a box given by `right` and `bottom` can pass into `inset: 0` | Proposed | |
| Easing | The CSS easing functions: `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier()`, `steps()`, and `linear()` with many points for springs | Proposed | Known names. The same easing serves the other keyframes of the product, volume and speed |
| A change over a duration | A keyframe command with a duration writes two entries: one that holds the current values at the start and one with the new values at the end | Proposed | "At 40 s, over 0.6 s, become this" is a single command |

### Layouts

| For | Tech | Status | Why |
|---|---|---|---|
| A layout | A small CSS file: a grid on the canvas with named slots, a fit per slot, and optionally a variant per format | Proposed | Agents can read and write it |
| Working out a layout | `taffy`, a Rust library that implements CSS grid, flexbox and block layout | Proposed | Real CSS layout rules in-process, with no browser involved |
| Applying a layout | The slots are worked out to boxes once and written as ordinary keyframes onto the frames of the elements involved; the keyframes carry the layout's name as a label | Proposed | Nothing runs a layout during playback, and hand edits stay possible |
| Starter set | Full, corner, split, stack, grid; shipped with the product | Proposed | |

### Project and data

| For | Tech | Status | Why |
|---|---|---|---|
| Storage | A `frame` entry on every visual clip in a sequence file and on every layer in an image document file: the CSS text and, for clips, the keyframes | Proposed | The frame travels with its element and is readable in the file |
| A project's own layouts | One CSS file per layout in `layouts/` | Proposed | |

### CLI and MCP

| For | Tech | Status | Why |
|---|---|---|---|
| Frame commands | `frame set`, `frame key`, `frame show`, `frame unkey`; `layout list`, `layout apply`, `layout save`. The same as MCP tools | Decided (control through CLI and MCP, 2026-12-11), Proposed (shape) | |
| Reading back | `frame show` returns the frame, its keyframes and, for a given time, the worked-out box in pixels, as JSON | Proposed | An agent can check an arrangement without guessing from a picture |
| Seeing frames | The snapshot command can draw the outline and name of every frame into the picture | Proposed | A quick check of a layout by eye |

Command sketch (names are placeholders):

```
bananas frame set camera "right: 48px; bottom: 48px; width: 22%; aspect-ratio: 1; border-radius: 50%; object-fit: cover"
bananas frame key camera --at 40s --over 0.6s "inset: 0; border-radius: 0" --ease ease-in-out
bananas frame key screen --at 70s --over 1s "object-view-box: inset(20% 40% 30% 10%)"
bananas frame show camera --at 40.3s
bananas frame set poster --layer mug "translate: 3% 0; scale: 1.1"

bananas layout list
bananas layout apply split --at 55s --over 0.5s left=camera right=screen
bananas snapshot --at 56s --outlines -o check.jpg
```

### User interface

| For | Tech | Status | Why |
|---|---|---|---|
| Handles in the preview | Empty web elements over the preview canvas, each styled with its frame's own CSS. Dragging changes the CSS and sends it through the frame commands | Proposed | The webview does the placing and the hit-testing, and a handle sits where the compositor drew the picture |
| Inspector | A frame section: box, fit, crop and corners, each with a keyframe button; the CSS text is shown and can be edited directly | Proposed | |
| Layout picker | Small pictures of the layouts; picking one applies it at the playhead | Proposed | |

### Packaging and quality

| For | Tech | Status | Why |
|---|---|---|---|
| Agreement with browsers | For each supported property, a test picture is drawn once by headless Chromium (an element with the frame's CSS) and once by the compositor, and the two are compared within a tolerance | Proposed | Keeps "it is CSS" true. Chromium is already on the machine for graphics capture |

## Choices that need a sentence more

**CSS is the contract; the compositor keeps drawing.** The decision is HTML and CSS as the basis. The proposal reads that as a contract on the language: a frame is CSS wherever it appears, and it means what a browser would draw for the same CSS. The pixels still come from the compositor, which implements a short list of properties. This keeps what the plan relies on elsewhere: one compositor for preview, export and snapshots, exact video frames, transparent video in the working format, long footage. The price is the short list. It grows one property at a time, each with a browser as the reference to test against. The other reading, a browser that draws everything, is the first row under alternatives and is tested in spike 14.

**Fit and crop are arithmetic on texture coordinates.** The source is first cut down to its view box, if one is set. `contain` scales it by the smaller of the two ratios between box and source, `cover` by the larger, and `object-position` spreads the difference. The result is a rectangle of the source mapped onto the box. Cropping never touches pixels and costs nothing per video frame, so a box can change shape on every one of them.

**A layout change is nothing but keyframes.** No layout engine runs during playback. A layout is worked out once, when it is applied, and the resulting boxes are written as keyframes. The compositor only ever blends between boxes. Layouts and hand edits therefore cannot contradict each other: after applying, there are only keyframes.

## Alternatives considered

| Option | What it offers | Why not now |
|---|---|---|
| A real browser draws everything: each sequence is a web page, captured video frame by video frame in headless Chromium, as Remotion and HyperFrames do | All of CSS at once: grid and flexbox, shadows, filters, blur behind a box, 3D transforms. Frames, graphics and text live in one page, and graphics need no baking. HTML is the format agents write best | Browsers do not seek video exactly, so these tools fetch the video frames by other means. The working format, HEVC with alpha, is not a browser format everywhere. Preview would run in the app's WebKit webview and export in Chromium, two engines that differ. Long footage, multicam, LUT files and speed changes are planned on the native compositor. Open as Q35, tested in spike 14 |
| Chrome's HTML-in-Canvas | A page can draw live HTML into a WebGL or WebGPU canvas, so a browser could mix shaders and HTML in one picture | New in 2026 and Chromium only; the app's webview on macOS is WebKit |
| A browser works out the boxes, the compositor draws them | Any CSS layout without layout code of ours | A browser in the loop for plain arithmetic; `taffy` does grid and flexbox in-process |
| Property names of our own (x, y, width, height, crop, fit) | Nothing to parse | One more vocabulary to teach every agent; CSS is known already |
| Position, scale and a crop rectangle per clip (the plan until now) | Simple to build | There is no box to fit into. A change of layout means working out scale and crop by hand for every element at every keyframe |

## Spikes

- Spike 14. **Frames in a browser and in the compositor.** Build the camera-and-screen example twice: a screen recording, and a camera clip that goes from a round picture in the corner to full screen and then into a one-third split. Once as a real web page captured by headless Chromium, with the setup of spike 2. Once as frames drawn through `wgpu`, with the setup of spike 3. Compare the pictures at corners and crop edges, check that every video frame is the right one, and time both. This answers Q35 and yields the first agreement tests.

## Later

- **More of the product in the same language**: effects and colour as CSS `filter` functions, shape masks as `clip-path`, shadows as `box-shadow`. Soft mask edges have no CSS property and would stay our own.
- **Follow the subject**: keyframes for `object-position` written from where Apple Vision finds the face, so that `cover` never cuts off a head.
- **Frames inside frames**: groups that move together (Q37).
- **Graphics that read frames**: the worked-out boxes of named elements handed to a graphic for each video frame, so a name tag can follow a camera picture.
- **A sequence as a web page**: since a frame is plain CSS, a sequence can be written out as an HTML file with one element per clip. Useful for debugging and as a hand-off.

## Facts to re-verify

- `object-view-box`: listed by caniuse as supported in Chromium-based browsers from version 104 and unsupported in Safari and Firefox; a Mozilla bug for it is open (read 2026-12-11). In the app's WebKit webview the handles show boxes only, so the property is not needed there.
- `taffy` implements block, flexbox and CSS grid layout according to its README. Whether the current version supports named grid areas (`grid-template-areas`) was not confirmed; slots can be addressed by grid lines otherwise.
- Remotion, found by web search on 2026-12-11, pages not read in full: `<OffthreadVideo>` extracts the exact video frame with a native extractor and shows it as an image while rendering, and Remotion's comparison of its video tags lists the HTML5 path as not guaranteed to be frame-perfect. Its docs now recommend `<Video>` from `@remotion/media` for new projects.
- HyperFrames by HeyGen, same search: Apache 2.0; a scene is a self-contained HTML page whose timeline is played through a headless browser and encoded to a video file. A third-party review dates its release to April 2026.
- HTML-in-Canvas: a Chrome developer post of October 2026 announces it as stable in Chrome 157, while an older post speaks of an origin trial running through Chrome 160. Not resolved.
- A write-up by Replit about its own renderer calls video playback in headless browsers fragile and often not repeatable. An anecdote, not a test.
- From memory, not checked: `cssparser` and `lightningcss` as crates for reading CSS values; the CSS `linear()` easing function as a way to write springs; that WebKit plays HEVC with alpha and Chromium does not, while Chromium plays VP9 with alpha and WebKit does not.

## Sources

- [MDN: object-view-box](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/object-view-box)
- [caniuse: object-view-box](https://caniuse.com/mdn-css_properties_object-view-box)
- [Mozilla bug 1773791: implement object-view-box](https://bugzilla.mozilla.org/show_bug.cgi?id=1773791)
- [taffy on GitHub](https://github.com/dioxuslabs/taffy)
- [Remotion: OffthreadVideo](https://www.remotion.dev/docs/offthreadvideo)
- [Remotion: comparison of video tags](https://www.remotion.dev/docs/video-tags)
- [HyperFrames on GitHub](https://github.com/heygen-com/hyperframes)
- [HyperFrames overview](https://developers.heygen.com/hyperframes-overview)
- [Chrome for Developers: HTML-in-Canvas in Chrome 157](https://developer.chrome.com/blog/html-in-canvas)
- [WICG: HTML-in-Canvas explainer](https://github.com/WICG/html-in-canvas)
- [Replit: browsers don't want to be cameras](https://replit.com/blog/browsers-dont-want-to-be-cameras)
