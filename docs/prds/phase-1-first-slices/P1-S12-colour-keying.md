# P1-S12 — Colour keying

> Phase 1 · First slices · Video slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S11](P1-S11-higgsfield-and-animate.md) |
| Needed by | [P1-S14](P1-S14-video-slice-end-to-end.md), [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md), [P4-S06](../phase-4-speech-and-footage/P4-S06-green-screen-uploads.md) |
| Components | [Transparency](../../ideas/transparency/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | M |

## Goal

The video that came back on a solid colour is transparent again, so the animated layer sits in the stack as the still did. Keying is a live effect on the clip and can be adjusted at any time. A check says whether the background stayed solid enough to trust the result.

## Scope

### The keyer

1. A WGSL shader in the compositor removes a key colour from a clip. It runs when the clip is drawn; nothing is baked.
2. Its settings: the key colour, a tolerance, a softness for the edge, and spill removal, which takes the key colour's tint out of the edges of the subject.
3. The settings are stored on the clip. Changing them is an ordinary undoable command, and the next snapshot shows the change.
4. Keying works the same in snapshot, contact sheet and render.

### Commands

5. `key <clip> --auto` reads the key colour from the clip's origin record, where [P1-S11](P1-S11-higgsfield-and-animate.md) wrote it, and sets sensible starting values.
6. `key <clip> --color <colour> [--tolerance] [--softness] [--spill]` sets them by hand.
7. `key <clip> --off` removes the effect.
8. `key <clip> --show` returns the current settings.

### Checking the result

9. `key check <clip>` measures, over the whole clip, how much of the area that should be background stays within the tolerance of the key colour. The area is taken from the still layer the clip was animated from: where the layer was transparent, the video should be the key colour.
10. It answers with one of three results and the numbers behind them: good, borderline, or failed. The threshold comes from [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md).
11. With `--sheet` it also writes a contact sheet of the keyed clip over a checkerboard, so an agent or a person can look.
12. On "failed" the answer names what can be done: regenerate with another model or colour, or cut the subject out by matting once [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) exists.
13. `key --auto` runs the check itself and reports the result with its answer.

## Commands

| Command | Does |
|---|---|
| `key <clip> --auto` | Keys a clip with the colour it was generated on |
| `key <clip> --color <colour> [--tolerance] [--softness] [--spill]` | Keys with settings given by hand |
| `key <clip> --off`, `key <clip> --show` | Remove or read the effect |
| `key check <clip> [--sheet]` | Says whether the background stayed solid |

## Not in this sprint

- Matting without a key colour: [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md).
- Falling back to matting automatically when the check fails: [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md), once both routes exist.
- Uploaded green-screen footage, picking the colour from the picture: [P4-S06](../phase-4-speech-and-footage/P4-S06-green-screen-uploads.md).
- Sliders in the app: [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md).

## Done when

- [ ] A layer animated on its key colour sits transparently over the other layers in a snapshot and in a render.
- [ ] Hard edges are clean, and no key-colour tint is left on the subject.
- [ ] Changing the tolerance changes the next snapshot, and `undo` brings the old picture back.
- [ ] `key check` calls the good clips from [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) good and the bad ones failed.
- [ ] The first video frame of the keyed clip lines up with the still it came from, within what [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) measured.

## Tests

- Golden frames of keyed clips, on the test material kept from [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md).
- Unit tests of the check on made-up clips: a perfectly solid background, a shaded one, a replaced one.
- A test that a keyed clip looks the same in snapshot and render.

## Open points

- **Proposed in the ideas documents, built here:** keying as a live shader, the quality gate.
- **Idea from the ideas documents, not built here:** using the PNG layer as a head start for a tracker. It belongs to matting and is weighed in [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) after spike 7.
- **From [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md):** the threshold of the check and the starting values of `--auto`.

## Risks

- **Soft edges.** Hair, steam and glass are what colour keying is weak at. The check cannot see a bad edge, only a bad background. The contact sheet is the honest answer until matting exists.
