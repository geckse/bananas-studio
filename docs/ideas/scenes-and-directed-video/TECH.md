# 3D scenes and directed video — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### User interface

| For | Tech | Status | Why |
|---|---|---|---|
| Scene view | A tab for a scene: its grey preview video, the list of shots (camera and frame range), the elements its objects stand for, and three buttons: render again, open in Blender, generate the shot. No 3D viewport | Proposed | Shows and plays a scene without any 3D code in the app |

### Project and data

| For | Tech | Status | Why |
|---|---|---|---|
| Scenes | One folder per scene in `scenes/`: the Blender file, the script that built it if there is one, and a small JSON file with its shots (camera and frame range), its element tags and the Blender version that saved it | Proposed | A scene stays an ordinary Blender file that opens outside the product |
| Scene changes | The Blender file's content hash is stored with every render and with every shot generated from it. A new hash renders the preview again and marks the generated shots out of date | Proposed | The same marking as after a reference change |

### CLI and MCP

| For | Tech | Status | Why |
|---|---|---|---|
| Scene commands | `scene build` (runs a Blender script), `scene import`, `scene info`, `scene render`, `scene snapshot`, `scene open`; `image dress` makes the first frame in the final look; `video direct` generates the shot from a motion reference | Decided (produce, show, render and play from the CLI, 2026-12-11), Proposed (shape) | An agent blocks a shot, looks at it and directs the video without the app |

### AI providers

| For | Tech | Status | Why |
|---|---|---|---|
| Motion reference | Video generation accepts a clip or a shot as its motion reference. The capability table records which models take a reference video, how many, and how long | Decided (directed video, 2026-12-11), Proposed (mechanism) | One mechanism for scenes, acted footage and animated graphics |
| Dressing the first frame | A Nano Banana 3 edit of the grey first frame, with the elements' references and the instruction to keep composition and poses. The result is an image document | Proposed | The step the published guides describe; it uses the edit path that exists anyway |

### 3D scenes

Decided 2026-12-11: scenes can be produced, shown, rendered and played from the app and the CLI, there is no 3D editor of our own, and compatibility with Blender is wanted ([IDEA.md](IDEA.md)). The rows below are the proposed way to do it.

| For | Tech | Status | Why |
|---|---|---|---|
| 3D engine | Blender itself, started as a separate program in the background. No 3D renderer, viewport or editor in the product | Proposed | Compatibility by construction, and the least to build |
| Scene file | A `.blend` file. Other formats Blender imports (glTF, USD, FBX, Alembic, OBJ) are converted to `.blend` once, on import | Proposed | One format inside the project; "Open in Blender" needs no conversion |
| Producing a scene | A Blender Python script, written by an agent or taken from a template, run by Blender in the background and kept beside the `.blend` it produced | Proposed | Agents write Blender scripts well; a script is readable and can be run again |
| Working in a running Blender | Nothing to build: Blender's own MCP server lets an agent work in a running Blender and save the scene into the project folder | Proposed | The same agent can be connected to both MCP servers |
| Preview render | Blender renders the shot to frames, which are encoded to the working format. A script of ours replaces all materials with flat grey and sets a plain light, so every scene looks alike. 720p at the sequence's frame rate | Spike 13 | A reference video has to be clear, not beautiful |
| Render engine | EEVEE or Workbench, which need the graphics card; Cycles with few samples as the fallback | Spike 13 | Whether the fast engines render in background mode on a Mac is unconfirmed |
| Finished render | The same command without the grey override, with a transparent background on request, baked to HEVC with alpha | Proposed | A scene can also be the final picture, as a 3D motion graphic |
| Shots | A shot names one camera and a frame range of a scene | Proposed | One set gives many shots that agree on where things stand |
| Frames for agents | Single frames and contact sheets of a shot, rendered small | Proposed | The agent checks the blocking before money is spent |
| Open in Blender | Starts the person's Blender with the scene file. The folder watcher notices the save and renders the preview again | Proposed | Blender is the 3D editor |
| Finding Blender | The installed application, or a path in the settings; a minimum version (5.2 LTS proposed); `doctor` reports what it found and offers the download | Proposed | Scenes are optional, so Blender is not shipped with the product |
| Element tags | A custom property on an object names the element it stands for, and each element gets a flat colour in the grey render. A script lists them for prompt assembly | Idea to test | Lets the prompt say which figure is who |
| Starter kit | Templates as scripts and `.blend` files: an empty stage, a mannequin, common camera moves | Proposed; movements open | A first scene without knowing Blender |
| Licence of the Blender scripts | The scripts that run inside Blender are published under the GPL, in a folder of their own. The core only starts Blender and exchanges files with it | To check before release | Blender's FAQ requires the GPL for scripts that use its API |
| Look-around view | A glTF export shown with three.js in the app | Later | The grey video already covers showing and playing |

## Choices that need a sentence more

**Blender is the 3D engine.** A scene is a Blender file, and Blender renders it. The core treats Blender the way it treats ffmpeg: a separate program that it starts with a script and some arguments, and whose output files it picks up. This gives full compatibility without reading Blender's file format, and it keeps 3D code out of the product. A scene reaches the timeline the way a graphic does: rendered once into a video that stands in for it, and rendered again when its source changes.

## Alternatives considered

| Option | What it offers | Why not now |
|---|---|---|
| An own 3D view and scene format on three.js and glTF, the route of the open source tool Blockout | A live 3D view in the app; no Blender needed | Needs staging tools, puppets and a movement library of our own, which is a 3D editor in all but name, and Blender compatibility would shrink to export. A three.js scene written by an agent already works as a graphics clip and can serve as a motion reference. |
| Reading `.blend` files without Blender | No dependency on an installed Blender | The format mirrors Blender's internal data. Evaluating rigs, modifiers and animation needs Blender itself. |
| Blender as a Python module inside the product | No separate program to find | Would pull Blender's GPL code into the product and needs a Python runtime. From memory, not checked. |

## Spikes

- Spike 13. **Blockout to video.** Build a grey scene by script: a room of boxes, one walking mannequin, a camera moving in an arc. Render it in background mode on a Mac with each engine and time it. Dress the first frame with Nano Banana 3. Send the grey render and the dressed frame to Seedance 2.5 and to Kling O3 through Higgsfield, and a mannequin performance to Kling 3.0 Motion Control. Judge how closely camera path, positions and timing are followed, and watch for mirrored results. Record how a video on the machine reaches the API, the limits on its length and size, and the price.

## Later

- **More from a scene**: depth and outline passes for models that take them, a look-around view in the app, props generated as 3D models from an image, and puppet movement generated from text or taken from footage.

## Facts to re-verify

- From memory, not checked: Blender's command-line options (`--background`, `--python`, `--render-anim`, `--render-output`, `--engine`), the place of its executable inside the macOS application, that it imports glTF, USD, FBX, Alembic and OBJ without add-ons, and that three.js plays glTF files with rigged characters.
