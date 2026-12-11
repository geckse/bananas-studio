# CLI and MCP — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

The two ways in for agents and scripts: the `bananas` command-line tool, and the same commands offered as MCP tools. It also covers what teaches an agent (guide and skill pack), what lets it see (rendered frames), dry runs, and the setup commands.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md)
- **Used by:** agents, scripts and people at a terminal
- **Built in:** Stage 1, since the product is built CLI first: every feature exists as a command before it has a button. Guide, skill pack and setup commands in stage 2. Each feature component supplies its own commands.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| AI access | CLI first: every function is a command-line command working on a project folder. The same commands are offered to agents over MCP and used by the desktop app. No built-in chat. Common AI actions are also buttons in the UI (decided 2026-12-11) |

## CLI, MCP and AI in the UI

Decided 2026-12-11: the product is built CLI first. It contains no chat and no language model. The intelligence is whichever agent the person uses; the product only calls the generation models with the person's keys.

| Way in | What it is |
|---|---|
| CLI | A command-line tool that does everything: generate, edit and split images, animate, render 3D scenes, key, edit the timeline, transcribe, render frames, export. It works on a project folder. Built and tested first. |
| MCP | The same commands offered to agents as tools. No single agent is the target: any MCP client works, and an agent that has a shell can use the CLI directly instead. |
| Desktop app | The image editor, and in video projects the timeline, preview and panels, for working by hand on the same core as the CLI. It adds no abilities of its own. |
| AI buttons in the app | Common AI actions as buttons and right-click entries with a small prompt field: generate, edit by prompt, edit a selected area, split into layers, cut out an object, upscale, animate, turn a scene into a finished shot, cut out the subject of a video, transcribe. The prompt field talks to the image or video model only; there is still no chat. Multi-step work is left to agents. |

Command groups, the same in CLI and MCP (sketch, not a spec):

| Group | Examples |
|---|---|
| Project | Create an image project or a video project; upgrade an image project to a video project |
| Image | Generate; edit by prompt, inside a mask or with a marked-up copy; split into layers; cut out an object; add, reorder and change layers; generate an SVG; upscale. Available in both project kinds |
| Video | Image-to-video for a clip or a layer; extend a clip; generate a shot that follows a motion reference. Video projects only, like the Speech, Edit and Transparency groups |
| Scenes | Build a scene from a script, import a 3D file, list its cameras and shots, render the grey preview, render single frames, open it in Blender, dress its first frame, generate the finished shot |
| Speech | Transcribe a clip, read the words with their timings, delete words, remove filler words, make captions |
| See | Read the timeline, list assets, render a snapshot or contact sheet so the agent can look at the result, with the frames of the elements outlined on request |
| Edit | Add, move, trim, split clips; set properties and keyframes; manage tracks; speed, colour, transitions, masks, effects; edit the text of a graphic |
| Frame | Set the frame of a clip or a layer as CSS; add, read and remove its keyframes; read back where an element is at a given time; list, apply and save layouts ([frames and layout](../frames/IDEA.md)). Available in both project kinds, keyframes and layouts in video projects only |
| References | List, create and update elements; attach or replace references; say which elements a generation involves |
| Transparency | Key a clip, matte a clip, check the result |
| Graphics | Create or update a graphics clip from code, fill a template |
| Jobs | Start, check and cancel long-running generations; estimate cost first |
| Export | Render a sequence; export an image document flat or as layers |

Principles:

- **One command set.** CLI, MCP and the app call the same commands, so whatever an agent does a person can also do, and the other way round.
- **The project folder is the truth.** Every command reads and writes the folder. A change made from the CLI or by an agent shows up in the open app.
- **Everything undoable.** Commands are recorded in the project together with their reverse, so undo works across CLI, MCP and app. An agent's batch of changes is one undo step, and an activity log shows what changed.
- **The agent needs eyes.** Without rendered frames coming back, it edits blind.
- **Spending guard.** Generations cost real money on the person's keys. Show an estimate, allow a budget cap, ask above a threshold.
- **Async by default.** Video generation takes minutes. Clips appear as placeholders and fill in when the job finishes.

## Further decisions

| Topic | Decision |
|---|---|
| Working with agents | One guide text serves the CLI guide command, the MCP instructions and an installable skill pack. Five end-to-end test tasks with recorded provider answers are run by hand before each release. Every command that spends money or changes the project has a dry run showing cost and changes |
| Setup | A check command tests keys, helper programs and the system. Keys are stored with one command. A sample project with free bundled media renders without any key. One command registers the MCP server and installs the skill pack |

## Questions, decided and open

- Q2. **Onboarding.** Decided 2026-12-11: no single agent is the target; any MCP client works, and agents with a shell can use the CLI. Still open: how a non-technical person installs it and adds keys in under five minutes.
