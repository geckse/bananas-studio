# P5-S04 — Pen masks and clip as mask

> Phase 5 · Deeper editing · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md), and [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) for masks |
| Needed by | nothing in the plan |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [image editor](../../ideas/image-editor/IDEA.md) |
| Size | L |

## Goal

Masks are complete as required. A free shape can be drawn with a pen and used as a mask with a soft edge. And any clip can be the mask of another: video inside text, or a shape that reveals what lies beneath.

## Scope

### Pen masks

1. A pen mask is a closed path of points with curve handles. Several paths can make one mask, and a path inside another cuts a hole.
2. `mask add <target> --path "<svg path data>"` takes the path as SVG path text, which agents write well. Positions are in percent or pixels of the element's own picture, like the shape masks of [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md).
3. The path is turned into triangles with `lyon` and drawn on the GPU.
4. A soft edge by blur, with a width setting. Invert, as for the other masks.
5. Pen masks work on clips and on layers of image documents.

### Masks that move

6. A mask's position, size and rotation can be keyframed on a clip, with the easing module of [P2-S08](../phase-2-generation-toolset/P2-S08-frames-and-keyframes.md), so a mask can follow something that moves in a straight line.
7. The points of a pen path can be keyframed as well: two versions of the path with the same number of points blend from one to the other.
8. This applies to the rectangle and ellipse masks of [P3-S12](../phase-3-desktop-app/P3-S12-editing-colour-masks-keying.md) too. It was left out of the first version.
9. Following a subject by itself is what subject masks are for. Tracking a hand-drawn mask to the picture is not part of this sprint.

### Clip as mask

10. `mask add <target> --clip <other clip> [--use alpha|brightness] [--invert]` uses another clip as the mask.
11. `alpha` shows the target where the other clip is opaque. `brightness` shows it where the other clip is bright.
12. The masking clip is read at the same timeline time as the target. It can be a still, a video, a graphic or a scene render, and it has its own frame and keyframes, which place the mask.
13. A clip used as a mask is not drawn itself, unless asked. It stays on its track with a sign that says what it masks.
14. The two classic uses are recipes in the guide: video inside text (a title graphic as the alpha mask of a video clip), and a reveal (an animated shape as the mask of the clip above).

### In the app

15. A pen tool in the preview and on the image editor's canvas: click to add points, drag to pull curve handles, click the first point to close. Points are moved, added and removed afterwards; a handle is broken or joined with a modifier key.
16. The mask's outline and its soft edge are shown while it is selected.
17. Mask keyframes on the timeline, as diamonds like those of [P3-S10](../phase-3-desktop-app/P3-S10-frames-in-the-app.md).
18. "Use as mask for…" in a clip's right-click menu, and a mask section in the inspector that names the masking clip and its mode.
19. In the image editor, a pen path can also become a selection for a masked edit, as the lasso does in [P3-S04](../phase-3-desktop-app/P3-S04-image-editor-selections-and-notes.md).

## Commands

| Command | Does |
|---|---|
| `mask add <target> --path "<svg path data>" [--feather] [--invert]` | A pen mask |
| `mask add <target> --clip <clip> [--use alpha\|brightness] [--invert]` | Another clip as the mask |
| `mask key <target> <mask> --at <time> [--over] "<settings or path>"` | Keyframes a mask |

## Not in this sprint

- Tracking a drawn mask to the picture.
- Shape masks written as CSS `clip-path` on a frame. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- A brush that paints a mask on a video, frame by frame. Not planned.

## Done when

- [ ] A pen mask with a curve and a hole shows the clip only inside its shape, with a soft edge.
- [ ] A path given as SVG path text on the command line gives the same mask as the same shape drawn by hand.
- [ ] A mask keyframed from left to right moves smoothly, and a path blends between two shapes.
- [ ] A video shows through the letters of a title, in preview and export.
- [ ] An animated graphic reveals the clip above it.
- [ ] A pen path in the image editor limits a masked edit to its shape.
- [ ] A clip with a pen mask stays on its subject while its frame moves.

## Tests

- Golden frames of pen masks with curves, holes and soft edges.
- Golden frames of both clip-as-mask modes at several moments.
- A test of path blending with equal and unequal point counts; unequal counts are refused with the reason.

## Open points

- **Decided 2026-12-11:** masks are required: shape masks (rectangle, ellipse, pen) with soft edges; subject masks; one clip used as the mask of another. Pen masks and clip as mask come after the first version.
- **Proposed in the ideas documents, built here:** pen paths turned into triangles with `lyon`; soft edges by blur; any clip's alpha or brightness as another clip's mask.
- **Proposed by this plan:** mask keyframes, which the ideas documents do not mention; paths given as SVG path text.

## Risks

- **A pen tool is a small vector editor.** It is easy to keep adding to it. This sprint builds what a mask needs: points, curves, close, edit. Stroke, fill and shape libraries are not its business.
