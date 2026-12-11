# P4-S01 — Long footage: import, linking, proxies, streamed decode

> Phase 4 · Speech and own footage · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S14](../phase-3-desktop-app/P3-S14-sequences-export-wrap-up.md) |
| Needed by | [P4-S03](P4-S03-speech-track.md), [P4-S06](P4-S06-green-screen-uploads.md), [P4-S07](P4-S07-layouts.md), [P6-S01](../phase-6-multicam-and-effects/P6-S01-multicam-sync.md) |
| Components | [Media engine and export](../../ideas/media-engine/TECH.md), [timeline and editing](../../ideas/timeline-and-editing/TECH.md), [project core](../../ideas/project-core/TECH.md) |
| Size | L |

## Goal

A recording that runs for minutes or for an hour can be brought into a project and worked with. Long footage is a second mode for the engine: it gets a low-resolution proxy file on import and is decoded as a stream, never held in memory. Export always reads the full-quality file. Large recordings can be linked in place of being copied, so projects stay movable without doubling them.

## Scope

### Import

1. `asset import <file>` handles long files. Conversion to the working format runs as a job in the background, with progress, and can be cancelled and picked up again.
2. The clip can be placed on the timeline as soon as the import has started. It shows as "importing" and becomes playable part by part, or all at once when done, whichever the conversion allows.
3. Unusual formats and containers go through the `ffmpeg` helper. Variable frame rates come out constant, with sound kept in step. Footage in high dynamic range, as recent phones record it, is converted to standard dynamic range on import, and the import says that it did so. Keeping HDR through the engine is not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
4. Several files can be imported at once; they queue.
5. In the app: drop files on the library or the timeline, with a progress line per file.

### Copy or link

6. Imported files are copied into the project by default.
7. `asset import <file> --link` leaves the file where it is and records its path. Linked assets are shown as linked, in `asset list`, in `status` and in the library.
8. For a linked file the working-format version and the proxy still live in the project, in `cache/`; only the original stays outside.
9. A linked file that has moved or changed is reported: by `status`, by `doctor`, and as a mark on its clips. `asset relink <asset> <new path>` points it at the file again, after checking that it is the same content.
10. `pack` lists linked files as not included, or includes them with `--with-linked` ([P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md)).
11. The app asks "copy or link?" above a file size, with the sizes shown.

### Proxies

12. A low-resolution proxy file is made on import for footage above a length, and kept in `cache/`. It can be deleted and is made again.
13. Preview, scrubbing, the timeline's small pictures and matting previews use the proxy.
14. Export, snapshots at full size and bakes read the full-quality file. A test compares an export made with and without proxies present: they are identical.
15. Whether a clip is short enough for the in-memory cache or long enough for the stream is decided by the engine, by length. Nothing has to be chosen by hand.

### Streamed decoding

16. Long clips are decoded as a stream with a small look-ahead. Memory use stays flat however long the clip is.
17. Seeking into a long clip shows the right video frame within a time that does not break scrubbing. The short keyframe interval of the working format is what makes this possible.
18. Several long clips at once play from their proxies: two for the camera-and-screen case here, four for multicam later.
19. The frame-exactness of [P1-S09](../phase-1-first-slices/P1-S09-video-in-the-engine.md) holds for long clips too.

### Timeline and library for long clips

20. Waveforms and small pictures for long clips are worked out in the background and drawn as they arrive.
21. Timeline zoom works from an hour down to a single video frame.
22. Disk use: `status` counts working-format files, proxies and linked originals apart.

### Sound

23. The sound of long recordings is decoded as a stream as well, and stays in step over the whole length. A drift test runs on an hour of material.

## Commands

| Command | Does |
|---|---|
| `asset import <file…> [--link]` | Imports long footage, copied or linked |
| `asset relink <asset> <path>` | Points a linked asset at its file again |
| `asset proxy <asset> [--rebuild]` | Makes or remakes a proxy |

## Not in this sprint

- Recording from screen, camera or microphone. Not planned: IDEA.md, section 8, leaves it without a decision.
- Multicam: [P6-S01](../phase-6-multicam-and-effects/P6-S01-multicam-sync.md).
- Transcription: [P4-S03](P4-S03-speech-track.md).

## Done when

- [ ] A half-hour recording from a phone imports in the background while editing goes on.
- [ ] It plays and scrubs smoothly from its proxy, and memory use does not grow with its length.
- [ ] An export of a part of it is identical with and without the proxy file present.
- [ ] A linked recording that is moved is reported, and `asset relink` brings it back.
- [ ] Sound and picture are in step at the end of an hour.
- [ ] An HDR recording from a phone imports with natural colour and brightness, not washed out, and the import reports the conversion.
- [ ] A screen recording and a camera recording of the same talk play together.
- [ ] Every golden frame and benchmark of the earlier phases still passes.

## Tests

- A long test recording with burnt-in numbers and a click track, checked for exactness and drift.
- A memory test while playing it.
- The comparison of exports with and without proxies.
- Tests of linking: moved, changed and missing files.

## Open points

- **Decided (delegated):** imported files are copied by default; long footage can be linked by path and is shown as linked.
- **Proposed in the ideas documents, built here:** proxies on import; streamed decoding; export from full quality.
- **To settle here:** the length above which a clip gets a proxy and is streamed, and the size of the proxy. Both from measurements on the reference Mac.

## Risks

- **A change under everything.** The engine gains a second way to read video. The tests of phases 1 to 3 are the safety net, and the choice between the two ways is made in one place.
- **Disk use.** A linked hour of 4K still needs its working-format copy. `status` shows it, and the size is said before the import starts.
