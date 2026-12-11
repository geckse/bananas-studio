# Phase 6 — Multicam and effects

> Stage 6 of the build order ([IDEA.md](../../../IDEA.md), section 7). All phases and sprints: [plan overview](../README.md).

## Goal

The last two required editing features. Multicam: up to four recordings of the same moment, lined up by their sound, viewed side by side, cut by switching angle. And effects beyond keying: blur, drop shadow, glow, vignette, grain, sharpen.

After this phase, every feature the ideas documents call required is built.

## Sprints

| ID | Sprint | Completes |
|---|---|---|
| [P6-S01](P6-S01-multicam-sync.md) | Multicam I: groups and sync by sound | Sync without timecode |
| [P6-S02](P6-S02-multicam-viewing-and-cutting.md) | Multicam II: grid view and cutting between angles | Multicam |
| [P6-S03](P6-S03-effects.md) | Effects beyond keying | Effects |

[P6-S02](P6-S02-multicam-viewing-and-cutting.md) builds on [P6-S01](P6-S01-multicam-sync.md). [P6-S03](P6-S03-effects.md) is independent of both and can come first.

## Before it starts

- Version 1.0 is out, or phase 4 is closed. Multicam stands on the long-footage mode of [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md), and on the speech track of [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md) for finding moments.
- Test material for multicam: four recordings of the same moment, each several minutes long, from different devices, started at different times, one of them with poor sound. They are made by hand before [P6-S01](P6-S01-multicam-sync.md) begins.

## Done when

- Four recordings are lined up by sound without any help, and the result is checked against a clap.
- The four angles play side by side without dropped video frames on the test machine, and a person cuts between them while they play.
- Each of the six effects looks the same in preview and export.
- The required rows of the editing table in [timeline and editing](../../ideas/timeline-and-editing/IDEA.md) are all complete.

## Experiments in this phase

| Spike | Experiment | Sprint |
|---|---|---|
| 10 | Multicam on proxies | [P6-S01](P6-S01-multicam-sync.md) for the sync, [P6-S02](P6-S02-multicam-viewing-and-cutting.md) for the grid |

## Risks of the phase

- **Four streams at once.** Decoding four recordings and keeping them in step with the sound is the heaviest thing the playback engine is asked to do. Spike 10 measures it on proxies before the feature is built around it.
- **Sync that fails quietly.** Recordings whose sound is too different, such as a far camera in a loud room, line up wrongly. The product reports how sure it is and lets a person correct the offset by hand.
