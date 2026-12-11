# 3D scenes and directed video — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

Rough 3D scenes with puppets and cameras that show how a shot should move, and the route by which a video model renders the shot as directed. It covers producing, rendering and playing a scene, the use of Blender as the 3D engine, and motion references in general.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md), [AI providers](../ai-providers/IDEA.md), [media engine and export](../media-engine/IDEA.md), [image editor](../image-editor/IDEA.md), [references and elements](../references-and-elements/IDEA.md)
- **Used by:** [timeline and editing](../timeline-and-editing/IDEA.md), [desktop app](../desktop-app/IDEA.md)
- **Built in:** Stage 0 runs the blockout-to-video experiment (spike 13). Building, rendering and directing from the command line in stage 2. The scene view with "Open in Blender" in stage 3. Outside the product it needs an installed Blender.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| 3D scenes | A key part of the product. Rough 3D scenes with puppets and cameras are the reference for how a shot moves, and video models render the shot as directed. App and CLI can produce, show, render and play a scene. There is no 3D editor of our own; compatibility with Blender is wanted, up to an "Open in Blender" button (decided 2026-12-11) |

## Terms

- **Scene**: a rough 3D set-up of shapes, puppets and cameras with animation, kept as a Blender file.
- **Shot**: one camera of a scene over a range of frames.
- **Motion reference**: a clip that shows a video model how things and the camera should move. A rendered scene is the usual one.

## 3D scenes and directed video

Decided 2026-12-11: 3D scenes are a key part of the product. A rough 3D scene with puppets and a camera shows how a shot should move, and the video model renders the shot that way, as directed. The app and the CLI can produce such a scene, show it, render it and play it. The product gets no 3D editor of its own. Compatibility with Blender is wanted, up to an "Open in Blender" button.

How this is done is proposed below and not yet confirmed.

**Why.** A prompt is a poor way to describe movement. "The camera circles the table while Mia walks to the window" comes out differently on every attempt, and each attempt costs money. A grey 3D mock-up fixes the camera path, the positions and the timing at no cost, and the video model only has to supply the look. This is common practice by now: people block a shot in Blender, render it in plain grey and hand the render to a video model as a reference.

### Block, dress, drive

| Step | What happens | Made with |
|---|---|---|
| Block | A scene is set up from simple shapes, puppets and a camera and animated roughly. It is rendered as a plain grey video | Blender |
| Dress | The first frame of the grey video is turned into the finished look: the same composition and poses, but with the real characters, products and style from the references ([references and elements](../references-and-elements/IDEA.md)). The result is an ordinary image document and can be corrected in the image editor | Nano Banana 3 |
| Drive | The video model receives the grey video as its motion reference and the dressed frame as its start, and renders the shot | A video model that follows a reference video, through Higgsfield |

The finished video becomes a take of the same clip, and the grey video stays as its first take. A whole film can therefore be cut in grey first and turned into finished shots one by one, without the edit moving.

**Motion reference.** The idea behind the third step is general: any clip in the project can show a video model how to move. A rendered 3D scene is the main source. Footage of a person acting something out is another, and so is an animated graphic. References ([references and elements](../references-and-elements/IDEA.md)) say who and what is in the picture; the motion reference says how it moves.

### Scenes

- A **scene** is a rough 3D set-up: a stage, stand-in shapes, puppets, one or more cameras, and animation. It has to be unambiguous, not beautiful.
- A **shot** is one camera of a scene over a range of frames. One scene can give many shots, and they agree on where everything stands.
- Proposal: scene is a fifth clip kind. On the timeline a scene clip shows its grey render, the way a graphics clip shows its captured frames. Turning it into a finished shot happens in place.
- Proposal: a scene can also be the final picture. Rendered with its own materials, on a transparent background if wished, it is a finished 3D motion graphic on the timeline.
- Proposal: a scene can also sit in an image project, where a single frame of it sets the composition of a generated image.
- Idea to test: objects in a scene are tagged with the elements they stand for, and each element gets its own flat colour. The app can then write "the blue figure is Mia" into the prompt and attach Mia's references by itself.

### Blender

Proposal: use Blender itself, not only its file format. Blender runs in the background as a separate program, and the product contains no 3D renderer and no 3D editor.

