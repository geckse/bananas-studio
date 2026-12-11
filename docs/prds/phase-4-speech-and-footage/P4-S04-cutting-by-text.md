# P4-S04 — Cutting by text and filler removal

> Phase 4 · Speech and own footage · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S03](P4-S03-speech-track.md), and [P3-S09](../phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md) for ripple delete |
| Needed by | [P4-S05](P4-S05-captions-and-ducking.md) |
| Components | [Speech and audio](../../ideas/speech-and-audio/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/TECH.md) |
| Size | L |

## Goal

Deleting words cuts picture and sound. A person selects words or sentences on the speech track and deletes them; the video is cut at those times and the gap closes. Filler words and long pauses are found and removed in one step. There is no second editing model behind this: deleting words becomes ordinary cut-and-close-gap commands on the linked clips.

## Scope

### Cutting by text

1. `speech delete <clip> --words <from>..<to>` removes a run of words. `--sentence <n>` and `--range <from time>..<to time>` are other ways to name it.
2. `speech delete <clip> --text "<phrase>"` removes the words that match a phrase, and refuses when the phrase occurs more than once without `--all` or `--nth`.
3. The deletion becomes the ripple commands of [P3-S09](../phase-3-desktop-app/P3-S09-timeline-snapping-markers-ai.md): the clip is split at the start and the end of the run, the middle is removed, and the gap closes on every unlocked track.
4. Picture and sound are cut together. Everything that is linked or lies above and below in the same time range moves with the cut, the way a ripple delete moves it.
5. One deletion is one undo step, however many splits it took.
6. Where a cut is placed: at the start of the first word and the end of the last, moved to the quietest point nearby within a small margin, so no word is clipped. The margin comes from spike 11.
7. A very short cross-fade is put on the sound at each cut, so cuts do not click.
8. Deleted words are not lost. The transcript keeps them, marked as cut, and `speech restore <clip> --words <from>..<to>` brings them back by undoing the cut where that is still possible, or by re-inserting the source range.

### Filler removal

9. `speech remove-fillers <clip|--sequence>` removes "ehm", "uh" and the like, and pauses longer than a threshold, in one step.
10. With ElevenLabs the fillers are taken from the transcript, where they are marked.
11. With Whisper, which tends to leave fillers out, they are found as sound between words that the transcript does not explain. This is less exact, and the command says which route it used.
12. `--dry-run` lists what would be removed, with times and the total time saved. `--pauses-above <duration>` sets the pause threshold; `--keep-pauses` and `--keep-fillers` switch a half off. A pause is shortened to a natural length, not removed whole.
13. All removals of one call are one undo step.
14. A filler that sits inside a word, or one whose removal would leave a jump shorter than a few video frames, is skipped and listed.

### Jump cuts

15. Cutting a talking head leaves jumps in the picture. The product does not hide them by itself. The guide names the usual ways: cover with b-roll or a graphic, punch in by changing the frame of every other piece, or accept them.
16. `speech delete … --punch-in <percent>` applies the second: the piece after each cut gets a slightly tighter crop through its frame.

### For agents

17. An agent cuts by meaning with what exists: it reads `speech show`, decides which sentences are "the part about pricing", and calls `speech delete` with their numbers. A recipe in the guide shows it.
18. `speech show --cut-list` returns what has been cut so far, so an agent can see the state of an edit.

### In the app

19. Words are selected on the speech track or in the transcript panel, by dragging or with shift, and deleted with the delete key.
20. Double-clicking a word cuts it; double-clicking a cut word restores it. Cut words stay visible in the transcript panel, struck through.
21. A "Remove filler words" button shows how many were found and how much time they take, and removes them after a look at the list.
22. After a cut, the playhead plays across it, so the result is heard at once.

## Commands

| Command | Does |
|---|---|
| `speech delete <clip> --words\|--sentence\|--range\|--text … [--punch-in]` | Cuts picture and sound by words |
| `speech restore <clip> --words <from>..<to>` | Brings cut words back |
| `speech remove-fillers <target> [--pauses-above] [--keep-pauses] [--keep-fillers]` | Removes fillers and long pauses in one step |
| `speech show <clip> --cut-list` | What has been cut so far |

## Not in this sprint

- Captions that follow the cuts: [P4-S05](P4-S05-captions-and-ducking.md).
- Smoothing a jump cut with a generated piece: [P7-S02](../phase-7-ai-first-editing/P7-S02-generated-transitions.md). Letting the sound run on across a cut: [P8-S04](../phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md).
- Noise removal: [P8-S05](../phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md).

## Done when

- [ ] Deleting a sentence on the speech track removes it from picture and sound, closes the gap, and no word next to it is clipped.
- [ ] One undo brings the sentence back.
- [ ] `speech remove-fillers` on the test recording removes the fillers that spike 11 counted, within the rate it measured, and lists what it skipped.
- [ ] The talking head after filler removal has no clicks at its cuts.
- [ ] A cut word is restored by double-click.
- [ ] An agent, asked through MCP to "remove the part about pricing", removes the right sentences.
- [ ] A graphics clip above the talking head stays over the words it belonged to after the cut.

## Tests

- Tests of cut placement on recordings with known word times.
- A test that many removals in one call are one undo step and leave the sequence consistent.
- A listening test by hand on the test recordings, with both providers.

## Open points

- **Decided 2026-12-11:** cutting by text and removing filler words.
- **Proposed in the ideas documents, built here:** deleting words becomes ordinary cut-and-close-gap commands; fillers from the transcript where it has them, otherwise unexplained sound between words.
- **Proposed by this plan:** cut words kept in the transcript and restorable; pauses shortened and not removed; the punch-in option.
- **From spike 11:** the margin for placing cuts and the pause threshold.

## Risks

- **Whisper's route is weaker.** With Whisper, filler removal is less exact by nature. The command says so every time, and ElevenLabs is the default for this reason.
- **Many small cuts.** A ten-minute recording can end up with two hundred cuts. The timeline, undo and playback have to stay fast with that many clips; the benchmark of [P3-S08](../phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) covers the timeline, and one is added here for playback across many cuts.
