# Coverage — every planned feature and the sprint that builds it

> Part of the [development plan](README.md). This list goes through the ideas documents row by row: [IDEA.md](../../IDEA.md), [TECH.md](../../TECH.md) and the thirteen component folders under [docs/ideas/](../ideas/README.md). Each planned feature, question, experiment and unchecked fact is named with the sprint that handles it.

## How to read this

- The left column follows the ideas documents, in their order and their words. The right column names the sprint, or sprints, of this plan.
- Where two sprints are named, the first builds the thing and the others extend it or bring it into the app.
- "Not planned" and "no sprint" appear in three cases only: this plan did not pick a "later" item, the ideas documents decided against something, or they left it without a decision. Section 12 gathers the first case with a reason for each, and section 13 the other two.
- When an ideas document changes, the matching row here changes with it, and so does the sprint.

Sections:

1. [By component](#1-by-component)
2. [The Nano Banana 3 checklist](#2-the-nano-banana-3-checklist)
3. [Command groups](#3-command-groups)
4. [AI buttons in the app](#4-ai-buttons-in-the-app)
5. [Questions Q1 to Q37](#5-questions-q1-to-q37)
6. [Experiments 1 to 14](#6-experiments-1-to-14)
7. [Proposals and where they are tested](#7-proposals-and-where-they-are-tested)
8. [Ideas to test](#8-ideas-to-test)
9. [Facts to re-verify](#9-facts-to-re-verify)
10. [Example flows](#10-example-flows)
11. [Project-wide decisions](#11-project-wide-decisions)
12. [What became of the "later" items](#12-what-became-of-the-later-items)
13. [Decided against, or left without a decision](#13-decided-against-or-left-without-a-decision)
14. [The build order, stage by stage](#14-the-build-order-stage-by-stage)

## 1. By component

### Project core

| Planned | Sprint |
|---|---|
| One Cargo workspace: core library, CLI binary, Tauri app | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) |
| One project is one folder of readable files; the folder layout | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md); each subfolder is first used by the sprint that starts its component |
| Two project kinds, a `kind` field, commands that refuse in the wrong kind | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) for image projects, [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) for video projects |
| An image project upgraded to a video project, one way | [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md); in the app [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| One set of Rust types for files, JSON output, UI types and MCP tool schemas | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md); MCP schemas [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md); UI types [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| Assets named by content hash | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) |
| Time as whole-number ticks | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md), [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| Origin record: prompt, model, settings, parent, cost | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) |
| Origin record: elements and reference versions used | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Undo and redo through `history.jsonl`, the same from CLI, MCP and app | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| A batch of changes as one undo step; the activity log | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| One file per job; costs in `costs.jsonl`; a job picked up again after a restart | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) |
| Several writers: a lock file while a command writes | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| Several writers: the app watches the folder and reloads | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), with spike 12 |
| Atomic writes | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| Takes: a list on every generated thing, one active, each an ordinary asset | In the files from [P1-S04](phase-1-first-slices/P1-S04-image-documents.md); commands [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| Takes: regenerating adds one; a clip keeps place, length and properties when its take is switched | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| Takes: several requested at once, with the cost shown first | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| Takes: a contact sheet to compare them | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| Takes: switching the take of a split image marks its layers out of date | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| Takes: unused ones can be cleared | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md), [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) |
| Takes in the app | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) for images, [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) for clips |
| Format version; older projects upgraded when opened; an older program refuses a newer project | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md); upgrade steps [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md); first released value fixed in [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| Imported files copied into the project | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) |
| Long footage linked by path and shown as linked | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) |
| The cache can always be deleted and rebuilds itself | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md); proven in [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) |
| `status`, `clean`, `pack` | [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) |
| Errors and logs | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| Command tests as snapshot tests | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |

### AI providers

| Planned | Sprint |
|---|---|
| Bring your own keys; an image project needs only the Gemini key | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md); Higgsfield key [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md); speech keys [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| Keys in the macOS Keychain or environment variables; never in the project, never returned to agents | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md); in the app [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| HTTP client | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |
| Nano Banana 3 on the Gemini API, called directly over REST | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |
| Which Gemini endpoint | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) decides, [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) builds on it |
| Nano Banana 3 settings per call (size, aspect ratio, background, thinking level, search grounding), stored with the asset | Carried from [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md); all reachable from [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) |
| Nano Banana 3 tasks: split and cut-outs through the prompt; `svg_layering` and `upscale` as named tasks | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md); [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) |
| Edits over several turns, with the conversation id used only while valid | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| Masked edits: image and mask PNG of the same size | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), [P1-S04](phase-1-first-slices/P1-S04-image-documents.md) |
| Masked edits on larger images: cut a region, edit, paste back | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| Batch at half price, arriving as an ordinary job | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md); "generate later" in the app [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Higgsfield over REST: submit, poll with backoff, download | [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md) |
| The video model shortlist with a default per task, shipped with the product | Confirmed or changed in [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) and [P0-S08](phase-0-experiments/P0-S08-findings-and-decisions.md); table [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md); every slot [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md); directed slots [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Drafts by default, a final as a take from the quality model | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| How a file on the machine reaches the provider | Found in [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) and [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md); built in [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md) |
| Provider traits with a capability and price table per model | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md); video [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md); speech [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| Prompt assembly in one step, the assembled request stored with the asset | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md); with elements and references [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Retries with backoff; a limit per provider | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |
| Cancelling a job | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md), [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |
| Provider tests against recorded answers | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), and every sprint that adds a call |
| Spending guard: estimate first, a budget cap, ask above a threshold | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md); in the app [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Async by default: placeholders that fill in when the job finishes | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md), [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md); in the app [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md), [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| Models that follow a reference video | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Speech to text: ElevenLabs Scribe by default, OpenAI Whisper as the alternative | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |

### Media engine and export

| Planned | Sprint |
|---|---|
| Pixel work on dedicated threads fed by channels | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Decode through AVFoundation and VideoToolbox | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md), [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| The compositor on `wgpu` with WGSL shaders; one compositor for preview, export, agent pictures and the image editor's canvas | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md); over time [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md); in the app [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md), [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| Every clip and layer drawn into its frame | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Encode through AVAssetWriter: H.264, HEVC, HEVC with alpha, ProRes | [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md), [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md); all presets [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| `ffmpeg` and `ffprobe` as LGPL helper programs | [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| The working format: HEVC, with alpha where needed, constant frame rate, short keyframe interval; PNG for stills | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md), [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Still image operations; static SVG to PNG | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md), [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) |
| Colour: standard dynamic range, Rec. 709 / sRGB, 8-bit, premultiplied alpha | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| Frame cache for short clips | [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md), [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| One size and one frame rate per sequence; the three sizes; 24, 25, 30, 60 | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| Material that does not match: fitted by its frame, frame rate matched by repeating or dropping | [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md), [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md) |
| Long footage as a second mode: proxies and streamed decode; export reads full quality | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) |
| Export: MP4 as H.264 and HEVC | [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Export: transparent MOV as HEVC with alpha and ProRes 4444 | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Export: transparent WebM as VP9 with alpha | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Import: all of those, plus PNG sequences | [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Presets per format: vertical, square, horizontal, transparent, still | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md); image exports [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md); export dialog [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md), [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| AI labelling: the IPTC mark on exports that contain generated material | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) for images, [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) for video |
| Export report listing generated assets and models | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Golden-frame tests | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), and every sprint that draws pixels |

### Frames and layout

| Planned | Sprint |
|---|---|
| Every visual element has a frame: clips and layers; audio clips have none | Layers [P1-S04](phase-1-first-slices/P1-S04-image-documents.md), [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md); clips [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| An image document on a timeline as one clip, its layers keeping their frames inside | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| A frame as CSS text in files, commands and the app | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| The compositor draws frames (Q35) | Tested in [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md); built in [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| First properties, the box: `left`, `top`, `right`, `bottom`, `inset`, `width`, `height`, `aspect-ratio` | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| First properties, the box: `rotate`, `scale`, `translate`, `transform-origin` | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| First properties, the picture: `object-fit`, `object-position`, `object-view-box` | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md); completed and tested against the browser in [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| First properties, the look: `opacity` | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| First properties, the look: `border-radius`, `mix-blend-mode` | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Anything else refused, with the list of supported properties | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Units: percent of the canvas, and pixels | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| Starting values `inset: 0; object-fit: contain` | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| An existing CSS parser | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md) picks it, [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) uses it |
| Working out a frame by plain arithmetic | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| Keyframes as entries of time, declarations and easing | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Blending as CSS defines it; boxes worked out to pixels before blending; choices switch at once | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| The CSS easing functions, shared with volume and speed keyframes | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md); reused in [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) and [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) |
| A change over a duration as one command that writes two entries | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| No keyframes in an image document | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Two things can move: the box, and the picture inside it | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| "Fit frame to content" | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md); in the app [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| `frame set`, `frame show` | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| `frame key`, `frame unkey`, the worked-out box at a time | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| A snapshot with all frames outlined and named | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Agreement tests against headless Chromium for each property | First tests from [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md); the full set in [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Handles in the preview as web elements styled with the frame's CSS | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) for layers, [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) for clips |
| Inspector section for the frame, with keyframe buttons and editable CSS text | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md), [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) |
| Layouts as small CSS files with named slots, a fit per slot, a variant per format | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Layouts worked out with `taffy` | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Applying a layout writes ordinary keyframes, labelled with the layout's name | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Starter set: full, corner, split, stack, grid | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| A project's own layouts in `layouts/` | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| `layout list`, `layout apply`, `layout save` | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Layout picker in the app | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Frames in percent survive the duplication of a sequence into another format | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |

### Image editor and image projects

| Planned | Sprint |
|---|---|
| Image documents: canvas size and a stack of layers, one JSON file each | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md) |
| A layer: a full-canvas transparent PNG or an SVG; name, visibility, frame, optional mask | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md), [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md); masks [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Takes and origin record per layer and per document | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md), [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| Several image documents in a project, as tabs; another format is another document (Q26) | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md); tabs [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| One subcommand per Nano Banana 3 capability | Section 2 below |
| The capability parity table | Started in [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md); complete in [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md); kept current by rule 8 of the plan |
| Without the model: moving, scaling, rotating and cropping layers through their frames | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md); by hand [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| Without the model: reordering, hiding, naming, locking layers | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md); layers panel [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| Without the model: opacity and blend modes | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md); layers panel [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| Without the model: cropping and resizing the canvas | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) |
| Without the model: the basic colour controls and rectangle, ellipse and subject masks on layers | [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Without the model: editing the text of vector layers | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md); in place [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Without the model: drawing selections and notes for the model | [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md); mask files for agents [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md), [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| No brushes, retouching tools or filters (Q27) | Held to in [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) and [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Text that belongs to the picture is changed by prompt | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| An image on the timeline as one clip, or unpacked into one clip per layer | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| Clips point at the document; an edit shows on the timeline at once (Q28) | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md); seen in the app [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| A video made from a layer that has changed is marked out of date | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| "Send frame to image editor" | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| Export: flat PNG at a chosen size, with or without transparency | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| Export: layered SVG and a folder of PNGs; no PSD | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| Export: a vector layer as an SVG file | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| Export: JPEG and WebP | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| Image size: 2K by default, 4K and 8K on request, by whichever way spike 5 found better | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md), [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) |
| Image documents drawn by the compositor; a vector layer is one captured picture from the graphics path | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) |
| Large canvases: screen size while editing, full size on export, the texture limit raised for 8K | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md); while editing [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| The editor's canvas: composited in Rust, shown in a canvas, with web elements on top | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| Layers panel: order by dragging; name, visibility, lock, opacity, blend mode; takes of the selected layer | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md); takes [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Selections: rectangle, lasso, brush, turned into a mask PNG in Rust | [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Selections: a click selects an object through Apple Vision; naming one selects it through a cut-out | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) and [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) as commands; [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) by hand |
| Notes for region edits: strokes and short texts flattened onto a copy | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) as a command; [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) by hand |
| The prompt field under the canvas; every result a take | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| The window of the image editor: tabs, library, canvas, layers, prompt and takes, inspector, status | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) to [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| The same editor as the whole window of an image project and as a tab of a video project | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md); as a tab [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| A scene in an image project, where one picture of it sets the composition | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |

### Timeline and editing

| Planned | Sprint |
|---|---|
| Sequences as one JSON file each, with their own format | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| Clip kinds: image, video, audio, graphics | Image [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md); video [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md); graphics [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md); audio [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| Untyped visual tracks; higher tracks draw on top | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| A fifth clip kind, scene (Q31) | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |
| Every visual clip has a frame; position, size, rotation, fit, crop, opacity and blend mode in it | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Blend modes: normal, multiply, screen, overlay, add, soft light | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Add, move, trim, split clips; manage tracks | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| One sequence per format, sharing assets, elements and graphics; duplicate and adjust | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md); in the app [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| Images at 2K by default so a still can be pushed in on | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md) |
| Video requested in the sequence's shape, at the largest size up to the sequence size | [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Filling time: keyframes on a still | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Filling time: looping back and forth, as part of the time map | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Filling time: extending from the last frame | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Work starts on the draft model; a final is a take from the quality model | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Widening a background for another format with Nano Banana 3 | Tested in [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md); built in [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) if the test allowed it |
| Three ways to put a layered image in motion: keyframes only | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Three ways: per layer | First in [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md) and [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md); in full [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Three ways: whole frame | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| The way is picked per shot; the guide gives the rule of thumb | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md), [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) |
| The further route: a shot blocked as a 3D scene | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) to [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Timeline drawing on a canvas | [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) |
| Timeline handling: mute, lock and hide per track; the usual shortcuts | [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) |
| Timeline handling: snapping to clip edges, playhead and markers; markers; ripple delete | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| Speed: a time map per clip; constant speed, reverse, freeze frame | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) |
| Speed: ramps | [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) |
| Smooth slow motion with computed in-between frames | [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md), with spike 9 |
| Sound at changed speed with its pitch kept | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) |
| Colour correction: exposure, contrast, saturation, white balance | [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Colour correction: curves and `.cube` LUT files | [P5-S02](phase-5-deeper-editing/P5-S02-curves-and-luts.md) |
| Transitions: cross-dissolve, dip to colour | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) |
| Transitions: wipe, push, zoom; the gl-transitions collection | [P5-S03](phase-5-deeper-editing/P5-S03-more-transitions.md) |
| Masks: rectangle and ellipse with soft edges | [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Masks: subject masks from matting | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md); as a mask [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Masks: pen | [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md) |
| Masks: one clip as the mask of another | [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md) |
| Subject in front of text: from a layer split, and by cutting the subject out of any video | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) as commands; by hand [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Multicam: sync by sound | [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md), with spike 10 |
| Multicam: up to four angles as a grid from proxies; cutting by switching angle | [P6-S02](phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md), with spike 10 |
| Effects beyond keying: blur, drop shadow, glow, vignette, grain, sharpen | [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md) |
| Long footage: proxies on import, streamed decode | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) |

