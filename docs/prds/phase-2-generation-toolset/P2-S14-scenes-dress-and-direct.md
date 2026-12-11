# P2-S14 — 3D scenes III: dress and direct

> Phase 2 · Full generation toolset · Scenes · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S04](P2-S04-references-and-elements.md), [P2-S09](P2-S09-video-generation-toolset.md), [P2-S13](P2-S13-scenes-on-the-timeline.md), and the findings of [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md) |
| Needed by | [P2-S16](P2-S16-guide-and-agent-tasks.md), [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md), [P7-S04](../phase-7-ai-first-editing/P7-S04-puppets-that-move.md) |
| Components | [3D scenes and directed video](../../ideas/scenes-and-directed-video/IDEA.md), [AI providers](../../ideas/ai-providers/TECH.md), [references and elements](../../ideas/references-and-elements/IDEA.md) |
| Size | L |

## Goal

Movement can be directed. A grey render shows how a shot should move, Nano Banana 3 turns its first picture into the finished look, and a video model renders the shot that way. The finished video becomes a take of the same clip, with the grey render kept beside it. This closes the directed slice.

## Scope

### Dress

1. `image dress <scene> --shot <shot> [--element <name>…] [--prompt "<look>"]` takes the first picture of the grey render and has Nano Banana 3 turn it into the finished look: the same composition and poses, with the real characters, products and style from the references.
2. It is an edit of the grey picture, built on the edit path that exists. Prompt assembly adds the elements' descriptions and references ([P2-S04](P2-S04-references-and-elements.md)) and the instruction to keep composition and poses.
3. Where objects of the scene are tagged with elements and coloured ([P2-S12](P2-S12-scenes-blender-bridge.md)), the prompt says which figure is who: "the blue figure is Mia". The elements' references are attached without being named on the command.
4. The result is an ordinary image document. It can be corrected in every way an image can, and it has takes.
5. `--at <time>` dresses another picture than the first, for a model that takes an end frame as well.

### Motion reference

6. The idea is general: any clip in the project can show a video model how to move. A rendered scene is the main source. Footage of a person acting something out is another, and so is an animated graphic.
7. The capability table records for each model whether it takes a reference video, how many, how long and how large, as [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md) found.
8. The reference reaches the provider by the route [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md) found. It is cut and re-encoded to the model's limits first, and the command says what it did.

### Direct

9. `video direct <scene> --shot <shot> --start <image> --prompt "<look>" [--model directed]` generates the shot with the grey render as motion reference and the dressed picture as its start.
10. `video direct <clip> --motion <other clip> --start <image>` is the general form, for acted footage or a graphic as the motion reference.
11. The models are those of the directed rows of the shortlist, as confirmed after [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md). Provisionally Seedance 2.5 by reference to video, with Kling O3 as the second candidate.
12. The reference video carries movement, camera path and pacing together. Taking only the camera is done by saying so in the prompt; `--camera-only` adds that sentence.
13. `video direct … --performance --character <image>` puts the movement of a person or puppet onto one character image, through the performance row of the shortlist (provisionally Kling 3.0 Motion Control), with its settings for orientation and original sound.
14. On a scene clip the result becomes a take of that clip. The grey render stays as its first take. The clip keeps its place and length.
15. The cost is estimated first. Drafts and finals work as in [P2-S09](P2-S09-video-generation-toolset.md) where the directed models have a cheaper sibling.
16. `take sheet <clip>` puts the grey take and the generated take side by side at the same moments, so camera path, positions and timing can be compared, and a mirrored result is seen at once.

### After a change

17. When the scene changes, the generated takes are out of date ([P2-S13](P2-S13-scenes-on-the-timeline.md)). `regenerate <clip>` runs dress and direct again with the cost shown first. The dressed picture is reused unless the first picture of the shot changed.

### The directed slice

18. A script runs the slice against recorded answers:

    ```
    bananas scene build kitchen.py
    bananas scene shot add kitchen orbit --camera cam --frames 1..144
    bananas scene render kitchen --shot orbit
    bananas scene snapshot kitchen --shot orbit --sheet -o look.jpg
    bananas image dress kitchen --shot orbit --element mia
    bananas clip add --scene kitchen --shot orbit --at 0s
    bananas video direct kitchen --shot orbit --start <image> --prompt "morning light" --wait
    bananas take sheet <clip> -o compare.jpg
    ```

19. `PRIVACY.md` gets the lines for `image dress` and `video direct`: the grey picture, the grey video, the dressed picture, the references and the prompt, and where each goes.

## Commands

| Command | Does |
|---|---|
| `image dress <scene> --shot <shot> [--element …] [--prompt] [--at]` | Turns a grey picture into the finished look |
| `video direct <scene> --shot <shot> --start <image> --prompt "<look>" [--camera-only]` | Generates the shot as directed |
| `video direct <clip> --motion <clip> --start <image>` | The same with any clip as the motion reference |
| `video direct … --performance --character <image>` | Puts a performance onto a character |

## Not in this sprint

- The scene view with its three buttons: [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md).
- Puppet movement from a library, from text or from footage: [P7-S04](../phase-7-ai-first-editing/P7-S04-puppets-that-move.md). Depth and outline passes are not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Higgsfield's own Blender plug-in. It is another product and is not used.

## Done when

- [ ] The directed slice script passes against recorded answers.
- [ ] The slice has been run by hand against the live providers: the generated shot follows the camera arc of the grey render, judged on the side-by-side sheet.
- [ ] The scene clip holds the grey take and the generated take, and switching between them leaves the edit untouched.
- [ ] A filmed clip serves as the motion reference of another shot.
- [ ] A reference video longer than the model allows is cut to fit, and the command says so.
- [ ] After the scene is changed, the generated take is marked out of date and one command renews it with the cost shown.
- [ ] The estimate matched the charge in the live run.

## Tests

- Tests against the recorded answers of [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md) for each directed model.
- A test of prompt assembly with tagged objects.
- The slice as an end-to-end test with the Blender stand-in.

## Open points

- **Decided 2026-12-11:** directed video is a key part of the product.
- **Proposed in the ideas documents, built here:** block, dress, drive; the motion reference as a general mechanism; the finished video as a take of the scene clip.
- **From [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md):** which models are used, how closely they follow, and whether performance transfer is built now.
- **Open, from the ideas documents:** the limits of the reference video for each model are not documented and are whatever [P0-S07](../phase-0-experiments/P0-S07-spike-blockout-to-video.md) measured.

## Risks

- **Following is not copying.** A video model keeps the camera path, the layout and the timing of a reference, not its exact shapes. The side-by-side sheet makes that visible; the guide ([P2-S16](P2-S16-guide-and-agent-tasks.md)) says what to expect.
- **A blocking mistake is not repaired.** The model does not fix what the grey render got wrong. The contact sheet of [P2-S12](P2-S12-scenes-blender-bridge.md) is the cheap place to catch it.
