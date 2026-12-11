# P8-S02 — Groups of frames

> Phase 8 · Rounding out the editor · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P8-S01](P8-S01-borders-shadows-backgrounds.md), [P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md) for layouts, [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md) for frames and keyframes, [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md) for frames in the app |
| Needed by | nothing in the plan |
| Components | [Frames and layout](../../ideas/frames/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/TECH.md), [image editor](../../ideas/image-editor/TECH.md) |
| Size | L |

## Goal

Several elements can form a group with a frame of its own. Moving, scaling or fading the group carries its members along. A camera picture and its name tag are the standing example: through any change of layout the tag stays where it belongs. This closes Q37.

## Scope

### What a group is

1. A group is a named set of visual elements with a frame. In a sequence its members are clips; in an image document its members are layers.
2. The frames of the members are worked out inside the group's box, the way CSS places an element inside a positioned parent: percent means percent of the group's box, and `inset: 0` fills the group.
3. The group's frame takes the box properties, `rotate`, `scale`, `translate`, `opacity`, and the border, shadow and background of [P8-S01](P8-S01-borders-shadows-backgrounds.md). Opacity fades the group as one picture, as CSS does, so overlapping members do not show through each other.
4. A group does not clip its members. A name tag may hang over the edge of its group.
5. A group has no timing. Its members keep their own tracks, start and length, and the group's frame applies to each while it is on screen.
6. What lies on top of what stays a matter of track and layer order. A group does not pull its members together in the stack.
7. A group cannot contain a group. One level covers the cases in hand, and the limit sits in one place.
8. An element belongs to at most one group.

### Storage

9. Groups are stored in the sequence file or the image document file: name, frame, keyframes for a sequence, and the ids of the members. The schema and the format version are raised, with an upgrade step that leaves old files unchanged.
10. Removing the last member removes the group. Removing a clip removes it from its group.

### Commands

11. `group new <name> <member…>` makes a group whose box is the smallest box around its members, and rewrites the members' frames so that nothing moves on screen.
12. `group add <group> <member>` and `group remove <group> <member>` keep the member where it is on screen, by rewriting its frame.
13. `group dissolve <group>` writes each member's worked-out frame back onto it, keyframes included, and removes the group. Nothing moves on screen.
14. `group list`, `group show <group>`.
15. `frame set`, `frame key`, `frame unkey` and `frame show` take a group as their target.
16. `frame show <member> --at <time>` returns the member's box on the canvas, worked out through its group, beside its box inside the group.
17. A snapshot with outlines ([P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md)) draws groups in a second colour, with their names.

### Keyframes

18. A group's frame is keyframed like any other. The members follow on every video frame.
19. A member can have keyframes of its own inside the group. The two combine: the tag slides out from under the camera picture while both travel across the screen.

### With layouts

20. A slot of a layout ([P4-S07](../phase-4-speech-and-footage/P4-S07-layouts.md)) can take a group: `layout apply split left=presenter right=screen`, where `presenter` is the group of camera and name tag.
21. The slot's fit applies to the group's box, not to its members.

### In the image editor

22. Layers can be grouped: the mug with its steam and its shadow. Groups show as folders in the layers panel of [P3-S02](../phase-3-desktop-app/P3-S02-image-editor-canvas-and-layers.md), can be folded, hidden and locked as one, and are moved and scaled as one on the canvas.
23. Exports of [P2-S07](../phase-2-generation-toolset/P2-S07-image-export-and-labelling.md) keep groups where the format has them: as groups in the layered SVG, as folders in the PNG folder.

### In the app

24. Grouped elements are outlined together in the preview. One click selects the group; a double click goes inside and selects a member; a click outside leaves it.
25. The group has handles like any frame ([P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md)), and its frame has its section in the inspector.
26. On the timeline, the members of a group carry a small mark and are selected together when one is clicked with the group tool; "group" and "ungroup" are in the right-click menu and on the usual keys.

## Commands

| Command | Does |
|---|---|
| `group new <name> <member…>` | Makes a group around its members |
| `group add\|remove <group> <member>` | Changes its members, without moving them on screen |
| `group dissolve <group>` | Writes the worked-out frames back and removes the group |
| `group list`, `group show <group>` | Read the groups |
| `frame set\|key\|unkey\|show <group> …` | A group's frame, like any other |

## Not in this sprint

- Groups inside groups, and groups that clip their members.
- Nested sequences, which nest time and not space. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- A graphic that asks where other elements are. Not planned: a name tag in a group with its camera picture already follows it.

## Done when

- [ ] A group of a camera picture and a name tag moves, scales and fades as one, in preview and export.
- [ ] Making a group, adding to it, removing from it and dissolving it never move anything on screen.
- [ ] The members of a group are placed as Chromium places the children of a positioned element, within the tolerance of [P0-S06](../phase-0-experiments/P0-S06-spike-frames-browser-vs-compositor.md).
- [ ] A group put into a layout slot travels through a change of layout with its tag in place.
- [ ] A member with keyframes of its own moves inside a moving group as the two sets of keyframes say.
- [ ] Layers grouped in the image editor move together, and the layered SVG export keeps the group.
- [ ] A project made before this sprint opens unchanged.
- [ ] Q37 has its answer in the ideas documents.

## Tests

- The browser comparison for elements inside a positioned parent, with rotation, scale and opacity on the parent.
- Unit tests that group, add, remove and dissolve leave every worked-out box where it was.
- Golden frames of a keyframed group with a keyframed member.

## Open points

- **Proposed in the ideas documents (Q37):** a frame holds other frames only where an image document sits on a timeline as one clip; general groups, such as a camera picture that carries its name tag along, come later. Built here, and Q37 is closed.
- **Proposed by this plan:** one level only; no clipping; no timing of the group's own; groups of layers in image documents.

## Risks

- **Group opacity costs a picture.** Fading a group as one means drawing it apart first. That happens only while a group's opacity is below one; otherwise members are drawn straight onto the canvas as before.
