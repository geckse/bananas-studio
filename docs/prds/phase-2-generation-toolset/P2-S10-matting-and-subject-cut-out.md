# P2-S10 — Matting and subject cut-out

> Phase 2 · Full generation toolset · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S09](P2-S09-video-generation-toolset.md) |
| Needed by | [P3-S04](../phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md), [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md), [P4-S06](../phase-4-speech-and-footage/P4-S06-green-screen-uploads.md), [P8-S03](../phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md), [P9-S03](../phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md) |
| Components | [Transparency](../../ideas/transparency/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/IDEA.md) |
| Size | L |

## Goal

A subject can be cut out of any clip without a key colour, on the machine. The result is a transparent clip that sits directly above the original, which is all that is needed to put a person in front of text. The same model on the machine also gives a selection from a click on a still. The sprint starts with spike 7.

## Scope

### Spike 7: Vision matting on generated clips

1. Run Apple Vision's foreground instance mask and its person segmentation over generated clips and over a filmed clip. Judge the edges and the flicker between video frames.
2. Try seeding a tracker with the first-frame cut-out that Nano Banana 3 gives, and compare with masks worked out per video frame.
3. The report says which of the two Vision requests to use for what, how the fixed mask resolution is scaled to the video frame, and whether the seeded tracker is worth building now. If not, it is not planned: nothing else in the plan builds one.

### Matting

4. Bindings to Apple Vision through `objc2-vision` or the `apple-vision` crate. Foreground instance masks need macOS 14.
5. `matte <clip>` runs the model over every video frame and bakes the result into a new HEVC-with-alpha asset. The original is kept as its parent.
6. `--person` uses person segmentation; the default is the foreground subject. Where a picture holds several subjects, `--pick <n>` chooses, and `matte <clip> --list` shows them numbered on a snapshot.
7. Matting is a job with progress and can be cancelled. It costs no money.
8. Small flicker is smoothed over time, within what spike 7 found safe.

### Cutting a subject out

9. `matte <clip> --above` is the one action the ideas documents describe: it cuts the subject out into a transparent clip directly above the original, with the same start, length and frame, on a new track if the one above is taken.
10. A graphics clip placed on a track between the two then sits behind the subject and in front of the background. The compositor needs no special case: it is plain stacking.
11. For generated images the layer split already delivers background and subject apart, so nothing has to be matted. The guide says so.

### Checking

12. `matte check <clip>` writes a contact sheet of the matted clip over a checkerboard and reports how much the mask changes from one video frame to the next, as a rough measure of flicker.

### The fallback from keying

13. When the key check of [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md) fails, `matte` is now a named way out. `video animate … --key --or-matte` runs it without asking again, since it costs nothing.

### Selections on stills

14. `image select <image> --at <x,y> -o <mask.png>` selects the object at a point, using Vision on the machine. It costs nothing and is what a click in the app will call.
15. `image select <image> --subject` selects the main subject.

### Subject masks

16. A subject mask for a clip or a layer is a matte used as a mask. The baked matte is stored once and can serve both as a cut-out clip and, from [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md), as the mask of an effect or a colour change.

## Commands

| Command | Does |
|---|---|
| `matte <clip> [--person] [--pick <n>] [--above]` | Cuts the subject out into a transparent asset or a clip above |
| `matte <clip> --list` | Shows the subjects found, numbered |
| `matte check <clip>` | A contact sheet and a flicker measure |
| `image select <image> --at <x,y> \| --subject -o <mask>` | A selection from the machine's own model |

## Not in this sprint

- Matting through a provider's API, and models that generate alpha directly. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Matting on Windows and Linux with an ONNX model: [P9-S03](../phase-9-windows-and-linux/P9-S03-matting-and-apple-only-features.md).
- Keying uploaded green-screen footage: [P4-S06](../phase-4-speech-and-footage/P4-S06-green-screen-uploads.md).
- Long footage. Matting a long recording works but takes long; proxies and streamed decoding come in [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md).
- The buttons in the app: [P3-S09](../phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) and [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md).

## Done when

- [ ] The spike 7 report is written.
- [ ] A generated whole-frame clip with a person has the person cut out, and a title placed between the two clips sits behind the person.
- [ ] The matted asset names the original as its parent, and removing the matte brings back the plain clip.
- [ ] `image select --at` on a still returns a mask that a masked edit accepts.
- [ ] A matting job can be cancelled and picked up again.
- [ ] `matte check` tells a steady matte from a flickering one on the test material.

## Tests

- Golden frames of "subject in front of text" on a test clip.
- A test that the matte lines up with the original on every video frame.
- Tests of the flicker measure on made-up mattes.

## Open points

- **Decided:** the Apple path for matting; baked, not live.
- **Proposed in the ideas documents, built here:** the crates; the cut-out as a clip above the original.
- **Spike here:** the seeded tracker.
- **Fact to check in spike 7:** the fixed resolution of Vision's masks and how well they scale.

## Risks

- **Flicker and fine edges.** These are what matting is weak at. The check shows them, smoothing helps a little, and generating on a key colour ([P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md)) stays the better route wherever the material allows it. Matting through a provider's API is not planned; a failed test set here is what would bring it back.
