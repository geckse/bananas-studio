# P2-S09 — Video generation toolset: drafts and finals, whole frame, extend, loop

> Phase 2 · Full generation toolset · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S01](P2-S01-takes.md), [P2-S08](P2-S08-frames-and-keyframes.md), and [P1-S11](../phase-1-first-slices/P1-S11-higgsfield-and-animate.md), [P1-S12](../phase-1-first-slices/P1-S12-colour-keying.md) |
| Needed by | [P2-S10](P2-S10-matting-and-subject-cut-out.md), [P2-S11](P2-S11-sequences-and-video-export.md), [P2-S14](P2-S14-scenes-dress-and-direct.md), [P7-S02](../phase-7-ai-first-editing/P7-S02-generated-transitions.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [AI providers](../../ideas/ai-providers/TECH.md), [transparency](../../ideas/transparency/IDEA.md) |
| Size | L |

## Goal

All three ways to put a layered image in motion work from the command line: keyframes only, per layer, and whole frame. Work starts on a cheap draft model and is finished with a take from the quality model. Short generated clips can fill more time by looping and by extending.

## Scope

### The shortlist, complete for plain video

1. The capability and price table holds the shortlist as confirmed in [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md), with a default per task: draft, quality, camera and reserve. Provisionally Kling 2.5, Kling 3.0, Higgsfield DoP and Seedance 2.5.
2. For each model the table records lengths, sizes, shapes, frame rate, price, whether it takes a start and an end frame, and whether it accepts references (from spike 6).
3. `--model` takes a slot name (`draft`, `quality`, `camera`) or a model name.
4. Video is requested in the sequence's shape, at the largest size the model offers up to the sequence size.

### Drafts and finals

5. Generations use the draft model by default.
6. `video finalise <clip>` adds a take from the quality model, with the same start picture, prompt and settings as the active draft take. The cost is shown first. The draft takes stay.
7. `timeline show` says for each generated clip whether its active take is a draft.

### The three ways

The person or agent picks the way per shot. The product does not choose by itself.

8. **Keyframes only.** Built in [P2-S08](P2-S08-frames-and-keyframes.md). Nothing is generated.
9. **Per layer.** `video animate <clip>` on a clip that shows one layer, as built in [P1-S11](../phase-1-first-slices/P1-S11-higgsfield-and-animate.md), followed by keying. Hardened here:
   - `video animate … --key` keys the result as soon as it arrives and runs the check.
   - When the check fails, the answer offers what can be done: another take, another key colour, the quality model, or matting once [P2-S10](P2-S10-matting-and-subject-cut-out.md) exists. Nothing is spent without being asked.
10. **Whole frame.** `video animate <clip> --whole` on a document clip flattens the layers into one picture and animates it as one clip. The result is flat; the layered still stays as the clip's first take, and the document itself is untouched.
11. The camera slot is for whole-frame shots with camera moves. If DoP works through presets, as [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) checked, `--move <preset>` picks one, and `models show camera` lists them.
12. The ways combine: a generated background layer under a product that is moved by keyframes is two clips with two different ways.

### More time from short clips

13. **Looping.** `clip loop <clip> --for <length>` stretches a clip by playing it forwards and backwards in turn. It is part of the clip's time map and costs nothing. It suits water, clouds and steam.
14. **Extending.** `video extend <clip>` starts a new generation from the last video frame of the clip and places the result right after it, on the same track.
15. The time map of a clip is introduced here in its plainest form, forwards and back-and-forth. Speed, reverse and freeze frame use the same map in [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md).

### Takes for video

16. `take add <clip> --count <n>` works for video with the cost shown first. `take sheet` shows the same moments of each take in rows.

### Sound

17. Where a model returns sound with its video, the sound is kept with the asset. Nothing plays it before [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md).

## Commands

| Command | Does |
|---|---|
| `video animate <clip> --prompt "<motion>" [--whole] [--key] [--model] [--move <preset>] [--length]` | Per layer, or the whole frame |
| `video finalise <clip>` | Adds a take from the quality model |
| `video extend <clip> [--prompt]` | Continues a clip from its last video frame |
| `clip loop <clip> --for <length>` | Stretches a clip back and forth |
| `models show <slot\|model>` | Shows one model with its limits, prices and presets |

## Not in this sprint

- Following a motion reference: [P2-S14](P2-S14-scenes-dress-and-direct.md).
- Generated transitions between two clips: [P7-S02](../phase-7-ai-first-editing/P7-S02-generated-transitions.md).
- Smooth slow motion: [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md).
- Constant speed, reverse and freeze frame: [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md).
- Widening a background for another format: [P2-S11](P2-S11-sequences-and-video-export.md).

## Done when

- [ ] One layered image is put in motion in each of the three ways, and each renders.
- [ ] A background layer animated by a model sits under a product layer moved by keyframes, and both stay in step.
- [ ] `video finalise` adds a quality take, and switching between draft and final leaves the edit untouched.
- [ ] A failed key check stops, explains, and spends nothing more by itself.
- [ ] A three-second clip looped to twelve seconds shows no jump where it turns around.
- [ ] An extended clip starts on the last video frame of the clip before it.
- [ ] Every estimate shown matched the charge in the live run.

## Tests

- Tests against recorded answers for each slot.
- Golden frames at the turning points of a looped clip and at the join of an extended one.
- A test of the time map: for every video frame of the sequence, the source frame number is the expected one.

## Open points

- **Q23, provisional:** the shortlist is whatever [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md) confirmed.
- **Q8, decided (delegated):** three ways, picked per shot.
- **Decided (delegated):** drafts by default; finalise by a take from the quality model; looping and extending.
- **From [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md):** whether DoP is built around camera-move presets.

## Risks

- **Layers animated apart drift apart.** No shared camera, light or perspective across layers. It works for subtle motion and breaks with camera moves. The guide ([P2-S16](P2-S16-guide-and-agent-tasks.md)) says which way suits which shot: camera movement or contact between layers means whole frame.
- **Whole frame loses the layers.** A subject can be cut out again by matting ([P2-S10](P2-S10-matting-and-subject-cut-out.md)); the rest cannot. The layered still stays as a take, so the way back is always there.
