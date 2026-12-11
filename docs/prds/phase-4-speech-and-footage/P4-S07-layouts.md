# P4-S07 — Layouts

> Phase 4 · Speech and own footage · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S01](P4-S01-long-footage.md), and [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md) for frames and keyframes |
| Needed by | [P4-S08](P4-S08-first-version-release.md), [P8-S02](../phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md) |
| Components | [Frames and layout](../../ideas/frames/TECH.md), [desktop app](../../ideas/desktop-app/TECH.md) |
| Size | L |

## Goal

Camera and screen are arranged and rearranged by named layouts. A layout is a named arrangement with slots, and elements are put into its slots. Applying one writes ordinary keyframes, so a change of layout is nothing but keyframes: no layout engine runs during playback, and hand edits stay possible afterwards.

This sprint assumes Q36 as proposed: layouts exist as small CSS files with slots.

## Scope

### What a layout is

1. A layout is a small CSS file: a grid on the canvas with named slots, a fit per slot, and optionally a variant per format.
2. A slot can bring its own fit. A camera fills its slot (`cover`); a screen recording is shown whole (`contain`).
3. One layout can describe each format differently. A split that stands side by side in 16:9 becomes a stack in 9:16.
4. Slots can carry more of a frame: round corners, a margin to the canvas edge.
5. The file is plain CSS that an agent or a person can read and write. Its exact form (which grid properties, how slots are named, how format variants are written) is fixed here and added to the guide.

### Working a layout out

6. A layout is worked out with `taffy`, a Rust library that implements CSS grid, flexbox and block layout. No browser is involved.
7. The result is one box per slot, in percent of the canvas, for the format of the sequence.
8. Only the grid properties the starter set needs are promised. A layout file that uses something else is refused with the list, as frames are.

### Applying a layout

9. `layout apply <layout> --at <time> [--over <duration>] [--ease <easing>] <slot>=<clip> …` puts clips into slots.
10. The slots are worked out to boxes once and written as ordinary keyframes onto the frames of the clips involved: the box, the slot's fit and its corners.
11. The keyframes carry the layout's name as a label. They can be changed by hand afterwards like any others; the label is only a note.
12. With `--over`, each clip passes from where it was to its slot over that time, by the two-entry form of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md).
13. A clip that is in a layout before and not in the next one keeps its frame. Whether it should fade or leave is the person's choice and is done with ordinary keyframes.
14. Without `--at`, in a sequence, the layout is applied at the start of the clips, as plain frames with no keyframes.
15. `layout apply` at a time where the same clips already have layout keyframes replaces those.

### The starter set

16. The product ships five layouts:

    | Layout | Arrangement |
    |---|---|
    | Full | One element on the whole canvas |
    | Corner | One element on the whole canvas, a second one small in a corner, round or with rounded corners. Which corner and how large are settings |
    | Split | Two elements side by side: one third and two thirds, or half and half |
    | Stack | Two elements one above the other, for vertical formats |
    | Grid | Up to four elements in equal cells |

17. `layout list` shows the shipped layouts and the project's own, with their slots. `layout show <layout>` prints the file and the worked-out boxes for a format.
18. A project's own layouts are CSS files in `layouts/`. `layout save <name> [--from <time>]` writes the current arrangement of the sequence at a time as a new layout, with one slot per clip.

### Layouts and image documents

19. The ideas documents disagree here: the command groups say layouts are for video projects only, and the "before and after" example uses a split in an image project. Proposed: `layout apply` works on an image document without `--at` and `--over`, and sets the frames of the layers directly. To confirm.

### In the app

20. A layout picker with small pictures of the layouts. Picking one applies it at the playhead; a dialog asks which clip goes into which slot, pre-filled from the clips under the playhead, and for the duration.
21. Layout keyframes show their label on the timeline, so a change of layout can be seen as one thing across several clips, and dragged in time as one.
22. "Save as layout" in the preview's menu.

### The camera-and-screen flow

23. The flow of the ideas documents is the test: a screen recording with a camera recording of the same talk. Corner, then full for the camera, then a split with the camera cropped around the face, then a zoom of the picture inside the screen's frame and back. A handful of commands from an agent, or some clicks by hand, and nothing is rendered again.
24. The two recordings are lined up in time by hand here. Lining them up by their sound comes with multicam in [P6-S01](../phase-6-multicam-and-effects/P6-S01-multicam-sync.md).

## Commands

| Command | Does |
|---|---|
| `layout list`, `layout show <layout>` | The layouts and their slots |
| `layout apply <layout> [--at] [--over] [--ease] <slot>=<clip> …` | Puts clips into slots; writes keyframes |
| `layout save <name> [--from <time>]` | Saves the current arrangement as a layout |

## Not in this sprint

- Following the subject, so that `cover` never cuts off a head: [P8-S03](../phase-8-rounding-out-the-editor/P8-S03-follow-the-subject.md).
- Groups, such as a camera picture that carries its name tag along: [P8-S02](../phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md).
- A name tag that reads where the camera picture is. Not planned: a name tag in a group with its camera picture ([P8-S02](../phase-8-rounding-out-the-editor/P8-S02-groups-of-frames.md)) follows it.
- Recording camera and screen inside the product. Not planned: IDEA.md, section 8, leaves it without a decision.

## Done when

- [ ] The camera-and-screen flow is done with three `layout apply` commands and one `frame key`, and by hand in the app.
- [ ] After applying, `frame show` returns ordinary keyframes with the layout's label, and one of them is then changed by hand without anything breaking.
- [ ] The same split is side by side in a 16:9 sequence and stacked in a 9:16 one.
- [ ] The camera fills its slot and the screen is shown whole in its slot, in every layout.
- [ ] A layout written by an agent as a CSS file in `layouts/` appears in `layout list` and applies.
- [ ] Each shipped layout's boxes match what a browser lays out for the same CSS, within the tolerance of the agreement tests.

## Tests

- Agreement tests: each shipped layout, in each format, laid out by headless Chromium and by `taffy`.
- Golden frames of the camera-and-screen flow at its key moments.
- A test that applying a layout twice at one time leaves one set of keyframes.

## Open points

- **Q36, proposed, confirmed here:** layouts are something of their own, as CSS files with slots, and applying one writes ordinary keyframes.
- **Proposed in the ideas documents, built here:** `taffy`; the starter set; labelled keyframes.
- **Fact to check here:** whether `taffy` supports named grid areas (`grid-template-areas`). If not, slots are addressed by grid lines.
- **To confirm here:** layouts on image documents.

## Risks

- **CSS raises expectations, again.** A layout file looks like any stylesheet, and an agent will write things `taffy` or the slot model does not cover. The refusal lists what works, and the shipped layouts are the examples to copy.
