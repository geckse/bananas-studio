# P0-S08 — Findings and decisions

> Phase 0 · Experiments · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P0-S02](P0-S02-spike-nano-banana-api.md), [P0-S03](P0-S03-spike-hevc-alpha-round-trip.md), [P0-S04](P0-S04-spike-graphics-capture.md), [P0-S05](P0-S05-spike-key-colour-video.md), [P0-S06](P0-S06-spike-frames-browser-vs-compositor.md), [P0-S07](P0-S07-spike-blockout-to-video.md) |
| Needed by | [P1-S01](../phase-1-first-slices/P1-S01-core-skeleton.md) and everything after it |
| Components | All |
| Size | S |

## Goal

What the six experiments found is turned into decisions, and the decisions are written where they belong: in the ideas documents and in this plan. Phase 1 starts from documents that match what was learned.

## Scope

### Decisions to take

Each is taken by the user on the recommendation of the report that covers it.

| Decision | From | Recommendation so far |
|---|---|---|
| Q35: who draws a frame | [P0-S06](P0-S06-spike-frames-browser-vs-compositor.md) | The compositor draws a fixed list of CSS properties |
| Q30: Blender itself, or only its file formats | [P0-S07](P0-S07-spike-blockout-to-video.md) | Blender itself, run in the background |
| Q23: the video shortlist | [P0-S05](P0-S05-spike-key-colour-video.md), [P0-S07](P0-S07-spike-blockout-to-video.md) | Kling 2.5 for drafts, Kling 3.0 for finals, DoP for camera moves, Seedance 2.5 in reserve and for directed shots |
| The Gemini endpoint | [P0-S02](P0-S02-spike-nano-banana-api.md) | One of the two for everything, if possible |
| The transparent working format | [P0-S03](P0-S03-spike-hevc-alpha-round-trip.md) | HEVC with alpha |
| The graphics capture engine | [P0-S04](P0-S04-spike-graphics-capture.md) | Headless Chromium under a virtual clock |
| Whether the per-layer route is built on keying | [P0-S05](P0-S05-spike-key-colour-video.md) | Yes, with matting as the fallback |
| Whether directed video is built as planned | [P0-S07](P0-S07-spike-blockout-to-video.md) | Yes |

### Documents to update

1. In each component's `IDEA.md` and `TECH.md`: rows that were "Proposed" or "Spike" and are now settled change their status and date. Rows that were overturned are rewritten, with the old choice moved to "Alternatives considered".
2. "Facts to re-verify" that were checked are removed from those lists or replaced by what was found.
3. The question table in [docs/ideas/README.md](../../ideas/README.md) gets the new states.
4. The capability table of the video models and the Nano Banana 3 parity table are written down in their first real form.

### Plan to correct

5. Every PRD of phases 1 and 2 is read against the findings. Where a finding changes a sprint, the sprint is changed, split or moved. The table "What the plan builds on" in the [plan overview](../README.md) says which sprints each finding can touch.
6. If Q35 falls to the browser, phases 1 to 3 are planned again before anything else happens.
7. [COVERAGE.md](../COVERAGE.md) is brought in line with the corrected plan.

### Fixtures

8. The recorded provider answers from [P0-S02](P0-S02-spike-nano-banana-api.md), [P0-S05](P0-S05-spike-key-colour-video.md) and [P0-S07](P0-S07-spike-blockout-to-video.md) are gathered in `fixtures/` in one layout, keys removed, so the provider tests of phase 1 can replay them.

## Not in this sprint

- New experiments. If a report left its question open, the experiment is finished in its own sprint first.
- Product code.

## Done when

- [ ] Every decision in the table above is recorded with its date, or kept open with a reason and a sprint that will close it.
- [ ] The ideas documents no longer say "Spike" or "to confirm" for anything phase 0 answered.
- [ ] The PRDs of phases 1 and 2 have been read against the findings, and the changes are made.
- [ ] The fixtures replay: a test fetches one recorded answer per provider and reads it.
- [ ] The total spend of phase 0 is written down.

## Open points

- Findings that turn a decision of 2026-12-11 around (unrestricted graphics code, 3D scenes as a key part, the per-layer route) are the user's to decide and are put to them as such, with what the experiment showed.

## Risks

- **Skipping this sprint.** It is short and easy to skip. Without it, phase 1 is built on documents that the experiments have already contradicted.
