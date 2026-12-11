# P1-S14 — Video slice end to end, CLI and MCP

> Phase 1 · First slices · Video slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S07](P1-S07-mcp-server.md), [P1-S12](P1-S12-colour-keying.md), [P1-S13](P1-S13-graphics-over-time.md) |
| Needed by | Phase 2 |
| Components | [CLI and MCP](../../ideas/cli-and-mcp/TECH.md), and every component built so far |
| Size | M |

## Goal

The video slice runs from the command line and through MCP, and the foundations are shown to hold outside the happy path. This closes phase 1 and the second half of spike 8.

## Scope

### The video slice

1. A script in the repository runs the slice as a row of commands:

   ```
   bananas init my-ad --kind video --format 9:16
   bananas image generate "mug on a kitchen counter, morning light"
   bananas image split <image> --separate "mug, steam, table"
   bananas clip add <image> --at 0s --for 5s
   bananas clip unpack <clip>
   bananas video animate steam --prompt "steam rising slowly" --model draft --wait
   bananas key steam --auto
   bananas graphic add title.svg --at 0s --for 3s
   bananas snapshot --sequence main --sheet -o check.jpg
   bananas render --sequence main -o out.mp4
   ```

2. It runs in CI against recorded answers, and by hand against the live providers.

### Spike 8, second half

3. The video slice is done by an agent through `bananas mcp`, from the same two MCP clients as in [P1-S07](P1-S07-mcp-server.md).
4. Checked on the way:
   - A long job: the agent starts the animation, receives progress, and goes on when it is done.
   - Seeing: the agent asks for a contact sheet, describes what it sees, and corrects one thing.
   - Undo: the agent's batch is undone from the CLI with one `undo`.
   - Money: the animation is not started before the estimate was shown.
5. The report of spike 8 is written: what agents did well, where they went wrong, which help texts and error messages misled them, and how each client coped with the number of tools.

### Hardening

The checks one happy path does not give.

6. **Two writers.** Two CLI processes change the same project at once, many times. No change is lost and no file is corrupted.
7. **A killed job.** The worker is killed while a video is being generated, and again while a graphic is being baked. Both are finished afterwards without a second charge and without a broken file.
8. **The wrong kind.** Every video-only command is run in an image project and refuses with its stable code.
9. **Undo across everything.** Each command of both slices is undone and redone in turn, and the project files match at every step.
10. **A deleted cache.** `cache/` is removed between two renders, and the second render matches the first.
11. **Output for programs.** Every command is run with `--json` for success and for failure, and the output is checked against its schema.
12. **Dry run.** Every command that spends or changes is run with `--dry-run`, and the project is shown to be untouched.

### Tidying up

13. The list of stable error codes is written down in one place.
14. Help texts are read through once as an agent would read them.
15. `PRIVACY.md` is checked against every command that sends data.

## Not in this sprint

- New features. Whatever the slice shows to be missing is noted for phase 2 and not built here, unless the slice cannot run without it.

## Done when

- [ ] The video slice script passes in CI against recorded answers.
- [ ] The slice has been run by hand against the live providers, and the rendered 9:16 clip shows steam moving over a still mug with a title on top.
- [ ] An agent in each of two MCP clients completes the slice from one plain request.
- [ ] Each of the seven hardening checks passes and is kept as an automated test.
- [ ] The spike 8 report is written.
- [ ] The done-list of the [phase](README.md) is ticked.

## Tests

- Both slice scripts as end-to-end tests against recorded answers.
- The hardening checks as tests.
- The agent runs by hand, with notes.

## Open points

- **From the spike 8 report:** anything that changes how commands are named or grouped is decided before phase 2 adds many more of them.
- **The first measurement of the whole loop:** how long the slice takes and what it costs against the live providers. Both numbers go into the report.

## Risks

- **A slice that works only for the test picture.** The live run is repeated with a second, different subject (a person in place of a product) before the phase is called done.
