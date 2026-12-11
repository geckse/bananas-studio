# P2-S12 — 3D scenes I: Blender bridge, build, render, look

> Phase 2 · Full generation toolset · Scenes · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S10](../phase-1-first-slices/P1-S10-sequence-render.md), and the findings of [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md) |
| Needed by | [P2-S13](P2-S13-scenes-on-the-timeline.md), [P2-S14](P2-S14-scenes-dress-and-direct.md) |
| Components | [3D scenes and directed video](../../ideas/scenes-and-directed-video/TECH.md) |
| Size | L |

## Goal

The core can produce, render and show a rough 3D scene with Blender as the engine. A scene is a Blender file in the project folder. Blender runs in the background as a separate program, the way ffmpeg does: started with a script and some arguments, its output files picked up. The product gets no 3D renderer and no 3D editor of its own.

This sprint assumes Q30 was decided as proposed: Blender itself.

## Scope

### Finding Blender

1. The installed Blender application is found, or a path in the settings is used (Q34: brought by the person, not downloaded by the product).
2. A minimum version, 5.2 LTS as proposed. An older Blender is refused with the reason.
3. When no Blender is found, every scene command says so and where to get it. Every other command keeps working. This is tested on a machine without Blender.
4. The check is a function that `doctor` ([P2-S17](P2-S17-setup-sample-distribution.md)) calls.

### The scene folder

5. One folder per scene in `scenes/`: the `.blend` file, the script that built it if there is one, and a small JSON file with its shots, its element tags and the Blender version that saved it.
6. A shot names one camera and a range of video frames of the scene. One scene gives many shots that agree on where everything stands.
7. Scenes exist in both project kinds.

### Producing a scene

8. `scene build <script.py> [--name]` runs a Blender Python script in the background and saves the `.blend` into the scene folder. The script is kept beside the file it produced, so it can be read and run again.
9. `scene import <file>` converts glTF, USD, FBX, Alembic or OBJ to a `.blend` once, through Blender.
10. `scene info <scene>` lists cameras, objects with their tags, the frame range, the frame rate, and the shots.
11. `scene shot add <scene> <name> --camera <camera> --frames <from>..<to>`, `scene shot list`, `scene shot remove`.
12. Working in a running Blender needs nothing built: Blender's own MCP server lets an agent work there and save into the project folder. A scene folder that gained a `.blend` this way is taken in with `scene import`.

### Rendering

13. `scene render <scene> --shot <shot>` has Blender render the shot in plain grey: a script of ours replaces all materials with flat grey and sets a plain light, so every scene looks alike. At 720p, in the shape and at the frame rate of the sequence, or as given.
14. The render engine is the one [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md) found to work in the background on a Mac, with Cycles at few samples as the fallback.
15. Blender writes pictures; the core encodes them to the working format. The result is an asset whose origin record names the scene, the shot and the content hash of the `.blend`.
16. Rendering is a job with progress and can be cancelled. It costs nothing.
17. How detailed the grey render is follows [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md): too much detail is reported to confuse the video model.

### Looking

18. `scene snapshot <scene> --shot <shot> --at <time> -o <file>` renders one small picture.
19. `scene snapshot … --sheet` renders a contact sheet of the shot, so an agent can check the blocking before money is spent.

### Changing

20. `scene open <scene>` starts the person's Blender with the scene file.
21. The content hash of the `.blend` is stored with every render. When the file has changed, the next scene command notices, marks the grey render as out of date, and `scene render` makes it anew. Watching the folder and rendering by itself comes with the app in [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md).
22. A file saved by a newer Blender than the one installed is reported before anything is run.

### Element tags

23. If [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md) found it useful: a custom property on an object names the element it stands for, and each element gets its own flat colour in the grey render. `scene tag <scene> <object> <element>` sets it, and `scene info` lists the tags for prompt assembly.

### Starter kit

24. Templates ship as scripts and `.blend` files: an empty stage, a mannequin, and common camera moves (an orbit, a push-in, a pan). `scene build --template <name>` starts from one.
25. The mannequin is a free one whose licence allows shipping, as checked in [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md). A library of body movements is not part of this sprint (Q33 stays open).

### Licence

26. The scripts that run inside Blender are published under the GPL, in a folder of their own with its own licence file. The core only starts Blender and exchanges files with it.

## Commands

| Command | Does |
|---|---|
| `scene build <script.py> \| --template <name>` | Builds a scene by script |
| `scene import <file>` | Takes in a 3D file |
| `scene info <scene>` | Cameras, objects, tags, shots |
| `scene shot add\|list\|remove` | Manage shots |
| `scene render <scene> --shot <shot>` | The grey preview render |
| `scene snapshot <scene> --shot <shot> --at <time> [--sheet]` | Single pictures and contact sheets |
| `scene open <scene>` | Opens the scene in Blender |
| `scene tag <scene> <object> <element>` | Tags an object with an element |

## Not in this sprint

- Scene clips on the timeline, and the render with the scene's own materials: [P2-S13](P2-S13-scenes-on-the-timeline.md).
- Dressing the first frame and generating the directed shot: [P2-S14](P2-S14-scenes-dress-and-direct.md).
- The scene view in the app, and rendering again by itself after a save in Blender: [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md).
- A movement library for puppets: [P7-S04](../phase-7-ai-first-editing/P7-S04-puppets-that-move.md). A look-around view, depth and outline passes and generated props are not planned; see the [plan overview](../README.md#what-became-of-the-later-items).

## Done when

- [ ] A script builds a kitchen of boxes with a mannequin and a camera on a half circle, and `scene render` gives a grey clip in the working format.
- [ ] `scene snapshot --sheet` shows the blocking in one picture.
- [ ] After the scene is changed and saved in Blender, the old render is marked out of date and a new render differs.
- [ ] A glTF file imports as a scene.
- [ ] On a machine without Blender, scene commands explain what is missing and every other test passes.
- [ ] A scene built from each shipped template renders.
- [ ] The GPL folder holds every script that runs inside Blender, and nothing else does.

## Tests

- Tests with a stand-in for Blender (a small program that writes known pictures), so CI needs no Blender.
- A set of tests that run with a real Blender, by hand or on a machine that has it.
- Snapshot tests of the scene JSON.

## Open points

- **Decided 2026-12-11:** scenes can be produced, shown, rendered and played from the CLI; no 3D editor of our own; compatibility with Blender.
- **Q30, Q34, proposed, built here:** Blender itself, the installed one.
- **Q33, open:** where puppets and their movements come from. This sprint ships a mannequin; movement stays open.
- **To check before release:** the reading of Blender's licence, that software which only starts Blender and exchanges files can be licensed freely.
- **Facts from [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md):** the command-line options, the place of the executable, the import formats without add-ons.

## Risks

- **Blender as a dependency.** A large separate program with its own release rhythm. The stand-in keeps CI independent of it, the version check catches mismatches, and without Blender everything else still works.
