# Bananas Studio — core components

> The planned project, split into its core components on 2026-12-11. Ideation only; nothing is built. What concerns the whole project stays in [IDEA.md](../../IDEA.md) and [TECH.md](../../TECH.md).

Bananas Studio is a desktop editor for images and video where the raw material is generated instead of filmed, and everything it can do is also a command for AI agents.

Each folder holds one component in two files. `IDEA.md` says what the component is, what is decided and what is open. `TECH.md` says which tech does what, which experiments it needs and which facts are still unchecked. These folders are where the plan is kept: a change to a component is made here. The text was moved over from the former project-wide documents as it stood; only headings and cross-references were adapted. Frames and layout was added afterwards as a component of its own.

## The components

**Foundations.** Everything else stands on these.

| Component | What it is | Files |
|---|---|---|
| Project core | The project folder and its data model: the two project kinds, how each asset was made, takes, the undo history, jobs and costs | [IDEA](project-core/IDEA.md) · [TECH](project-core/TECH.md) |
| AI providers | The calls to Nano Banana 3, Higgsfield and speech to text on the person's own keys; model shortlist, prompt assembly, spending guard | [IDEA](ai-providers/IDEA.md) · [TECH](ai-providers/TECH.md) |
| Media engine and export | Decoding, the compositor that stacks clips into a frame, encoding, the working format, export | [IDEA](media-engine/IDEA.md) · [TECH](media-engine/TECH.md) |
| Frames and layout | The box every visual element sits in: position, size, fit and crop, keyframes on all of them, named layouts | [IDEA](frames/IDEA.md) · [TECH](frames/TECH.md) |

**Features.** What a person or an agent actually works with.

| Component | What it is | Files |
|---|---|---|
| Image editor and image projects | Image projects, the layered image document, and everything Nano Banana 3 offers, layer split above all | [IDEA](image-editor/IDEA.md) · [TECH](image-editor/TECH.md) |
| Timeline and editing | Video projects: sequences, tracks, clips, keyframes, the editing features, multicam | [IDEA](timeline-and-editing/IDEA.md) · [TECH](timeline-and-editing/TECH.md) |
| References and elements | Named characters, products and looks with their reference files, fed into prompts automatically | [IDEA](references-and-elements/IDEA.md) · [TECH](references-and-elements/TECH.md) |
| Transparency | Colour keying, matting and the formats for transparent video | [IDEA](transparency/IDEA.md) · [TECH](transparency/TECH.md) |
| Graphics | Titles, captions and illustrations as SVG or HTML code; all text on screen, brand kit, snippets | [IDEA](graphics/IDEA.md) · [TECH](graphics/TECH.md) |
| 3D scenes and directed video | Rough 3D scenes in Blender that direct how a shot moves; motion references | [IDEA](scenes-and-directed-video/IDEA.md) · [TECH](scenes-and-directed-video/TECH.md) |
| Speech and audio | The speech track, cutting by text, filler removal, captions, audio basics | [IDEA](speech-and-audio/IDEA.md) · [TECH](speech-and-audio/TECH.md) |

**Ways in.** They add no abilities of their own; every action is a core command.

| Component | What it is | Files |
|---|---|---|
| CLI and MCP | The `bananas` command line and the same commands as MCP tools; guide, dry run, setup | [IDEA](cli-and-mcp/IDEA.md) · [TECH](cli-and-mcp/TECH.md) |
| Desktop app | The Tauri app for working by hand: layout, tabs, preview, AI buttons, packaging | [IDEA](desktop-app/IDEA.md) · [TECH](desktop-app/TECH.md) |

## How they stack

```
 Ways in        CLI and MCP                     Desktop app
                ───────────────────────────────────────────────────────
 Features       Image editor                    Timeline and editing
                3D scenes and directed video    Graphics
                Speech and audio                References and elements
                Transparency
                ───────────────────────────────────────────────────────
 Foundations    Project core      AI providers      Media engine
                Frames and layout
```

## What needs what

