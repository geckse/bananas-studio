# P2-S04 — References and elements

> Phase 2 · Full generation toolset · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S01](P2-S01-takes.md) (out-of-date marking), [P2-S02](P2-S02-nano-banana-generating-and-layers.md) |
| Needed by | [P2-S06](P2-S06-graphics-brand-snippets-helper.md), [P2-S14](P2-S14-scenes-dress-and-direct.md), [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) |
| Components | [References and elements](../../ideas/references-and-elements/IDEA.md), [AI providers](../../ideas/ai-providers/TECH.md), [project core](../../ideas/project-core/IDEA.md) |
| Size | L |

## Goal

Generated material stays consistent because every prompt carries the same information about who and what is in the picture. A project has named elements with reference files. They are fed into prompts automatically, and when a reference changes, everything made with the old version is marked out of date. The sprint starts with spike 6.

## Scope

### Spike 6: reference fidelity

1. Find how many reference images Nano Banana 3 accepts in one request.
2. Generate ten images with one character and ten with one product, and judge how well each holds. Try two main characters in one picture.
3. Check which Higgsfield models accept references over the API, and whether its character features ("Soul ID", reference "Elements") are reachable.
4. The results go into the capability table (the maximum number of references per model) and into a report in `docs/spikes/`.

### Elements

5. An element is a record in `project.json`: an id, a name, alternative names, a kind (character, product, place, look, brand), a short description, its references with one marked as primary, and a switch "applies to every generation".
6. `element add`, `element list`, `element show`, `element set`, `element remove`.

### References

7. A reference is a file in `references/`, named by content hash, attached to an element. Every version is kept.
8. `reference add <element> <file> [--primary]` attaches a file from the file system.
9. `reference add <element> --from <asset|layer>` turns something already in the project into a reference: a clean cut-out, or the first image of a character that turned out well. A character sheet is made the same way: an agent generates it with `image generate` and attaches the result.
10. `reference replace <element> <reference> <file>` creates a new version. The old one stays, so old results keep pointing at what they were made with.
11. References belong to one project. There is no shared library.

### Into the prompt

12. Every generation has a list of the elements it involves, filled in two ways. Named: `--element <name>` on the command, or `@Name` in the prompt text. Detected: element names and alternative names that appear in the prompt text, matched as whole words without regard to case.
13. Elements switched to "applies to every generation" are always on the list.
14. The matches are shown before the job runs: in the `--dry-run` output and in the estimate. `--without <element>` removes a wrong match, and `--no-detect` turns detection off for one call.
15. Prompt assembly builds the full request: the instruction, then each element's description and reference images. The primary reference of each element is sent first; extras are added while the model's limit leaves room. What was left out is reported.
16. The assembled request is stored with the result and can be read back with `asset show <asset> --request`.
17. Each generated asset records the element ids and the reference hashes it was made with.

### Out of date

18. An asset is out of date when a reference hash it recorded is no longer the current version of that reference. This uses the marking built in [P2-S01](P2-S01-takes.md) and adds no bookkeeping.
19. `stale list` shows these with the reason "reference of @Mia changed".
20. `regenerate <targets…>` or `regenerate --stale` adds new takes made with the current references. The cost of all of them is shown first. The old results stay as takes. Nothing is ever regenerated automatically.
21. Idea to test: a layer can be tagged with the elements it shows (`image layer tag`). A changed product reference then marks only the layers tagged with it, and not the background.

### Limits

22. A refusal by the provider, for example of references that show real people, arrives as its stable error code with the provider's reason.
23. For video, references act at the image stage: image-to-video starts from a picture that is already consistent. Where spike 6 found a video model that accepts references, the capability table records it and [P2-S09](P2-S09-video-generation-toolset.md) uses it.

## Commands

| Command | Does |
|---|---|
| `element add\|list\|show\|set\|remove` | Manage elements |
| `reference add <element> <file> \| --from <asset>` | Attach a reference |
| `reference replace`, `reference list`, `reference remove` | Manage references and their versions |
| `--element <name>`, `--without <name>`, `--no-detect` on generating commands | Say which elements a generation involves |
| `asset show <asset> --request` | Shows the request as it was assembled |
| `regenerate --stale \| <targets…>` | Regenerates what is out of date, on request |
| `image layer tag <image> <layer> <element>` | Tags a layer with an element |

## Not in this sprint

- The references panel with drag and drop: [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md).
- The brand as files in `brand/` handed to graphics: [P2-S06](P2-S06-graphics-brand-snippets-helper.md). A brand element exists here; what graphics do with it comes there.
- Element tags on the objects of a 3D scene: [P2-S12](P2-S12-scenes-blender-bridge.md).

## Done when

- [ ] The spike 6 report is written, and the capability table holds the reference limit of each model.
- [ ] "Mia picks up the mug" sends Mia's sheet and the mug photos along, with neither named on the command.
- [ ] `--dry-run` lists the detected elements, and `--without` removes one.
- [ ] With more references than the model accepts, the primaries go first and the report says what was dropped.
- [ ] Replacing Mia's sheet marks every asset made with the old sheet as out of date, and nothing else.
- [ ] `regenerate --stale` shows the total cost first and leaves the old results as takes.
- [ ] The assembled request of any generated asset can be read back.

## Tests

- Unit tests of name matching: whole words, alternative names, names inside other words, two elements with similar names.
- Tests of prompt assembly against the limits of several made-up models.
- A test of the out-of-date marks across a reference replacement and its undo.
- Tests against recorded answers for generations with references.

## Open points

- **Decided 2026-12-11:** a dedicated area per project; named and detected; mark and offer, never automatic.
- **Proposed in the ideas documents, built here:** element records in `project.json`, reference files by content hash, plain name matching.
- **Idea to test here:** element tags on layers.
- **Facts to check in spike 6:** the reference limit of Nano Banana 3 (up to 14 according to one third-party article); whether Higgsfield's API accepts references.

## Risks

- **References are not a guarantee.** Models sometimes ignore them, and consistency is reported as weaker beyond one or two main characters. The product cannot fix that; `take sheet` and the guide are how a person or agent checks by eye.
- **False matches.** An element called "Sun" matches every sunny prompt. Detection is shown before every run, and an element can be set to "named only".
