# P2-S13 — 3D scenes II: scene clips, shots on the timeline, finished render

> Phase 2 · Full generation toolset · Scenes · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S01](P2-S01-takes.md), [P2-S12](P2-S12-scenes-blender-bridge.md) |
| Needed by | [P2-S14](P2-S14-scenes-dress-and-direct.md), [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md) |
| Components | [3D scenes and directed video](../../ideas/scenes-and-directed-video/IDEA.md), [timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [image editor](../../ideas/image-editor/IDEA.md) |
| Size | M |

## Goal

A scene sits on the timeline as a clip of its own kind and shows its grey render, the way a graphics clip shows its captured pictures. A whole film can be cut in grey before any money is spent. A scene can also be the final picture, rendered with its own materials.

This sprint assumes Q31 and Q32 as proposed: a scene is a fifth clip kind, and a scene can be the final picture.

## Scope

### The scene clip

1. A fifth clip kind, scene. A scene clip points at one shot of one scene.
2. `clip add --scene <scene> --shot <shot> --at <time>` places it. Its length is the shot's length at the sequence's frame rate. It has a frame like every other visual clip.
3. On the timeline the clip shows the grey render of its shot. If no render exists or the render is out of date, one is started, and the clip is marked until it is done.
4. The grey render is the clip's first take. Later takes, a finished render here and a generated shot in [P2-S14](P2-S14-scenes-dress-and-direct.md), join it. Turning a scene into a finished shot therefore happens in place, and the edit does not move.
5. Scene clips can be moved, trimmed and split like any clip. Trimming changes which part of the shot shows, and does not render again.

### When the scene changes

6. A clip whose scene file has a new content hash is out of date. `stale list` shows it with the reason "scene kitchen changed", using the marking of [P2-S01](P2-S01-takes.md).
7. The grey take is rendered anew on request or when the clip is next drawn. Takes that were generated from the old version stay, marked out of date, and are regenerated only when asked.

### The finished render

8. `scene render <scene> --shot <shot> --final [--transparent]` renders with the scene's own materials and lights in place of the grey override. With `--transparent` the background is transparent, and the result is baked to HEVC with alpha.
9. `--size` and `--engine` are open for the final render; the grey preview stays at 720p.
10. On a scene clip, `scene render <clip> --final` adds the result as a take of that clip.
11. A finished render is a 3D motion graphic on the timeline. It involves no video model and costs nothing but time.
12. Its origin record says "rendered", so an export that holds only such material is not marked as AI-generated.

### Scenes in image projects

13. `image new --from-scene <scene> --shot <shot> --at <time>` makes an image document whose source picture is one grey picture of the scene. It sets the composition of an image that is then dressed ([P2-S14](P2-S14-scenes-dress-and-direct.md)) or edited.
14. Scene clips themselves are for video projects only. In an image project `clip add --scene` refuses like any other clip command.

### Cutting in grey

15. A recipe and a test for the "grey cut first" flow: several shots of several scenes are placed, trimmed and reordered, and the sequence is rendered as a grey animatic.
16. `timeline show` says for each scene clip which take is active: grey, finished, or generated.

## Commands

| Command | Does |
|---|---|
| `clip add --scene <scene> --shot <shot> --at <time> [--track]` | Places a shot on the timeline |
| `scene render <scene\|clip> --shot <shot> --final [--transparent] [--size] [--engine]` | Renders with the scene's own materials |
| `image new --from-scene <scene> --shot <shot> --at <time>` | An image document from one picture of a scene |

## Not in this sprint

- Dressing and directing: [P2-S14](P2-S14-scenes-dress-and-direct.md).
- The scene tab in the app: [P3-S13](../phase-3-desktop-app/P3-S13-graphics-and-scenes-in-the-app.md).
- Depth and outline passes. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).

## Done when

- [ ] Three shots of two scenes are cut together on a timeline, and the sequence renders as a grey animatic.
- [ ] A scene clip trimmed shorter shows the right part of its shot and starts no new render.
- [ ] After the scene is changed in Blender, its clips are listed as out of date, and one command brings them up to date.
- [ ] A finished render with a transparent background sits over a still in a snapshot, with clean edges.
- [ ] Switching a scene clip between its grey take and its finished take leaves the edit untouched.
- [ ] An image document made from a scene picture has that picture as its source.

## Tests

- Tests with the stand-in for Blender from [P2-S12](P2-S12-scenes-blender-bridge.md).
- Snapshot tests of the sequence file with scene clips.
- Golden frames of a transparent finished render over a background, from stored pictures.

## Open points

- **Q31, proposed, confirmed here:** a scene is a fifth clip kind. If it is turned down, scene renders become ordinary video clips that remember their scene, and items 1 to 5 shrink to that.
- **Q32, proposed, confirmed here:** a scene can be the final picture.
- **Proposed in the ideas documents, built here:** a scene in an image project, where a single picture sets the composition.

## Risks

- **Render time on the timeline.** A changed scene with many shots means many renders. Renders are jobs, they are cached by content hash and shot, and only the shots that are on a timeline are rendered without being asked.
