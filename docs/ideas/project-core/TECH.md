# Project core — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### App shell and core

| For | Tech | Status | Why |
|---|---|---|---|
| Code layout | One Cargo workspace: a core library, the CLI binary and the Tauri app, all on the same core | Decided (2026-12-11) | CLI first; the app adds no logic of its own |
| Core language | Rust | Decided | |
| Waiting work: provider calls, downloads, MCP, job orchestration | tokio | Decided | |
| Errors and logs | `thiserror`, `anyhow`, `tracing` | Proposed | Standard |

### Project and data

| For | Tech | Status | Why |
|---|---|---|---|
| Project on disk | One folder per project, laid out as shown below | Decided (2026-12-11) | Readable, versionable and usable from the command line |
| Project kind | A `kind` field in `project.json`: `image` or `video`. It decides which views the app shows and which commands apply; sequence, video, audio and speech commands refuse in an image project with a clear error | Decided (two kinds, 2026-12-11), Proposed (mechanism) | One core and one folder layout for both kinds |
| Upgrading a project | An image project becomes a video project by changing `kind` and adding a first sequence. There is no way back | Proposed | A video project holds everything an image project holds |
| File format and schemas | `serde`, `schemars` | Proposed | One set of Rust types produces the files, the CLI's JSON output, the UI types and the MCP tool schemas |
| Asset identity | Content hash (`blake3`) | Proposed | No duplicates, safe cache keys |
| Time values | Whole-number ticks, never floating point | Proposed | No drift between tracks |
| Undo and redo | Every command is appended to `history.jsonl` together with its reverse | Proposed | One history, so undo works the same from CLI, MCP and app |
| Jobs and costs | One JSON file per job in `jobs/`; costs appended to `costs.jsonl` | Proposed | Plain files instead of a database; any front end can pick a job up again after a restart |
| Several writers | A lock file held while a command writes; the app watches the folder with `notify` and reloads what changed | Proposed | CLI, MCP and app can work on the same project |
| Saving | Atomic writes (temp file, then rename) | Proposed | No half-written files |
| Takes | Each generated clip lists its takes and names the active one; every take is an ordinary asset with its own origin record | Decided (delegated) | Switching a take changes one field, not the edit |
| Format version | `project.json` carries a format version; older projects are upgraded when opened, and an older program refuses a newer project | Decided (delegated) | Cheap now, very expensive to add later |
| Imported files | Copied into the project by default; long footage can be linked by path instead and is shown as linked | Decided (delegated) | Projects stay movable without doubling large recordings |

```
my-project/
  project.json      kind (image or video), settings, elements, list of assets
  images/           one file per image document: canvas size and stack of layers
  sequences/        video projects only: one file per sequence with its format,
                    tracks and clips
  layouts/          video projects only: the project's own layouts, one CSS file each
  assets/           generated and imported media, named by content hash,
                    each with a small file recording its origin
  references/       reference files, every version kept
  brand/            logo, fonts, colours
  graphics/         one folder per graphic: entry file, scripts, libraries, parameters
  scenes/           one folder per 3D scene: Blender file, build script, shot list
  transcripts/      video projects only: timestamped words per audio source
  jobs/             one file per running or finished generation
  history.jsonl     every command with its reverse
  costs.jsonl       what each generation cost
  cache/            proxies, baked graphics, scene previews, thumbnails, waveforms;
                    safe to delete
```

### Packaging and quality

| For | Tech | Status | Why |
|---|---|---|---|
| Command tests | Snapshot tests (`insta`) | Proposed | |

## Choices that need a sentence more

**The project folder is the truth.** Every command reads the folder, changes it and writes it back, and only the core library does this. The CLI does it once per call. The desktop app keeps the project loaded, writes each change straight away and watches the folder, so changes made by the CLI or an agent appear in the open timeline. One history file makes undo work across all three.

## Alternatives considered

| Option | What it offers | Why not now |
|---|---|---|
| SQLite for jobs and costs | Safe concurrent writes, queries | Not readable as plain files; the project folder should be inspectable from the command line. |

## Spikes

- Spike 12. **Shared folder.** Change a project from the CLI while the app has it open. Check the locking and that the timeline updates.
