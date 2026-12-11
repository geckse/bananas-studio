# Desktop app — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

The Tauri application for working by hand: the shell, the window layout with its tabs, the library and inspector, the preview display, the buttons for common AI actions, and packaging and updates. It adds no abilities of its own; every action is a core command. The feature-specific parts of the interface are described with their components.

## How it fits

- **Needs:** every other component
- **Used by:** people working by hand
- **Built in:** Stage 3, on a core that already works from the command line: first the image editor, then the video side.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| App | Desktop app with a Rust core (tokio) and Tauri for the UI. CLI and app are two front ends on the same core; the app calls the core directly instead of running the CLI as a separate program |

## The app as a way in

| Way in | What it is |
|---|---|
| Desktop app | The image editor, and in video projects the timeline, preview and panels, for working by hand on the same core as the CLI. It adds no abilities of its own. |
| AI buttons in the app | Common AI actions as buttons and right-click entries with a small prompt field: generate, edit by prompt, edit a selected area, split into layers, cut out an object, upscale, animate, turn a scene into a finished shot, cut out the subject of a video, transcribe. The prompt field talks to the image or video model only; there is still no chat. Multi-step work is left to agents. |

## Further decisions

| Topic | Decision |
|---|---|
| App layout and timeline handling | A conventional layout: tabs on top, library left, preview centre, inspector right, timeline below, jobs and spend in a status bar. The image editor adds a layers panel and has a prompt and takes strip in place of the timeline. First version: snapping, markers, ripple delete, mute, lock and hide per track, the usual shortcuts. Later: roll, slip and slide edits, nested sequences |

## Mock

[mock/editor.html](mock/editor.html) is a click-through picture of the layout above: one HTML file with nothing to install, opened straight in a browser. It shows a video project with a 20-second ad on the timeline, the image editor in a tab and the 3D scene in a tab. Generations are simulated, the pictures are drawings and the prices are examples. None of it is product code.

It shows some things that are still proposals as if they were settled, so that they can be judged by eye: the 3D scene as a clip on the timeline, the clip that follows its image document, and the three steps block, dress, drive. Adding `#selftest` to the address runs its built-in check of the main interactions.

The look follows the direction given on 2026-12-11: it should read as a desktop app, not a web page (a window title bar with tabs and no logo, panels you can resize, plain controls), very dark, with one gold accent that glows on what is selected or live (selected clip, playhead, timecode, sliders, waveforms).

## Questions, decided and open

- Q1. **AI only through MCP, or also buttons?** Decided 2026-12-11: buttons and right-click entries for common AI actions; multi-step work stays with agents ([CLI and MCP](../cli-and-mcp/IDEA.md)).
