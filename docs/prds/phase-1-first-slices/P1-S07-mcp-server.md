# P1-S07 — MCP server and the image slice through MCP

> Phase 1 · First slices · Image slice · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S06](P1-S06-vector-layer-and-export.md) |
| Needed by | [P1-S14](P1-S14-video-slice-end-to-end.md), and every agent workflow after it |
| Components | [CLI and MCP](../../ideas/cli-and-mcp/TECH.md) |
| Size | M |

## Goal

Every command is also an MCP tool, with no second server program and no hand-written tool list. An agent does the image slice through `bananas mcp`, sees what it made, and its changes can be undone as one step. This is the first half of spike 8.

## Scope

### The server

1. `bananas mcp` starts the CLI in MCP mode, built on `rmcp`, over stdio.
2. The server works on one project folder: the one it was started in, or the one given with `--project`. A tool call can name another project folder.
3. The tools are generated from the command types: one tool per command, its input schema from `schemars`, its description from the command's help text.
4. A tool in the wrong project kind refuses with the same error code as the CLI.
5. The server sends short instructions on connect: what the product is, that every change can be undone, that generations cost money, and to call `snapshot` to look. The full guide comes in [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md).

### Results

6. Results are structured JSON, the same as `--json` on the CLI.
7. `snapshot` returns a JPEG as an image result, so the agent sees the picture and does not have to open a file.
8. Errors carry the stable code and the message.
9. A key is never part of any result.

### Long jobs

10. A tool that starts a job returns the job id at once, or waits when asked to. While it waits, progress is sent as MCP progress notifications.
11. `job wait` and `job cancel` are tools like any other.
12. The spending guard works without a terminal: a call above the threshold fails with the estimate, and the agent repeats it with the confirmation set. The instructions tell the agent to show the estimate to the person first.

### Undo

13. `batch begin` and `batch end` are tools. The instructions tell the agent to wrap each piece of work in a batch, since neither a shell nor MCP shows where an agent's turn ends.
14. `undo`, `redo` and `log` are tools.

### Spike 8, first half

15. The image slice is done through MCP from two different MCP clients. One of them is an agent that also has a shell, to compare the two ways in.
16. Checked on the way: image results arrive and are looked at; a batch of changes is undone by one `undo`; an edit made through MCP shows up for a CLI call on the same folder a moment later.

## Commands

| Command | Does |
|---|---|
| `mcp [--project <path>]` | Runs the MCP server over stdio |

## Not in this sprint

- Streamable HTTP on `127.0.0.1` with a token and an Origin check: [P2-S17](../phase-2-generation-toolset/P2-S17-setup-sample-distribution.md).
- Registering the server with common clients, the MCP Bundle for Claude Desktop: [P2-S17](../phase-2-generation-toolset/P2-S17-setup-sample-distribution.md).
- The guide command and the skill pack: [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md).
- A long job over MCP with progress, as part of the video slice: [P1-S14](P1-S14-video-slice-end-to-end.md).

## Done when

- [ ] Every command that exists so far appears as a tool, and none was written by hand.
- [ ] Adding a new command to the core makes its tool appear without further work. This is shown with a throwaway command.
- [ ] An agent in each of two MCP clients completes the image slice from one plain request.
- [ ] `snapshot` comes back as a picture the agent can describe.
- [ ] The agent's batch is undone with one `undo` from the CLI.
- [ ] A generation above the threshold is not run until it is confirmed.

## Tests

- A test client drives the server over stdio through the image slice against recorded answers.
- A test compares the list of tools with the list of commands.
- The runs with real MCP clients are done by hand, and what the agents did well and badly is written into the spike 8 report.

## Open points

- **Proposed in the ideas documents, built here:** `rmcp`, stdio by default, schemas from `schemars`, image results for snapshots, progress notifications.
- **To settle here:** how tools are named (one flat list such as `image_split`, or grouped), and whether tools for the other project kind are hidden or shown and refused. Shown and refused is proposed, because the server may be asked about another folder.
- **Fact to check:** that `rmcp` in its current version supports image results and progress notifications as needed.

## Risks

- **Too many tools.** The command set will grow past a hundred. Some MCP clients handle long tool lists badly. The report of spike 8 notes how each client coped, and [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) can answer with grouping or with fewer, broader tools.
