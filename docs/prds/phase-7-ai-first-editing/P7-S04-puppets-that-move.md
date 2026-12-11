# P7-S04 — Puppets that move

> Phase 7 · AI-first editing · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) for directed video, [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) for the Blender bridge, [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) for the scene view |
| Needed by | nothing in the plan |
| Components | [3D scenes and directed video](../../ideas/scenes-and-directed-video/TECH.md) |
| Size | L |

## Goal

A puppet in a scene can walk, sit, wave and turn. Until now a scene could move its camera and slide its puppets from place to place, and the ideas documents name the gap as a risk: blocking positions and cameras is easy, believable body movement needs a source. This sprint finds the source and closes Q33.

## Scope

### The check first

1. **A movement library.** Sources of recorded body movement whose licence allows shipping them with an MIT or Apache 2.0 product. For each: the licence text, the format, and whether its skeleton can be carried over to the mannequin shipped in [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md).
2. **Movement from footage.** Apple Vision reads a body pose in three dimensions from video. Measured on a person filmed with a phone: is the result steady enough to block a shot, after smoothing?
3. **Movement from text.** Whether a model that writes a movement from a description can be reached with a licence that fits. If not, this route is recorded as not built.
4. The report says which routes hold. At least one must, or the sprint stops and Q33 stays open with the reasons written down.

### Movements on a puppet

5. A movement is an ordinary animation in the scene's Blender file, put there through the bridge of [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md). It can be changed in Blender afterwards, and it opens outside the product.
6. `scene move <scene> <puppet> <movement> [--from <time>] [--to <time>]` applies one over a stretch of time. Several in a row blend into each other over a short overlap.
7. Movements that travel, such as a walk, take a path: `--to-point <x,y>` or `--along <named path in the scene>`. The speed along the path is matched to the stride, so the feet do not slide more than a rough blocking allows.
8. `scene info` of [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) lists a scene's puppets with their movements. `scene move --clear <puppet>` removes them.
9. Applying a movement changes the Blender file, so the grey preview is rendered again and shots generated from the old version are marked out of date, by the marking of [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md).

### Route A: the library

10. A starter set ships with the product, if a source passed the check: walk, run, sit down, stand up, turn, wave, point, pick something up, and a standing idle.
11. The movements are fitted to the shipped mannequin once, at build time, and stored as files. Nothing is fitted on the person's machine.
12. `scene moves` lists the library with a small picture each.
13. The licence of each movement is recorded in the repository and shown by `scene moves --licence`.

### Route B: from footage

14. `scene move <scene> <puppet> --from-clip <clip> [--range <from>..<to>]` reads the body pose of a person in a clip of the project, video frame by video frame, and puts it onto the puppet.
15. The pose is smoothed, and feet that should stand still are held still where that can be told.
16. It runs on the machine and costs no money. It is a job with progress, and it reads the proxy of long footage ([P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md)).
17. One person per clip. With several in the picture, `--pick <n>` chooses, from a numbered snapshot.
18. This is the cheap way to get a specific movement: act it out in front of a phone.

### Route C: from text

19. Built only if the check found a model: `scene move <scene> <puppet> --text "<description>"`, as a job, paid or on the machine as the model requires.

### The starter kit

20. The scene templates of [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) gain ones that use movement: a person walking through a room, two people at a table.
21. The agent test task "Directed shot" of [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) is changed so that its mannequin walks.

### With directed video

22. The grey render now shows a figure that moves like a person, and `video direct` of [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) follows it as it follows the camera.
23. The guide says when to use which: a scene with a moving puppet for a planned shot with camera and positions; the performance route of [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md), which puts acted footage onto a character image directly, when only the acting matters and there is no set.

### In the app

24. The scene view of [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) lists the puppets of a scene and their movements along the shot's time.
25. "Add movement" on a puppet opens the library with its small pictures. "From a clip" picks a clip in the library.
26. There is still no 3D viewport. The result is seen in the grey preview, which renders again after each change.

### Licences

27. The scripts that run inside Blender stay in the GPL folder set up in [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md). Movement data is data, not code, and carries its own licence, recorded per file.

## Commands

| Command | Does |
|---|---|
| `scene moves [--licence]` | The movement library |
| `scene move <scene> <puppet> <movement> [--from] [--to] [--to-point\|--along]` | A movement from the library |
| `scene move <scene> <puppet> --from-clip <clip> [--range] [--pick]` | A movement read from footage |
| `scene move <scene> <puppet> --text "<description>"` | A movement from a description, if the check allowed it |
| `scene move <scene> --clear <puppet>` | Removes a puppet's movements |

## Not in this sprint

- Faces, hands and fingers. Blocking needs the body.
- Movement for anything but the shipped mannequin and puppets rigged like it.
- A look-around view of the scene in the app. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).

## Done when

- [ ] The check is written, with licences.
- [ ] A puppet walks from one point to another by one command, and its feet hold roughly.
- [ ] A movement acted in front of a phone is recognisable on the puppet.
- [ ] A directed shot generated from a scene with a walking puppet shows a person walking that path.
- [ ] A movement applied by command can be opened and changed in Blender.
- [ ] The licence of everything shipped is recorded, and the licence check passes.
- [ ] Q33 has its answer in the ideas documents.

## Tests

- A bridge test: a movement applied to the mannequin gives the expected positions of hips and feet at set times.
- A pose test with a made clip of a stick figure.
- The changed agent test task, against recorded answers.

## Open points

- **Open (Q33):** where puppets and their movements come from. Closed here.
- **Proposed in the ideas documents:** puppet movement generated from text or taken from footage, later; a movement library that needs a source whose licence allows shipping.
- **Facts to check first:** sources and licences for movement data; three-dimensional body pose from Apple Vision; a text-to-movement model.
- **Proposed by this plan:** movements as ordinary Blender animation applied by one command; paths for movements that travel.

## Risks

- **No library with a fitting licence.** Then route B carries the sprint: every movement is acted once and kept in the project. That is slower, and it is honest about what can be shipped.
- **Pose from one camera is rough.** Depth is guessed, and limbs hidden behind the body jump. Smoothing hides some of it. The bar is blocking, not animation.