### References and elements

| Planned | Sprint |
|---|---|
| Elements with a name, alternative names, a kind and a short description | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Kinds: character, product, place, look, brand | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md); the brand element feeds graphics in [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Element records in `project.json`; reference files in `references/`, every version kept, named by content hash | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Per project only, no shared library | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Anything already in the project can become a reference | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| An agent creates elements and generates a character sheet | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md); the recipe and its test task in [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) |
| Elements named explicitly: an option, `@Name` in the prompt, a list from an agent | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Elements detected from the prompt by name and alternative names, shown before the job runs | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md); shown in the app [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md), [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| An element that applies to every generation | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| The assembled request can be inspected and is stored with the result | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Replacing a reference creates a new version; new generations use it | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Results made with an old version are marked out of date | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md); the general marking [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| Regeneration offered, never automatic, with a cost estimate; old results stay as takes | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| One primary reference per element; extras while room remains; the limit per model in the capability table | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Providers may refuse references that show real people | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| References panel with drag and drop from the file system | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Out-of-date marks on the timeline | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |

### Transparency

| Planned | Sprint |
|---|---|
| Stills on transparency: the transparent background setting and cut-outs | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) |
| Whether Higgsfield can return transparent video | Checked in [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) |
| Route 1, key colour: generate on a solid colour and remove it on the machine | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md), [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md) |
| Colour keying as a live shader: key colour, tolerance, softness, spill removal | [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md); sliders [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Route 2, matting without a key colour, through Apple Vision, baked to a transparent asset | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), with spike 7 |
| Keying of uploaded green-screen footage | [P4-S06](phase-4-speech-and-footage/P4-S06-green-screen-uploads.md) |
| Route 3, hosted matting: a matting provider's API, called with the person's own key | Not planned; section 12 |
| Route 4, models that generate colour and alpha | Not planned; section 12. A provider that offers it becomes a line in the capability table of [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |
| Formats: PNG for still layers | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md) |
| Formats: HEVC with alpha inside the project | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md), [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Formats: WebM with alpha and ProRes 4444 for export | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Formats: import of all of those, plus PNG sequences | [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| A subject in front of text as plain stacking | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| "Key a clip, matte a clip, check the result" | [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md), [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |

### Graphics

| Planned | Sprint |
|---|---|
| A graphics clip is a small web page with a transparent background, kept as code | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) for one picture; [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) over time |
| Unrestricted code: HTML, CSS, JavaScript, canvas, WebGL, libraries | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md), [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| One folder per graphic: entry file, scripts, libraries, images, a parameter file | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md); parameters [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Sources: Nano Banana 3 SVG output | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) |
| Sources: code written by an agent and handed over as files | [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| Sources: templates with declared parameters, saved and reused | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| A graphics clip has a frame; the page is captured at its own size and fitted by the compositor | [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| The virtual clock: timers and animation frames advance only on command | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md), [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| Capture with headless Chromium over its debugging protocol, with transparency | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md); one picture [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md); over time [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| `chrome-headless-shell` downloaded on first use at a pinned version | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md); checked by `doctor` in [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| Baked to an HEVC-with-alpha file in the cache; baked again when the graphic changes | [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| The code runs sealed off from the app and from the person's files | [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md), [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md); the live view [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Network during capture allowed; copies of what was fetched; own machine and private network blocked | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| The frame-driven authoring style, recommended in the guide | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md), [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) |
| The time helper: easing, springs, mapping time to values, MIT-licensed | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Only MIT-licensed animation libraries shipped; no GSAP, no Remotion | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Fonts stored in the project; capture waits for the fonts | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| No separate text tool: text is real text in SVG or HTML; drawn text is a parameter | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Text SVG templates shipped with the product | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Restyling a template with Nano Banana 3 | Tested in [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md); built in [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) by the way the test found |
| Stable ids on every text element and group of a generated SVG | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Editing text by command, written into the file with an XML library | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Line breaks as one `<tspan>` per line | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Missing fonts: names matched to project fonts, unmatched ones flagged | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Brand kit: `brand/` with logo, fonts and a colour file, handed to every graphic as CSS custom properties | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Brand colours and fonts filled into image prompts | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Animated snippets: lower third, call-to-action button, notification, counter, progress bar | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Text edited in place over the preview, and through inspector fields | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) for vector layers; [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) for graphics clips |
| Code editor for graphics | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Live view while editing, in a sandboxed frame | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Captions as graphics generated from the words | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |

### 3D scenes and directed video

| Planned | Sprint |
|---|---|
| Blender itself as the 3D engine, run in the background (Q30) | Tested in [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md); built in [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| A scene as a `.blend` file in one folder per scene, with its script, shots, element tags and Blender version | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Other 3D formats converted to `.blend` on import | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Producing a scene: a Blender script run by a command | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Producing a scene: an agent in a running Blender through Blender's own MCP server | Nothing to build; described in [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) and in the guide of [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) |
| Producing a scene: a person builds it in Blender | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), through `scene import` and "Open in Blender" |
| Starter kit: an empty stage, a mannequin, common camera moves | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| The grey preview render: materials replaced, plain light, 720p at the sequence's frame rate | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Render engine: EEVEE or Workbench, Cycles as the fallback | Measured in [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md); built in [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Shots: one camera and a frame range | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Single pictures and contact sheets of a shot for agents | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| "Open in Blender"; a save there renders the preview again | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md); the button [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| A changed scene file marks its renders and generated shots out of date | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |
| Finding Blender: installed application or a path; minimum version; `doctor` reports and offers the download (Q34) | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| The Blender scripts under the GPL in a folder of their own | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md); confirmed before release in [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| Scene clips on the timeline, showing the grey render (Q31) | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |
| The finished render: own materials, transparent on request (Q32) | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |
| A scene in an image project | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |
| Element tags on objects, a flat colour per element, listed for prompt assembly | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Dress: the first picture turned into the finished look, as an image document | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Drive: the video model follows the grey video from the dressed picture | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| The finished video as a take of the same clip, the grey video staying as its first take | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Motion reference in general: any clip, acted footage, an animated graphic | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| A performance put onto a character image | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| The capability table records which models take a reference video, how many and how long | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| The scene view in the app: grey preview, shots, elements, three buttons; no 3D viewport | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |

### Speech and audio

| Planned | Sprint |
|---|---|
| Audio decode and encode; Opus in WebM through the helper | [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| Mixer in Rust; resampling | [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| Playback with the sound clock setting the timing | [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| Waveforms from peak files in the cache | [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md); drawn in [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) |
| The speech track: words with timestamps on their own track, linked to their sound, not a clip kind | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| One JSON file per audio source: each word with start, end and kind | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| Transcription on the person's own key, ElevenLabs by default, Whisper as the alternative | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| An agent reads the transcript with its timings and finds the moment something is said | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| Cutting by text: deleting words becomes cut-and-close-gap commands on the linked clips | [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md) |
| An agent cuts by meaning | [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md) |
| Filler words and long pauses removed in one step | [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md) |
| Fillers found from the transcript, or as unexplained sound between words | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md), [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md), with spike 11 |
| Captions from the same words | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| Volume per clip with keyframes; fade handles | [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) |
| Mute and solo | Mute [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md); solo [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) |
| Music lowered under speech from the word timings | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| Loudness: measured, brought to −14 LUFS with one gain change, peaks under −1 dB | [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) |
| Import of long recordings | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) |

### CLI and MCP

| Planned | Sprint |
|---|---|
| One binary with a subcommand per core command | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| `--json` on every command; errors as JSON with stable codes | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md), and rule 2 of the plan |
| `bananas mcp` on the official Rust SDK | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) |
| Transport: stdio by default | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) |
| Transport: Streamable HTTP on the loopback address, with a random token and an Origin check | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| Tool schemas generated from the command types | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) |
| The snapshot command: one picture or a contact sheet at low resolution, as an image result over MCP | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md); over MCP [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) |
| Frames outlined and named in a snapshot | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Long jobs: a job id at once, or `--wait`; status and wait commands; MCP progress notifications | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md), [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) |
| Help texts, MCP server instructions and a guide command | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md); the guide [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) |
| The batch command for undo grouping | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md); over MCP [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) |
| `--dry-run` on every command that spends money or changes the project | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md), [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md), and rule 2 of the plan |
| One guide text feeding the guide command, the MCP instructions and the skill pack | [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) |
| Five agent test tasks against recorded answers, run by hand before each release | [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md); run in [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md), [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md); two more added in [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| `doctor`, `keys set`, `init --sample`, `setup agent` | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| An MCP Bundle for Claude Desktop | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| `status`, `clean`, `pack` | [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) |
| The CLI as a standalone download and through Homebrew | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| The CLI inside the app bundle with an "install command-line tool" action | [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Both first slices through two MCP clients (spike 8) | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md), [P1-S14](phase-1-first-slices/P1-S14-video-slice-end-to-end.md) |

### Desktop app

| Planned | Sprint |
|---|---|
| Tauri 2 shell: windows, menus | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| Minimum system: macOS 14, Apple silicon | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| TypeScript, Vite, React, shadcn/ui, Tailwind | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| The app links the core directly; it adds no abilities of its own | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), and rule 1 of the plan |
| Shared types between Rust and the UI | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| Project files loaded through the asset protocol, scoped to the project folder | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| One app window per project | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| Window layout: tabs, library, preview, inspector, timeline, status bar with jobs and spend | Shell [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md); filled by [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) to [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| Tabs: one per sequence, one per opened image; one per image document in an image project | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md); image tabs [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md); sequence tabs [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md), [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| Library panel: media with takes and out-of-date marks, references, graphics, brand | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) for image projects; media and scenes [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md), [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md), [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Preview on a canvas fed with compositor pictures | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) with spike 4; canvas [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md); playback [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| Frames in the preview: handles, guides | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md), [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) |
| AI buttons and right-click actions as small prompt popovers | Section 4 below |
| The look: reads as a desktop app, very dark, one gold accent | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), after the mock named in the phase 3 overview |
| Bundle, sign, notarise; outside the Mac App Store | [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Updates | [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| The mock as visual reference | Phase 3 overview |

## 2. The Nano Banana 3 checklist

The checklist of [image editor](../ideas/image-editor/IDEA.md), row by row. "Command" is where the capability becomes a command; "In the editor" is where it gets its place in the app. Every capability is first called once in [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md).

| Nano Banana 3 can | Command | In the editor |
|---|---|---|
| Split an image into 3 to 6 layers, optionally naming the items | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md); steering and splitting again [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Cut out objects: one, several, or the marked ones | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md); by a click [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Generate onto a transparent background | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Edit strictly inside a mask | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md); above 2K [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) | [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Edit a region marked by a sketch or a note | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) | [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Edit by prompt, turn after turn | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md); chains [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Follow exact colour codes and font names | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Generate from text at 1K, 2K, 4K or 8K in a chosen shape | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md); every size and shape [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Generate an SVG with live text and separate groups | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md); text in place [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Upscale to 2K, 4K or 8K | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Use reference images | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Render text inside a picture and translate it | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) | [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Think longer, in three levels | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Ground a generation in a web search | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Run requests as a batch at half price | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Read depth, surfaces and object outlines | Not planned yet in the ideas documents, and not planned here; section 12 | |
| Take video as input | Not planned yet in the ideas documents, and not planned here; section 13 | |
| Mark its output as AI-generated | Nothing to build for single images; a flattened export is marked again in [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) | |

## 3. Command groups

The groups of [CLI and MCP](../ideas/cli-and-mcp/IDEA.md).

| Group | Planned | Sprint |
|---|---|---|
| Project | Create an image project or a video project | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md), [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| Project | Upgrade an image project to a video project | [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) |
| Image | Generate; edit by prompt; edit inside a mask; split into layers | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md) |
| Image | Edit with a marked-up copy | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| Image | Cut out an object; add, reorder and change layers; upscale | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md) |
| Image | Generate an SVG | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) |
| Video | Image-to-video for a clip or a layer | [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Video | Extend a clip | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Video | Generate a shot that follows a motion reference | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Scenes | Build from a script; import a 3D file; list cameras and shots; render the grey preview; render single pictures; open in Blender | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Scenes | Dress the first picture; generate the finished shot | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Speech | Transcribe a clip; read the words with their timings | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| Speech | Delete words; remove filler words | [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md) |
| Speech | Make captions | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| See | Read the timeline | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| See | List assets | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) |
| See | Render a snapshot or a contact sheet | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md) |
| See | Frames outlined on request | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Edit | Add, move, trim, split clips; manage tracks | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| Edit | Set properties and keyframes | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Edit | Speed | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md), [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) |
| Edit | Colour | [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md), [P5-S02](phase-5-deeper-editing/P5-S02-curves-and-luts.md) |
| Edit | Transitions | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md), [P5-S03](phase-5-deeper-editing/P5-S03-more-transitions.md) |
| Edit | Masks | [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md), [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md) |
| Edit | Effects | [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md) |
| Edit | Edit the text of a graphic | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Frame | Set a frame as CSS; read it back | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| Frame | Add, read and remove keyframes; read where an element is at a time | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Frame | List, apply and save layouts | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| References | List, create and update elements; attach or replace references; say which elements a generation involves | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Transparency | Key a clip; check the result | [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md) |
| Transparency | Matte a clip | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| Graphics | Create or update a graphics clip from code | [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| Graphics | Fill a template | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| Jobs | Start, check and cancel long-running generations; estimate cost first | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) |
| Export | Render a sequence | [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Export | Export an image document flat or as layers | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |

The six principles under that table: one command set, rule 1 of the plan; the project folder is the truth, [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) and [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md); everything undoable, [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md); the agent needs eyes, [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) and [P1-S10](phase-1-first-slices/P1-S10-sequence-render.md); the spending guard, [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md); async by default, [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) and [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md).

Commands that phases 7 to 9 add to these groups. The names are placeholders, like all the others.

| Group | Added | Sprint |
|---|---|---|
| Edit | Match the colour of clips to a reference | [P7-S01](phase-7-ai-first-editing/P7-S01-colour-matching.md) |
| Video | Generate a transition between two clips; smooth a jump cut | [P7-S02](phase-7-ai-first-editing/P7-S02-generated-transitions.md) |
| Speech | Find, name and correct speakers | [P7-S03](phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md) |
| Edit | Say which multicam angle shows which speaker; suggest a cut that follows the speaker | [P7-S03](phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md) |
| Scenes | List movements; give a puppet a movement from the library, from footage or from text | [P7-S04](phase-7-ai-first-editing/P7-S04-puppets-that-move.md) |
| Frame | Borders, shadows and backgrounds, through the frame commands that exist | [P8-S01](phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md) |
| Frame | Make, change and dissolve groups; a group's frame | [P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md) |
| Frame | Follow the subject; check the crop | [P8-S03](phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md) |
| Edit | Roll, slip and slide | [P8-S04](phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md) |
| Edit | Sound processors on a clip, a track or the mix; clean a voice; presets | [P8-S05](phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) |
| Edit | Upscale a video; match its frame rate; compare two takes | [P8-S06](phase-8-rounding-out-the-editor/P8-S06-upscaling-and-frame-rate-conversion.md) |
| Setup | The state of each platform-bound feature in the check command; model downloads | [P9-S01](phase-9-windows-and-linux/P9-S01-portability-and-working-format.md), [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md) |

## 4. AI buttons in the app

The list decided under Q1.

| Button or right-click entry | Sprint |
|---|---|
| Generate | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Edit by prompt | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Edit a selected area | [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Split into layers | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Cut out an object | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md), [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Upscale | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| Animate | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| Turn a scene into a finished shot | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Cut out the subject of a video | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md), [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Transcribe | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| The prompt field talks to the image or video model only; no chat; multi-step work is left to agents | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md), [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |

## 5. Questions Q1 to Q37

| No. | Question | State in the ideas documents | Sprint that builds on it, tests it or closes it |
|---|---|---|---|
| Q1 | AI only through MCP, or also buttons? | Decided: buttons too | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md), [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| Q2 | Onboarding | Decided: no single agent. Open: install and keys in under five minutes | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) for agents; the open half measured in [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Q3 | Typed or untyped tracks? | Decided: untyped | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| Q4 | How much classic editing? | Decided: all required. Open: the order | The order is a planning choice of this plan: [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md), [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md), then [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) to [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md), then [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md) to [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md) |
| Q5 | Audio | Decided: speech track and captions; no generated audio | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md), [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| Q6 | Graphics contract | Decided: unrestricted | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md), [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| Q7 | Model choice | Decided: a curated shortlist | [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Q8 | Whole frame or layers? | Decided (delegated): three ways | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Q9 | Consistency | Answered by references and elements | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Q10 | Multi-format | Decided: one sequence per format | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Q11 | Brand kit | Decided: in the first version, with snippets | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Q12 | Layered still export | Decided: layered SVG and PNG folder, no PSD | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md), [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| Q13 | Later business model | Decided: none for now | No sprint |
| Q14 | Name | Decided: Bananas Studio | Trademark check in [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md), [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| Q15 | After a reference changes | Decided: mark and offer, never automatic | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Q16 | How does a generation know its elements? | Decided: named and detected | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Q17 | Where do references live? | Decided: per project | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Q18 | Effects starter set | Decided: none in the first version | [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md) |
| Q19 | Multicam scope | Decided: four angles, by sound, no timecode | [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md), [P6-S02](phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) |
| Q20 | Text without a generation | Decided: text SVG templates. Open: how restyling works | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md); the open half tested in [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Q21 | Speech-to-text default | Decided: ElevenLabs | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| Q22 | Graphics and the network | Decided: allowed. Proposed: copies and blocking | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Q23 | Which video models go on the shortlist? | Provisional | Tested in [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) and [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md); settled in [P0-S08](phase-0-experiments/P0-S08-findings-and-decisions.md); shipped in [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md) and [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Q24 | Which open source licence? | Decided (delegated): MIT or Apache 2.0 | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) |
| Q25 | One kind of project or two? | Decided: two | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md), [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| Q26 | How many images in an image project? | Proposed: several, as tabs | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md); tabs [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| Q27 | Pixel tools in the image editor? | Proposed: no | Held to in [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) and [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md); judged at the image release, [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Q28 | Linked or copied on the timeline? | Proposed: linked | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md); seen in the app [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| Q29 | 3D scenes | Decided: a key part | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) to [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md), [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Q30 | Blender itself, or only its file formats? | Proposed: Blender itself | Tested in [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md); settled in [P0-S08](phase-0-experiments/P0-S08-findings-and-decisions.md); built in [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Q31 | Is a scene a fifth clip kind? | Proposed: yes | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |
| Q32 | Can a scene also be the final picture? | Proposed: yes | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |
| Q33 | Where do puppets and their movements come from? | Open | A mannequin and scripted movement in [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md); closed in [P7-S04](phase-7-ai-first-editing/P7-S04-puppets-that-move.md) |
| Q34 | Blender downloaded or brought? | Proposed: the installed one is used | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| Q35 | Who draws a frame? | Proposed: the compositor | Tested in [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md); settled in [P0-S08](phase-0-experiments/P0-S08-findings-and-decisions.md); built in [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| Q36 | Are layouts something of their own? | Proposed: yes, CSS files that write keyframes | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Q37 | Can a frame hold other frames? | Proposed: only an image document on a timeline; groups later | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md); groups in [P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md), which closes it |

## 6. Experiments 1 to 14

| No. | Experiment | Stage in the ideas documents | Sprint |
|---|---|---|---|
| 1 | Key-colour video | 0 | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) |
| 2 | Graphics capture | 0 | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md) |
| 3 | HEVC with alpha round trip | 0 | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) |
| 4 | Preview transport | When its stage comes up | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| 5 | Nano Banana 3 API shape | 0 | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| 6 | Reference fidelity | When its stage comes up | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md); the video half in [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| 7 | Vision matting on generated clips | When its stage comes up | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md); the spike also decides the seeded tracker: built there, or not planned |
| 8 | CLI and MCP end to end | When its stage comes up | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) for the image slice, [P1-S14](phase-1-first-slices/P1-S14-video-slice-end-to-end.md) for the video slice |
| 9 | Smooth slow motion | When its stage comes up | [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) |
| 10 | Multicam on proxies | When its stage comes up | [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md) for the sync, [P6-S02](phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) for the grid |
| 11 | Filler words | When its stage comes up | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| 12 | Shared folder | When its stage comes up | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| 13 | Blockout to video | 0 | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md) |
| 14 | Frames in a browser and in the compositor | 0 | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md) |

