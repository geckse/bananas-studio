# Phase 7 — AI-first editing

> Comes after stage 6 of the build order ([IDEA.md](../../../IDEA.md), section 7), which ends there. This phase is a planning choice of this plan. All phases and sprints: [plan overview](../README.md).

## Goal

After phase 6 every required editing feature is built in its classic form. The ideas documents put an "AI-first idea" beside each of them: the form that belongs to a product whose material is generated. Two of those are already built by then, smooth slow motion and subject masks. This phase builds the other three, and it closes the one question about directed video that is still fully open: how a puppet moves.

| AI-first idea in the ideas documents | Sprint |
|---|---|
| Match colour between clips automatically, since generated pieces rarely match each other | [P7-S01](P7-S01-colour-matching.md) |
| A generated transition: a video model receives the last frame of one clip and the first frame of the next | [P7-S02](P7-S02-generated-transitions.md) |
| An agent picks the multicam angle, for example by who is speaking | [P7-S03](P7-S03-speakers-and-angle-picking.md) |
| Smooth slow motion with computed in-between frames | Built in [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) |
| Subject masks from matting, with no drawing by hand | Built in [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |

## Why these are in the plan

The ideas documents name generated transitions and automatic colour matching among the things that follow the first version, and they call puppet movement an open risk of a key part of the product. They gave none of them a stage. Decided 2026-12-11 on request: what is essential among the "later" items gets a phase with an order, and the rest is taken out of the plan. The full list of what was kept and what was not is in the [plan overview](../README.md).

## Sprints

| ID | Sprint | Result | Builds on | Size |
|---|---|---|---|---|
| [P7-S01](P7-S01-colour-matching.md) | Colour matching | Clips brought to the colour of a reference clip by one command | [P5-S02](../phase-5-deeper-editing/P5-S02-curves-and-luts.md) | M |
| [P7-S02](P7-S02-generated-transitions.md) | Generated transitions | A generated piece that joins two clips | [P5-S03](../phase-5-deeper-editing/P5-S03-more-transitions.md), [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md) | M |
| [P7-S03](P7-S03-speakers-and-angle-picking.md) | Speakers and angle picking | Who speaks when, and a cut that follows the speaker | [P6-S02](../phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md), [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md) | M |
| [P7-S04](P7-S04-puppets-that-move.md) | Puppets that move | Body movement for puppets, from a library and from acted footage | [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md), [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) | L |

The order is by cost and by how much each rests on things outside the product. [P7-S01](P7-S01-colour-matching.md) runs on the machine and costs nothing. [P7-S02](P7-S02-generated-transitions.md) needs one model capability that is listed but not yet called. [P7-S03](P7-S03-speakers-and-angle-picking.md) needs speaker labels from the speech providers. [P7-S04](P7-S04-puppets-that-move.md) needs movement data with a licence that allows shipping. The four do not depend on each other.

## Before it starts

- Phases 5 and 6 are closed: curves and statistics, the transition model, and multicam are what three of the four sprints stand on.
- [P7-S04](P7-S04-puppets-that-move.md) stands on phase 2 and phase 3 only and can be built earlier if directed video proves to need it.

## Done when

- Two generated clips that visibly differ in colour are brought together by one command, and the settings it wrote can be read and changed.
- A generated piece joins two clips without a visible jump at either end.
- An agent cuts a recording of two speakers on three angles so that the speaker is on screen.
- A puppet walks across a scene by one command, and a directed shot generated from that scene shows a person walking.
- Q33 has an answer in the ideas documents.
- The guide has a recipe for each, and the agent test tasks have grown by the two named in [P7-S03](P7-S03-speakers-and-angle-picking.md) and [P7-S04](P7-S04-puppets-that-move.md).

## Release

Each sprint can ship in a minor version by itself. New fields are added to project files; the format version is raised with an upgrade step that does nothing to old files.

## Risks of the phase

- **Outside dependencies.** A first-and-last-frame mode, speaker labels and movement data are each read from documentation or search results, not tested. Each sprint begins with its check and says what is built if the check fails.
- **Results that cannot be promised.** A generated transition may drift, and a matched clip may still look wrong. Each feature writes something ordinary that a person can change: a clip with takes, correction settings, a cut plan, an animation in a Blender file.
