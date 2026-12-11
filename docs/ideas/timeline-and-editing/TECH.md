# Timeline and editing — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### User interface

| For | Tech | Status | Why |
|---|---|---|---|
| Timeline drawing | Custom Canvas 2D | Proposed | Hundreds of clips and waveforms stay smooth; DOM elements would not |
| Timeline handling, first version | Snapping to clip edges, playhead and markers; markers; ripple delete; mute, lock and hide per track; the usual shortcuts (space, J K L, I and O, undo) | Decided (delegated) | Ripple delete is needed for cutting by text anyway |
| Timeline handling, later | Roll, slip and slide edits; nested sequences | Later | |

### Project and data

| For | Tech | Status | Why |
|---|---|---|---|
| Sequences | One JSON file per sequence in `sequences/`, each with its own format | Decided (2026-12-11) | One sequence per output format |

### Editing features

Required since 2026-12-11 ([IDEA.md](IDEA.md)). Everything here runs in the compositor unless the row says otherwise.

First version (delegated decision): constant speed, reverse and freeze frame; looping and extending; cross-dissolve and dip to colour; exposure, contrast, saturation and white balance; rectangle and ellipse masks; subject masks. After the first version: speed ramps, smooth slow motion, curves and LUT files, the gl-transitions collection, pen masks, clip as mask, multicam and effects.

| For | Tech | Status | Why |
|---|---|---|---|
| Position, size, rotation, fit and crop | The clip's frame ([frames and layout](../frames/TECH.md)), worked out for each video frame into a transform and texture coordinates and applied in the compositor's shader | Proposed | Keyframes change numbers, not pixels |
| Blend modes | Blend formulas in WGSL (normal, multiply, screen, overlay, add, soft light), chosen through the frame's `mix-blend-mode` | Proposed | |
| Effects beyond keying | A stack of WGSL passes per clip: blur, drop shadow, glow, vignette, grain, sharpen | Later (decided 2026-12-11: not in the first version) | Each effect is one small shader |
| Colour correction | One WGSL pass: exposure, contrast, saturation, white balance, curves; `.cube` LUT files as 3D textures | Proposed | |
| Transitions | WGSL shaders that mix two overlapping clips; the open gl-transitions collection translated from GLSL with `naga` | Proposed | Dozens of transitions without writing each one |
| Speed | A time map per clip from timeline time to source time, constant or keyframed; reverse and freeze frame are special cases | Proposed | |
| Looping | Back-and-forth playback as part of the clip's time map | Decided (delegated) | Stretches a short background clip at no cost |
| Extending | A new generation that starts from the last frame of the clip before it, placed right after it | Decided (delegated) | Reuses the existing image-to-video path |
| Smooth slow motion | In-between frames from Apple's VTFrameProcessor frame-rate conversion (macOS 15.4 and later), baked to a new asset | Spike | Runs on the machine |
| Sound at changed speed | Pitch-preserving time stretch (Signalsmith Stretch) | Proposed | Voices stay natural |
| Shape masks | Rectangle and ellipse computed in the shader; pen paths turned into triangles with `lyon`; soft edges by blur | Proposed | |
| Subject masks | Vision matting ([transparency](../transparency/TECH.md)), baked | Decided (Apple path) | Puts a person in front of text |
| Clip as mask | Any clip's alpha or brightness used as another clip's mask | Proposed | Video inside text, reveals |
| Multicam sync | By sound: audio cross-correlation with `rustfft`, with file timestamps as a first guess | Decided (by sound), Proposed (method) | Works without timecode |
| Multicam viewing | The compositor renders up to four angles as a grid, from proxy files | Decided (four angles), Proposed (method) | Four streams at proxy size stay cheap to decode |
| Long footage | Low-resolution proxy files made on import; frames decoded as a stream, not held in memory | Proposed | Multicam and uploads run for minutes, unlike generated clips |

## Spikes

- Spike 9. **Smooth slow motion.** Run a generated clip through VTFrameProcessor frame-rate conversion from Rust and judge the in-between frames.
- Spike 10. **Multicam on proxies.** Sync four long recordings by sound, play them as a grid, and cut between them without dropped frames.

## Later

- **Depth-driven motion**: Nano Banana 3 advertises reading depth from an image. A depth map could drive the keyframes-only motion of a still. No API details were found.

## Facts to re-verify

- Apple's VTFrameProcessor offers frame-rate conversion for slow motion from macOS 15.4. Calling it from Rust through `objc2-video-toolbox` is untested.
- From memory, not checked: the gl-transitions collection's licence, how well `naga` translates its GLSL, and whether Signalsmith Stretch has usable Rust bindings.

## Sources

- [Apple: VTFrameProcessor](https://developer.apple.com/documentation/videotoolbox/vtframeprocessor)
- [Apple: VTFrameRateConversionConfiguration](https://developer.apple.com/documentation/videotoolbox/vtframerateconversionconfiguration)
- [Apple WWDC25: machine-learning video effects in Video Toolbox](https://developer.apple.com/videos/play/wwdc2025/300/)
