# Bananas Studio — TECH

> **Status: proposal (2026-12-11).** Companion to [IDEA.md](IDEA.md). This document holds the tech that concerns the whole project. Which tech does what inside a component is described in that component's TECH.md under [docs/ideas/](docs/ideas/README.md), and changes to a component are made there. Nothing is built yet.

## 1. Shape of the product

One Rust core library with three front ends: the CLI, the MCP server and the desktop app. The project folder on disk is the truth, and the core is the only code that writes it.

```
 Terminal, scripts,     AI agents           People
 agents with a shell    (any MCP client)
        │                       │                   │
        ▼                       ▼                   ▼
 ┌──────────────┐       ┌───────────────┐   ┌────────────────┐
 │ CLI          │       │ MCP server    │   │ Desktop app    │
 │ bananas      │       │ bananas mcp   │   │ Tauri + web UI │
 └──────┬───────┘       └───────┬───────┘   └───────┬────────┘
        └───────────────────────┼───────────────────┘
                                ▼
 ┌───────────────────────────────────────────────────────────┐
 │ Core library (Rust, tokio)                                │
 │  commands and history ── project model                    │
 │  jobs ── provider clients (Gemini, Higgsfield, speech)    │
 │  media engine: decode ─▶ compositor (wgpu) ─▶ encode      │
 │  transparency · graphics capture · 3D scenes via Blender  │
 └──────────────────────────────┬────────────────────────────┘
                                ▼
            Project folder (one project, one folder)
```

A project is either an image project or a video project (see [image editor](docs/ideas/image-editor/IDEA.md)). Both run on the same core and use the same folder layout; an image project never touches the video, audio and speech parts.

## 2. Where the tech is described

| Area | Component |
|---|---|
| Project folder, file formats, undo history, jobs, takes | [Project core](docs/ideas/project-core/TECH.md) |
| Model calls, keys, the video model shortlist, prompt assembly | [AI providers](docs/ideas/ai-providers/TECH.md) |
| Decode, compositor, encode, working format, export | [Media engine and export](docs/ideas/media-engine/TECH.md) |
| The frame of every element, fit and crop, frame keyframes, layouts | [Frames and layout](docs/ideas/frames/TECH.md) |
| Image documents, selections and masks, the Nano Banana 3 commands | [Image editor and image projects](docs/ideas/image-editor/TECH.md) |
| Timeline drawing and handling, the editing features, multicam | [Timeline and editing](docs/ideas/timeline-and-editing/TECH.md) |
| Storage of elements, out-of-date marking, reference limits | [References and elements](docs/ideas/references-and-elements/TECH.md) |
| Keying and matting | [Transparency](docs/ideas/transparency/TECH.md) |
| Graphics capture, text editing, brand kit, snippets | [Graphics](docs/ideas/graphics/TECH.md) |
| Blender, scene rendering, motion references | [3D scenes and directed video](docs/ideas/scenes-and-directed-video/TECH.md) |
| Speech track data, mixing, loudness | [Speech and audio](docs/ideas/speech-and-audio/TECH.md) |
| Command-line tool, MCP server, guidance for agents | [CLI and MCP](docs/ideas/cli-and-mcp/TECH.md) |
| Tauri shell, the user interface stack, window layout, bundling and updates | [Desktop app](docs/ideas/desktop-app/TECH.md) |

Choices that need a sentence more, alternatives considered, facts to re-verify and sources are kept with the components as well.

## 3. Packaging and project housekeeping

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed.

| For | Tech | Status | Why |
|---|---|---|---|
| Licence | MIT or Apache 2.0, at the user's choice | Decided (delegated) | The Rust convention and the fewest obstacles to adoption. Every shipped component must fit it: ffmpeg as a separate LGPL helper, no GSAP. The scripts that run inside Blender are the exception and carry the GPL (see [3D scenes and directed video](docs/ideas/scenes-and-directed-video/TECH.md)) |
| Contributions | A sign-off line on each commit instead of a contributor agreement; contributor guide and code of conduct in the repository | Decided (delegated) | Least friction for contributors |
| Releases | GitHub Releases with signed and notarised macOS builds; the CLI also through a Homebrew tap; semantic version numbers | Decided (delegated) | |
| Privacy | No telemetry, no account, no server of ours; a `PRIVACY.md` states what each command sends to which provider | Decided (delegated) | Trust, and nothing to operate |
| Continuous integration | GitHub Actions on macOS runners: build, unit tests, golden frames | Proposed | Whether the runners offer a usable GPU needs checking |

## 4. Experiments

Small experiments (spikes) to run before committing to the choices made in the components. Stage 0 of the build order ([IDEA.md](IDEA.md), section 7) runs numbers 1, 2, 3, 5, 13 and 14 first; the others run when their stage comes up. Each one is described in the TECH.md of its component.

| No. | Experiment | Component |
|---|---|---|
| 1 | Key-colour video | [transparency](docs/ideas/transparency/TECH.md) |
| 2 | Graphics capture | [graphics](docs/ideas/graphics/TECH.md) |
| 3 | HEVC with alpha round trip | [media engine and export](docs/ideas/media-engine/TECH.md) |
| 4 | Preview transport | [desktop app](docs/ideas/desktop-app/TECH.md) |
| 5 | Nano Banana 3 API shape | [AI providers](docs/ideas/ai-providers/TECH.md) |
| 6 | Reference fidelity | [references and elements](docs/ideas/references-and-elements/TECH.md) |
| 7 | Vision matting on generated clips | [transparency](docs/ideas/transparency/TECH.md) |
| 8 | CLI and MCP end to end | [CLI and MCP](docs/ideas/cli-and-mcp/TECH.md) |
| 9 | Smooth slow motion | [timeline and editing](docs/ideas/timeline-and-editing/TECH.md) |
| 10 | Multicam on proxies | [timeline and editing](docs/ideas/timeline-and-editing/TECH.md) |
| 11 | Filler words | [speech and audio](docs/ideas/speech-and-audio/TECH.md) |
| 12 | Shared folder | [project core](docs/ideas/project-core/TECH.md) |
| 13 | Blockout to video | [3D scenes and directed video](docs/ideas/scenes-and-directed-video/TECH.md) |
| 14 | Frames in a browser and in the compositor | [frames and layout](docs/ideas/frames/TECH.md) |

## 5. Later

- **Windows and Linux**: `wgpu` already runs there. Decode and encode move to ffmpeg libraries or the platform's own APIs, matting to an ONNX model. Graphics capture already uses headless Chromium. The traits described with the AI providers, the media engine and transparency are where these plug in.

Later items that belong to one component are listed with it.
