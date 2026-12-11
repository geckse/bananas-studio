# P3-S11 — Basic editing set I: speed and transitions

> Phase 3 · Desktop app · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S09](P3-S09-timeline-snapping-markers-ai.md), and [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md) for the time map |
| Needed by | [P3-S14](P3-S14-sequences-export-wrap-up.md), [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md), [P5-S03](../phase-5-deeper-editing/P5-S03-more-transitions.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | L |

## Goal

The first half of the basic editing set: constant speed, reverse and freeze frame; cross-dissolve and dip to colour. Each is built command first, in the compositor, and then gets its place in the app. These are the easy forms; ramps and more transitions follow in phase 5.

## Scope

### Speed

1. Every clip has a time map from timeline time to source time. [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md) introduced it for looping; here it gains a constant speed.
2. `clip speed <clip> <factor>` plays a clip faster or slower. By default the clip's length changes with it; `--keep-length` keeps the length and shows more or less of the source.
3. `clip reverse <clip>` plays it backwards. It is the time map run the other way and needs no new file.
4. `clip freeze <clip> --at <time> [--for <length>]` holds one video frame. With a length it inserts a still of that length at that point and moves the rest back; without one it turns the rest of the clip into the held picture.
5. Slowed material repeats video frames. Smooth slow motion with computed in-between frames is [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md), and the help text says so.
6. Speed, reverse and looping combine in one time map, in a fixed order that is written down.

### Sound at changed speed

7. The sound of a clip follows its speed. The pitch is kept by a time stretch (Signalsmith Stretch), so voices stay natural.
8. Reversed clips play their sound reversed. A frozen picture is silent.
9. `--no-pitch-fix` lets the pitch follow the speed.
10. If Signalsmith Stretch has no usable binding from Rust, the fallback is the `ffmpeg` helper's time stretch, baked to a cached file.

### Transitions

11. A transition mixes two clips where one replaces the other. It is not a change of layout: in a layout change every element stays on screen and the frames move.
12. `transition add <clip a> <clip b> --kind dissolve|dip [--length <time>] [--colour <colour>]` puts a transition where two clips on one track meet.
13. A transition needs material past the cut on both sides, half its length each. Where a clip has none, the transition is shortened, or the command says what is missing. A still always has enough.
14. **Cross-dissolve** blends from one clip to the next.
15. **Dip to colour** fades the first clip to a colour, black unless given, and the second clip in from it.
16. A transition at the start or end of a single clip is a fade in from or out to nothing.
17. Transitions are WGSL shaders that receive both pictures and a progress value. The shape is the one the gl-transitions collection uses, so [P5-S03](../phase-5-deeper-editing/P5-S03-more-transitions.md) can add many more.
18. Sound across a transition cross-fades over the same length.
19. `transition set` changes length and settings; `transition remove` takes it away.

### In the app

20. Speed in the inspector: a factor, a reverse switch, a keep-pitch switch. A clip that is not at normal speed shows its factor on the timeline.
21. "Freeze frame" in the right-click menu at the playhead.
22. A transition is dragged from a small list onto a cut, or added with a key. It shows on the timeline as a block over the cut whose edges can be dragged to change its length.
23. A cut without enough material shows why when a transition is dropped on it.

## Commands

| Command | Does |
|---|---|
| `clip speed <clip> <factor> [--keep-length] [--no-pitch-fix]` | Constant speed |
| `clip reverse <clip>` | Plays a clip backwards |
| `clip freeze <clip> --at <time> [--for <length>]` | Holds one video frame |
| `transition add <a> <b> --kind dissolve\|dip [--length] [--colour]` | A transition at a cut |
| `transition set\|remove <transition>` | Change or remove one |

## Not in this sprint

- Speed ramps and smooth slow motion: [P5-S01](../phase-5-deeper-editing/P5-S01-speed-ramps-and-slow-motion.md).
- Wipe, push, zoom and the gl-transitions collection: [P5-S03](../phase-5-deeper-editing/P5-S03-more-transitions.md).
- Generated transitions, where a video model receives the last and first frame: [P7-S02](../phase-7-ai-first-editing/P7-S02-generated-transitions.md).
- Volume keyframes and fades by hand: [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md).

## Done when

- [ ] A clip at half speed and at double speed shows the right source frame at every moment, checked with burnt-in numbers.
- [ ] A reversed clip is the forward clip mirrored in time, frame for frame.
- [ ] A voice at 1.5 times speed keeps its pitch.
- [ ] A cross-dissolve between two video clips, and a dip to black between a still and a video, render as expected.
- [ ] A transition on a cut without spare material is shortened or refused with the reason.
- [ ] Each of these works from the CLI before its button exists, and the button calls the command.
- [ ] Speed and transitions look the same in preview and export.

## Tests

- The frame-number test through the time map, for each speed case and their combinations.
- Golden frames at a quarter, half and three quarters through each transition.
- A sound test: length and pitch of a stretched tone.

## Open points

- **Decided 2026-12-11:** speed changes and transitions are required. **Decided (delegated):** the first version has constant speed, reverse and freeze frame; cross-dissolve and dip to colour.
- **Proposed in the ideas documents, built here:** the time map; transitions as WGSL shaders that mix two overlapping clips; pitch-preserving time stretch.
- **Fact to check here:** whether Signalsmith Stretch has usable Rust bindings.

## Risks

- **Transitions and ripple.** A transition ties two clips together. Moving one of them, or ripple-deleting next to them, has to keep or drop the transition in a way people expect. The rule: a transition lives on a cut, and when the cut goes, so does the transition, with a notice.