| Need | How |
|---|---|
| Scene file | A Blender file (`.blend`) in the project folder. Anything Blender can import (glTF, USD, FBX, Alembic, OBJ) can become a scene |
| Produce | An agent writes a Blender script that builds the scene, and a command runs it. Or the agent works in a running Blender through Blender's own MCP server and saves into the project. Or a person builds the scene in Blender. Templates for common set-ups ship with the product |
| Render | A command has Blender render the shot in plain grey, in the sequence's shape and frame rate. Free, on the machine, repeatable |
| Show and play | The grey render plays on the timeline and in the preview like any clip. The CLI returns frames and contact sheets, so an agent can look at the blocking |
| Change | "Open in Blender" opens the scene file. Saving it there renders the preview again, and shots generated from the old version are marked out of date ([references and elements](../references-and-elements/IDEA.md)) |

What this costs: Blender has to be installed in a recent version, though only for projects that use scenes. A scene cannot be looked around in or changed inside the app; that happens in Blender. A simple look-around view can come later.

The alternative is an own scene format with an own 3D view, which is how the open source tool Blockout works. It gives a live view and needs no Blender. But it means building staging tools, puppets and a movement library, which is a 3D editor in all but name, and Blender compatibility would shrink to exporting files.

### Open points

- **Does the model follow?** Reports say camera path, layout and timing carry over well, exact shapes do not, and one report describes a mirrored result. Too much detail in the grey render is said to confuse the model.
- **Which models.** Higgsfield's API lists several that take a reference video: Seedance 2.5, Kling O3 and Kling Omni for whole shots, Kling Motion Control and Genjutsu for putting a performance onto a character. Their limits are not documented.
- **Puppets and their movement.** A free mannequin is easy to ship. A library of movements (walk, sit, wave) needs a source whose licence allows shipping it. An agent can animate positions and cameras by script; convincing body movement is harder.
- **Rendering in the background on a Mac.** Blender's fast renderers need the graphics card. Whether they run without a window has to be tested.
- **Licence.** Blender is under the GPL. Scripts that run inside Blender must be GPL as well. The rest of the product only starts Blender and exchanges files with it, which should leave its own licence untouched. To be confirmed before a release.

## Example flows

**Directed shot.** The agent writes a script that builds a kitchen from boxes, puts a mannequin at the counter and moves the camera in a half circle around it over six seconds. One command renders it in grey. Nano Banana 3 dresses the first frame with Mia's character sheet and the look of the series. The video model gets the grey render and the dressed frame and returns the shot with that camera move. The move is too fast: open the scene in Blender, stretch it, save, and generate again.

**Grey cut first.** Block every shot of a 30-second ad as scenes and cut the grey renders on the timeline until the timing works. Only then spend money: the shots are turned into finished video one by one, each staying in its place.

## Risks

- **Blender as a dependency.** Scenes need a recent Blender on the machine, a large separate program with its own release rhythm. A file saved by a newer Blender may not open in an older one. Without Blender everything else still works.
- **Following is not copying.** A video model keeps the camera path, layout and timing of a reference, not its exact shapes. How faithfully depends on the model and has to be measured.
- **Puppets need movement.** Blocking positions and cameras is easy. Believable body movement needs a movement library or acted footage, and no source for a library is in hand yet.

## Questions, decided and open

- Q29. **3D scenes.** Decided 2026-12-11: a key part of the product. Rough 3D scenes direct how a shot moves; app and CLI produce, show, render and play them; there is no 3D editor of our own.
- Q30. **Blender itself, or only its file formats?** Proposed: Blender itself as the 3D engine, run in the background, with `.blend` as the scene file and an "Open in Blender" button. The price is that scenes need Blender installed. The alternative is an own 3D view on glTF files, with export to Blender.
- Q31. **Is a scene a fifth clip kind?** Proposed: yes.
- Q32. **Can a scene also be the final picture?** Proposed: yes. Rendered with its own materials it is a finished 3D motion graphic.
- Q33. **Where do puppets and their movements come from?** Open. A free mannequin can ship with the product; a movement library needs a source whose licence allows shipping it.
- Q34. **Is Blender downloaded by the product or brought by the person?** Proposed: the installed Blender is used. If none is found, the setup check says so and offers the download.

## Facts to re-verify

