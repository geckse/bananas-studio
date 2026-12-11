# Phase 0 — Experiments

> Stage 0 of the build order ([IDEA.md](../../../IDEA.md), section 7). All phases and sprints: [plan overview](../README.md).

## Goal

Answer the questions that could change what gets built, before anything is built on them. Six experiments run here. Four are the ones the first slices depend on. Two more decide the shape of whole components: whether a grey 3D render can direct a video model, and whether the compositor or a browser draws a frame.

Nothing written in this phase ships. The code lives in `spikes/` and is thrown away or mined for parts. What stays are the reports, the recorded provider answers and the decisions.

## Sprints

| ID | Sprint | Answers |
|---|---|---|
| [P0-S01](P0-S01-repository-foundation.md) | Repository foundation | Where code, experiments and reports live; how the project is licensed and checked |
| [P0-S02](P0-S02-spike-nano-banana-api.md) | Spike 5: Nano Banana 3 API shape | What the image model really accepts and returns |
| [P0-S03](P0-S03-spike-hevc-alpha-round-trip.md) | Spike 3: HEVC with alpha round trip | Whether the planned transparent working format works through `objc2` and `wgpu` |
| [P0-S04](P0-S04-spike-graphics-capture.md) | Spike 2: Graphics capture | Whether unrestricted graphics code can be captured exactly and repeatably |
| [P0-S05](P0-S05-spike-key-colour-video.md) | Spike 1: Key-colour video | Which video models keep a solid background, and what the Higgsfield API looks like |
| [P0-S06](P0-S06-spike-frames-browser-vs-compositor.md) | Spike 14: Frames in a browser and in the compositor | Q35: who draws a frame |
| [P0-S07](P0-S07-spike-blockout-to-video.md) | Spike 13: Blockout to video | Whether directed video works, and how Blender renders in the background |
| [P0-S08](P0-S08-findings-and-decisions.md) | Findings and decisions | What changes in the ideas documents and in this plan |

[P0-S02](P0-S02-spike-nano-banana-api.md), [P0-S03](P0-S03-spike-hevc-alpha-round-trip.md) and [P0-S04](P0-S04-spike-graphics-capture.md) do not depend on each other and can run side by side.

## Before it starts

- A Mac with Apple silicon and macOS 14 or later.
- A Gemini API key on the paid tier. Nano Banana 3 is paid tier only.
- A Higgsfield account with credit (the minimum top-up is $5).
- Blender 5.2 LTS or later installed, for [P0-S07](P0-S07-spike-blockout-to-video.md).
- A spend cap for the experiments, set in [P0-S01](P0-S01-repository-foundation.md).

## Done when

- Each of the six experiments has a report in `docs/spikes/` with its method, its numbers and a plain answer to its question.
- The provider answers recorded on the way are stored as test fixtures, with keys removed.
- Q35 (who draws a frame) and Q30 (Blender itself) are decided or kept as proposals with a reason.
- The video shortlist (Q23) is confirmed or changed.
- The Gemini endpoint is chosen.
- The ideas documents are updated, and the PRDs of phases 1 and 2 are corrected where a finding changes them.

## Experiments that run later

Stage 0 runs experiments 1, 2, 3, 5, 13 and 14. The others run when their stage comes up, inside the sprint that needs the answer.

| Spike | Experiment | Runs in |
|---|---|---|
| 4 | Preview transport | [P3-S01](../phase-3-desktop-app/P3-S01-app-shell.md) |
| 6 | Reference fidelity | [P2-S04](../phase-2-generation-toolset/P2-S04-references-and-elements.md) |
| 7 | Vision matting on generated clips | [P2-S10](../phase-2-generation-toolset/P2-S10-matting-and-subject-cut-out.md) |
| 8 | CLI and MCP end to end | [P1-S07](../phase-1-first-slices/P1-S07-mcp-server.md) and [P1-S14](../phase-1-first-slices/P1-S14-video-slice-end-to-end.md) |
| 9 | Smooth slow motion | [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md) |
| 10 | Multicam on proxies | [P6-S01](../phase-6-multicam-and-effects/P6-S01-multicam-sync.md) |
| 11 | Filler words | [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md) |
| 12 | Shared folder | [P3-S01](../phase-3-desktop-app/P3-S01-app-shell.md) |

## Risks of the phase

- **Experiments that grow.** Each one has a question and stops when the question is answered. Polishing a spike into product code is not part of this phase.
- **Young APIs.** Nano Banana 3 launched on 2026-12-08, and the sources on Higgsfield contradict each other. An experiment may end with "the documentation is wrong" as its main finding, and that is a valid result.
- **Money.** Video experiments are billed per second. Each report records what was spent.