[P0-S08](phase-0-experiments/P0-S08-findings-and-decisions.md) gathers the findings of the six stage 0 experiments and corrects the ideas documents and this plan.

## 7. Proposals and where they are tested

The ideas documents mark many rows as proposed. The plan builds on them; this table names where each is confirmed or overturned. The questions marked proposed are in section 5 and are not repeated.

| Proposal | From | Confirmed or overturned in |
|---|---|---|
| The mechanism of project kinds: a field that decides views and commands | Project core | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| Content hashes as asset identity | Project core | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) |
| Ticks for time | Project core | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md), [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| `history.jsonl` with every command and its reverse | Project core | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| Jobs and costs as plain files | Project core | [P1-S02](phase-1-first-slices/P1-S02-assets-jobs-costs.md) |
| A lock file and a folder watcher | Project core | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md); [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) with spike 12 |
| Keys in the keychain or the environment | AI providers | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |
| Nano Banana 3 called directly over REST | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Every edit sends the current image; the conversation id only while valid | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| The shape of the masked edit request; the region route for large images | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| The Batch API for queued takes | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| Provider traits with capability and price tables | AI providers | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md) |
| Prompt assembly as one stored step | AI providers | [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Decode and encode through the `objc2` framework crates | Media engine | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md), [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| The compositor on `wgpu` | Media engine | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md), [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| `ffmpeg` and `ffprobe` as helper programs | Media engine | [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Convert on import to one working format | Media engine | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md), [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md) |
| Standard dynamic range, 8-bit, premultiplied alpha | Media engine | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md); not lifted: HDR is not planned (section 12), and HDR footage is converted on import in [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) |
| A memory frame cache for short clips | Media engine | [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md), [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| Golden frames; a GPU on the CI runners | Media engine, project-wide TECH | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md), [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| The form of a frame as CSS declarations; the first property list; refusal of the rest | Frames | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md), [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Starting values that differ from CSS | Frames | [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| Keyframes modelled on the Web Animations API; blending as CSS defines it | Frames | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| A duration written as two entries | Frames | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Layouts as CSS files, worked out once with `taffy`, written as keyframes | Frames | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Handles as web elements that carry the frame's CSS | Frames | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md), [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) |
| Agreement tests against headless Chromium | Frames | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| The staging of frames across stages 1 to 4 | Frames | Followed by [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md), [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Image documents as one JSON file each; clips that point at them | Image editor | [P1-S04](phase-1-first-slices/P1-S04-image-documents.md), [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) |
| "Every documented capability is a command and has a place in the editor" | Image editor | [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) for commands, [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) for the editor |
| "Send frame to image editor" | Image editor | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| Selections turned into mask PNGs; a local click through Apple Vision | Image editor | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| JPEG and WebP as further flat formats | Image editor | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| Large canvases and the raised texture limit | Image editor | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| A scene as a fifth clip kind | Timeline and editing | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) |
| Timeline drawing on a canvas | Timeline and editing | [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) |
| Blend formulas, the colour pass, transitions as shaders, the time map | Timeline and editing | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md), [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| Pitch-preserving time stretch | Timeline and editing | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) |
| Pen paths with `lyon`; clip as mask | Timeline and editing | [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md) |
| The gl-transitions collection through `naga` | Timeline and editing | [P5-S03](phase-5-deeper-editing/P5-S03-more-transitions.md) |
| Sync by cross-correlation; the grid from proxies | Timeline and editing | [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md), [P6-S02](phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) |
| Proxies and streamed decode for long footage | Timeline and editing | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) |
| Storage of elements and references; out-of-date marking by hashes | References and elements | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Detection by plain name matching | References and elements | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Keying as a WGSL shader | Transparency | [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md) |
| Matting through `objc2-vision` or the `apple-vision` crate | Transparency | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| Headless Chromium for capture, downloaded at a pinned version | Graphics | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md), [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md) |
| The virtual clock | Graphics | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md), [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| Baking to the cache; capture at the page's own size | Graphics | [P1-S13](phase-1-first-slices/P1-S13-graphics-over-time.md) |
| Copies of fetched files; blocking of local addresses | Graphics | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| Stable ids, text editing through an XML library, lines as `<tspan>` | Graphics | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |
| The brand handed over as CSS custom properties; the set of snippets | Graphics | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| A sandboxed frame for the live view; the code editor | Graphics | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| The scene folder; marking by the Blender file's hash | 3D scenes | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| The scene commands | 3D scenes | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) to [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| The grey override script; 720p previews | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Shots; pictures for agents; "Open in Blender" with the folder watcher | 3D scenes | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Dressing as a Nano Banana 3 edit that keeps composition and poses | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| The motion reference as one mechanism for scenes, footage and graphics | 3D scenes | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| The scene view without a 3D viewport | 3D scenes | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| The speech track linked to its audio, not a clip kind | Speech and audio | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| Transcripts as JSON; cutting by text as ordinary commands | Speech and audio | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md), [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md) |
| Captions as SVG graphics with timings as parameters | Speech and audio | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| The mixer, resampling, `cpal`, peak files | Speech and audio | [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| `clap`, `--json`, stable error codes | CLI and MCP | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| `rmcp`, stdio, Streamable HTTP with its access control | CLI and MCP | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md), [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| The setup command and the MCP Bundle | CLI and MCP | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| The batch command | CLI and MCP | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) |
| The CLI inside the app bundle | CLI and MCP | [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| macOS 14 and Apple silicon as the minimum | Desktop app | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| The UI stack | Desktop app | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| The preview on a canvas over a Tauri channel | Desktop app | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) with spike 4; a native Metal layer only if the spike fails, as an extra sprint before [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| The tab details; the window of the image editor | Desktop app | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| Bundling, signing, the updater, one window per project | Desktop app | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Continuous integration on macOS runners | Project-wide TECH | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) |

## 8. Ideas to test

Rows the ideas documents mark as an idea to test, not as a proposal.

| Idea | From | Sprint |
|---|---|---|
| Pick the key colour per layer: the colour furthest from the layer's own | Transparency | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md), [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md) |
| Use the PNG layer as a head start: seed a tracker with the first-frame cut-out | Transparency | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) with spike 7; not planned if the spike finds no gain |
| A quality gate after keying: did the background stay solid? | Transparency | [P1-S12](phase-1-first-slices/P1-S12-colour-keying.md) |
| Layers tagged with their elements, so a changed product marks only the layers that show it | References and elements | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| Objects in a scene tagged with elements, each with a flat colour, so the prompt can say who is who | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Widening a background for another format | Timeline and editing | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Restyling a text SVG template and keeping its text editable | Graphics | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) |

