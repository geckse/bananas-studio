# Phase 5 — Deeper editing

> Stage 5 of the build order ([IDEA.md](../../../IDEA.md), section 7). All phases and sprints: [plan overview](../README.md).

## Goal

The harder forms of the required editing features. The first version has each of them in its easy form: constant speed, two transitions, four colour controls, two mask shapes. This phase adds speed that changes over a clip and smooth slow motion, curves and LUT files, the rest of the transitions, pen masks, and one clip as the mask of another.

## Sprints

| ID | Sprint | Completes |
|---|---|---|
| [P5-S01](P5-S01-speed-ramps-and-slow-motion.md) | Speed ramps and smooth slow motion | Speed changes |
| [P5-S02](P5-S02-curves-and-luts.md) | Curves and LUT files | Colour correction |
| [P5-S03](P5-S03-more-transitions.md) | More transitions | Transitions |
| [P5-S04](P5-S04-pen-masks-and-clip-as-mask.md) | Pen masks and clip as mask | Masks |

The four sprints do not depend on each other and can be built in any order, or picked one at a time by what is wanted most. Each builds its feature whole: command, compositor, app.

## Before it starts

- Version 1.0 is out, or phase 4 is closed.
- macOS 15.4 or later on the test machine for [P5-S01](P5-S01-speed-ramps-and-slow-motion.md): smooth slow motion uses Apple's frame-rate conversion, which needs it. The minimum system of the product stays macOS 14, and the feature is offered only where it can run.

## Done when

- Every row of the required editing features in [timeline and editing](../../ideas/timeline-and-editing/IDEA.md) is complete, except multicam and effects, which are phase 6.
- Each new feature gives the same picture in preview and export.
- The guide has a section for each.

## Experiments in this phase

| Spike | Experiment | Sprint |
|---|---|---|
| 9 | Smooth slow motion | [P5-S01](P5-S01-speed-ramps-and-slow-motion.md) |

## Release

Each sprint can ship in a minor version by itself. Nothing here changes the project format in a way an older project would notice; new fields are added, and the format version is raised with an upgrade step that does nothing to old files.

## Risks of the phase

- **Borrowed shaders.** The gl-transitions collection is translated from GLSL with `naga`. Its licence and how well the translation works are both from memory and are checked first in [P5-S03](P5-S03-more-transitions.md).
- **A feature for one system version.** Smooth slow motion needs macOS 15.4. The product says so where the feature is offered, and falls back to repeated video frames elsewhere.
