# P2-S03 — Nano Banana 3 in full II: edit chains, marks, large masks, presets, batch

> Phase 2 · Full generation toolset · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S02](P2-S02-nano-banana-generating-and-layers.md) |
| Needed by | [P2-S16](P2-S16-guide-and-agent-tasks.md), [P3-S03](../phase-3-desktop-app/P3-S03-image-editor-prompt-takes-ai.md), [P3-S04](../phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) |
| Components | [Image editor and image projects](../../ideas/image-editor/IDEA.md), [AI providers](../../ideas/ai-providers/TECH.md) |
| Size | L |

## Goal

Every way the model can change an existing picture is a command, and the parity table is complete. After this sprint, "an image project fully supports what the model offers" can be checked row by row.

## Scope

### Edits turn after turn

1. Each edit adds a take, and the chain of edits is the history of the layer or picture. `take list` shows the chain with the instruction of each step.
2. Every edit sends the current image with the new instruction, so the project folder stays the truth.
3. The conversation id kept at Google is passed along while it is still valid, if [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) showed that it improves results. When it has expired or the layer was changed by other means, the edit falls back to the image alone, without an error.

### Edits by a marked-up copy

4. `image edit <image> --marks <file.png> "<instruction>"` sends the clean image and then a copy with marks on it: circles, arrows, a few words.
5. `--marks` also accepts a small description of marks (shapes and texts with positions), which the core draws onto a copy. An agent cannot draw, so it describes.
6. The marked copy is stored with the origin record.

### Masked edits above 2K

7. A masked edit on an image larger than 2K cuts a region of at most 2K around the white area of the mask, edits that region, and pastes it back through the mask. The seam is feathered.
8. If the white area itself is larger than 2K, the command says so and offers the choices: edit at 2K and upscale after, or edit without a mask.
9. If [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md) found that masked edits work above 2K after all, this route is not built and the limit in the capability table is raised.

### Masks for agents

10. `image select <image> --rect <x,y,w,h> | --ellipse <x,y,w,h> -o <mask.png>` writes a black-and-white mask of the image's size.
11. `image select <image> --object "<name>" -o <mask.png>` makes the mask from a cut-out ([P2-S02](P2-S02-nano-banana-generating-and-layers.md)).
12. Masks can be combined: `--add <mask>` and `--subtract <mask>`.
13. A mask can be stored in the project as an asset and named, so a later command can refer to it.

### Edit presets

14. Presets wrap common instructions: `image edit <image> --preset wording --text "<new text>"` changes the wording of text in the picture; `--preset translate --to <language>` translates it.
15. Presets are data shipped with the product, each a named instruction with placeholders. `image presets` lists them.

### Generate later

16. `--later` on a generating or editing command queues the request with the Gemini Batch API at half price. The result arrives as an ordinary job, and the estimate shows the lower price.
17. `take add <target> --count <n> --later` queues many takes cheaply.
18. A queued job can be cancelled before it starts.

### The parity table

19. The table in the repository is complete: every documented capability of Nano Banana 3, its command, its test against a recorded answer, and its limits. The rows that are not planned (depth and outlines, video input) say so. Marking output as AI-generated is noted as done by the model for single images and by the export for composites ([P2-S07](P2-S07-image-export-and-labelling.md)).
20. A test fails when a row has no command or no passing test.

## Commands

| Command | Does |
|---|---|
| `image edit <image> --marks <file\|description> "<instruction>"` | Edits a region pointed at by marks |
| `image edit <image> --preset wording\|translate …` | Edits with a preset |
| `image edit … --mask <file>` | Now also works above 2K |
| `image select <image> --rect\|--ellipse\|--object … -o <mask>` | Writes a mask |
| `image presets` | Lists the edit presets |
| `--later` on generating and editing commands | Queues at half price |

## Not in this sprint

- Selecting an object by a click, on the machine: [P2-S10](P2-S10-matting-and-subject-cut-out.md) (the function) and [P3-S04](../phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md) (the click).
- Lasso and brush selections, and drawing notes by hand: [P3-S04](../phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md).
- The brand's colours and fonts filled into a prompt: [P2-S06](P2-S06-graphics-brand-snippets-helper.md).
- References: [P2-S04](P2-S04-references-and-elements.md).

## Done when

- [ ] Three edits in a row on one layer leave four takes whose chain can be read back.
- [ ] An edit by marks changes the marked region, with marks given as a file and as a description.
- [ ] A masked edit on a 4K image changes only the masked area, and no seam shows in a golden frame.
- [ ] `image select --object` followed by a masked edit works with no file drawn by hand.
- [ ] The translate preset changes the language of text in a picture.
- [ ] A batch of takes queued with `--later` arrives as takes, at the lower price in `cost show`.
- [ ] The parity test passes with every row filled.

## Tests

- Tests against recorded answers for each kind of edit.
- Golden frames of the paste-back, with close-ups of the seam.
- Unit tests of mask arithmetic.
- The parity test.

## Open points

- **Proposed in the ideas documents, built here:** the cut, edit and paste route for large masks; the batch API for cheap takes; the parity table.
- **Proposed by this plan:** `image select` as a command, and marks given as a description.
- **From [P0-S02](../phase-0-experiments/P0-S02-spike-nano-banana-api.md):** whether the conversation id is worth using, and how long it lasts.

## Risks

- **Paste-back seams.** A region edited apart can differ in tone from its surroundings. Feathering hides small differences; a large one is shown by the snapshot, and the guide ([P2-S16](P2-S16-guide-and-agent-tasks.md)) then recommends the edit at 2K.
- **The model changes.** The parity table is the tool for that day: a new capability is a new row without a command, and the test shows the gap.