| Component | Needs |
|---|---|
| Project core | Nothing else |
| AI providers | Project core |
| Media engine and export | Project core |
| Frames and layout | Project core, media engine and export |
| Image editor and image projects | Project core, AI providers, media engine and export, frames and layout, references and elements, graphics |
| Timeline and editing | Project core, media engine and export, frames and layout, AI providers, transparency, image editor |
| References and elements | Project core, AI providers |
| Transparency | Media engine and export, AI providers |
| Graphics | Project core, media engine and export, AI providers |
| 3D scenes and directed video | Project core, AI providers, media engine and export, image editor, references and elements |
| Speech and audio | Project core, AI providers, timeline and editing, graphics, media engine and export |
| CLI and MCP | Project core |
| Desktop app | Every other component |

3D scenes also need Blender, which is installed separately.

## Build order by component

The stages are those of the project-wide [IDEA.md](../../IDEA.md), section 7. The first version is stages 1 to 4, and within each stage the image side is built first.

| Stage | Components worked on |
|---|---|
| 0. Experiments | AI providers (spike 5), transparency (spike 1), graphics (spike 2), media engine (spike 3), 3D scenes (spike 13), frames and layout (spike 14) |
| 1. First slices | Project core, CLI and MCP, AI providers, media engine and frames in their smallest form. Image slice: image editor, graphics. Video slice: timeline and editing, transparency |
| 2. Full generation toolset | Image editor (the rest of Nano Banana 3), 3D scenes and directed video, references and elements, graphics (brand kit, snippets, templates), transparency (subject cut-out), project core (takes), frames and layout (keyframes), CLI and MCP (guide, setup) |
| 3. Desktop app | Desktop app, with the interface parts of the image editor first, then timeline, frame handles, scene view and references panel |
| 4. Speech and own footage | Speech and audio, transparency (uploaded green-screen footage), media engine (long footage), frames and layout (layouts) |
| 5. Deeper editing | Timeline and editing |
| 6. Multicam and effects | Timeline and editing |

## What stays project-wide

These belong to no single component and are kept only in the project-wide documents:

- One-liner, core idea, name, audience, first-class outputs and platform: [IDEA.md](../../IDEA.md), sections 1 to 3
- The technical direction in brief: IDEA.md, section 5
- Risks that concern the whole project (audience against setup, scope): IDEA.md, section 6
- Build order, first version and the first slices: IDEA.md, section 7
- Business model, licence, privacy, releases and contributions: IDEA.md, section 8, and [TECH.md](../../TECH.md), section 3
- The shape of the product as one core with three front ends, and Windows and Linux later: TECH.md, sections 1 and 5

A few passages appear in two components because both need them: the two rows that describe the app as a way in, four principles of the command set, the sketch of the image editor's window and one source link.

## Where each question lives