## 9. Facts to re-verify

Every "facts to re-verify" list of the ideas documents, with the sprint that checks the fact before building on it.

| Fact | From | Checked in |
|---|---|---|
| Nano Banana 3: prices per size, batch at half; what a layer split costs | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Nano Banana 3: settings per request; the list of aspect ratios; whether 4K and 8K are generated directly | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Nano Banana 3: editing over turns, by marked-up copy, inside a mask; mask format; the 512 and 2K limits | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Nano Banana 3: the split gives 3 to 6 layers with a filled-in bottom layer; no setting for number or names; splitting again | AI providers, image editor | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Nano Banana 3: cut-outs of one, several or marked objects | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Nano Banana 3: `svg_layering` takes text only, one turn, no search; only on the direct API | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Nano Banana 3: `upscale` takes no prompt; 8K needs a 2K input; whether transparency survives | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| Nano Banana 3: how long a conversation is kept | Image editor | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| Nano Banana 3: up to 14 reference images; how well one or two characters hold; references ignored | AI providers, references and elements | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) with spike 6 |
| Nano Banana 3: every output carries SynthID and C2PA | AI providers | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md), [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| Higgsfield: host names, request format, billing, the API catalog | AI providers | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md), [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md) |
| Higgsfield: the prices of the shortlisted models, which sources contradict | AI providers | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md), [P1-S11](phase-1-first-slices/P1-S11-higgsfield-and-animate.md) |
| Higgsfield: which models accept a start and an end frame | AI providers, timeline and editing | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md); checked again and used in [P7-S02](phase-7-ai-first-editing/P7-S02-generated-transitions.md) |
| That DoP is the model built around camera-move presets | AI providers | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) |
| Higgsfield: transparent video through the API | Transparency | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) |
| Higgsfield: "Soul ID" and reference "Elements" through the API | References and elements | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md), [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md) |
| Higgsfield: models that take a reference video; limits on its length and size; how a file reaches the API | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md) |
| Seedance 2.5 and Kling 3.0 Motion Control as described by other providers | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| That blocking in grey is followed: camera path, layout and timing; mirrored results; too much detail | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md) |
| That most video models deliver 24 frames per second | Media engine | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) |
| That −14 LUFS is the level the large platforms play at | Media engine | [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) |
| The IPTC digital-source-type values and which platforms read them | Media engine | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| The `ebur128` crate | Media engine | [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md) |
| The `c2pa` crate | Media engine | Not checked: signed content credentials are not planned (section 12) |
| Whether GitHub's macOS runners offer a GPU that `wgpu` can use | Media engine, project-wide TECH | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) |
| `object-view-box`: Chromium only | Frames | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md), [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| `taffy` and named grid areas | Frames | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| How Remotion and HyperFrames handle video in a page; HTML-in-Canvas; the Replit write-up | Frames | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md), and only if the answer to Q35 turns |
| `cssparser` and `lightningcss` | Frames | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md), [P1-S05](phase-1-first-slices/P1-S05-compositor-and-frames.md) |
| The CSS `linear()` easing as a way to write springs | Frames | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| Which browser engine plays HEVC with alpha and which VP9 with alpha | Frames | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md); matters again in [P9-S01](phase-9-windows-and-linux/P9-S01-portability-and-working-format.md) and [P9-S04](phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md) |
| That `wgpu` limits textures to 8192 pixels per side by default | Image editor | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| VTFrameProcessor frame-rate conversion from macOS 15.4, called from Rust | Timeline and editing | [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) with spike 9 |
| The gl-transitions licence; how well `naga` translates its GLSL | Timeline and editing | [P5-S03](phase-5-deeper-editing/P5-S03-more-transitions.md) |
| Whether Signalsmith Stretch has usable Rust bindings | Timeline and editing | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) |
| Apple Vision foreground instance masks: macOS 14, fixed mask resolution | Transparency | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| Remotion's licence and whether it may be redistributed; GSAP's licence | Graphics | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md); Remotion is not checked again: its compositions are not planned (section 12) |
| WebKit snapshots on a transparent background and their gaps | Graphics | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md) |
| `chromiumoxide`, Chromium's virtual-time controls, `chrome-headless-shell` as a separate download | Graphics | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md) |
| That an iframe in the Tauri webview has no access to app APIs | Graphics | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Blender: versions; its own MCP server; Higgsfield's plug-in | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Blender: command-line options, import formats, whether the fast renderers work in the background | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Blender's licence: scripts under the GPL; software that only starts it can be licensed freely | 3D scenes | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md), [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md); confirmed before release in [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| The CC0 mannequin and its rig; no movement library checked | 3D scenes | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md); movements and their licences in [P7-S04](phase-7-ai-first-editing/P7-S04-puppets-that-move.md) |
| That three.js plays glTF files with rigged characters | 3D scenes | Not checked: the look-around view is not planned (section 12) |
| Speech to text: word timestamps only in `verbose_json`; Whisper drops fillers; Scribe keeps them | Speech and audio | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) with spike 11 |
| CrisperWhisper and its licence | Speech and audio | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md); not checked again: speech on the machine is not planned (section 12) |
| `rmcp` and its Streamable HTTP feature served through `axum` | CLI and MCP | [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md), [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| MCP Bundles for Claude Desktop | CLI and MCP | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| Tauri 2 as the current stable line | Desktop app | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) |
| Raw-byte payloads over Tauri channels; a local WebSocket as the fallback | Desktop app | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md) with spike 4 |

