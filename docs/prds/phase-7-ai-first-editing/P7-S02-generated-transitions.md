# P7-S02 — Generated transitions

> Phase 7 · AI-first editing · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P5-S03](../phase-5-deeper-editing/P5-S03-more-transitions.md) for the transitions browser, [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md) for the video toolset, and [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) for transitions at a cut |
| Needed by | nothing in the plan |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [AI providers](../../ideas/ai-providers/TECH.md) |
| Size | M |

## Goal

A video model receives the last picture of one clip and the first picture of the next, and generates the piece between them. Two shots that were generated apart can then flow into each other, which no shader transition can do.

## Scope

### The check first

1. Which model on Higgsfield accepts a start and an end picture. The ideas documents name a first-and-last-frame mode for Kling O3 and Kling Omni, listed but not tested. [P0-S05](../phase-0-experiments/P0-S05-spike-key-colour-video.md) recorded what it found; here the mode is called.
2. Recorded: the request, the lengths on offer, the price, the sizes, and how closely the first and last video frame of the result match the two pictures that were sent.
3. If no reachable model offers the mode, the sprint ends with that finding. Extending a clip ([P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md)) and the shader transitions stay the tools.

### The capability

4. The capability table of [P1-S11](../phase-1-first-slices/P1-S11-higgsfield-and-animate.md) gains "takes a first and a last picture". The shortlist gains a slot for it, with a default model.
5. Draft and final work as in [P2-S09](../phase-2-generation-toolset/P2-S09-video-generation-toolset.md) where the slot has two models; otherwise there is one.

### Generating

6. `transition generate <a> <b> [--prompt "<what happens>"] [--length <duration>] [--model]` makes the piece for the cut between two neighbouring clips.
7. The two pictures are taken as they are seen: the sequence rendered just before and just after the cut, with every track, frame, correction and keying applied. `--clips-only` takes the two clips alone, without what lies above and below them.
8. The prompt is assembled like any other ([P2-S04](../phase-2-generation-toolset/P2-S04-references-and-elements.md)): elements named in it or detected bring their descriptions along. Reference images are sent only if the model takes them beside the two pictures.
9. It is a paid job through the spending guard of [P1-S02](../phase-1-first-slices/P1-S02-assets-jobs-costs.md), with the estimate first and `--dry-run`.
10. The line in `PRIVACY.md`: two pictures of the sequence are sent to Higgsfield.

### On the timeline

11. The result is a video clip placed at the cut. `--insert`, the default, puts it between the two clips and moves what follows later by its length. `--replace` takes half of its length out of each neighbour, so the sequence keeps its length and stays in step with its music.
12. `--replace` is refused, with the reason, when a neighbour has too little material to give up.
13. The clip is an ordinary generated clip: it has takes, an origin record with both neighbours as parents, and a placeholder while the job runs.
14. When either neighbour changes at the cut, the piece is out of date by the marking of [P2-S01](../phase-2-generation-toolset/P2-S01-takes.md). The two pictures it was made from are stored by hash, so the check is exact.
15. The generated piece carries no sound. The sound of the two neighbours is cross-faded beneath it.
16. A cut that already has a shader transition is refused until that is removed.

### Smoothing a jump cut

17. Cutting words out of a recording ([P4-S04](../phase-4-speech-and-footage/P4-S04-cutting-by-text.md)) leaves jump cuts: the same person, a slightly different pose. A very short generated piece between the two sides can hide one.
18. `transition generate --smooth <cut>` tries this with the shortest length on offer and `--replace`. It is tried on the test recordings of [P4-S04](../phase-4-speech-and-footage/P4-S04-cutting-by-text.md) and kept in the product only if the result passes by eye; the finding is written down either way.

### In the app

19. "Generate transition" in the right-click menu of a cut and in the transitions browser of [P5-S03](../phase-5-deeper-editing/P5-S03-more-transitions.md), with a small prompt field and the price shown before it runs.
20. The piece shows as a placeholder on the timeline until the job is done, then with its takes in the inspector.
21. An out-of-date mark on the piece when a neighbour has changed, with "generate again".

### Guide

22. A recipe: when a generated transition is the right tool (two shots of the same place or subject), and when a cut or a dissolve is better. The rule of thumb on cost: one transition costs as much as a short clip.

## Commands

| Command | Does |
|---|---|
| `transition generate <a> <b> [--prompt] [--length] [--model] [--insert\|--replace] [--clips-only]` | A generated piece between two clips |
| `transition generate --smooth <cut>` | A very short piece over a jump cut |
| `models show transition` | The model of the slot, its lengths and its price |

## Not in this sprint

- Generated transitions between more than two clips, or over a stack of separately moving layers. The piece is one flat clip.
- A model run on the machine.

## Done when

- [ ] The check is written, with the request and the price.
- [ ] A generated piece joins two clips, and its first and last video frame match the neighbours closely enough that no jump shows.
- [ ] The price is shown before it runs, and the job is refused over the spending limit.
- [ ] `--replace` keeps the length of the sequence to the video frame.
- [ ] Changing a neighbour at the cut marks the piece out of date.
- [ ] A second take can be generated and switched to without the timeline moving.
- [ ] The finding on jump cuts is recorded, and the command exists only if it held.

## Tests

- Recorded provider answers for the first-and-last-picture request.
- A timeline test of `--insert` and `--replace`, with and without spare material.
- A test of the out-of-date marking when a neighbour's frame, correction or take changes.

## Open points

- **Proposed in the ideas documents:** a generated transition, as the AI-first idea beside transitions; named among the things that follow the first version.
- **Fact to check first:** a first-and-last-frame mode on Higgsfield for Kling O3 and Kling Omni.
- **Proposed by this plan:** the pictures taken as seen; insert or replace; jump-cut smoothing as a use of the same command.

## Risks

- **A piece that drifts.** Between two pictures a model may invent motion that fits neither shot. Takes, a short length and a prompt that says what happens are the tools. The shader transitions stay the dependable ones.
