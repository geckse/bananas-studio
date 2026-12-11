# P2-S16 — Guide, skill pack and agent test tasks

> Phase 2 · Full generation toolset · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S02](P2-S02-nano-banana-generating-and-layers.md) to [P2-S15](P2-S15-project-care.md) |
| Needed by | [P2-S17](P2-S17-setup-sample-distribution.md), and every release |
| Components | [CLI and MCP](../../ideas/cli-and-mcp/IDEA.md) |
| Size | L |

## Goal

An agent can learn the product from the product itself and finish whole jobs with it. One guide text is written once and serves three places. Five end-to-end tasks show, without spending money, whether agents can really do the work. The command set is checked as a whole, now that it is complete for the generation side.

## Scope

### One guide text

1. One guide text in the repository, in chapters. It feeds three things, so they are never out of step:
   - `bananas guide [chapter]` on the command line.
   - The instructions the MCP server sends on connect. They are the short opening chapter with pointers to the rest, and the other chapters are reachable through a `guide` tool.
   - An installable skill pack for agents.
2. The chapters:

   | Chapter | Holds |
   |---|---|
   | Start | What the product is, project kinds, the folder, undo and batches, looking with `snapshot`, money and `--dry-run` |
   | Images | Generate, split, edit, masks and marks, cut-outs, takes, upscaling last, export |
   | Motion | The three ways to put a layered image in motion and which shot wants which; drafts and finals; loop and extend; keying and matting |
   | Frames | The supported CSS properties, the starting values, keyframes and easing, percent against pixels, what is refused |
   | Graphics | The rules for writing a graphic: transparent background, the frame-driven function, the helper, parameters, fonts, brand properties, what the sealed page may and may not do |
   | References | Elements, mentions, detection, what out of date means, regenerating on request |
   | Scenes | Block, dress, drive; what a scene script should and should not contain; working through Blender's own MCP server; what a video model keeps of a reference |
   | Recipes | The example flows of the ideas documents as rows of commands |

3. The guide states limits plainly: what is not supported, what costs money, what cannot be undone.

### Help texts and errors

4. Every command's help text is read through as an agent would read it: what it does, what it changes, what it costs, one example.
5. Every stable error code has a sentence on what to do next.
6. What the spike 8 report found misleading is fixed here.

### The command set as a whole

7. A test walks every command and checks the rules of the plan: `--json` output that fits its schema, a help text, a check of the project kind, an entry in the history with a reverse or a stated reason why not, `--dry-run` where it spends or changes, and a line in `PRIVACY.md` where it sends data.
8. The MCP tool list is compared with the command list, as in [P1-S07](../phase-1-first-slices/P1-S07-mcp-server.md), now with over a hundred commands. If MCP clients cope badly with that many tools, the tools are grouped here.

### Agent test tasks

9. Five end-to-end tasks, each given to an agent as one plain request, run against recorded provider answers, and checked by rules on the resulting project folder.

   | Task | Request, in short | Checked by |
   |---|---|---|
   | Poster | A 4:5 poster for a product, layered, with a headline, exported flat and as layers | A document with layers, a vector layer with the wording, two export files |
   | Product ad | A 9:16 ad from product photos, with a moving background and a title, also in 1:1 | An element with references, two sequences, a generated video clip, a graphics clip, two renders |
   | Recurring character | Three images of one character; then her sheet changes and the images are brought up to date | An element, three assets made with the old reference and marked out of date, new takes made with the new one |
   | Directed shot | A six-second shot of a kitchen with a camera move, blocked in 3D first | A scene with a shot, a grey take and a generated take on one clip |
   | Fix and vary | In an existing project, change the colour of one layer, pick the best of four takes, and undo a mistake | Takes on the layer, one active, the history showing a batch and its undo |

10. A harness replays the recorded provider answers through a local server, so the tasks spend nothing and repeat.
11. The tasks are run by hand before each release, with at least two different agents. The rules are checked by a script.
12. A sixth and seventh task (talking head, explainer) are added in [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md), when speech exists.

### The skill pack

13. The skill pack is built from the guide text by a script: the chapters, the command list with one-line descriptions, and the recipes.
14. Installing it is part of `setup agent` in [P2-S17](P2-S17-setup-sample-distribution.md).

## Commands

| Command | Does |
|---|---|
| `guide [chapter]` | Prints the guide or one chapter |

## Not in this sprint

- Registering the MCP server with clients and installing the skill pack: [P2-S17](P2-S17-setup-sample-distribution.md).
- Chapters on speech, layouts and the editing features. Each is added by the sprint that builds the feature, under rule 7 of the plan.

## Done when

- [ ] `bananas guide`, the MCP instructions and the skill pack come from one source, and a test fails when they differ.
- [ ] The walk over all commands passes.
- [ ] Each of the five tasks has been completed by two different agents from its one request, and the rule checks pass.
- [ ] An agent that has only the MCP connection, and no other knowledge of the product, completes the poster task.
- [ ] The fixes asked for by the spike 8 report are made.

## Tests

- The walk over all commands, as an automated test.
- The rule checks of the five tasks, as scripts.
- The task runs themselves, by hand, with notes on where agents went wrong.

## Open points

- **Decided (delegated):** one guide text for the guide command, the MCP instructions and a skill pack; five tasks with recorded answers, run by hand before each release.
- **Chosen by this plan:** which five tasks.
- **To settle here:** whether the MCP tools are grouped, from what the task runs show.

## Risks

- **A guide that describes a wish.** The guide is written from the commands as they are, and the recipes in it are run as tests. A recipe that no longer runs fails the build.
- **Recorded answers hide real behaviour.** The tasks prove that an agent can drive the product, not that the models deliver. The live runs of the three phase demos cover that side.
