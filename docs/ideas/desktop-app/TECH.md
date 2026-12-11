# Desktop app — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### App shell and core

| For | Tech | Status | Why |
|---|---|---|---|
| Desktop shell, windows, menus, bundling | Tauri 2 | Decided | Web UI on the Rust core; the webview also shows graphics live while they are edited |
| Minimum system | macOS 14, Apple silicon | Proposed | Vision subject masks need macOS 14; smooth slow motion needs 15.4 |

### User interface

| For | Tech | Status | Why |
|---|---|---|---|
| Language and build | TypeScript, Vite | Proposed | Standard for Tauri |
| UI framework | React | Proposed (taste) | Largest component ecosystem; nothing else depends on this choice, so Svelte or Solid would also work |
| Components and styling | shadcn/ui (Radix) with Tailwind CSS | Proposed | Polished panels and menus quickly |
| Preview display | `<canvas>` fed with compositor frames over a Tauri channel | Proposed | Simple and portable |
| Frames in the preview | Handles, guides and a layout picker, as described in [frames and layout](../frames/TECH.md). A handle is a web element that carries its frame's own CSS, so it sits where the compositor drew the picture | Proposed | Overlays were going to be web elements anyway |
| Shared types Rust ↔ UI | `specta` with `tauri-specta` | Proposed | TypeScript types generated from the Rust types |
| AI buttons and right-click actions | Small prompt popovers that call the same core commands as the CLI | Decided (2026-12-11) | Common AI steps work without an agent |
| Tabs | A tab bar in the project window. Video project: one tab per sequence, plus one per image opened from the library or the timeline. Image project: one tab per image document | Decided (open in a new tab, 2026-12-11), Proposed (details) | The image editor is the same component in both project kinds |
| Loading project files into the UI | Tauri asset protocol, scoped to the project folder | Proposed | Thumbnails and media without copying |
| Window layout | Tabs on top, library left, preview centre, inspector right, timeline below, status bar with jobs and spend. The image editor adds a layers panel above the inspector and has a prompt and takes strip in place of the timeline; sketches below | Decided (delegated), Proposed (image editor) | Conventional, so nothing has to be learned |
| Library panel | Four tabs: media, scenes included, with takes and out-of-date marks, references, graphics (templates and snippets), brand. An image project shows images, references and brand | Decided (delegated) | One place for everything that is not on the timeline or the canvas |

A video project:

```
┌─────────────────────────────────────────────────────────┐
│ Tabs       Main 9:16 │ Square 1:1 │ mug scene (image)   │
├────────────┬──────────────────────────────┬─────────────┤
│ Library    │                              │ Inspector   │
│  Media     │           Preview            │  properties │
│  References│                              │  prompt     │
│  Graphics  │                              │  takes      │
│  Brand     │                              │             │
├────────────┴──────────────────────────────┴─────────────┤
│ Timeline   visual tracks · audio tracks · speech track  │
├─────────────────────────────────────────────────────────┤
│ Status     running jobs · spend in this project         │
└─────────────────────────────────────────────────────────┘
```

The image editor, which is the whole window of an image project and one tab of a video project:

```
┌─────────────────────────────────────────────────────────┐
│ Tabs       poster 4:5 │ story 9:16 │ +                  │
├────────────┬──────────────────────────────┬─────────────┤
│ Library    │                              │ Layers      │
│  Images    │           Canvas             │  headline   │
│  References│                              │  steam      │
│  Brand     │                              │  mug        │
│            │                              │  background │
├────────────┴──────────────────────────────┼─────────────┤
│ Prompt     for the picture or a layer     │ Inspector   │
│ Takes      of the selected layer          │  properties │
├───────────────────────────────────────────┴─────────────┤
│ Status     running jobs · spend in this project         │
└─────────────────────────────────────────────────────────┘
```

### Packaging and quality

| For | Tech | Status | Why |
|---|---|---|---|
| Bundle, sign, notarise | Tauri bundler, Developer ID | Proposed | Distributed outside the Mac App Store: helper programs and a downloaded browser do not fit its sandbox |
| Updates | Tauri updater plugin | Proposed | |
| One app window per project | Tauri single-instance plugin together with the project lock file | Proposed | Two windows must not edit one project |

## Choices that need a sentence more

**Preview goes to a canvas first.** The compositor sends frames at preview size to a canvas in the UI. Overlays such as handles and guides are then ordinary web elements. The upgrade, when full-resolution real-time preview matters, is a native Metal layer placed behind the webview; that is faster but harder to keep aligned with the layout.

## Alternatives considered

| Option | What it offers | Why not now |
|---|---|---|
| The app drives the CLI as a separate server process | The app could do nothing the CLI cannot | Preview frames would cross an extra process boundary. Decided against on 2026-12-11 in favour of one core used in-process. |
| Native Metal layer for the preview | Full resolution, no frame copying | Layout sync and transparent-webview complexity; kept as the upgrade path |

## Spikes

- Spike 4. **Preview transport.** Stream frames to a canvas over a Tauri channel. Measure frame rate and delay at 720p and 1080p.

## Facts to re-verify

- Tauri 2 is the current stable line (2.12 was announced in September 2026). No Tauri 3 found.
- Raw-byte payloads over Tauri channels: from memory, not confirmed by search. Fallback is a local WebSocket.

## Sources

- [Tauri release notes](https://v2.tauri.app/release/)