| No. | Question | State | Component |
|---|---|---|---|
| Q1 | AI only through MCP, or also buttons? | Decided | [desktop app](desktop-app/IDEA.md) |
| Q2 | Onboarding | Decided | [CLI and MCP](cli-and-mcp/IDEA.md) |
| Q3 | Typed or untyped tracks? | Decided | [timeline and editing](timeline-and-editing/IDEA.md) |
| Q4 | How much classic editing? | Decided | [timeline and editing](timeline-and-editing/IDEA.md) |
| Q5 | Audio | Decided | [speech and audio](speech-and-audio/IDEA.md) |
| Q6 | Graphics contract | Decided | [graphics](graphics/IDEA.md) |
| Q7 | Model choice | Decided | [AI providers](ai-providers/IDEA.md) |
| Q8 | Whole frame or layers? | Decided (delegated) | [timeline and editing](timeline-and-editing/IDEA.md) |
| Q9 | Consistency | Answered | [references and elements](references-and-elements/IDEA.md) |
| Q10 | Multi-format | Decided | [timeline and editing](timeline-and-editing/IDEA.md) |
| Q11 | Brand kit | Decided | [graphics](graphics/IDEA.md) |
| Q12 | Layered still export | Decided | [image editor](image-editor/IDEA.md) |
| Q13 | Later business model | Decided | project-wide [IDEA.md](../../IDEA.md) |
| Q14 | Name | Decided | project-wide [IDEA.md](../../IDEA.md) |
| Q15 | After a reference changes: regenerate automatically or on request? | Decided | [references and elements](references-and-elements/IDEA.md) |
| Q16 | How does a generation know its elements? | Decided | [references and elements](references-and-elements/IDEA.md) |
| Q17 | Where do references live? | Decided | [references and elements](references-and-elements/IDEA.md) |
| Q18 | Effects starter set | Decided | [timeline and editing](timeline-and-editing/IDEA.md) |
| Q19 | Multicam scope | Decided | [timeline and editing](timeline-and-editing/IDEA.md) |
| Q20 | Text without a generation | Decided | [graphics](graphics/IDEA.md) |
| Q21 | Speech-to-text default | Decided | [speech and audio](speech-and-audio/IDEA.md) |
| Q22 | Graphics and the network | Decided | [graphics](graphics/IDEA.md) |
| Q23 | Which video models go on the shortlist? | Provisional | [AI providers](ai-providers/IDEA.md) |
| Q24 | Which open source licence? | Decided (delegated) | project-wide [IDEA.md](../../IDEA.md) |
| Q25 | One kind of project or two? | Decided | [project core](project-core/IDEA.md) |
| Q26 | How many images in an image project? | Proposed | [image editor](image-editor/IDEA.md) |
| Q27 | Does the image editor get pixel tools of its own (brush, clone, heal, filters)? | Proposed | [image editor](image-editor/IDEA.md) |
| Q28 | Is an image on the timeline linked to its image document, or a copy of it? | Proposed | [image editor](image-editor/IDEA.md) |
| Q29 | 3D scenes | Decided | [3D scenes and directed video](scenes-and-directed-video/IDEA.md) |
| Q30 | Blender itself, or only its file formats? | Proposed | [3D scenes and directed video](scenes-and-directed-video/IDEA.md) |
| Q31 | Is a scene a fifth clip kind? | Proposed | [3D scenes and directed video](scenes-and-directed-video/IDEA.md) |
| Q32 | Can a scene also be the final picture? | Proposed | [3D scenes and directed video](scenes-and-directed-video/IDEA.md) |
| Q33 | Where do puppets and their movements come from? | Open | [3D scenes and directed video](scenes-and-directed-video/IDEA.md) |
| Q34 | Is Blender downloaded by the product or brought by the person? | Proposed | [3D scenes and directed video](scenes-and-directed-video/IDEA.md) |
| Q35 | Who draws a frame: our compositor, or a real browser? | Proposed | [frames and layout](frames/IDEA.md) |
| Q36 | Are layouts something of their own, or only keyframes? | Proposed | [frames and layout](frames/IDEA.md) |
| Q37 | Can a frame hold other frames? | Proposed | [frames and layout](frames/IDEA.md) |

## Where each spike lives

| No. | Experiment | Component |
|---|---|---|
| 1 | Key-colour video | [transparency](transparency/TECH.md) |
| 2 | Graphics capture | [graphics](graphics/TECH.md) |
| 3 | HEVC with alpha round trip | [media engine and export](media-engine/TECH.md) |
| 4 | Preview transport | [desktop app](desktop-app/TECH.md) |
| 5 | Nano Banana 3 API shape | [AI providers](ai-providers/TECH.md) |
| 6 | Reference fidelity | [references and elements](references-and-elements/TECH.md) |
| 7 | Vision matting on generated clips | [transparency](transparency/TECH.md) |
| 8 | CLI and MCP end to end | [CLI and MCP](cli-and-mcp/TECH.md) |
| 9 | Smooth slow motion | [timeline and editing](timeline-and-editing/TECH.md) |
| 10 | Multicam on proxies | [timeline and editing](timeline-and-editing/TECH.md) |
| 11 | Filler words | [speech and audio](speech-and-audio/TECH.md) |
| 12 | Shared folder | [project core](project-core/TECH.md) |
| 13 | Blockout to video | [3D scenes and directed video](scenes-and-directed-video/TECH.md) |
| 14 | Frames in a browser and in the compositor | [frames and layout](frames/TECH.md) |
