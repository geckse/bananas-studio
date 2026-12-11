# P4-S06 — Green-screen keying of uploaded footage

> Phase 4 · Speech and own footage · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S01](P4-S01-long-footage.md), and [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md), [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md), [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) for the keyer and matting |
| Needed by | [P4-S08](P4-S08-first-version-release.md) |
| Components | [Transparency](../../ideas/transparency/IDEA.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | M |

## Goal

A person who filmed themselves in front of a green screen is placed over a generated background. The keyer has existed since phase 1 for generated layers on a perfectly solid colour. Filmed footage is harder: the green is uneven, lit and shadowed, it spills onto skin and hair, and the clip runs for minutes. This sprint makes the keyer good enough for that.

## Scope

### Finding the colour

1. `key <clip> --auto` on an uploaded clip has no origin record to read the colour from. It samples the edges of the picture over several moments of the clip and picks the dominant colour there.
2. `key <clip> --pick <x,y> [--at <time>]` takes the colour from a point of the picture. In the app this is the picker in the preview.
3. Any colour can be keyed, not only green: blue screens work the same way.

### A keyer for uneven screens

4. The key works on colour difference in a space where lighting changes matter less than hue changes, so a screen that is brighter on one side keys evenly.
5. Two thresholds in place of one tolerance: what is certainly background, and what is certainly subject. Between them the edge is soft.
6. Spill removal that takes the green tint out of skin, hair and light clothes without greying them.
7. An edge control that pulls the matte in or lets it out by a fraction of a pixel, and a small blur for the matte alone.
8. The settings stay live and adjustable, as decided: keying is cheap, so it is a clip effect with sliders, and nothing is baked.
9. On long clips the preview keys the proxy; the export keys the full-quality file with the same settings.

### What a key cannot remove

10. A garbage mask: a rectangle or ellipse mask ([P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md)) that cuts away lamp stands and the edges of the cloth, used together with the key.
11. Where the screen is too uneven for one colour, a second key can be added on the same clip for the second shade.
12. Where the key fails on hair or fine edges, matting ([P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md)) is the other route. "Key, then matte the rest" is not combined by the product; the person picks one per clip.

### Checking

13. `key check <clip>` works on uploads: it reports how even the screen is, and shows a contact sheet of the keyed clip over a checkerboard and over the chosen background.
14. A view of the matte alone, black and white, to see holes in the subject and noise in the background.

### Footage shot without a screen

15. For footage with no screen at all, matting is the route, as built in [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md). On long clips it runs as a background job from the full-quality file, with progress, and can be cancelled and picked up again.

### In the app

16. The keying section of the inspector ([P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md)) gains the two thresholds, the edge controls and the second key.
17. "Key out background" in the right-click menu of an uploaded clip runs `--auto` and opens the section.
18. A switch shows the result, the matte, or the original.

### The explainer flow

19. A script runs the flow against recorded answers: a title card, lower thirds and illustrations on the graphics track, generated b-roll, a person filmed on green keyed and placed over a generated background, exported.

## Commands

| Command | Does |
|---|---|
| `key <clip> --auto` | Now also finds the screen colour of an upload |
| `key <clip> --pick <x,y> [--at <time>]` | Takes the key colour from the picture |
| `key <clip> [--low] [--high] [--spill] [--edge] [--matte-blur]` | The settings for filmed footage |
| `key <clip> --add` | A second key on the same clip |
| `key check <clip>` | Now also reports how even the screen is |

## Not in this sprint

- Matting through a provider's API. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Light wrap, where the background's light spills onto the subject's edge. Not asked for and not planned; it would be one more effect in the list of [P6-S03](../phase-6-multicam-and-effects/P6-S03-effects.md).
- Relighting a subject to fit a background. Not planned.

## Done when

- [ ] The test recording of a person on green is keyed with `--auto` and two small corrections, and sits cleanly over a generated background.
- [ ] No green is left on skin or hair, and skin tones are unchanged.
- [ ] A screen lit unevenly from one side keys evenly.
- [ ] A lamp stand at the edge is cut away with a garbage mask.
- [ ] The keyed half-hour clip plays from its proxy, and the export keys the full-quality file.
- [ ] The same settings give the same picture in preview and export.
- [ ] The explainer flow script passes, and the flow has been done by hand.

## Tests

- Golden frames of keyed test footage, including close-ups of hair.
- A test that the keyer's result on a perfectly solid colour is unchanged from [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md).
- The explainer flow as an end-to-end test.

## Open points

- **Decided:** colour keying, done on the machine. **Built in stage 4** as the ideas documents say: keying of uploaded green-screen footage.
- **Proposed in the ideas documents, built here:** key colour, tolerance, softness and spill removal as a live shader. This sprint refines the tolerance into two thresholds and adds edge controls.
- **To settle here:** whether the refined keyer replaces the simple one of [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md) for generated layers too, or sits beside it. Proposed: one keyer, with the simple settings as a preset.

## Risks

- **Bad footage.** A wrinkled, badly lit cloth cannot be keyed cleanly by any keyer. The check says how even the screen is, and matting is the way out.