## 10. Example flows

Each example flow of the ideas documents, with the sprint after which it can be done from the command line and the sprint after which it can be done by hand. All of them are done once by hand on the release build in [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md).

| Flow | From | By commands | By hand |
|---|---|---|---|
| The image slice | Project-wide IDEA | [P1-S06](phase-1-first-slices/P1-S06-vector-layer-and-export.md); through MCP [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| The video slice | Project-wide IDEA | [P1-S14](phase-1-first-slices/P1-S14-video-slice-end-to-end.md) | [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| The directed slice | Project-wide IDEA | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Poster | Image editor | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md); agent task in [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Fixing an image from the timeline | Image editor | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) | [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| Product ad, 9:16 | Timeline and editing | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md); agent task in [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) | [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| Series with a recurring character | References and elements | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md); agent task in [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Directed shot | 3D scenes | [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md); agent task in [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Grey cut first | 3D scenes | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md) | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Talking-head video | Speech and audio | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md); agent task in [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| Explainer | Graphics | [P4-S06](phase-4-speech-and-footage/P4-S06-green-screen-uploads.md); agent task in [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) | [P4-S06](phase-4-speech-and-footage/P4-S06-green-screen-uploads.md) |
| Screen recording with camera | Frames and layout | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| Before and after | Frames and layout | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |

## 11. Project-wide decisions

| Decision | From | Sprint |
|---|---|---|
| Name: Bananas Studio; a trademark check before the first public release | IDEA, sections 3 and 8 | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md), [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| An open source desktop project, no business model | IDEA, section 3 | No sprint; hosted credits were dropped, see section 13 |
| Audience and first-class outputs | IDEA, section 3 | Carried by the example flows, section 10 |
| Hand-editable throughout | IDEA, section 3 | Phase 3 |
| macOS first, the core kept portable | IDEA, section 3 | Traits in [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), [P1-S09](phase-1-first-slices/P1-S09-video-in-the-engine.md), [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md); the other platforms in [P9-S01](phase-9-windows-and-linux/P9-S01-portability-and-working-format.md) to [P9-S04](phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md) |
| The first version is stages 1 to 4, the image side first within each stage | IDEA, section 7 | Phases 1 to 4; the image side first in each phase overview |
| A release for image projects alone is possible | IDEA, section 7 | [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Licence: MIT or Apache 2.0; every shipped component fits it | IDEA, section 8; TECH, section 3 | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md); the licence check runs in every release sprint |
| Contributions with a sign-off line; contributor guide and code of conduct | TECH, section 3 | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) |
| Releases on GitHub as signed and notarised macOS builds; semantic version numbers | TECH, section 3 | [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md), [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| The CLI through a Homebrew tap | TECH, section 3 | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| No telemetry, no account, no server of ours | IDEA, section 8 | Held to throughout; stated in [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md); checked at each release |
| `PRIVACY.md` states what each command sends to which provider | TECH, section 3 | Started in [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md); kept by rule 3 of the plan; complete in [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| A read of the providers' terms before the first public release; no provider logos | IDEA, section 8 | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md), [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| The project file carries a format version; older projects are upgraded | IDEA, section 8 | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md), [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) |
| Continuous integration: build, unit tests, golden frames | TECH, section 3 | [P0-S01](phase-0-experiments/P0-S01-repository-foundation.md) |
| Tension: audience against setup | IDEA, section 6 | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Tension: scope | IDEA, section 6 | The cut into phases, and the three release points |

## 12. What became of the "later" items

Everything the ideas documents mark as "later" or as not in the first version. Decided 2026-12-11, delegated on request: an item is either planned, in a phase with an order, or not planned. Nothing is kept in between. The reasons for each line of the selection are in the [plan overview](README.md#what-became-of-the-later-items).

**Has a stage in the build order of IDEA.md**

| Item | From | Sprint |
|---|---|---|
| Speed ramps, smooth slow motion | Timeline and editing | [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) |
| Curves and LUT files | Timeline and editing | [P5-S02](phase-5-deeper-editing/P5-S02-curves-and-luts.md) |
| The gl-transitions collection; wipe, push, zoom | Timeline and editing | [P5-S03](phase-5-deeper-editing/P5-S03-more-transitions.md) |
| Pen masks; clip as mask | Timeline and editing | [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md) |
| Multicam | Timeline and editing | [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md), [P6-S02](phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) |
| Effects beyond keying | Timeline and editing | [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md) |

**Planned by this plan, in phases 7 to 9**

| Item | From | Sprint |
|---|---|---|
| AI-first idea: colour matched between clips automatically | Timeline and editing | [P7-S01](phase-7-ai-first-editing/P7-S01-colour-matching.md) |
| AI-first idea: a generated transition | Timeline and editing | [P7-S02](phase-7-ai-first-editing/P7-S02-generated-transitions.md) |
| AI-first idea: an agent picks the multicam angle | Timeline and editing | [P7-S03](phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md) |
| Puppet movement generated from text or taken from footage; a movement library | 3D scenes | [P7-S04](phase-7-ai-first-editing/P7-S04-puppets-that-move.md) |
| Further frame properties: `border`, `box-shadow`, `background-color` | Frames | [P8-S01](phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md) |
| More of the product in the same language: shadows as `box-shadow` | Frames | [P8-S01](phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md) |
| Frames inside frames: groups | Frames | [P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md) |
| Follow the subject | Frames | [P8-S03](phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md) |
| Roll, slip and slide edits | Timeline and editing, desktop app | [P8-S04](phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md) |
| Equaliser, compressor, noise removal | Speech and audio | [P8-S05](phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) |
| Smarter upscaling and smooth frame-rate conversion | Media engine, timeline and editing | [P8-S06](phase-8-rounding-out-the-editor/P8-S06-upscaling-and-frame-rate-conversion.md) |
| Windows and Linux | Project-wide TECH | [P9-S01](phase-9-windows-and-linux/P9-S01-portability-and-working-format.md), [P9-S02](phase-9-windows-and-linux/P9-S02-video-engine-on-linux-and-windows.md), [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md), [P9-S04](phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md) |
| Matting on Windows and Linux with an ONNX model | Transparency | [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md) |

**Not planned**

| Item | From | In short | Where the plan says so |
|---|---|---|---|
| Further frame properties: `filter`, `clip-path` | Frames | A second way to reach colour, effects and masks | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P8-S01](phase-8-rounding-out-the-editor/P8-S01-borders-shadows-backgrounds.md) |
| More of the product in the same language: effects and colour as `filter`, shape masks as `clip-path` | Frames | The same | [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md), [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md) |
| Graphics that read frames | Frames | Groups cover the name tag | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md), [P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md) |
| A sequence as a web page | Frames | None of the outputs the product is for | Plan overview |
| Nested sequences | Timeline and editing | Multicam clips, image documents as clips and groups cover its uses | [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md), [P8-S02](phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md), [P8-S04](phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md) |
| Depth-driven motion | Timeline and editing, image editor | No documented API for depth | Plan overview |
| HDR | Media engine | Outputs and generated material are standard dynamic range; HDR footage is converted on import | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md), [P5-S02](phase-5-deeper-editing/P5-S02-curves-and-luts.md), [P8-S06](phase-8-rounding-out-the-editor/P8-S06-upscaling-and-frame-rate-conversion.md) |
| Hand-off to other editors: OpenTimelineIO or Final Cut XML | Media engine | Carries the cuts and none of the rest; finished clips are handed over as files | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md), [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| Signed content credentials | Media engine | Needs a certificate that an open-source program cannot carry; exports are labelled in metadata | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| Hosted matting: a matting provider's API, called with the person's own key | Transparency | Costs money and sends footage away for what the machine does | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), [P4-S06](phase-4-speech-and-footage/P4-S06-green-screen-uploads.md), [P9-S03](phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md) |
| Tracking a subject from the first frame | Transparency | Decided by spike 7: built in [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) or not at all | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| Native RGBA generation | Transparency | Nothing to build until a provider offers it | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| Remotion compositions as a graphics source | Graphics | A Remotion render can be imported as a video file | [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md), [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| A look-around view of a scene in the app | 3D scenes | The grey video and "Open in Blender" cover it | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md), [P7-S04](phase-7-ai-first-editing/P7-S04-puppets-that-move.md) |
| Depth and outline passes from a scene | 3D scenes | No shortlisted model is documented to take them | [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| Props generated as 3D models from an image | 3D scenes | Needs a fourth kind of provider; a grey box directs a shot | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) |
| Speech on the machine | Speech and audio | The usual local model drops filler words; the other's licence is unchecked | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md), [P8-S05](phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) |
| A native Metal layer for the preview | Desktop app | Only the fallback of spike 4 | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md), [P9-S04](phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md) |
| Hosted credits | AI providers | Decided against on 2026-12-11 | Section 13 |

