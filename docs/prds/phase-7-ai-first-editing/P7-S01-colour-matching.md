# P7-S01 — Colour matching

> Phase 7 · AI-first editing · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md), and [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) for the colour pass |
| Needed by | nothing in the plan |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/IDEA.md) |
| Size | M |

## Goal

Generated pieces rarely match each other. One command brings clips to the colour of a reference clip. What it writes is an ordinary colour correction, so the result can be read, changed and undone like any other.

## Scope

### Measuring

1. A clip is measured over several of its video frames, spread across its length, with the statistics of [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md): the range of brightness, the average colour in the dark, middle and bright parts, and the saturation.
2. Only what is seen counts: a clip is measured after its own keying and masks, and transparent pixels are left out. A cut-out subject is measured as the subject alone.
3. `--within <mask>` limits the measuring to a part of the picture, on the reference, on the target, or on both. `--within subject` uses the subject mask of [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md).
4. `--at <time>` measures one moment in place of the whole clip, for clips whose light changes.

### Matching

5. `colour match <target…> --to <reference>` works out a correction for each target and writes it into the target's ordinary colour settings: exposure, contrast, saturation, white balance, and a curve per channel where the four controls are not enough.
6. Nothing hidden is stored. `colour show` reads back what was written, and every value can be changed afterwards with the commands of [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) and [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md).
7. A correction the target already has is taken into account: the command works out what the clip needs from its uncorrected picture and replaces the old settings. Undo brings them back.
8. `--strength <0..1>` sets how far the match goes. `--only exposure,white-balance,…` limits which controls it may use.
9. A LUT on the target is left alone. It is a look laid on top, and the match is made beneath it.
10. `--dry-run` reports the measured numbers of both sides and the settings that would be written.

### What can be a reference

11. A clip, a still or any asset of the project.
12. An element of the kind "look" ([P2-S04](../phase-2-generation-toolset/P2-S04-references-and-elements.md)): its primary reference picture is the reference. The look that feeds the prompts then also pulls stray results back towards it.
13. A layer of an image document. Matching works on layers as it does on clips, because the colour pass is shared: a layer generated apart can be brought to its background.

### Many at once

14. Targets can be several clips, a track, or `--sequence`, which matches every visual clip of a sequence to the reference.
15. Graphics clips are skipped unless named. Their colours are set on purpose, by the brand.
16. The work runs on the machine and costs no money. Above a number of clips it is a job with progress.

### Checking

17. The command returns, per target, how far apart the two were before and after, as numbers.
18. `colour match --check <target> --to <reference> -o <file>` renders the reference, the target before and the target after side by side in one picture, for an agent or a person to judge.

### In the app

19. "Match colour to…" in the inspector's colour section and in a clip's right-click menu. The reference is picked by clicking a clip on the timeline or an entry in the library.
20. The before-and-after split of [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md) shows the result, with the strength as a slider.
21. Several clips selected are matched in one step, as one undo step.

### Guide

22. A recipe for agents: match, then look at the check picture; match on the subject when the backgrounds differ on purpose; never match a product whose colour must be exact, and correct the others towards it instead.

## Commands

| Command | Does |
|---|---|
| `colour match <target…> --to <clip\|asset\|element\|layer> [--strength] [--only] [--within] [--at]` | Brings targets to the colour of a reference |
| `colour match --track <track> \| --sequence --to <reference>` | The same for many clips |
| `colour match --check <target> --to <reference> -o <file>` | Reference, before and after in one picture |

## Not in this sprint

- Matching through a model. The match is arithmetic on measured numbers.
- Matching grain, sharpness or lighting direction. Colour only.
- A continuous match that changes over a clip's length. One correction per clip.

## Done when

- [ ] Two generated clips that visibly differ in colour are brought together by one command, by eye and by the returned numbers.
- [ ] The settings it wrote can be read with `colour show` and changed by hand.
- [ ] At half strength the result lies between the two.
- [ ] A cut-out subject is matched from its visible pixels only.
- [ ] Matching a clip to itself writes nothing.
- [ ] Matching to a look element moves three stray images towards the look.
- [ ] Undo restores the settings a clip had before.
- [ ] Preview and export show the same result, which follows from the settings being ordinary ones.

## Tests

- Unit tests of the measuring and the solve on made pictures: a known colour cast and a known exposure shift are found and removed.
- Golden frames before and after on fixed material.
- A test with a transparent clip whose hidden pixels have a strong colour.

## Open points

- **Proposed in the ideas documents:** matching colour between clips automatically, as the AI-first idea beside colour correction. It was not checked against anything; it needs no provider.
- **Proposed by this plan:** the match written as ordinary settings; look elements and layers as references; the check picture.

## Risks

- **Matching numbers is not matching a look.** A shot of a red wall and a shot of a green field should not be given the same average colour. `--within` and the strength are the tools, the guide says to match on what the shots share, and the check picture shows when it went wrong.
