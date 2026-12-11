# P8-S06 — Upscaling and frame-rate conversion

> Phase 8 · Rounding out the editor · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) for the bindings to Apple's frame processing and for in-between frames |
| Needed by | nothing in the plan |
| Components | [Media engine and export](../../ideas/media-engine/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/TECH.md) |
| Size | M |

## Goal

Material that does not match its sequence is made to fit properly. Generated video is often smaller than the sequence it is used in, and footage often has another frame rate. The first version scales the one plainly and repeats or drops video frames for the other. This sprint adds the better form of both, as steps that write a new take.

## Scope

### Upscaling video

1. `asset upscale <asset|clip> --to <size>` makes a larger version of a video. Sizes are given as a height, as a factor, or as `sequence`, which means the size the clip is shown at in its sequence.
2. The work is done on the machine by Apple's frame processing where the system offers it. A check at the start of the sprint records which system versions and which Macs do, how fast it runs, and whether it is better than plain scaling on generated video, on footage and on graphics.
3. Transparency survives. Colour and alpha are processed so that edges stay clean, and a transparent test clip is part of the acceptance.
4. The result is a new take of the asset ([P2-S01](../phase-2-generation-toolset/P2-S01-takes.md)), in the working format, with an origin record that names the source and the method. The earlier take stays, and switching back is one command.
5. Where the machine cannot do it, the command says so and names plain scaling as what happens in the compositor anyway.
6. A video model of a provider is used for upscaling only if the provider the person already has a key for offers it. The check records whether Higgsfield does. If it does, `--by provider` is offered, with an estimate and the spending guard, and the local route stays the default.
7. Still images keep the upscale of Nano Banana 3 ([P2-S02](../phase-2-generation-toolset/P2-S02-nano-banana-generating-and-layers.md)). `asset upscale` on an image points there.

### Converting the frame rate

8. `asset conform <asset|clip> --fps <rate>` makes a version of a video at another frame rate with computed in-between frames, using the same step as the smooth slow motion of [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md).
9. `--fps sequence` takes the rate of the sequence the clip is in.
10. The result is a new take, as for upscaling.
11. Rates that divide evenly, such as 60 to 30, need no computed pictures. The command says so and does nothing.
12. Computed in-between frames fail on some material: fast movement across the picture, flicker, cuts inside the clip. Cuts are found first and no picture is computed across one. The check sheet of item 16 is how a person or an agent judges the rest.

### Suggestions

13. `status` ([P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md)), which already lists what needs attention, gains two notes: clips shown larger than their source by more than a set factor, and clips whose rate does not divide into the sequence's. Each note names the command that would help.
14. Nothing is converted without being asked. The notes are notes.

### Jobs and cost

15. Both steps are jobs with progress and can be cancelled. Local work costs no money. The size of the new file is estimated before the job starts, and `--dry-run` reports it.

### Checking

16. `asset compare <take a> <take b> --at <time…> -o <file>` writes a sheet with crops of both at the same places and times, enlarged, so that a difference can be seen and judged.

### In the app

17. "Upscale" and "Match frame rate" in the right-click menu of a video clip and in the library, with the estimate of time and size.
18. The notes of item 13 appear as marks on the clips, with the action in the menu.
19. The list of takes in the inspector ([P3-S09](../phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md)) shows the new take beside the old one, with its size and rate.

### Guide

20. A short section: when upscaling helps and when it does not, and that it comes last, after the clip is chosen and trimmed.

## Commands

| Command | Does |
|---|---|
| `asset upscale <asset\|clip> --to <size> [--by local\|provider]` | A larger version of a video, as a new take |
| `asset conform <asset\|clip> --fps <rate>` | A version at another frame rate with computed in-between frames |
| `asset compare <take a> <take b> --at <time…> -o <file>` | Crops of two takes side by side |

## Not in this sprint

- HDR and wider colour. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items). From [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md) on, HDR footage is converted to standard dynamic range on import.
- Restoring damaged footage: removing compression blocks, grain or shake.
- Upscaling during playback. The step writes a file.

## Done when

- [ ] A 720p generated clip upscaled to 1080p is visibly sharper than plain scaling in the comparison sheet, on at least two of the three kinds of material.
- [ ] A transparent clip keeps clean edges through the upscale.
- [ ] A 24 fps clip conformed to 30 fps shows no doubled pictures in a pan, and nothing is computed across a cut inside it.
- [ ] Each result is a new take, and switching back restores the earlier picture.
- [ ] On a Mac that cannot run the step, the command says so plainly.
- [ ] `status` names the clips that would gain.

## Tests

- Golden frames of an upscaled and a conformed test clip, on a machine that supports the step; the tests are skipped with a note elsewhere.
- A test that the origin record names source and method, and that the take is marked out of date when the source changes.
- A test for the cut detection on a clip with two known cuts.

## Open points

- **Proposed in the ideas documents:** smarter upscaling and smooth frame-rate conversion, after the first version; VTFrameProcessor for in-between frames from macOS 15.4.
- **Proposed by this plan:** both as steps that write a take; the notes in `status`; the comparison sheet; a provider only where the person already has its key.
- **Facts to check first:** which upscaling Apple's frame processing offers, from which macOS version and on which Macs; whether it accepts the sizes of generated video; whether Higgsfield offers a video upscale and at what price.

## Risks

- **No gain on generated video.** Upscalers are built for camera footage and can sharpen the faults of a generated clip. If the check shows no gain on generated material, the command ships for footage and says so, and the note in `status` is limited to footage.
- **Tied to new systems.** The step may need a newer macOS than the product does. It is then absent on older systems with a plain note, as smooth slow motion is.