## 13. Decided against, or left without a decision

These have no sprint, on purpose. They are listed so that their absence is not read as a gap.

**Left without a decision** in [IDEA.md](../../IDEA.md), section 8. None of the four is planned. Each needs a decision by the user before it can be, and the table says what that decision is about.

| Item | What stands in for it | What a decision would have to settle |
|---|---|---|
| Recording from screen, camera or microphone | Recordings are imported ([P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md)) and arranged by layouts ([P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md)) | Whether the product captures at all. If so: the system permissions, a recorder in the app, and keeping camera, screen and sound in step |
| Third-party providers and plug-ins | Providers sit behind three traits ([P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md)) | How code from outside is loaded, what it may do, and who answers for what it costs and where it sends data |
| Several people working on one project | A project is a folder and can be packed ([P2-S15](phase-2-generation-toolset/P2-S15-project-care.md)) | Whether a project is shared through a synced folder or a repository, and what happens to `history.jsonl` when two people change it at once |
| Translated captions | Captions in the spoken language, and subtitle files ([P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md)) | Who translates. The product has no language model of its own, by decision, so it would be an agent that rewrites the caption text, or one more kind of provider |

**Not planned yet** in the Nano Banana 3 checklist, and not planned here:

| Capability | Why | What would change it |
|---|---|---|
| Reading depth, surfaces and object outlines | Advertised without API details | Documentation. It would first get a call in the capability table of [P1-S03](phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md), and depth-driven motion (section 12) could then be looked at again |
| Taking video as input | What the model does with video was not described | The same |

