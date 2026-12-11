# References and elements — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

What keeps generated material consistent: named elements (a character, a product, a look) and the reference files that show them. References are fed into prompts automatically, and when one changes, everything made with the old version is marked out of date.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md), [AI providers](../ai-providers/IDEA.md)
- **Used by:** [image editor](../image-editor/IDEA.md), [timeline and editing](../timeline-and-editing/IDEA.md), [3D scenes and directed video](../scenes-and-directed-video/IDEA.md), [graphics](../graphics/IDEA.md)
- **Built in:** Stage 2, from the command line. The references panel in stage 3.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| References | A dedicated area for elements (characters, products, looks) and their reference files, fed into prompts automatically. Elements are named explicitly or detected from the prompt text. References belong to one project; there is no shared library (decided 2026-12-11) |
| Reference updates | Results made with an old reference are marked out of date and regeneration is offered, never automatic (decided 2026-12-11) |

## Terms

- **Element**: a named thing that recurs in the project, such as a character, a product or a look.
- **Reference**: a file that shows an element, such as a character sheet or example images.

## References and elements

Proposed 2026-12-11.

Generated material only stays consistent when every prompt carries the same information about who and what is in the picture. References make that automatic.

- An **element** is a named thing that recurs in the project: a character, a product, a place, a look, a brand. It has a short written description.
- A **reference** is a file that shows the element: a character sheet, product photos, example images, a logo.

**A dedicated area.** References live in their own panel beside the timeline. They are never clips. Files are dragged in from the file system and assigned to an element. References belong to the project they were dropped into; there is no shared library across projects (decided 2026-12-11). Anything already in the project can also become a reference: a clean cut-out from a layer split, or the first image of a character that turned out well. An agent can create elements and generate a character sheet through MCP.

| Kind of element | Typical references | What the model takes from them |
|---|---|---|
| Character | Character sheet, face and outfit images | Identity |
| Product | Photos from several angles | Identity and exact details |
| Place | Location photos, set designs | Setting |
| Look | Example images, mood boards | Colours, lighting, rendering style |
| Brand | Logo, colours, fonts | Brand rules; also feeds graphics templates |

**Into the prompt automatically.** Each generation has a list of the elements it involves. Decided 2026-12-11, the list is filled both ways: elements can be named explicitly (tagging the clip, `@Mia` in the prompt, or a list passed by an agent), and elements whose names appear in the prompt text are detected. The product has no language model, so detection means matching names and alternative names; detected elements are shown before the generation runs, so a wrong match can be removed. The app then builds the full request: the instruction, plus each element's description and reference images. The person or agent writes "Mia picks up the mug" and the app sends Mia's sheet and the mug photos along. An element can be set to apply to every generation, which suits a look or a brand. The assembled request can be inspected and is stored with the result.

**Updating a reference.** Replacing a reference file creates a new version of it.

- New generations use the new version from then on, with no prompt edits.
- Everything made with the old version is marked out of date on the timeline. This works because each asset records the elements and reference versions it was made with ([project core](../project-core/IDEA.md)).
- Regeneration is offered, never automatic (decided 2026-12-11), because it costs money: selected clips or all of them, with a cost estimate first. The old results stay as alternative takes.
- Idea to test: if layers are tagged with their elements, a changed product marks only the layers showing it, not the backgrounds.

**Limits to design around:**

- Models accept a limited number of reference images per request. Nano Banana 3's predecessors took up to 14, and one third-party article gives the same figure for Nano Banana 3; Google's own pages state none. Each element therefore names one primary reference, and extras are added while room remains. A character sheet packs several views into one image.
- Consistency is reported as reliable for one or two main characters per image and weaker beyond that.
- For video, references act mainly at the image stage: image-to-video starts from a picture that is already consistent. Higgsfield has its own character features (trained "Soul ID" identities, reusable reference "Elements"), but whether its API accepts them is unconfirmed. Movement is steered separately, by a motion reference ([3D scenes and directed video](../scenes-and-directed-video/IDEA.md)).
- Providers may refuse references that show real people.

## Example flows

**Series with a recurring character.** Create the element "Mia" from a character sheet. Every image generated for the series carries the sheet along, so Mia looks the same in each episode. When the sheet is redrawn with a new outfit, the clips showing Mia are marked out of date and can be regenerated in one step.

## Risks

- **References are not a guarantee.** Models sometimes ignore reference images, and each accepts only a limited number. Consistency across many shots still needs checking by eye.

## Questions, decided and open

- Q9. **Consistency.** Same character or product across many shots: now covered by references and elements; the remaining decisions are Q15 to Q17.
- Q15. **After a reference changes: regenerate automatically or on request?** Decided 2026-12-11: mark results as out of date and offer regeneration; never automatic.
- Q16. **How does a generation know its elements?** Decided 2026-12-11: both. Named explicitly, and detected from the prompt text by name.
- Q17. **Where do references live?** Decided 2026-12-11: per project only, no shared library.

## Facts to re-verify

- Reference images: Nano Banana 2 and Pro accept up to 14 per request; for Nano Banana 3 see above. Reports say consistency holds for one or two main characters and that references are sometimes ignored.
- Higgsfield character features: "Soul ID" is an identity trained from 20 to 80 photos and tied to one model; reference "Elements" carry a character into video in its web app. No API documentation found for either.

## Sources

- [Nano Banana 2 character consistency guide — Runware](https://runware.ai/docs/models/google-nano-banana-2/guides/character-consistency)
- [Creating images with Nano Banana — Runway help](https://help.runwayml.com/hc/en-us/articles/50317213804435-Creating-images-with-Nano-Banana)
- [How many consistent characters can Nano Banana 2 maintain — Zilliz](https://zilliz.com/ai-faq/how-many-consistent-characters-can-nano-banana-2-maintain-across-a-workflow.md)
- [Nano Banana Pro ignoring reference images — Google AI forum](https://discuss.ai.google.dev/t/nano-banan-pro-ignoring-prompt-and-reference-images/112781)
- [Keeping an AI character consistent — Higgsfield](https://higgsfield.ai/blog/keep-ai-character-consistent)
- [Soul ID vs. single references — Higgsfield](https://higgsfield.ai/blog/higgsfield-soul-id-vs-runway-references)
