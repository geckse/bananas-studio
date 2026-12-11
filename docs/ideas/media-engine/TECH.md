# Media engine and export — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### App shell and core

| For | Tech | Status | Why |
|---|---|---|---|
| Pixel work: decode, compositing, encode, matting | Dedicated threads fed by channels | Proposed | Long CPU/GPU work must not block the async runtime |

### Media engine

| For | Tech | Status | Why |
|---|---|---|---|
| Decode | AVFoundation and VideoToolbox through the `objc2` framework crates | Proposed | Hardware decode, HEVC with alpha |
| Compositor | `wgpu` (Metal on macOS), shaders in WGSL | Proposed | Portable GPU layer; one compositor for preview, export and agent frames |
| Placing elements | Every clip and layer is drawn into its frame: box, fit, crop, corners, opacity and blend mode come from the frame's CSS ([frames and layout](../frames/TECH.md)) | Proposed | One way of placing things, the same for clips and layers |
| Encode | AVAssetWriter: H.264, HEVC, HEVC with alpha, ProRes | Proposed | Hardware encode |
| Formats Apple does not cover, file inspection | `ffmpeg` and `ffprobe` shipped as helper programs (LGPL build) | Proposed | WebM in and out, unusual uploads |
| Working format | Convert on import to HEVC (with alpha where needed), constant frame rate, short keyframe interval; PNG for stills | Proposed | The engine handles one known format |
| Still image operations | `image` crate; `resvg` for static SVG to PNG | Proposed | |
| Colour | Standard dynamic range, Rec. 709 / sRGB, 8-bit, premultiplied alpha | Proposed (first-version limit) | Clean transparent edges; HDR later |
| Frame cache | Decoded frames kept in memory at preview size, for short clips | Proposed | Generated clips are only seconds long; long footage uses proxy files ([timeline and editing](../timeline-and-editing/TECH.md)) |
| Sequence size and frame rate | One size and one frame rate per sequence: 1080 × 1920, 1080 × 1080 or 1920 × 1080; 24 frames per second by default, with 25, 30 and 60 selectable | Decided (delegated) | 24 is what most video models deliver, to be confirmed in spike 1 |
| Material that does not match | Fitted into its frame in the compositor, shown whole by default; frame rate matched by repeating or dropping frames | Decided (delegated) | No extra processing step; smarter upscaling and smooth conversion later |

### Export

| For | Tech | Status |
|---|---|---|
| MP4 (H.264, HEVC) | AVAssetWriter | Proposed |
| Transparent MOV (HEVC with alpha, ProRes 4444) | AVAssetWriter | Proposed |
| Transparent WebM (VP9 with alpha) | `ffmpeg` helper (libvpx-vp9) | Proposed |
| Presets | Per format, not per platform: vertical, square and horizontal as H.264 MP4 with AAC; transparent; still | Decided (delegated) |
| AI labelling | When a sequence or image document contains generated material, the export carries the IPTC digital-source-type mark in its metadata. Nano Banana 3 marks its own outputs (SynthID, C2PA), but a composited export is a new file and is marked again. Signed content credentials (`c2pa` crate) later | Decided (delegated), details to verify |
| Export report | A small JSON file next to the export, listing the generated assets and the models used | Decided (delegated) |

### Packaging and quality

| For | Tech | Status | Why |
|---|---|---|---|
| Compositor tests | Golden frames: render a fixed project, compare against stored images | Proposed | Catches visual regressions |

## Terms

- **Compositor**: the component that stacks all clips at a given time into one finished frame.
- **Bake**: render something once into a cached file so the compositor can treat it like ordinary video.

## Choices that need a sentence more

**Convert on import.** Every video is converted to one working format when it enters the project. Generated clips are seconds long, so this is quick. In return the engine never has to cope with variable frame rates, odd pixel formats or codecs that scrub badly. Long uploads convert in the background.

**One compositor, three uses.** The same code produces the preview, the export and the frames an agent looks at. Only resolution differs. A second compositor in the webview would be easier to start with, but preview and export would then disagree in small ways.

**tokio for waiting, threads for pixels.** tokio handles everything that waits on the network or disk. Decoding, compositing and encoding run on their own threads and talk to the async side through channels.

**Long footage is a second mode for the engine.** Generated clips are seconds long and can sit decoded in memory. Multicam and uploaded recordings run for minutes. They get low-resolution proxy files on import and are decoded as a stream. Export always reads the full-quality files.

## Alternatives considered

| Option | What it offers | Why not now |
|---|---|---|
| GStreamer with GStreamer Editing Services (`gstreamer-rs`) | A ready-made timeline engine: playback, sync, mixing, export | Heavy to bundle and sign on macOS; less control over frame-exact rendering and custom GPU effects. Worth revisiting if the own engine stalls. |
| AVFoundation's composition engine | Apple's own editing engine; least work for a macOS-only app | Puts the heart of the app in Apple-only code, against the portable core. The fastest shortcut if portability is dropped. |
| Everything in the webview (WebCodecs, WebGPU) | No native media code | HTML cannot be drawn into a canvas in the app's WebKit webview, and Chrome's new HTML-in-Canvas API is Chromium only; alpha video through WebCodecs in WKWebView is unproven; moves the heavy work out of Rust. The question returns as Q35 in [frames and layout](../frames/IDEA.md) |
| Linking the ffmpeg libraries into the app | One portable decode path | Build and licence complexity; Apple's frameworks are better on macOS. Revisit for Windows/Linux. |

## Spikes

- Spike 3. **HEVC with alpha round trip.** Encode, decode, scrub and composite a transparent clip through `objc2` and `wgpu`.

## Later

- **Hand-off to other editors**: OpenTimelineIO or Final Cut XML export.

## Facts to re-verify

- From memory, not checked: the `ebur128` and `c2pa` crates, the IPTC digital-source-type values and which platforms read them, the frame rates the shortlisted video models deliver, and whether GitHub's macOS runners offer a GPU that `wgpu` can use.