**Decided against** in the ideas documents:

| Not built | Decided in |
|---|---|
| A built-in chat or a language model of the product's own | CLI and MCP |
| A separate text tool | Graphics |
| PSD export | Image editor, Q12 |
| Brushes, retouching tools and filters in the image editor | Image editor, Q27 (proposed) |
| A still as a timeline one frame long | Image editor |
| Typed tracks | Timeline and editing, Q3 |
| Generated voiceover, music and sound effects | Speech and audio, Q5 |
| A shared reference library across projects | References and elements, Q17 |
| Automatic regeneration after a reference change | References and elements, Q15 |
| A 3D editor or a 3D renderer of the product's own | 3D scenes, Q29 |
| Shipping Blender with the product | 3D scenes, Q34 (proposed) |
| Shipping GSAP or Remotion | Graphics |
| Graphics limited to declarative code | Graphics, Q6 |
| Multicam by timecode; more than four angles | Timeline and editing, Q19 |
| Telemetry, an account, a server of ours | Project-wide IDEA |
| Hosted credits, or any backend of ours between the person and the providers | AI providers, decided 2026-12-11: bring your own keys, used locally through the CLI, the MCP server and the app |
| A business model | Project-wide IDEA, Q13 |
| The Mac App Store | Desktop app |
| SQLite for jobs and costs | Project core |
| The app driving the CLI as a separate process | Desktop app |
| GStreamer, AVFoundation's composition engine, everything in the webview | Media engine |
| Property names of our own for frames | Frames |

