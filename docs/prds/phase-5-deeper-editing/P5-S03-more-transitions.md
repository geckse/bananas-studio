# P5-S03 — More transitions

> Phase 5 · Deeper editing · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md), and [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md) for the transition model |
| Needed by | [P7-S02](../phase-7-ai-first-editing/P7-S02-generated-transitions.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md) |
| Size | M |

## Goal

Transitions are complete as required: wipe, push and zoom join cross-dissolve and dip to colour, and the open gl-transitions collection adds dozens more without each being written by hand.

## Scope

### Checks first

1. The licence of the gl-transitions collection is read. It must fit MIT or Apache 2.0 for the shaders to ship; the licence of each transition is recorded, and those that do not fit are left out.
2. A handful of its shaders are translated from GLSL to WGSL with `naga`, to see how well that works and what has to be fixed by hand.
3. If either check fails, the three named transitions are written by hand and the collection is dropped.

### The three named transitions

4. **Wipe**: the second clip is revealed along a moving edge. Direction and softness of the edge are settings.
5. **Push**: the second clip pushes the first out of the picture. Direction is a setting.
6. **Zoom**: the picture zooms into the first clip and out of the second, with a short blur at the cut.
7. Each is a WGSL shader in the shape fixed in [P3-S11](../phase-3-desktop-app/P3-S11-editing-speed-and-transitions.md): two pictures and a progress value in, one picture out.

### The collection

8. The shaders of the collection are translated at build time and shipped as WGSL. Nothing is translated on the person's machine.
9. Each transition has a name, its settings with their types and defaults, and a small picture.
10. `transition list` shows all of them; `transition show <kind>` shows the settings of one.
11. `transition add … --kind <name> [setting=value …]` takes any of them.
12. Every shipped transition is tested once: it draws, starts on the first picture and ends on the second.

### An easing for the progress

13. A transition's progress can be eased with the CSS easing names of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md): `--ease`. The default is the transition's own.

### Custom transitions

14. A project can hold its own transition as a WGSL file in the same shape. `transition import <file.wgsl>` checks it and adds it. An agent can write one.
15. A custom shader runs on the GPU with no access to anything but its two pictures and its settings.

### In the app

16. A transitions browser in the library's graphics tab, or a tab of its own if the list is long: each transition plays on the two clips under the playhead when pointed at.
17. Dragging one onto a cut applies it. Its settings appear in the inspector.
18. The most used ones can be marked, and a default transition is set for the "add transition" key.

## Commands

| Command | Does |
|---|---|
| `transition list`, `transition show <kind>` | The transitions and their settings |
| `transition add <a> <b> --kind <name> [setting=value …] [--ease]` | Now takes any shipped or imported transition |
| `transition import <file.wgsl>` | Adds a transition of the project's own |

## Not in this sprint

- Generated transitions, where a video model receives the last frame of one clip and the first of the next: [P7-S02](../phase-7-ai-first-editing/P7-S02-generated-transitions.md).
- Transitions between layouts. A change of layout is keyframes on frames, not a transition.

## Done when

- [ ] The licence of everything shipped from the collection is recorded, and the licence check passes.
- [ ] Wipe, push and zoom render as expected, each in two directions.
- [ ] Every shipped transition passes its start-and-end test.
- [ ] Each looks the same in preview and export.
- [ ] A transition written as a WGSL file by an agent is imported and used.
- [ ] The browser plays a transition on the actual two clips.

## Tests

- Golden frames at a quarter, half and three quarters through each named transition.
- The start-and-end test over the whole collection.
- A test that a broken WGSL file is refused with the compiler's message.

## Open points

- **Decided 2026-12-11:** transitions are required: cross-dissolve, dip to colour, wipe, push, zoom. The last three come after the first version.
- **Proposed in the ideas documents, built here:** the gl-transitions collection translated from GLSL with `naga`.
- **Facts to check first:** the collection's licence, and how well `naga` translates its GLSL. Both are from memory.

## Risks

- **Dozens of transitions, most of them unused.** A long list of flashy transitions makes the product look like a toy. The browser shows a short list first and the rest behind "more".
