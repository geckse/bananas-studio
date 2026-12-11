# P3-S01 — App shell

> Phase 3 · Desktop app · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S17](../phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) |
| Needed by | [P3-S02](P3-S02-image-editor-canvas-and-layers.md), [P3-S07](P3-S07-playback-engine.md) and everything in the app |
| Components | [Desktop app](../../ideas/desktop-app/TECH.md), [project core](../../ideas/project-core/TECH.md) |
| Size | L |

## Goal

A window that opens a project, shows its picture, and follows changes made to the folder from outside. The app links the core directly, so there is no second program in between. The empty panels of the layout are in place for the sprints that fill them. Two experiments are run on the way: how compositor pictures reach the screen, and how the app and the CLI share one folder.

## Scope

### The shell

1. A Tauri 2 app in the workspace, on the same core as the CLI. Minimum system: macOS 14, Apple silicon.
2. The interface in TypeScript with Vite and React, components from shadcn/ui (Radix) with Tailwind CSS.
3. TypeScript types are generated from the Rust types with `specta` and `tauri-specta`. A core command is called from the interface with its typed arguments, and nothing is typed twice.
4. Every action in the interface calls a core command. The app's own state is what is open, what is selected and where the view is scrolled; nothing else.

### Opening a project

5. A start window: new image project, new video project, open a folder, recent projects, open the sample.
6. One window per project. A project that is already open is brought to the front, through Tauri's single-instance plugin together with the project lock file.
7. Project files reach the interface through Tauri's asset protocol, scoped to the project folder: thumbnails and media without copying.

### The layout

8. The window layout as decided: a tab bar on top, the library on the left, the preview or canvas in the centre, the inspector on the right, a bottom area (timeline, or prompt and takes), and a status bar.
9. The tab bar: in an image project one tab per image document; in a video project one tab per sequence, plus one per image or scene opened from the library or the timeline.
10. The panels are empty frames here, with resizable borders whose positions are remembered per project kind.
11. A menu bar with the usual entries, and undo and redo wired to the core's history.

### Spike 4: preview transport

12. Compositor pictures are streamed to a `<canvas>` over a Tauri channel. Frame rate and delay are measured at 720p and 1080p.
13. If raw bytes over a channel are too slow or not possible, the fallback is a local WebSocket. The result decides the transport for [P3-S02](P3-S02-image-editor-canvas-and-layers.md) and [P3-S07](P3-S07-playback-engine.md) and is written into a report.
14. The canvas shows a snapshot of the open document or sequence. This is the first picture in the app.

### Spike 12: shared folder

15. The app keeps the project loaded, writes each change straight away, and watches the folder with `notify`. A change made by the CLI or an agent appears in the open window.
16. The experiment: change a project from the CLI while the app has it open, many times and fast. Check that the lock holds, that nothing is lost, and that the window follows.
17. What reloads is only what changed: one document, one sequence, the asset list.
18. A change that arrives while the person is in the middle of a drag is applied after the drag ends, and a drag that no longer fits is dropped with a short notice.

### Status bar

19. Running jobs with their progress, and the spend in this project. Both read from the core and follow the folder.

## Not in this sprint

- Any editing. The canvas shows a picture and nothing can be dragged yet: [P3-S02](P3-S02-image-editor-canvas-and-layers.md).
- Playback: [P3-S07](P3-S07-playback-engine.md).
- Bundling, signing and updates: [P3-S06](P3-S06-packaging-and-image-release.md).
- A native Metal layer for the preview. Not planned, unless spike 4 fails; see the risks below.

## Done when

- [ ] The app opens an image project and a video project, and each shows its picture.
- [ ] Opening the same project a second time brings the first window forward.
- [ ] `bananas image edit …` in a terminal changes the picture in the open window, without a click.
- [ ] `bananas undo` in a terminal undoes what was just done in the app, and the app's undo undoes a CLI change.
- [ ] A hundred fast CLI changes against an open app lose nothing.
- [ ] The spike 4 report gives frame rate and delay at 720p and 1080p and names the transport.
- [ ] The spike 12 report says how locking and reloading behaved.
- [ ] A type changed in Rust breaks the build of the interface until the interface follows.

## Tests

- An end-to-end test that drives the app and the CLI on one folder.
- The measurements of spike 4, kept as a benchmark that can be run again.
- A check that the interface holds no project logic: every button maps to a command.

## Open points

- **Decided:** Tauri 2 with the core used in-process; the app does not run the CLI as a separate server.
- **Proposed in the ideas documents, built here:** React (a matter of taste; nothing else depends on it), shadcn/ui, `specta`, the asset protocol, the single-instance plugin with the lock file.
- **Facts to check:** that Tauri channels carry raw bytes fast enough; that Tauri 2 is still the current line.

## Risks

- **Preview transport too slow.** If neither a channel nor a WebSocket gives smooth pictures at 1080p, the preview runs at 720p for now, and a native Metal layer behind the webview is planned as an extra sprint before [P3-S07](P3-S07-playback-engine.md). If the canvas route holds, that layer is not planned.
- **Reload storms.** An agent that makes fifty changes a second must not make the window flicker. Reloads are gathered and applied at most a few times per second.
