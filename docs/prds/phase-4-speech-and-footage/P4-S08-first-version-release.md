# P4-S08 — First version release

> Phase 4 · Speech and own footage · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S01](P4-S01-long-footage.md) to [P4-S07](P4-S07-layouts.md), and [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md) for the release machinery |
| Needed by | Phases 5 to 9 |
| Components | All; project-wide: [IDEA.md](../../../IDEA.md), sections 7 and 8, and [TECH.md](../../../TECH.md), section 3 |
| Size | M |

## Goal

Version 1.0: stages 1 to 4 of the build order, released. Both project kinds, the full generation toolset, the desktop app with the basic editing set, speech and own footage. Nothing new is built here. The sprint proves that the whole works, freezes the project format, and puts it out.

## Scope

### The whole, checked

1. **Every example flow** of the ideas documents is done once by hand on the release build, by someone who did not build that part: poster; fixing an image from the timeline; product ad; series with a recurring character; directed shot; grey cut first; talking-head video; explainer; screen recording with camera; before and after.
2. **The agent test tasks.** The five tasks of [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md), plus two added here: a talking head (transcribe, remove fillers, cut a passage by meaning, add captions) and an explainer (title card, lower thirds, keyed footage over a generated background). All seven are run by hand with two different agents against recorded answers, and their rule checks pass.
3. **The rules of the plan**, walked for every command as in [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md): JSON output, help text, project kind, history, dry run, privacy line.
4. **The first-version list.** Every item of "the first version is stages 1 to 4" and of the basic editing set is ticked against [COVERAGE.md](../COVERAGE.md), with the sprint that built it and the test that proves it.
5. **The not-in-the-first-version list.** Each item is confirmed absent or clearly marked: multicam, speed ramps, smooth slow motion, curves and LUT files, further transitions, pen masks, effects beyond keying, generated transitions, automatic colour matching, Remotion compositions, Windows and Linux, recording, a 3D view inside the app.

### The project format

6. The format version is set to its first released value. From here on, rule 5 of the plan is binding: a change to a file's shape raises the version and brings an upgrade step.
7. The stored test projects of [P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md) get their 1.0 members: one image project and one video project that use every feature.
8. The schemas of all project files are published with the release.

### Guide and documents

9. The guide has its chapters on speech, audio and layouts, added by the sprints that built them. It is read through once as a whole.
10. A short manual for people: installing, keys and what they cost, the two project kinds, the layout of the app, the ways in for agents.
11. `PRIVACY.md` is complete: every command that sends data, what it sends, and to which provider (Gemini, Higgsfield, and ElevenLabs or OpenAI for speech). It also names the one request that goes to no provider: the update check, which contacts GitHub.
12. The ideas documents are brought up to date: what was proposed and is now built is marked as such.
13. The sample project gains a short talking-head clip with a bundled transcript, so captions and cutting by text can be tried without a key.

### Performance and stability

14. The benchmark sequences of [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md), [P3-S08](../phase-3-desktop-app/P3-S08-timeline-drawing-and-handling.md) and [P4-S04](P4-S04-cutting-by-text.md) are run on the release build on the oldest supported machine. The numbers are written into the release notes as what to expect.
15. A soak test: an hour of editing by a script that mixes app actions and CLI calls on one project. No crash, no lost change, no growth of memory.
16. Crash handling: a crash loses at most the action in flight, because every change is written at once. This is shown by killing the app at random moments.

### The release checklist

17. A trademark check on the name.
18. A read of the providers' terms: Gemini, Higgsfield, ElevenLabs, OpenAI.
19. No provider logos in the app, the documents or the release pages.
20. Licence texts for everything shipped. The licence check passes. The Blender scripts are in their GPL folder, and the reading of Blender's licence is confirmed: software that only starts Blender and exchanges files with it can be licensed freely.
21. The licences of the shipped media: the mannequin, the sample project's media, the fonts of the templates.
22. Contributor guide, code of conduct and the sign-off rule are in place and current.
23. The app and the CLI are signed and notarised; the updater feed and the Homebrew tap are updated; the MCP Bundle is rebuilt.
24. Release notes: what the product does, what it does not do yet, what it costs to use, and the known limits found on the way.

## Not in this sprint

- New features. A gap found here is fixed if the first version cannot stand without it, and otherwise goes into the release notes as a known limit and into the phase that covers it.

## Done when

- [ ] All ten example flows are done by hand on the release build.
- [ ] All seven agent tasks pass with two agents.
- [ ] Every item of the first-version list is ticked in the coverage list with its test.
- [ ] A project made with the image-project release of [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md) opens in 1.0.
- [ ] The soak test and the kill test pass.
- [ ] The release checklist is ticked.
- [ ] Version 1.0 is on GitHub Releases and in the Homebrew tap, or held back by a decision of the user with the reason written down.

## Tests

- Everything above is a test. What can be automated runs in CI; the flows by hand and the agent runs are recorded with notes.

## Open points

- **Decided (delegated):** the first version is stages 1 to 4.
- **The user's call:** the date, the version number, and whether anything on the checklist is waived.
- **Left without a decision in IDEA.md, section 8, not planned, and restated in the release notes:** recording from screen, camera or microphone; third-party providers and plug-ins; several people working on one project; translated captions.

## Risks

- **Scope.** The ideas documents name it as the second project-wide risk: four first-class outputs on top of a timeline editor is a lot. If phase 4 runs long, the image-project release of [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md) has already put something useful into people's hands, and a release after phase 3 without speech is the fallback.
- **Vendor change on release day.** The image model was days old when this plan was written. The capability tables are data, the live test suites show drift, and a release can ship with a corrected table without a new build of the logic.
