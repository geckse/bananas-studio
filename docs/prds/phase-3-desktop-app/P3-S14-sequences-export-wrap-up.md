# P3-S14 — Sequences, export and the video side made whole

> Phase 3 · Desktop app · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S11](P3-S11-editing-speed-and-transitions.md), [P3-S12](P3-S12-editing-colour-masks-keying.md), [P3-S13](P3-S13-graphics-and-scenes-in-the-app.md) |
| Needed by | [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md) |
| Components | [Desktop app](../../ideas/desktop-app/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [media engine and export](../../ideas/media-engine/TECH.md), [project core](../../ideas/project-core/IDEA.md) |
| Size | M |

## Goal

The video side of the app is whole. Sequences for several formats are made and exported from the app, the project's care actions have their place, and the product ad is done by hand from start to export. This closes phase 3.

## Scope

### Sequences and formats

1. A new sequence is made from the tab bar's "+": a format and a frame rate.
2. "Duplicate into another format" copies the active sequence. The report of [P2-S11](../phase-2-generation-toolset/P2-S11-sequences-and-video-export.md) is shown as a list: which clips leave empty space, with the two ways out (crop to fill, or widen if the model can) as buttons on each.
3. Sequences are renamed and removed from their tab's menu. Removing asks first.

### Export

4. An export dialog for the active sequence: the preset (vertical, square, horizontal, transparent, transparent for the web, still), the codec where there is a choice, the whole sequence or the range between the in and out points, and the report.
5. It says whether the file will be marked as AI-generated, and why.
6. Export runs as a job in the status bar, with progress and cancel. The app stays usable while it runs.
7. "Export all formats" renders every sequence of the project with its matching preset.
8. A still of the picture under the playhead is one click.

### Project care in the app

9. A project window: size by category, what needs attention (stalled jobs, things out of date, missing fonts), and buttons for "clean cache", "clear unused takes" and "pack project", each showing what it would free before it acts.
10. "Upgrade to video project" in an image project's menu, with its warning that there is no way back.
11. A project in an older format is upgraded on opening, with a notice that a backup was kept.

### History

12. An activity panel lists what changed, when and from where: app, CLI or MCP. An agent's batch is one entry that can be opened.
13. Clicking an entry shows the state before it; "undo to here" steps back that far.

### Settings

14. One settings window: keys; the spending cap and threshold; the path to Blender; the preview size; the updater switch; the place of the command-line tool.

### Video projects for everyone

15. The switch that kept video projects in the app marked as unfinished ([P3-S06](P3-S06-packaging-and-image-release.md)) is removed.
16. The first-run welcome offers the video sample.

### The whole, checked

17. **Cross-front-end.** Each kind of change is made once from the app and once from the CLI while the app is open, and the other side follows.
18. **Performance.** The benchmark sequences of [P3-S07](P3-S07-playback-engine.md) and [P3-S08](P3-S08-timeline-drawing-and-handling.md) are run again on the finished app. What dropped is found and fixed or written down.
19. **Keyboard and screen reader.** Every panel can be reached by keyboard. The custom-drawn timeline gets a description for screen readers: tracks and clips as a list that follows the selection.
20. **Words.** Every label, tooltip and error in the app is read through once. Errors say what happened and what to do, from the stable error codes.
21. **The guide.** A chapter for people, not agents: the layout, the three ways of motion, frames, and what costs money. It is reachable from the help menu.

## Not in this sprint

- Long footage, speech, audio controls and layouts: phase 4.
- Hand-off to other editors. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).

## Done when

- [ ] The product ad is done by hand by someone who did not build the app: product photos as an element, a generated scene around the product, split, the background animated, the product kept sharp with a scale keyframe, a headline that animates in, exported in 9:16 and 1:1.
- [ ] "Export all formats" writes one file per sequence, each with sound and each marked as it should be.
- [ ] An agent's batch made through MCP while the app is open appears as one entry in the activity panel and is undone with one click.
- [ ] The benchmark sequences play as they did in [P3-S07](P3-S07-playback-engine.md).
- [ ] Every panel is reachable by keyboard.
- [ ] The done-list of the [phase](README.md) is ticked.

## Tests

- The product ad as a scripted interface test against recorded answers.
- The cross-front-end test for each kind of change.
- The benchmarks, compared with their earlier runs.

## Open points

- **Q10, decided 2026-12-11:** one sequence per format; to make another, a sequence is duplicated and adjusted.
- **Proposed by this plan:** "export all formats"; the activity panel's "undo to here".
- **To decide at the end of the phase:** whether a release with video projects goes out now or with version 1.0 after phase 4. The build order says the first version is stages 1 to 4, so the default is to wait.

## Risks

- **A long tail.** A wrap-up sprint collects everything that was put off. What does not fit is listed with the phase it moves to, and none of it is dropped without a note.