## 14. The build order, stage by stage

The rows of the build order in [IDEA.md](../../IDEA.md), section 7, item by item.

| Stage | Item | Sprint |
|---|---|---|
| 0 | Nano Banana 3 API shape | [P0-S02](phase-0-experiments/P0-S02-spike-nano-banana-api.md) |
| 0 | Key-colour video | [P0-S05](phase-0-experiments/P0-S05-spike-key-colour-video.md) |
| 0 | Graphics capture | [P0-S04](phase-0-experiments/P0-S04-spike-graphics-capture.md) |
| 0 | Transparent video round trip | [P0-S03](phase-0-experiments/P0-S03-spike-hevc-alpha-round-trip.md) |
| 0 | Blockout to video | [P0-S07](phase-0-experiments/P0-S07-spike-blockout-to-video.md) |
| 0 | Frames drawn by a browser and by the compositor | [P0-S06](phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md) |
| 1 | The image slice | [P1-S01](phase-1-first-slices/P1-S01-core-skeleton.md) to [P1-S07](phase-1-first-slices/P1-S07-mcp-server.md) |
| 1 | The video slice | [P1-S08](phase-1-first-slices/P1-S08-video-project-model.md) to [P1-S14](phase-1-first-slices/P1-S14-video-slice-end-to-end.md) |
| 2 | The rest of what Nano Banana 3 offers | [P2-S02](phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md), [P2-S03](phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) |
| 2 | 3D scenes and directed video | [P2-S12](phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md), [P2-S13](phase-2-generation-toolset/P2-S13-scenes-on-the-timeline.md), [P2-S14](phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) |
| 2 | References and elements | [P2-S04](phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| 2 | Takes | [P2-S01](phase-2-generation-toolset/P2-S01-takes.md) |
| 2 | Keyframes on frames | [P2-S08](phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) |
| 2 | Brand kit, snippets and text templates | [P2-S05](phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md), [P2-S06](phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) |
| 2 | Subject cut-out | [P2-S10](phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| 2 | Sequences per format | [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) |
| 2 | Image export | [P2-S07](phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) |
| 2 | Guide and skill pack | [P2-S16](phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) |
| 2 | Setup commands, sample project | [P2-S17](phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| 2 | Not named in the build order, placed here by this plan: the video generation toolset, video export, project care | [P2-S09](phase-2-generation-toolset/P2-S09-video-generation-toolset.md), [P2-S11](phase-2-generation-toolset/P2-S11-sequences-and-video-export.md), [P2-S15](phase-2-generation-toolset/P2-S15-project-care.md) |
| 3 | Image editor: canvas, layers | [P3-S02](phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md) |
| 3 | Image editor: prompt field, takes, AI buttons | [P3-S03](phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md) |
| 3 | Image editor: selections | [P3-S04](phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| 3 | Image editor: library, text editing in place | [P3-S05](phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| 3 | Video side: tabs | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) |
| 3 | Video side: timeline with snapping, markers and ripple delete | [P3-S08](phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md), [P3-S09](phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) |
| 3 | Video side: preview | [P3-S07](phase-3-desktop-app/P3-S07-playback-engine.md) |
| 3 | Video side: frames with handles and keyframes | [P3-S10](phase-3-desktop-app/P3-S10-frames-in-the-app.md) |
| 3 | Video side: the scene view with "Open in Blender" | [P3-S13](phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| 3 | Video side: the basic editing set | [P3-S11](phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md), [P3-S12](phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) |
| 3 | Not named in the build order, placed here by this plan: the shell, packaging, the export dialog | [P3-S01](phase-3-desktop-app/P3-S01-app-shell.md), [P3-S06](phase-3-desktop-app/P3-S06-packaging-and-image-release.md), [P3-S14](phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| 4 | Import of long recordings | [P4-S01](phase-4-speech-and-footage/P4-S01-long-footage.md) |
| 4 | Speech track | [P4-S03](phase-4-speech-and-footage/P4-S03-speech-track.md) |
| 4 | Cutting by text, filler removal | [P4-S04](phase-4-speech-and-footage/P4-S04-cutting-by-text.md) |
| 4 | Captions | [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| 4 | Audio basics | [P4-S02](phase-4-speech-and-footage/P4-S02-audio-basics.md), [P4-S05](phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| 4 | Green-screen keying of uploads | [P4-S06](phase-4-speech-and-footage/P4-S06-green-screen-uploads.md) |
| 4 | Layouts for camera and screen | [P4-S07](phase-4-speech-and-footage/P4-S07-layouts.md) |
| 4 | Not named in the build order, placed here by this plan: the release of the first version | [P4-S08](phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| 5 | Speed ramps and smooth slow motion | [P5-S01](phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) |
| 5 | Curves and LUT files | [P5-S02](phase-5-deeper-editing/P5-S02-curves-and-luts.md) |
| 5 | More transitions | [P5-S03](phase-5-deeper-editing/P5-S03-more-transitions.md) |
| 5 | Pen masks, one clip as the mask of another | [P5-S04](phase-5-deeper-editing/P5-S04-pen-masks-and-clip-as-mask.md) |
| 6 | Multicam with up to four angles | [P6-S01](phase-6-multicam-and-effects/P6-S01-multicam-sync.md), [P6-S02](phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) |
| 6 | Effects beyond keying | [P6-S03](phase-6-multicam-and-effects/P6-S03-effects.md) |

Phases 7 to 9 are not part of the build order in IDEA.md. They hold what this plan picked from the "later" items, and section 12 lists them sprint by sprint.
