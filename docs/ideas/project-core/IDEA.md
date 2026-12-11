# Project core — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

The project folder and everything that keeps it consistent: the data model, the two project kinds, the record of how each asset was made, takes, the history that makes undo work, jobs and costs, and the rules for several programs writing to one folder. Every other component reads and changes a project through this one.

## How it fits

- **Needs:** nothing else
- **Used by:** every other component
- **Built in:** Stage 1 with the minimum the first slices need (folder, kinds, assets with their origin, history). Takes, clean-up, packing and format upgrades in stage 2.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| Project | One project is one folder of readable files that the CLI works on |
| Project kinds | Two kinds, chosen when a project is created. An image project is only about making images with Nano Banana 3 and supports everything the model offers, layering above all. A video project has the timeline. Right-clicking an image in a video project opens it in the same image editor, in a new tab (decided 2026-12-11, see [image editor](../image-editor/IDEA.md)) |
| Takes | Every generated clip keeps its takes; regenerating never overwrites (delegated decision 2026-12-11) |

## Terms

- **Project kind**: image or video, chosen when the project is created.
- **Asset**: a file a clip points to (image, video, audio, graphic), with a record of how it was made.

## Origin record

- Every asset remembers its origin: prompt, model, settings, parent asset, elements and reference versions used ([references and elements](../references-and-elements/IDEA.md)), cost. The chain "image → layers → videos" stays visible, so anything can be regenerated or varied later without rebuilding the edit.

## Takes

Delegated decision 2026-12-11. A generation gives a different result each time, so every generated image, video and SVG keeps its takes.

- Regenerating adds a take and never overwrites one. One take is active; the others wait.
- A clip keeps its place, length and properties when its take is switched, so trying another take does not disturb the edit.
- Several takes can be requested at once, with the cost shown first.
- A contact sheet lays takes side by side for a person or an agent to compare.
- Switching the take of an image that was split marks its layers as out of date, the same way a changed reference does.
- Unused takes can be cleared to save space.

## Principles

- **The project folder is the truth.** Every command reads and writes the folder. A change made from the CLI or by an agent shows up in the open app.
- **Everything undoable.** Commands are recorded in the project together with their reverse, so undo works across CLI, MCP and app. An agent's batch of changes is one undo step, and an activity log shows what changed.

## Further decisions

| Topic | Decision |
|---|---|
| Takes and variations | Every generated clip keeps its takes; regenerating adds one and never overwrites |
| Disk use | The cache can always be deleted and rebuilds itself. A status command shows size by category, a clean command removes cache and unused takes, and a pack command zips a project without its cache for moving or archiving. Imported files are copied into the project; long footage can be linked instead |

## Risks

- **Several writers on one folder.** CLI, MCP and the app can all change the same project. Changes must not collide and must show up everywhere.

## Questions, decided and open

- Q25. **One kind of project or two?** Decided 2026-12-11: two. An image project is only about making images with Nano Banana 3 and supports everything the model offers; a video project has the timeline and opens its images in the same image editor, in a new tab ([image editor](../image-editor/IDEA.md)).
