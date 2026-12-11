# P3-S13 — Graphics and scenes in the app

> Phase 3 · Desktop app · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S09](P3-S09-timeline-snapping-markers-ai.md), and [P2-S05](../phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md), [P2-S06](../phase-2-generation-toolset/P2-S06-graphics-brand-snippets-helper.md), [P2-S12](../phase-2-generation-toolset/P2-S12-scenes-blender-bridge.md) to [P2-S14](../phase-2-generation-toolset/P2-S14-scenes-dress-and-direct.md) for the commands behind it |
| Needed by | [P3-S14](P3-S14-sequences-export-wrap-up.md), [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md), [P7-S04](../phase-7-ai-first-editing/P7-S04-puppets-that-move.md) |
| Components | [Graphics](../../ideas/graphics/TECH.md), [3D scenes and directed video](../../ideas/scenes-and-directed-video/TECH.md), [desktop app](../../ideas/desktop-app/TECH.md) |
| Size | L |

## Goal

Graphics are picked, filled in and edited in place, and a 3D scene has a view of its own with "Open in Blender". Both are views onto things the core can already do; the app adds seeing, typing and clicking.

## Scope

### The graphics tab of the library

1. The graphics tab lists the text templates and animated snippets that ship with the product, the project's own templates, and the graphics already in the project. Each plays a short preview when pointed at.
2. Dragging one onto the timeline adds a graphics clip and opens its parameter form.
3. The form is built from the graphic's parameter file: text fields, numbers, colours, durations, pictures. The brand's colours and fonts are offered first.
4. "Save as template" on a graphics clip stores it with its parameters for reuse.

### The inspector for a graphics clip

5. The parameters of the selected graphic, the list of its text with fonts and sizes, and its takes.
6. Missing fonts are flagged with a "match to…" action.
7. A baking graphic shows progress on its clip and in the inspector. The last finished bake stays visible until the new one is done.

### Text in place over the preview

8. A click on a line of text of a graphics clip in the preview puts a cursor into it. The line is retyped there; font, size and colour are changed in the inspector; the artwork around it stays untouched.
9. This is the text editing of [P3-S05](P3-S05-image-editor-library-text-export.md), now over a video preview and at the playhead's time. Text that only appears at another moment is reached by moving the playhead.
10. Leaving the text writes the change through `graphic text set` and bakes the graphic again in the background.
11. A graphic that draws its own text shows its parameter field instead.

### The code editor

12. "Edit code" opens the graphic's entry file in a code editor (CodeMirror 6) in a tab, with the other files of its folder in a small list.
13. Beside it runs a live view in a sandboxed `<iframe>` with no access to the app's functions. A graphic in the frame-driven style is scrubbed live with a slider, because the app calls its function for any time. Other graphics play on their own clock in the live view and are exact only after baking; the view says so.
14. Saving writes the files through `graphic update` and bakes again.

### AI for graphics

15. "Generate graphic" makes an SVG from a prompt through Nano Banana 3 and places it. "Restyle" is offered if [P2-S05](../phase-2-generation-toolset/P2-S05-graphics-text-and-templates.md) found a way that works.

### The scene view

16. A scene opens in a tab from the library, where scenes are listed with the media, or from a scene clip. The tab has no 3D viewport.
17. It shows the grey preview video of the selected shot with a play button and a scrub bar; the list of shots with their camera and range; and the elements its objects stand for.
18. Three buttons:
    - **Render again** renders the grey preview.
    - **Open in Blender** starts the person's Blender with the scene file.
    - **Generate the shot** turns the scene into a finished shot. This is the AI action "turn a scene into a finished shot".
19. The three steps block, dress, drive are shown as a row with the state of each: the grey render; the dressed first picture, which opens in the image editor to be corrected; and the generated shot. Each step that costs money shows its estimate.
20. A switch shows the grey render, the dressed picture, or the generated shot, and a side-by-side view compares grey and generated at the same moments.
21. While the app is open it watches the scene folder. When the scene is saved in Blender, the preview is rendered again by itself, and shots generated from the old version are marked out of date. Rendering is free; nothing that costs money starts by itself.
22. Without Blender, the tab still plays existing renders and says what is needed for the three buttons.
23. A new scene is started from a template of the starter kit, or by importing a 3D file. The scene is then opened in Blender; the app does not build scenes.

### Scene clips on the timeline

24. A scene clip shows its grey render and its takes like any generated clip. Its right-click menu offers "Open scene", "Open in Blender", "Render again" and "Generate the shot".

## Not in this sprint

- A look-around view of the scene with three.js. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Rendering a person's own Remotion composition. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Captions: [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md).

## Done when

- [ ] A lower third is dragged from the library, filled with a name and a title, and sits on the timeline in the brand's look.
- [ ] A title's wording is changed by typing over the preview, and the bake follows.
- [ ] A frame-driven graphic is scrubbed live in the code editor's view, and the live view cannot reach the app's functions.
- [ ] A scene opens in its tab, its grey render plays, and its shots are listed.
- [ ] "Open in Blender", a change and a save there lead to a new grey render in the app with no further click, and to an out-of-date mark on the generated shot.
- [ ] "Generate the shot" runs dress and direct with the estimate shown at each step, and the result is a take of the scene clip.
- [ ] On a Mac without Blender, the tab explains itself and nothing else is affected.

## Tests

- Interface tests for the parameter form and for text in place.
- The sandbox test of [P3-S05](P3-S05-image-editor-library-text-export.md) for the live view.
- An end-to-end test of the scene view with the Blender stand-in, including the folder watcher.

## Open points

- **Decided 2026-12-11:** the app can produce, show, render and play a scene; there is no 3D editor of our own; an "Open in Blender" button.
- **Proposed in the ideas documents, built here:** the scene view with three buttons and no 3D viewport; live while edited, baked when composited.
- **To settle here:** whether the grey render after a save in Blender starts at once or after a short quiet time. Blender saves often; a few seconds of quiet is proposed.

## Risks

- **A live view that lies.** Unrestricted code on its own clock looks different live than baked. The view says which kind of graphic it is showing, and the guide recommends the frame-driven style for exactly this reason.
