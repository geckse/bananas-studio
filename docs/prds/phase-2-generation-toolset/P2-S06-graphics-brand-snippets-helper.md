# P2-S06 — Graphics II: brand kit, snippets, time helper, capture hardening

> Phase 2 · Full generation toolset · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S04](P2-S04-references-and-elements.md), [P2-S05](P2-S05-graphics-text-and-templates.md) |
| Needed by | [P2-S16](P2-S16-guide-and-agent-tasks.md), [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md), [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md), [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) |
| Components | [Graphics](../../ideas/graphics/TECH.md), [references and elements](../../ideas/references-and-elements/IDEA.md), [image editor](../../ideas/image-editor/IDEA.md) |
| Size | L |

## Goal

Every graphic picks up the brand without being edited. The product ships a starter library of animated snippets and a small helper for writing graphics in the frame-driven style. Capture becomes repeatable offline, because everything a graphic fetched is kept.

## Scope

### Brand kit

1. A brand lives in the `brand/` folder of its project: logo files, font files, and a small JSON file of colours and font names. To reuse it elsewhere, the folder is copied.
2. `brand set colour <name> <value>`, `brand set font <role> <font>`, `brand set logo <file>` and `brand show`.
3. The brand is handed to every graphic as CSS custom properties: the colours, the font names, and the logo as a URL the sealed page may read. A graphic that uses them needs no edit when the brand changes.
4. A change to the brand bakes again every graphic that uses a brand property, and only those.
5. The brand is also an element of kind "brand" ([P2-S04](P2-S04-references-and-elements.md)), so its logo can be a reference for the image model.
6. The brand's colour codes and font names are filled into image prompts. Nano Banana 3 follows exact colour codes and font names; `--brand` on a generating command adds them, and an element set to "applies to every generation" does it always. This closes that row of the parity table.

### Animated snippets

7. The product ships a starter set of animated HTML graphics: a lower third, a call-to-action button, a notification, a counter and a progress bar.
8. Each is filled in through parameters ([P2-S05](P2-S05-graphics-text-and-templates.md)) and styled by the brand's CSS properties. Each is written in the frame-driven style.
9. They appear in `graphic template list` beside the text templates, marked as shipped.
10. The product ships and uses only MIT-licensed animation libraries (Motion, anime.js). GSAP is not shipped. A person may use any library in their own graphics.

### The time helper

11. A small MIT-licensed helper of our own, shipped with the product and copied into a graphic's folder on request: easing functions, springs, and mapping a time to a value between keyframes.
12. It wraps the frame-driven contract fixed in [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md): the author writes one function that draws the picture for a given time.
13. The easing names match the CSS easing functions that frames will use ([P2-S08](P2-S08-frames-and-keyframes.md)), so one vocabulary serves both.
14. Neither Remotion nor GSAP is shipped, because of their licences.

### Capture hardening

15. Everything a graphic fetches from the internet during capture is copied into its cache. Later captures use the copies, so they repeat exactly and work offline.
16. `graphic fetch <graphic> --refresh` fetches again on purpose.
17. The fetched copies travel with `pack` ([P2-S15](P2-S15-project-care.md)) and are not removed by a plain `clean`, since they cannot always be fetched again.
18. Requests to the person's own machine and private network stay blocked, as since [P1-S06](../phase-1-first-slices/P1-S06-vector-layer-and-export.md). A test with a list of such addresses, in several spellings, is added.
19. A graphic whose capture differs between two runs is detected: a sample of pictures is captured twice on the first bake, and a difference is reported with the advice to use the frame-driven style.
20. If bakes of long graphics proved slow in [P1-S13](../phase-1-first-slices/P1-S13-graphics-over-time.md), baking only the part of a clip that is on the timeline, and re-baking only when the code changed and not when the clip was merely trimmed shorter.

## Commands

| Command | Does |
|---|---|
| `brand set colour\|font\|logo …`, `brand show` | Manage the brand kit |
| `--brand` on generating commands | Fills the brand's colours and fonts into the prompt |
| `graphic template list` | Now also lists the shipped snippets |
| `graphic helper add <graphic>` | Copies the time helper into a graphic's folder |
| `graphic fetch <graphic> --refresh` | Fetches a graphic's remote files again |

## Not in this sprint

- The brand tab in the app and the snippet picker with parameter forms: [P3-S05](../phase-3-desktop-app/P3-S05-image-editor-library-text-export.md) and [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md).
- The guide chapter on writing graphics: [P2-S16](P2-S16-guide-and-agent-tasks.md). This sprint supplies its content.
- Rendering a person's own Remotion composition. Not planned, because a Remotion render can be imported as a video file; see the [plan overview](../README.md#what-became-of-the-later-items).

## Done when

- [ ] Changing a brand colour changes every snippet and template that uses it, in the next snapshot, with no edit to any graphic.
- [ ] A graphic that uses no brand property is not baked again when the brand changes.
- [ ] Each of the five snippets sits on a timeline, filled with parameters, in the brand's look.
- [ ] A graphic written with the helper scrubs exactly: the picture at any time is the same whether reached forwards, backwards or directly.
- [ ] A graphic that loads a library from the internet is captured with the network switched off on the second run.
- [ ] `image generate … --brand` shows the colour codes and font names in the assembled request.
- [ ] The licence check passes for everything shipped.

## Tests

- Golden frames of each snippet at three moments.
- A test that bakes a graphic online, then again offline, and compares.
- The blocked-address test.
- A test of what a brand change re-bakes.

## Open points

- **Decided 2026-12-11:** brand kit and snippets in the first version; loading from the internet allowed.
- **Decided (delegated):** the frame-driven style recommended, with a helper of our own; neither GSAP nor Remotion shipped.
- **Proposed in the ideas documents, built here:** the brand as CSS custom properties; copies of fetched files; blocking of local addresses.
- **Facts to check:** the licences of Motion and anime.js as shipped; GSAP's standard licence and Remotion's licence are read again before the release checklist is signed.

## Risks

- **Fetched copies go stale.** A library copied once stays at that version. That is the point, but a security fix upstream does not arrive. `--refresh` is the answer, and the guide says so.
