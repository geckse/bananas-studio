# P8-S03 — Follow the subject

> Phase 8 · Rounding out the editor · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) for the bindings to Apple Vision, [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) for sequences per format, [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) for keyframes, [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md) for frames in the app |
| Needed by | nothing in the plan |
| Components | [Frames and layout](../../ideas/frames/TECH.md), [transparency](../../ideas/transparency/TECH.md) |
| Size | M |

## Goal

When a picture is cropped by `cover`, the crop follows the subject, so that a head is never cut off. A wide recording placed in a vertical sequence keeps the speaker in view by one command. What the command writes is ordinary keyframes.

## Scope

### Finding the subject

1. Apple Vision finds the subject in the video frames of a clip, on the machine: a face, a whole person, or the most prominent thing in the picture. `--subject face|person|object` chooses; the default is the face where one is found, and the person otherwise.
2. With several people in the picture: `--pick <n>` follows one, chosen from a numbered snapshot; `--all` keeps the box around all of them in view as far as the crop allows.
3. Long footage is read from its proxy ([P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md)). The work is a job with progress and costs no money.
4. Where the subject is lost for a moment, the path is carried across the gap. Where it is lost for long, the crop eases back to the middle, and the stretch is reported.

### Writing the crop

5. `frame follow <clip>` writes keyframes for `object-position`, so that the subject stays inside the visible part of the picture while the frame crops with `cover`.
6. `--zoom <factor>` also moves the picture in on the subject, by keyframes for `object-view-box`. Without it the scale is left alone.
7. The path is made calm before it is written:
   - a dead zone, so that small movements of the subject move nothing;
   - smoothing, with its strength as a setting;
   - a top speed, so that the crop never whips across.
8. The path is thinned to as few keyframes as carry it. A person can still move one by hand.
9. The keyframes are ordinary ones, with a label that says where they came from. They can be eased, edited and removed like any others, and nothing is worked out again at playback.
10. `frame follow <clip> --off` removes the labelled keyframes and leaves hand-made ones alone.
11. A clip whose frame does not crop is refused with the reason and the hint to set `object-fit: cover` or to pass `--zoom`.
12. Keyframe times are relative to the clip, by the rule of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md). Trimming a followed clip keeps the path in step with the picture.

### For another format

13. The main use is one recording in several formats ([P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md)): duplicate the 16:9 sequence as 9:16, then `frame follow --sequence <name>`, which follows the subject in every video clip of the sequence that shows a person and crops.
14. The box that must stay in view can be given room: `--margin <percent>` keeps that much space around the subject.

### Checking

15. `frame follow <clip> --check -o <file>` renders a contact sheet along the clip with the crop drawn over the whole picture and the found subject marked, for an agent or a person to judge before the keyframes are kept.

### In the app

16. A "follow subject" button beside the fit controls in the inspector of [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md), with the choice of subject, the smoothing and the margin.
17. While it is selected, the preview can show the whole picture dimmed, with the crop as a window that moves along the path.
18. The keyframes appear on the timeline like any others, as diamonds, and are dragged like any others.

### Guide

19. A recipe for turning a recording into a vertical clip: duplicate the sequence, follow, check the sheet, fix the two places where it went wrong by hand.

## Commands

| Command | Does |
|---|---|
| `frame follow <clip> [--subject] [--pick\|--all] [--zoom] [--smooth] [--margin]` | Keyframes the crop so that the subject stays in view |
| `frame follow --sequence <name>` | The same for every cropped clip that shows a person |
| `frame follow <clip> --check -o <file>` | A contact sheet of the crop along the clip |
| `frame follow <clip> --off` | Removes the followed keyframes |

## Not in this sprint

- Moving a whole element so that it stays on something in another clip. That is tracking, and it is not planned.
- Choosing whom to follow by who is speaking. [P7-S03](../phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md) knows the speakers; joining the two is left until someone asks.
- Other platforms. Phase 9 looks for a replacement for Apple Vision.

## Done when

- [ ] A 16:9 recording of a person walking, placed in a 9:16 sequence with `cover`, keeps the face in view throughout.
- [ ] The crop does not twitch while the person sits still and talks.
- [ ] With two people, `--pick` follows the chosen one and `--all` keeps both in view.
- [ ] A keyframe moved by hand stays where it was put, and `--off` removes only the followed ones.
- [ ] Preview and export show the same crop.
- [ ] A half-hour recording is followed from its proxy without the app freezing.

## Tests

- Unit tests of the path: dead zone, smoothing, top speed and thinning, on made paths.
- Golden frames of a followed crop on test footage, at several moments.
- A test that trimming the clip keeps the keyframes in step.

## Open points

- **Proposed in the ideas documents:** follow the subject by keyframes for `object-position` written from where Apple Vision finds the face, so that `cover` never cuts off a head. Listed under later.
- **Proposed by this plan:** the dead zone, smoothing and top speed; thinning; the zoom through `object-view-box`; the check sheet; following a whole sequence at once.
- **Fact to check first:** which Vision requests give a steady face and body box on macOS 14, and how fast they run on a proxy.

## Risks

- **A crop that draws the eye.** A follow that moves too much is worse than a head near the edge. The defaults are calm on purpose, and the check sheet is part of the recipe.
