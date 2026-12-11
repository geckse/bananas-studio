# Graphics — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### User interface

| For | Tech | Status | Why |
|---|---|---|---|
| Code editor for graphics | CodeMirror 6 | Proposed | Hand edits to SVG/HTML |

### Graphics clips

| For | Tech | Status | Why |
|---|---|---|---|
| What code is allowed | Anything: HTML, CSS, JavaScript, canvas, WebGL, libraries | Decided (2026-12-11) | |
| Storage | One folder per graphic in `graphics/`: an entry file (`.svg` or `.html`), its scripts, libraries and images, and a parameter file | Proposed | Plain files that agents and people can read and edit |
| Live view while editing | Sandboxed `<iframe>` in the app's webview, with no access to app APIs | Proposed | The code is written by an agent and must be treated as untrusted |
| Controlling time | A virtual clock: the page's timers, animation frames and time functions advance only on command | Proposed | Arbitrary scripts then give the same frames on every capture |
| Recommended authoring style | Frame-driven: the graphic exposes one function that draws the picture for a given time, and the app calls it per frame, in the live view and during capture | Decided (delegated) | Exact capture without clock tricks, live scrubbing while editing, and a style agents already write well |
| Time helper | A small MIT-licensed helper of our own: easing, springs, mapping time to values | Decided (delegated) | The frame-driven style without shipping Remotion |
| Frame capture | Headless Chromium driven over its debugging protocol (`chromiumoxide`), with a transparent background | Spike | Works from the CLI with no app running and handles canvas and WebGL. Alternative: WKWebView snapshots |
| Getting the browser | `chrome-headless-shell`, downloaded on first use at a pinned version | Proposed | Small installer; the same output on every machine |
| In the composite | Baked frame by frame to an HEVC-with-alpha file in `cache/`; re-baked when the graphic changes | Proposed | The compositor stays simple |
| Graphics in a frame | The page is captured at its own size, the sequence's by default, and the compositor fits the result into the clip's frame ([frames and layout](../frames/TECH.md)) | Proposed | A graphic is placed like any other clip, and moving its frame needs no new capture |
| Network during capture | Allowed. Everything a graphic fetches is copied into its cache and reused on later captures; requests to the person's own machine and private network are blocked | Decided (allowed, 2026-12-11), Proposed (copies and blocking) | Later captures repeat exactly and work offline; agent-written code cannot probe the local network |
| Fonts | Font files stored in the project; capture waits for `document.fonts.ready` | Proposed | Same text on every machine |
| Text | No separate text tool: text is real text inside SVG or HTML graphics; a graphic that draws its own text exposes it as a parameter | Decided | One place for all on-screen text |
| Text templates | A small set of plain text SVGs shipped with the product; Nano Banana 3 can restyle one. How is open: its SVG task is documented as taking a text prompt only (spike 5) | Decided (2026-12-11), restyling to confirm | A title without a generation, also offline |
| Preparing a generated SVG | On import, every text element and group gets a stable id | Proposed | Makes text addressable |
| Editing text | Inspector fields, plus editing in place over the preview; the change is written into the file in Rust with an XML library (`quick-xml`) | Proposed | CLI, MCP and app use the same command |
| Line breaks | SVG text does not wrap by itself; the editor writes each line as its own `<tspan>` | Proposed | |
| Missing fonts | Font names in a generated SVG are matched to font files in the project; unmatched ones are flagged | Proposed | Generated SVG may name fonts the machine lacks |
| Animation libraries | The author's choice. The product itself ships and uses only MIT-licensed ones (Motion, anime.js), not GSAP | Proposed | GSAP's licence prohibits use in tools for building animations that compete with Webflow |
| Brand kit | A `brand/` folder in the project: logo files, font files and a small JSON file of colours and font names, handed to every graphic as CSS custom properties | Decided (first version), Proposed (mechanism) | Graphics pick up the brand without being edited |
| Animated snippets | A starter set of animated HTML graphics shipped with the product (lower third, call-to-action button, notification, counter, progress bar), filled in through parameters and styled by the brand's CSS properties | Decided (2026-12-11), Proposed (the set) | Reusable motion without writing code |

## Choices that need a sentence more

**Graphics are live while edited and baked when composited.** HTML cannot be drawn into a GPU texture directly, and unrestricted scripts cannot be scrubbed. So a graphic runs live only in its editor panel. For the timeline it is captured frame by frame under a virtual clock into a transparent video, which stands in for it. Changing a graphic captures it again in the background.

**Text is SVG, edited in place.** The compositor has no text renderer. Text exists only inside graphics, as real SVG or HTML text, so it takes the same live-then-baked path as every other graphic. Changing a word changes the SVG file and triggers a re-bake.

## Alternatives considered

| Option | What it offers | Why not now |
|---|---|---|
| Declarative-only graphics (CSS and Web Animations, no scripts) | Exact seeking without a virtual clock, a simple sandbox | Decided against on 2026-12-11: unrestricted code was chosen for its expressive power. |
| Remotion as the graphics engine | Frame-exact rendering in a style agents know well | Source-available licence with a paid tier for companies above three people; needs Node and React. Not shipped. Rendering a person's own composition is a later option. |
| WKWebView snapshots for graphics capture | No extra download; the same engine as the app's live view | Needs a running app, and developers report missing WebGL content and alpha problems. Unrestricted code and CLI first both favour headless Chromium. Kept as the alternative. |

## Spikes

- Spike 2. **Graphics capture.** Capture three graphics with headless Chromium under a virtual clock and with transparency: an animated SVG, a script-driven HTML animation and a WebGL scene. Check that two runs give identical frames, and measure speed.

## Later

- **Remotion compositions as a graphics source**: render a person's own Remotion composition through their install and place the result on the timeline. Depends on Remotion rendering with transparency, which was not confirmed.

## Facts to re-verify

- WebKit can snapshot page contents on a transparent background, but developers report gaps (some content missing, alpha problems) and doubt its speed for per-frame capture. Together with unrestricted graphics code and CLI first, this makes headless Chromium the first choice.
- From memory, not checked: `chromiumoxide` as the Rust crate for driving Chromium, Chromium's virtual-time controls, and `chrome-headless-shell` as a separate download.
- An iframe in the Tauri webview having no access to app APIs depends on configuration and must be tested.
- GSAP's standard licence (since April 2025) is free of charge but prohibits use in tools that let people build visual animations without code and compete with Webflow. Its scope is debated; the safe reading is not to ship it.
- Remotion's licence is source-available: free for individuals and for companies of up to three people, paid above that. Whether it may be redistributed inside another product was not confirmed.

## Sources

- [WebKit change: snapshot page contents with transparency](https://lists.webkit.org/pipermail/webkit-changes/2023-October/291551.html)
- [WebKit bug 220849: snapshot export with a transparent web view](https://bugs.webkit.org/show_bug.cgi?id=220849)
- [Apple forum: takeSnapshot not showing some content](https://developer.apple.com/forums/thread/751334)
- [GSAP standard licence](https://gsap.com/community/standard-license/)
- [Remotion licence](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)
- [Remotion licence FAQ](https://www.remotion.dev/docs/license/faq)
