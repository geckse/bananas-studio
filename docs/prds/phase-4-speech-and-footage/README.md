# Phase 4 — Speech and own footage

> Stage 4 of the build order ([IDEA.md](../../../IDEA.md), section 7). All phases and sprints: [plan overview](../README.md).

## Goal

Talking-head and explainer work. Until now the raw material was generated and seconds long. This phase brings in what people record themselves: long recordings, speech, sound that has to be mixed, footage shot on green, and a camera and a screen that share the picture. It ends with the first version.

## Sprints

| ID | Sprint |
|---|---|
| [P4-S01](P4-S01-long-footage.md) | Long footage: import, linking, proxies, streamed decode |
| [P4-S02](P4-S02-audio-basics.md) | Audio basics: volume, fades, solo, loudness |
| [P4-S03](P4-S03-speech-track.md) | Speech track and transcription |
| [P4-S04](P4-S04-cutting-by-text.md) | Cutting by text and filler removal |
| [P4-S05](P4-S05-captions-and-ducking.md) | Captions and music under speech |
| [P4-S06](P4-S06-green-screen-uploads.md) | Green-screen keying of uploaded footage |
| [P4-S07](P4-S07-layouts.md) | Layouts |
| [P4-S08](P4-S08-first-version-release.md) | First version release |

From this phase on, every sprint builds a feature whole: the core command first, then its place in the app, in one sprint.

[P4-S02](P4-S02-audio-basics.md) needs only the playback engine and can be built beside [P4-S01](P4-S01-long-footage.md). [P4-S06](P4-S06-green-screen-uploads.md) and [P4-S07](P4-S07-layouts.md) need only [P4-S01](P4-S01-long-footage.md).

## Before it starts

- Phase 3 is closed: both project kinds are usable by hand.
- A speech key (ElevenLabs, or OpenAI as the alternative) for [P4-S03](P4-S03-speech-track.md).
- Test recordings: a talking head of several minutes full of filler words, a screen recording with a camera recording of the same talk, and a person filmed in front of a green screen.

## The demos

**Talking-head video** closes [P4-S05](P4-S05-captions-and-ducking.md):

> Record yourself and transcribe the recording. Remove the filler words in one step, cut the rest by deleting sentences on the speech track, and add captions made from the same words.

**Explainer** closes [P4-S06](P4-S06-green-screen-uploads.md):

> From a script, the agent builds a title card, lower thirds and animated SVG illustrations on the graphics track, and generates b-roll. The person records themselves in front of a green screen; the editor keys the footage locally and places it over a generated background.

**Screen recording with camera** closes [P4-S07](P4-S07-layouts.md):

> The screen fills the canvas, and the camera sits in a round frame in the bottom right corner. For a personal aside the camera's frame grows to the whole canvas over half a second while its corners straighten. Then both move into a split: the camera in the left third, cropped around the face, the screen in the right two thirds. While a detail is explained, the picture inside the screen's frame zooms in on that part of the recording and back out.

## Done when

- A recording of half an hour imports in the background, plays from a proxy, and exports from the full-quality file.
- The three demos have been done by hand, and each by an agent through MCP.
- An export sits at −14 LUFS with its peaks under −1 dB.
- Version 1.0 is released, or ready to be.

## Experiments in this phase

| Spike | Experiment | Sprint |
|---|---|---|
| 11 | Filler words | [P4-S03](P4-S03-speech-track.md) |

## Risks of the phase

- **Long footage is a second mode for the engine.** Generated clips sit decoded in memory; recordings run for minutes and must be streamed. [P4-S01](P4-S01-long-footage.md) changes the engine under everything built so far, and the golden frames and benchmarks of earlier phases are its safety net.
- **Filler words.** Removing them needs a transcript that contains them. Whisper tends to leave them out; ElevenLabs keeps them unless told otherwise. Spike 11 measures how well each route works before the feature is built on it.
- **Recording is not part of the product.** Camera and screen recordings are imported. Recording from screen, camera or microphone is not planned: IDEA.md, section 8, leaves it without a decision.
