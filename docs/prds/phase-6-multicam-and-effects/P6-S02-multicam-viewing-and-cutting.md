# P6-S02 — Multicam II: grid view and cutting between angles

> Phase 6 · Multicam and effects · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P6-S01](P6-S01-multicam-sync.md), and [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md) for playback |
| Needed by | [P7-S03](../phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md), [desktop app](../../ideas/desktop-app/TECH.md) |
| Size | L |

## Goal

The angles of a group are seen side by side while they play, and the cut is made by switching angle. On the timeline a multicam cut is ordinary clips, so everything else in the product works on it.

## Scope

### Spike 10, second half: the grid

1. Play four long recordings as a grid from their proxies, in step with the sound, and cut between them while they play.
2. Measure dropped video frames, memory, and the delay between pressing a key and seeing the cut.
3. If four streams at proxy size do not hold on the test machine, the answers are smaller proxies for the grid, or a grid at half the frame rate; the report says which.

### A group on the timeline

4. `multicam place <group> [--track] [--at] [--angle <n>]` puts a group on a timeline as a multicam clip. It shows one angle at a time, and it plays the group's sound.
5. A multicam clip is a clip like any other: it has a frame, keyframes, colour, masks, and it can be trimmed and split.
6. Which angle is shown is a property that changes at cut points along the clip. Stored, it is a list of moments with the angle that starts there.
7. Sound stays continuous across angle cuts, because it comes from the group's sound source and not from the angle shown.

### Cutting by switching angle

8. `multicam cut <clip> --at <time> --angle <n>` switches the angle from that moment on.
9. `multicam angle <clip> <cut> <n>` changes the angle of a piece already cut. `multicam move <clip> <cut> <time>` moves a cut point, which is a roll between two angles: nothing else shifts.
10. `multicam cuts <clip>` lists the cuts. `multicam uncut <clip> <cut>` removes one.
11. A whole cut can be given at once as a list of times and angles, which is how an agent works: `multicam cut <clip> --plan <file|->`.
12. The speech track of [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md) gives the moments worth cutting at: `speech find` and the pauses between sentences.

### The grid

13. The compositor renders up to four angles as a grid from the proxy files, each with its name and number, with the shown angle outlined.
14. The grid plays in step with the sound, by the same clock as normal playback.
15. `render grid <group|clip> [--from] [--to]` writes the grid as a video file, and `render frame --grid` as a still, so an agent can see all angles of a moment.
16. Export never uses the grid or the proxies: it reads the full-quality file of the angle shown at each moment.

### In the app

17. A multicam viewer: the grid beside the normal preview, shown when a multicam clip is selected or a group is opened.
18. While playing, pressing 1 to 4 or clicking an angle cuts to it at the playhead. Playback does not stop.
19. Paused, the same keys change the angle of the piece under the playhead.
20. On the timeline, a multicam clip shows its cut points and the angle of each piece by colour and number. A cut point is dragged to roll it.
21. "Flatten" turns a multicam clip into ordinary clips of the angle assets, one per piece, for work that needs them apart. It can be undone but not reversed later.
22. A sign on the viewer when video frames are dropped, as in [P3-S07](../phase-3-desktop-app/P3-S07-playback-engine.md).

### With layouts

23. Angles can also be shown together in the finished video, not only chosen between: each angle of a group can be placed as its own clip, in step, and arranged with the layouts of [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md). `multicam place --all` does that.

## Commands

| Command | Does |
|---|---|
| `multicam place <group> [--track] [--at] [--angle] [--all]` | Puts a group on a timeline |
| `multicam cut <clip> --at <time> --angle <n>`, `multicam cut <clip> --plan <file>` | Switches angle |
| `multicam angle\|move\|uncut <clip> <cut> …`, `multicam cuts <clip>` | Change and read the cuts |
| `multicam flatten <clip>` | Turns it into ordinary clips |
| `render grid <group\|clip>`, `render frame --grid` | All angles in one picture |

## Not in this sprint

- An agent that picks the angle by who is speaking: [P7-S03](../phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md). The commands it needs are all here: the grid render, the speech track, and `multicam cut --plan`.
- More than four angles, and sync by timecode.

## Done when

- [ ] The spike 10 report has its grid half.
- [ ] Four angles of several minutes play as a grid without dropped video frames on the test machine.
- [ ] A person cuts between angles with the number keys while the grid plays, and the cuts land on the video frame where the key was pressed.
- [ ] The sound has no click or gap at an angle cut.
- [ ] An export shows the right angle at every moment, at full quality, checked with burnt-in angle names.
- [ ] An agent cuts a three-minute recording from a plan file, using the speech track for the moments.
- [ ] A cut point is rolled, and nothing after it moves.
- [ ] A multicam clip takes a frame, a colour correction and a mask like any clip.

## Tests

- Golden frames of the grid and of an export across several angle cuts.
- A timing test of the grid against the sound clock.
- Unit tests of the cut list: add, move, remove, never two cuts at one time, never a cut outside the clip.

## Open points

- **Decided 2026-12-11:** multicam is required; up to four angles; viewed side by side, cut by switching angle.
- **Proposed in the ideas documents, built here:** the compositor renders up to four angles as a grid, from proxy files.
- **Proposed by this plan:** the multicam clip with a list of angle cuts; continuous sound from the group; flatten; `render grid` for agents; all angles placed at once for layouts.

## Risks

- **Key to picture delay.** A cut that lands late feels wrong, and people will cut by ear. The cut is recorded at the playhead time when the key went down, not when the picture changed.
