# P9-S03 — Matting and the Apple-only features elsewhere

> Phase 9 · Windows and Linux · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P9-S02](P9-S02-video-engine-on-linux-and-windows.md), with the matting trait of [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| Needed by | [P9-S04](P9-S04-the-app-on-windows-and-linux.md) |
| Components | [Transparency](../../ideas/transparency/TECH.md), [image editor](../../ideas/image-editor/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/TECH.md) |
| Size | L |

## Goal

A subject can be cut out of a clip without a key colour on Linux and on Windows, by a model that runs on the machine. Every other feature that rests on an Apple framework is either given a replacement or is plainly absent there, and the product says which in one place. After this sprint the CLI on Linux and Windows is complete.

## Scope

### Choosing the models

1. Matting on these platforms runs an ONNX model through `ort`, behind the matting trait of [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), as the ideas documents name it.
2. The licence comes first. For every candidate the licence of the code and the licence of the weights are read, and a model is used only if both allow use in a product under MIT or Apache 2.0 and allow the weights to be downloaded by the product. The result is written down per candidate.
3. Two kinds of model are needed, as on macOS: one that separates a person or the main subject from its background across a clip, and one that selects a thing from a click or a box.
4. Candidates are judged on the matting test set of [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md): hair, fast movement, a subject that leaves the picture, a generated clip, and a talking head. Apple Vision's result on the same clips is the reference.
5. If no model with a fitting licence reaches a usable result, matting stays absent on these platforms, the sprint says so, and colour keying remains the route to transparency there. The other parts of the sprint are built all the same.

### Running a model

6. Models are not part of the download. They are fetched on first use or by `doctor --fix`, at a pinned version, with a checksum, into the cache folder of the system. The size is named before the download starts.
7. Inference runs on the processor by default and on the GPU where `ort` offers a route that works on the machine. Both are measured on the reference machines, and the speed is reported as video frames per second in the job's progress.
8. Matting is a job, as on macOS: it can be cancelled, costs no money, and writes its result as a matte in the working format of the platform.
9. Work on a long clip happens in pieces, so that memory stays bounded and a cancelled job leaves nothing half-written.

### What works through it

10. `clip matte` and the subject cut-out of [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), with the same options as on macOS. Options a model cannot honour are refused with the reason.
11. Selecting by a click for agents and in the image editor (`image select` of [P2-S03](../phase-2-generation-toolset/P2-S03-nano-banana-editing-and-batch.md) and [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), and the selections of [P3-S04](../phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md)).
12. Subject masks in the editing set and the subject in front of text ([P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md)).
13. The origin record names the model and its version, so that a result can be marked out of date when the model changes.
14. A project matted on one platform shows the same matte on another, because the matte is a file. Matting it again on another platform may give a different edge; the command says so when the take was made elsewhere.

### The other features on Apple frameworks

15. For each feature below that exists when this sprint starts, a replacement that fits the licence rule is looked for. If one is found and reaches the bar of the feature's own "Done when", it is built behind the same trait. If not, the feature is absent on these platforms.

| Feature | From | On macOS | Elsewhere |
|---|---|---|---|
| Smooth slow motion | [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) | Apple's frame processing | An interpolation model, if one fits; otherwise repeated video frames with a note |
| Follow the subject | [P8-S03](../phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md) | Apple Vision | A face and person detector through `ort` |
| Upscaling and frame-rate conversion | [P8-S06](../phase-8-rounding-out-the-editor/P8-S06-upscaling-and-frame-rate-conversion.md) | Apple's frame processing | Models through `ort`, if they fit; otherwise absent |
| Noise removal | [P8-S05](../phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) | A voice model, or Apple's voice processing | The voice model, which is portable; absent if [P8-S05](../phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) chose Apple's |
| Movement from footage | [P7-S04](../phase-7-ai-first-editing/P7-S04-puppets-that-move.md) | Apple Vision body pose | A pose model through `ort`, if one fits; otherwise absent |

16. A feature that is absent fails with the one error code of [P9-S01](P9-S01-portability-and-working-format.md) and a sentence that names what works in its place.
17. Nothing is replaced by a provider's API without being asked for. A feature that is local and free on a Mac does not start costing money elsewhere.

### Saying what is there

18. `doctor` lists every platform-bound feature with one of three states: available, needs a download, or not available here.
19. The guide gains a table of the same, so that an agent reads once what it can use.
20. The agent test tasks skipped in [P9-S02](P9-S02-video-engine-on-linux-and-windows.md) are run. Each passes, or is recorded as not possible on the platform with the feature it needs.

## Commands

No new commands. `doctor --fix` fetches the models. `doctor` lists the state of each platform-bound feature.

## Not in this sprint

- Matting by a provider's API. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Using the ONNX models on macOS in place of Apple Vision. The Mac keeps its route.
- The app on these platforms: [P9-S04](P9-S04-the-app-on-windows-and-linux.md).

## Done when

- [ ] The licence of code and weights of every model used is recorded, and each fits.
- [ ] A person is cut out of a talking-head clip on Linux and on Windows, and the result is judged usable beside Apple Vision's on the test set, with the report saying where it is worse.
- [ ] A click selects an object in an image on both.
- [ ] A ten-second clip at 1080p is matted in a time that is written down for each reference machine, on processor and on GPU.
- [ ] Every feature in the table is either replaced and passes its own acceptance, or fails with the one error code and a useful sentence.
- [ ] `doctor` and the guide agree with what the commands do.
- [ ] No agent test task is left skipped without a recorded reason.

## Tests

- The matting test set against stored mattes, with a tolerance, on each platform.
- A test per absent feature that the error code and the sentence are right.
- A test that a missing model leads to the download prompt and not to a crash, and that a wrong checksum is refused.

## Open points

- **Proposed in the ideas documents:** matting on Windows and Linux by an ONNX model through `ort`, with the model licences to be checked first.
- **Proposed by this plan:** two kinds of model; models fetched and pinned, not shipped; the table of replacements; no silent move to a paid route.
- **Facts to check first:** the licences of code and weights of the candidate models for video matting, for selection by a click, for frame interpolation, for upscaling and for body pose; which GPU routes `ort` offers on each platform and what they need installed; the licence of ONNX Runtime itself and of what it links.

## Risks

- **Good models with unusable weights.** The best-known matting models are often published for research only. The sprint may end with a weaker model or with none. Colour keying still works everywhere, and the product says plainly what is missing.
- **Slow on the processor.** Matting a long clip without a GPU can take longer than the clip by a large factor. The estimate is shown before the job starts, and the proxy is offered as the input for a draft.
