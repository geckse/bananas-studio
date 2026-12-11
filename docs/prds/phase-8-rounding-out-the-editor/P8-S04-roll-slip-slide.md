# P8-S04 — Roll, slip and slide

> Phase 8 · Rounding out the editor · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S09](../phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) for timeline handling, [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md) for sound that is linked to its picture |
| Needed by | nothing in the plan |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [desktop app](../../ideas/desktop-app/TECH.md) |
| Size | M |

## Goal

The three fine trims that the first version left out, as commands and as tools: roll a cut, slip a clip, slide a clip. With them comes the cut that every interview needs, where the sound of the next shot starts before its picture or runs on after it.

## Scope

### The three trims

1. **Roll** moves the cut between two neighbouring clips. One gets longer, the other shorter by the same amount. Nothing else on the timeline moves.
2. **Slip** changes which part of the source a clip shows. Its place and length on the timeline stay.
3. **Slide** moves a clip between its two neighbours. The clip keeps its content and length; the neighbour before it gets longer or shorter, and the one after it the opposite.
4. Each is limited by the material there is. A clip cannot be rolled or slipped past the start or the end of its source, and a neighbour cannot shrink below one video frame. A command that asks for more is refused and names how far it could go; `--clamp` goes as far as possible instead.
5. Amounts are given in time or in video frames, forwards or backwards, and land on whole video frames of the sequence.
6. Each is one entry in the history and is undone in one step.

### What travels with a trim

7. Keyframes on a clip are relative to the clip ([P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md)). A slip therefore keeps them where they are on the timeline while the picture moves beneath them; `--with-keyframes` moves them with the picture instead.
8. A speed set on the clip ([P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md)) is respected: amounts are timeline time, and the source moves by that amount times the speed.
9. A transition on a rolled cut ([P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md)) travels with the cut. A roll that would leave too little material for the transition is refused with the reason.
10. The words of a speech track ([P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md)) follow their clip through a slip, because they belong to the source.
11. Clips that only stand still, such as images and vector graphics, have nothing to slip. Rolling and sliding work on them.
12. A locked track is not changed. A trim that would need to change one is refused.

### Picture and sound apart

13. A video clip and its sound are trimmed together by default, whether the sound is still part of the clip or detached and linked ([P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md)).
14. `--picture-only` and `--sound-only` roll one without the other. Rolling only the sound of a cut makes it start before the picture or run on after it, which editors call J and L cuts.
15. Where the sound is still part of the clip, a split trim detaches it first, in the same history entry.
16. Sound that overlaps at such a cut gets a short fade on each side by default ([P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md)), so that the join does not click.
17. A cut made by deleting words ([P4-S04](../phase-4-speech-and-footage/P4-S04-cutting-by-text.md)) can be softened in the same way: the sound of the piece before is let run on beneath the next one.

### Commands

18. `clip roll <clip> --edge start|end <amount> [--picture-only|--sound-only] [--clamp]`
19. `clip slip <clip> <amount> [--with-keyframes] [--clamp]`
20. `clip slide <clip> <amount> [--clamp]`
21. `--dry-run` reports the new in and out points of every clip that would change.

### In the app

22. A trim tool with the three modes, on the usual keys and in the toolbar. With the selection tool, dragging the cut itself rolls it, and a modifier key turns a drag on a clip into a slip or a slide.
23. While trimming, the preview shows two pictures side by side: the last video frame of the outgoing clip and the first of the incoming one. A slip shows the clip's new first and last video frame.
24. A readout beside the pointer gives the amount, and the trim stops at the limit of the material with a visible mark.
25. Trimming from the keyboard: select a cut, then nudge it by one video frame or by ten. The same keys slip a selected clip.
26. Snapping of [P3-S09](../phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) applies to a rolled cut and to a slid clip.
27. A modifier while rolling a cut moves only the picture or only the sound.

### Guide

28. A section on fine trims, and a recipe for an interview: cut by text, then let the answers start under the questions.

## Commands

| Command | Does |
|---|---|
| `clip roll <clip> --edge start\|end <amount>` | Moves the cut between two neighbours |
| `clip slip <clip> <amount>` | Changes which part of the source a clip shows |
| `clip slide <clip> <amount>` | Moves a clip between its neighbours |

## Not in this sprint

- Nested sequences. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Rolling a cut inside a multicam clip. [P6-S02](../phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) has it.
- A trim window with playback in a loop around the cut.

## Done when

- [ ] Each of the three trims changes exactly the clips it should, and the length of the sequence stays the same.
- [ ] A trim beyond the material is refused with the furthest possible amount, and `--clamp` goes that far.
- [ ] A slipped clip with keyframes and with a speed of 50 % shows the expected picture at three chosen times.
- [ ] A cut with a cross-dissolve is rolled, and the dissolve is still on the cut.
- [ ] The sound of a clip starts half a second before its picture, with no click at the join, in preview and export.
- [ ] Each trim is undone in one step.
- [ ] The two-up view shows the right video frames while dragging.

## Tests

- Unit tests of each trim on a small sequence, with the edge cases: start of source, end of source, one video frame left, locked track.
- Property tests: after any roll, slip or slide the sequence is as long as before and no clip overlaps another on its track.
- Golden frames around a slipped and a rolled cut.

## Open points

- **Proposed in the ideas documents:** roll, slip and slide edits, listed under later in timeline handling and in the app layout.
- **Proposed by this plan:** picture-only and sound-only rolls for J and L cuts; trimming from the keyboard; the two-up view; what keyframes do in a slip.

## Risks

- **Linked sound out of step.** A split trim is the first operation that moves a picture and its sound apart on purpose. Everything that assumed they share their times, such as ripple delete and cutting by text, is run again in the tests with a J cut in the sequence.
