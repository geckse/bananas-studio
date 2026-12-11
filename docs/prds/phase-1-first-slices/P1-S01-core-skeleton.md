# P1-S01 — Core skeleton: project folder, commands, history, CLI

> Phase 1 · First slices · Foundations · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P0-S08](../phase-0-experiments/P0-S08-findings-and-decisions.md) |
| Needed by | every sprint after it |
| Components | [Project core](../../ideas/project-core/TECH.md), [CLI and MCP](../../ideas/cli-and-mcp/TECH.md) |
| Size | L |

## Goal

A project is a folder, and the core is the only code that writes it. Every change is a command that is recorded with its reverse. The `bananas` binary creates a project, changes it and undoes the change. Nothing can be generated or drawn yet; what exists is the frame every later feature is hung on.

## Scope

### The project folder

1. `bananas init <name> --kind image|video` creates the folder as laid out in [project core TECH](../../ideas/project-core/TECH.md): `project.json`, `images/`, `assets/`, `references/`, `brand/`, `graphics/`, `scenes/`, `jobs/`, `history.jsonl`, `costs.jsonl`, `cache/`, and for video projects also `sequences/`, `layouts/` and `transcripts/`.
2. `project.json` holds the kind, a format version, the settings, and the lists that later sprints fill (elements, assets).
3. The format version is written from the first day. A program refuses a project with a newer version than it knows. Upgrading older projects comes in [P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md).
4. Every file in the folder is produced from Rust types with `serde`, and each type also yields a schema through `schemars`.
5. Writes are atomic: a temporary file, then a rename.
6. A lock file is held while a command writes. A second command waits a short time and then fails with a clear error.
7. Everything that can be addressed (documents, layers, sequences, tracks, clips, elements, graphics, scenes) has a stable id and may have a name that is unique among its kind. Commands accept either.

### Time

8. Time values are whole-number ticks, never floating point. The tick rate is chosen in this sprint so that 24, 25, 30 and 60 pictures per second and the common audio sample rates all divide evenly.
9. The CLI reads times as text: seconds (`2.5s`), video frames (`60f`) and timecode. They are turned into ticks at the edge.

### Commands and history

10. A command is a typed value with a name, its arguments, the project kinds it applies to, and whether it changes the project.
11. Applying a command yields the changed project and the reverse command. Both are appended to `history.jsonl` together with a time, the front end it came from (CLI, MCP, app), and a batch id if there is one.
12. `bananas undo` and `bananas redo` walk the history. Undo works on changes from any front end.
13. A batch turns several changes into one undo step: `bananas batch begin`, the commands, `bananas batch end`. A batch left open is closed by the next `batch begin` or after a time limit.
14. `bananas log` shows the activity log: what changed, when and from where.
15. A command that does not apply to the project kind refuses with a clear error and a stable code. In this sprint that is tested with a placeholder sequence command in an image project.
16. `--dry-run` is handled by the command layer: the command is worked out, the changes are shown, nothing is written.

### The CLI

17. One binary, `bananas`, with a subcommand per core command, parsed with `clap`.
18. The project is found from the current folder or given with `--project`.
19. `--json` on every command. Errors are JSON with a stable code, a message and, where it helps, what to do next. Exit codes are fixed.
20. `bananas project show` prints kind, format version and settings.
21. Errors use `thiserror` and `anyhow`; logs use `tracing` and go to standard error, never into `--json` output.

## Commands

| Command | Does |
|---|---|
| `init <name> --kind image\|video` | Creates a project folder. `--size` for the first image document and `--format` for the first sequence are accepted and stored; they take effect in [P1-S04](P1-S04-image-documents.md) and [P1-S08](P1-S08-video-project-model.md) |
| `project show` | Prints the project's kind, version and settings |
| `undo`, `redo` | Step through the history |
| `batch begin [--label]`, `batch end` | Group changes into one undo step |
| `log` | Shows the activity log |

## Not in this sprint

- Assets, jobs and costs: [P1-S02](P1-S02-assets-jobs-costs.md).
- The MCP server: [P1-S07](P1-S07-mcp-server.md). The command types are built so that tool schemas can be generated from them.
- Watching the folder for changes from outside: [P3-S01](../phase-3-desktop-app/P3-S01-app-shell.md), with the app.
- Upgrading a project to a newer format, and image project to video project: [P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md).

## Done when

- [ ] `bananas init` creates both kinds of project, and the folder matches the documented layout.
- [ ] A change, its undo and its redo leave the files byte for byte as expected.
- [ ] Three changes inside a batch are undone by one `undo`.
- [ ] A video-only command in an image project fails with its stable error code.
- [ ] A command killed in the middle of a write leaves the project readable.
- [ ] Two commands started at the same moment do not corrupt the project; one waits or fails cleanly.
- [ ] A project with a higher format version is refused.
- [ ] Every command prints valid JSON with `--json`, for success and for failure.

## Tests

- Snapshot tests (`insta`) of command output and of the project files after a row of commands.
- A property test: for any command, applying it and then its reverse gives back the same project.
- A test that starts two writers at once.

## Open points

- **Proposed in the ideas documents, built here:** `history.jsonl` with command and reverse, the lock file, atomic writes, content from `serde` and `schemars`, ticks.
- **Shape proposed by this plan:** `batch begin` and `batch end` as two commands. The ideas documents only say that an explicit batch command exists.
- **To settle here:** the tick rate; how long a history grows before it is trimmed, and whether trimming is part of `clean` ([P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md)).

## Risks

- **A history that cannot express a later command.** Generation, takes and jobs all have to fit the same "command with its reverse" shape. [P1-S02](P1-S02-assets-jobs-costs.md) is the first test of that; if it strains, the shape is changed there and not later.
