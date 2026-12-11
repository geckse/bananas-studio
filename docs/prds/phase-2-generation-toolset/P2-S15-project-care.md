# P2-S15 — Project care: status, clean, pack, upgrades

> Phase 2 · Full generation toolset · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S01](P2-S01-takes.md) |
| Needed by | [P2-S16](P2-S16-guide-and-agent-tasks.md), [P2-S17](P2-S17-setup-sample-distribution.md) |
| Components | [Project core](../../ideas/project-core/TECH.md), [CLI and MCP](../../ideas/cli-and-mcp/TECH.md) |
| Size | M |

## Goal

Projects stay small and movable, and a project made today opens in a later version. A person can see what takes up space, free it, and zip a project for moving or archiving. An image project can become a video project.

## Scope

### Status

1. `status` shows the size of the project by category: assets in use, unused takes, references, graphics, scenes, cache (proxies, baked graphics, scene previews, thumbnails, waveforms), fetched files of graphics, and history.
2. It also shows what needs attention: running and stalled jobs, things out of date, missing fonts, files that are linked and cannot be found.
3. As JSON it is what an agent reads first when it meets a project.

### Clean

4. `clean` removes the cache. The cache can always be deleted and rebuilds itself; a test proves that for each kind of cached file.
5. `clean --unused-takes` (from [P2-S01](P2-S01-takes.md)) and `clean --originals`, which removes the untouched originals of uploads that [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) kept beside their working-format files.
6. `clean --history --keep <n>` trims the history to the last steps. Undo then reaches only that far, and the command says so.
7. Every form shows what would be freed and asks first. `--dry-run` shows the same and stops.
8. The fetched files of graphics are kept by a plain `clean`, because they cannot always be fetched again.

### Pack

9. `pack [-o <file>]` zips a project without its cache.
10. The zip opens on another machine as a complete project: assets, references, brand with fonts, graphics with their fetched files, scenes, history.
11. Linked files (long footage, from [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md)) are listed in the pack's report as not included, or included with `--with-linked`.
12. `unpack <file>` is the other direction.

### Format upgrades

13. `project.json` has carried a format version since [P1-S01](../phase-1-first-slices/P1-S01-core-skeleton.md). This sprint builds the machinery that uses it: a chain of upgrade steps, each turning one version into the next.
14. An older project is upgraded when it is opened. Before the first change is written, the old files are copied aside into the project as a backup.
15. A program refuses a project newer than it knows, with a message that names the version needed.
16. `project check` reads every file of a project against its schema and reports what does not fit, without changing anything.
17. A set of stored projects, one per format version from now on, is kept as test data. Each must open in every later version.

### Image project to video project

18. `project upgrade --to video [--format 9:16]` changes the kind and adds a first sequence. A video project holds everything an image project holds, so nothing is lost.
19. There is no way back, and the command says so before it acts. `undo` covers the moment right after.

## Commands

| Command | Does |
|---|---|
| `status` | Sizes by category and what needs attention |
| `clean [--unused-takes] [--originals] [--history --keep <n>]` | Frees space |
| `pack [-o <file>] [--with-linked]`, `unpack <file>` | Zips a project without its cache, and opens such a zip |
| `project check` | Checks every file against its schema |
| `project upgrade --to video [--format]` | Turns an image project into a video project |

## Not in this sprint

- Linking long footage in place of copying it: [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md).
- The same actions in the app: [P3-S14](../phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md).
- Several people working on one project. Not planned: IDEA.md, section 8, leaves it without a decision.

## Done when

- [ ] `status` adds up to the size of the folder on disk.
- [ ] After `clean`, a snapshot and a render give the same pictures as before.
- [ ] A packed project, unpacked on another machine, renders the same file.
- [ ] A project saved in a made-up older format opens, is upgraded, and has its backup.
- [ ] A project with a higher version is refused with the version named.
- [ ] An image project upgraded to a video project has a sequence and still holds all its documents.
- [ ] `project check` finds a file that was damaged by hand.

## Tests

- A test that deletes each part of the cache in turn and compares renders.
- A round-trip test of pack and unpack.
- The stored projects of older versions.
- A test of the upgrade from image to video and its undo.

## Open points

- **Decided (delegated):** status, clean and pack; the format version; older projects upgraded when opened.
- **Proposed in the ideas documents, built here:** the upgrade from image project to video project, one way.
- **Proposed by this plan:** a backup before a format upgrade; `project check`; trimming the history as part of `clean`.

## Risks

- **An upgrade that loses something.** It would be found only when a person opens an old project. The stored projects and the backup are the two guards; both exist before the first release.
