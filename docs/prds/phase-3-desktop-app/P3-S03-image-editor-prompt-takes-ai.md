# P3-S03 — Image editor II: prompt, takes, AI buttons, jobs and spend

> Phase 3 · Desktop app · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S02](P3-S02-image-editor-canvas-and-layers.md) |
| Needed by | [P3-S04](P3-S04-image-editor-selections-and-notes.md), [P3-S05](P3-S05-image-editor-library-text-export.md) |
| Components | [Image editor and image projects](../../ideas/image-editor/TECH.md), [desktop app](../../ideas/desktop-app/IDEA.md), [AI providers](../../ideas/ai-providers/IDEA.md) |
| Size | L |

## Goal

Images are generated and changed from the app. A prompt field under the canvas acts on the selected layer or on the whole picture, every result is a take, and common AI actions are buttons. Money is always visible: an estimate before, the spend after. The product still has no chat; the prompt field talks to the image model only.

## Scope

### The prompt field

1. One field under the canvas. It sends an edit for whatever is selected: the selected layer, or the whole picture when nothing is selected. A label beside the field says which.
2. Sending calls `image edit`. In an empty document it calls `image generate`.
3. A settings popover beside the field: size (1K to 8K), shape, effort (the model's thinking level), search grounding, and transparent background. The defaults are the project's.
4. `@` in the field offers the project's elements by name. Elements detected in the text are shown as small tags under the field before sending, and a wrong one can be removed. This is the interface for [P2-S04](../phase-2-generation-toolset/P2-S04-references-and-elements.md).
5. A "generate later" switch queues the request at half price.

### Takes

6. A strip beside the prompt field shows the takes of the selected layer, or of the source picture when nothing is selected, as small pictures.
7. A click switches the active take. The canvas follows.
8. "More takes" asks for one or several further takes, with the total cost on the button.
9. A compare view lays the takes side by side at full size, as `take sheet` does.
10. A take that is not active can be removed. The chain of edits behind a take, its instruction, model and cost, can be read by hovering or opening it.

### AI buttons and right-click actions

11. Common AI actions are buttons and right-click entries with a small prompt popover. Each calls the same core command as the CLI.

    | Action | Where | Calls |
    |---|---|---|
    | Generate | New document, empty canvas | `image generate` |
    | Edit by prompt | Prompt field | `image edit` |
    | Split into layers | Document menu, right-click on a flat layer; an optional list of items to separate | `image split` |
    | Cut out an object | Right-click on the canvas; a field for the object's name | `image cutout` |
    | Add layer | Layers panel "+"; a prompt | `image layer add` |
    | Add vector layer | Layers panel "+"; a prompt or a template | `image svg`, `image layer add --template` |
    | Upscale | Document menu and layer menu; 2K, 4K or 8K | `image upscale` |
    | Regenerate | Right-click on anything out of date | `regenerate` |

12. Multi-step work is left to agents. The buttons do one thing each.

### Money

13. Every button that spends shows its estimate on the button itself, before it is pressed.
14. Above the threshold of the spending guard, a confirmation names the amount. At the cap, the action is refused with the reason.
15. The status bar shows the spend in this project. Clicking it opens the list of what was spent on what.
16. Cap and threshold are set in the project's settings.

### Jobs

17. A running generation shows as a placeholder on its layer in the panel and as a soft overlay on the canvas, with progress where the provider gives any.
18. The status bar lists running jobs. Each can be cancelled.
19. A failed job says why in plain words, from the stable error codes: refused content, out of credit, no key, rate limit.
20. A job that was running when the app was closed is picked up when the project opens again.

### Keys

21. A settings screen for keys: enter, test and remove a key per provider, stored in the Keychain through the same core function as `keys set`. A key is never shown again after it was entered.
22. An action that needs a missing key opens this screen with a sentence on where to get the key.

## Not in this sprint

- Editing inside a selection, and editing by marks: [P3-S04](P3-S04-image-editor-selections-and-notes.md).
- The references panel behind the `@` menu: [P3-S05](P3-S05-image-editor-library-text-export.md). Until then the menu lists elements made from the CLI.
- AI actions on video clips: [P3-S09](P3-S09-timeline-snapping-markers-ai.md).

## Done when

- [ ] Typing a prompt with a layer selected changes that layer and adds a take; the other layers are untouched.
- [ ] Switching takes in the strip changes the canvas, and one undo switches back.
- [ ] "Split into layers" with three named items gives layers in the panel.
- [ ] Every spending button shows an amount, and the amount matches `--dry-run` of the same command.
- [ ] A generation above the threshold asks first.
- [ ] A job cancelled from the status bar leaves no placeholder.
- [ ] Closing and reopening the app during a generation loses nothing.
- [ ] A person with no key is led to the key screen and can go on from there.

## Tests

- Interface tests against recorded provider answers for each action in the table.
- A test that each button's estimate equals the core's estimate.
- A test of reopening the app in the middle of a job.

## Open points

- **Q1, decided 2026-12-11:** buttons and right-click entries for common AI actions; multi-step work stays with agents; no chat.
- **Proposed in the ideas documents, built here:** one prompt field under the canvas; the takes strip.
- **To settle here:** whether the prompt field keeps a history of earlier prompts. Cheap, and useful for retyping; proposed yes, per project.

## Risks

- **A prompt field looks like a chat.** People will type questions into it. The label and the placeholder text say what it does: "Describe the change to the mug layer". It answers with a picture or an error, never with words.