- Blocking shots in 3D for video models, as found on 2026-12-11 in creator guides and vendor posts, none of them independent tests. The usual route renders a Blender scene of simple shapes in plain grey, restyles its first frame with an image model while keeping composition and poses (Nano Banana is named), and gives a video model the grey render as reference video and the restyled frame as start. Seedance 2.5 and Kling O3 are named as following well. Reported limits: layout, camera path and timing are kept but not exact shapes; one report of a mirrored camera path; too much detail in the render confuses the model; the model does not repair a blocking mistake.
- Higgsfield API, models that take a reference video, from its model index on 2026-12-11: Genjutsu (motion transfer, object swap, restyle; $0.154 per second; a Light version at $0.074 uses the first 15 seconds); Kling 3.0 Motion Control, standard and pro (a character image plus a video, with an optional prompt and settings for the original sound and the character's orientation); Kling 2.6 Motion Control; Kling O3 and Kling Omni (video reference, video edit, first and last frame, image reference; O3 at $0.068 per second); Seedance 2.5 (up to 30 seconds from text, image, video or audio; $0.118 per second); Wan 2.6 and 2.7 (optional video references). Not found: length and size limits for the reference video, and how a file on the machine reaches the API.
- Seedance 2.5 according to another provider's documentation: up to 10 reference videos of under 30 seconds together and up to 30 images, named in the prompt as `@Video1` and `@Image1`. The reference video carries movement, camera path and pacing together; taking only the camera is done by saying so in the prompt.
- Kling 3.0 Motion Control according to other providers: the reference video should be at least 3 seconds long; the output runs up to 10 or 30 seconds depending on the orientation setting.
- Blender: 5.2 LTS was released 2026-07-14 and is supported until July 2028; 5.3 followed on 2026-11-10. Blender Lab has offered an official MCP server since April 2026, for Blender 5.1 and later. Higgsfield offers its own Blender plug-in, also for 5.1 and later, which generates video from the viewport with Seedance 2.5.
- Blender's own pages refused automated reading, so these are unchecked: the command-line options for rendering in the background and running scripts, the list of import formats, and whether the fast renderers work in the background. Older developer statements say EEVEE and Workbench cannot render without a display; whether a Mac with a logged-in user is enough, and what changed in version 5, is not known.
- Blender licence, as its FAQ is quoted in search results: scripts that use Blender's Python API must be published under the GPL; software that runs outside Blender, uses none of its code or API and only produces data for it can be licensed freely.
- Prior art: Blockout, an open source previs app (Apache 2.0, Electron and three.js, no Blender). Per shot it exports a shaded reference video, optional depth and normal videos, stills, a prompt text and a workflow file, and it hands scenes to Blender as glTF with an import script. Its design notes say a Blender add-on was considered and rejected. Intangible is a commercial product in the same field.
- Puppets: a CC0 prototyping mannequin with glTF and Blender files, and a free rig for it, were found; their licences are to be confirmed. No source for a movement library was checked.

## Sources

- [Video generation — Higgsfield API docs](https://docs.higgsfield.ai/docs/models/video-generation)
- [Kling 3.0 Motion Control (Pro) — Higgsfield API reference](https://open.higgsfield.ai/models/kling-video/v3/motion-control/pro/api-reference)
- [Higgsfield for Blender](https://higgsfield.ai/blog/higgsfield-blender-plugin)
- [Blender to Seedance 2.5: a 30-second one-shot — Higgsfield creator post](https://higgsfield.ai/@valxbst/blogs/previz)
- [Claude, Blender, Higgsfield and Seedance 2.5 — creator post with the mirrored result](https://note.com/tkvrpg/n/nfa791c421336?hl=en)
- [Motion and performance transfer with Seedance 2.5 — Runware docs](https://runware.ai/docs/models/bytedance-seedance-2-5/guides/motion-control)
- [Kling 3.0 Motion Control — Replicate](https://replicate.com/kwaivgi/kling-v3-motion-control)
- [Kling 3.0 Motion Control API notes — APIDot](https://github.com/APIDotAI/kling-3-0-motion-control-api)
- [Blender for AI filmmaking: the 2026 guide — Flick](https://flick.art/blog/blender-ai-filmmaking)
- [Blender previz with Seedance — Hinton Studios](https://www.hintonstudios.com/blog/opus-5-5-blender-previz-seedance)
- [Blockout to video — MCP for Blender](https://www.mcp-for-blender.com/blog/blockout-to-video)
- [Blender + Seedance vs. Intangible](https://www.intangible.ai/blog/blender-seedance-vs-intangible)
- [Blockout — open source previs app](https://github.com/wassermanproductions/blockout)
- [Blockout design notes](https://github.com/wassermanproductions/blockout/blob/main/docs/DESIGN.md)
- [Blender 5.2 LTS](https://www.blender.org/releases/5-2/)
- [Blender FAQ](https://www.blender.org/support/faq/)
- [Blender MCP server guide — MCP Playground](https://mcpplaygroundonline.com/blog/blender-mcp-server)
- [Blender issue: headless rendering with Workbench and EEVEE](https://developer.blender.org/T64316)
- [Prototyping Mannequin, CC0](https://burning-barb.itch.io/mannequin)
