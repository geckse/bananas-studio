# P4-S05 — Captions and music under speech

> Phase 4 · Speech and own footage · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S04](P4-S04-cutting-by-text.md), and [P2-S05](../phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md), [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md) for graphics |
| Needed by | [P4-S08](P4-S08-first-version-release.md), [P8-S05](../phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md) |
| Components | [Speech and audio](../../ideas/speech-and-audio/TECH.md), [graphics](../../ideas/graphics/IDEA.md) |
| Size | M |

## Goal

The words of the speech track do two more jobs. They become captions, as ordinary SVG graphics on the graphics track. And their timings lower the music under speech, with no audio analysis. With this the talking-head flow is complete.

## Scope

### Captions

1. `speech captions <clip|--sequence> [--style <template>]` makes captions from the words. The result is graphics clips on a visual track above the picture.
2. Captions are ordinary graphics: SVG generated from the words, with the timings as parameters. They are placed by a frame, styled by the brand, baked and composited like every other graphic. There is no caption renderer beside the graphics path.
3. The words are grouped into caption blocks by sentence, by pauses and by a longest length in characters and in seconds. `--max-chars`, `--max-lines` and `--max-seconds` set the limits.
4. One graphics clip per block, or one clip for a run of blocks; whichever [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md)'s baking cost makes cheaper. The choice is made here and does not show to the person.
5. Caption styles ship as templates with the product:
   - Plain lines, a block at a time.
   - Word by word, with the spoken word highlighted.
   - A few words at a time, large, for vertical video.
6. Styles take the brand's fonts and colours and are filled through parameters. A person or an agent can add a style as a graphic template.
7. Captions follow corrected text ([P4-S03](P4-S03-speech-track.md)). Fillers and cut words are left out.
8. Placement is a frame per format: lower third in 16:9, lower middle and clear of the platform's own buttons in 9:16. It is a default that can be changed like any frame.

### Captions after an edit

9. Captions are made from the words as they now sound on the timeline. After more cuts they are out of date, by the marking of [P2-S01](../phase-2-generation-toolset/P2-S01-takes.md), with the reason "speech was cut".
10. `speech captions --update` makes them anew and keeps the style and any text that was changed by hand where the words still match.
11. A caption's text can be changed like any graphic's text. A change made by hand is remembered against its words.
12. Captions made before a ripple delete move with the cut like every clip; only the block that spanned the cut needs renewing.

### Caption files

13. `speech export <clip|--sequence> --format srt|vtt -o <file>` writes the captions as a subtitle file with the timings of the timeline, for platforms that take captions apart from the picture.

### Music under speech

14. `audio duck <music clip|track> --under <speech clip|track> [--by <dB>] [--attack] [--release]` lowers music under speech. It writes ordinary volume keyframes, worked out from the word timings of the speech track.
15. Short gaps between sentences do not let the music come up. A gap above a length does. The lengths and the amount have sensible defaults.
16. The keyframes carry a label saying they came from ducking. They can be changed by hand afterwards like any others.
17. After a cut, ducking is out of date. `audio duck --update` replaces the labelled keyframes and leaves keyframes set by hand alone.
18. No audio analysis is needed; the timings already exist. A clip without a transcript is refused with the advice to transcribe it.

### In the app

19. "Make captions" on a transcribed clip opens a picker of styles with a live preview on the clip's own words.
20. A caption block is edited in place over the preview, like any graphic text ([P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md)).
21. A banner offers "update captions" after a cut.
22. "Lower under speech" in the right-click menu of a music clip, with the amount as a setting. The written keyframes show on the clip's volume line.

### The talking-head flow

23. A script runs the flow against recorded answers: import a recording, transcribe, remove the fillers, delete two sentences, make captions, add music and lower it under speech, export at −14 LUFS.

## Commands

| Command | Does |
|---|---|
| `speech captions <target> [--style] [--max-chars] [--max-lines] [--max-seconds] [--update]` | Makes captions as graphics clips |
| `speech export <target> --format srt\|vtt -o <file>` | Writes a subtitle file |
| `audio duck <music> --under <speech> [--by] [--attack] [--release] [--update]` | Lowers music under speech |

## Not in this sprint

- Translated captions. Not planned: IDEA.md, section 8, leaves them without a decision.
- Speaker names in captions. Not asked for; the transcript format leaves room for a speaker field.
- Compressor and equaliser on the voice: [P8-S05](../phase-8-rounding-out-the-editor/P8-S05-voice-clean-up.md).

## Done when

- [ ] The talking-head flow script passes.
- [ ] The flow has been done by hand, and by an agent through MCP.
- [ ] Each of the three caption styles is in step with the sound, in preview and export, in 9:16 and 16:9.
- [ ] Changing the brand font changes the captions.
- [ ] After two more cuts, "update captions" renews what is needed and keeps a wording that was fixed by hand.
- [ ] The music drops under each sentence and comes back in a long pause, and the keyframes that did it can be seen and moved.
- [ ] The `.srt` file's timings match the picture.

## Tests

- Tests of the grouping of words into blocks against the limits.
- Golden frames of each caption style at fixed words.
- A test of ducking keyframes against a made-up transcript.
- The talking-head flow as an end-to-end test.

## Open points

- **Decided 2026-12-11:** captions from speech. **Decided (delegated):** music is lowered under speech automatically, using the word timings.
- **Proposed in the ideas documents, built here:** captions as SVG graphics with the timings as parameters; ducking as volume keyframes written from the word timings.
- **Proposed by this plan:** the three shipped styles; subtitle files; labelled keyframes that an update replaces.
- **To settle here:** one graphic per block or one per run. It decides how fast captions bake and how they look on the timeline.

## Risks

- **Baking many small graphics.** A ten-minute video has hundreds of caption blocks. Caption styles are written in the frame-driven style and bake fast; the bake of a run is cut where the words did not change.
