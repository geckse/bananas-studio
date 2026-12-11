# CLI and MCP — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### CLI and MCP

| For | Tech | Status | Why |
|---|---|---|---|
| Command-line tool | One binary, `bananas` (working name), with a subcommand per core command; parsed with `clap` | Decided (CLI first), Proposed (details) | Built and tested before any UI |
| Output for agents and scripts | `--json` on every command; errors as JSON with stable codes | Proposed | Results can be read reliably |
| MCP server | `bananas mcp`: the CLI in MCP mode, built on `rmcp`, the official Rust SDK | Proposed | Same commands, no separate server program |
| MCP transport | stdio by default; Streamable HTTP on `127.0.0.1` as an option | Proposed | Every MCP client can launch a stdio server, and the desktop app need not be running |
| Installing into agents | A setup command that registers the server with common clients; an MCP Bundle (`.mcpb`) for Claude Desktop | Proposed | One step instead of editing configuration by hand |
| Access control for HTTP | Loopback only, random token, Origin check | Proposed | Other local programs and web pages must not drive the editor |
| Tool schemas | Generated with `schemars` from the command types | Proposed | CLI, MCP and app cannot drift apart |
| Letting the agent see | A snapshot command renders one video frame or a contact sheet at low resolution; over MCP it comes back as a JPEG image result. On request the frames of all elements are outlined and named in it | Proposed | Without this the agent edits blind |
| Long jobs | Commands return a job id at once, or block with `--wait`; status and wait commands; MCP progress notifications | Proposed | Video generation takes minutes |
| Teaching agents | Help texts, MCP server instructions and a guide command (graphics rules, recipes) | Proposed | The agent has no other manual |
| Undo grouping | An explicit batch command that turns several changes into one undo step | Proposed | Neither a shell nor MCP reveals where an agent's turn ends |
| Dry run | `--dry-run` on every command that spends money or changes the project: shows the cost, what would be sent to a provider and what would change | Decided (delegated) | The spending guard and the privacy check in one place |
| Guide and skill pack | One guide text in the repository feeds the guide command, the MCP instructions and an installable skill pack for agents | Decided (delegated) | Written once, never out of step |
| Agent test tasks | Five end-to-end tasks run by an agent against recorded provider answers, checked by rules on the resulting project folder; run by hand before each release | Decided (delegated) | Shows whether agents can really finish jobs, without spending |
| Setup and care commands | `doctor` (checks keys, helper programs, system), `keys set`, `init --sample`, `setup agent`, `status`, `clean`, `pack` | Decided (delegated) | The first run works without a key; projects stay small and movable |

Command sketch (names are placeholders):

```
bananas init my-poster --kind image --size 4:5
bananas image generate "mug on a kitchen counter, morning light" --element mug
bananas image split <image> --separate "mug, steam, table"
bananas image edit <image> --layer mug "matte black glaze"
bananas image edit <image> --mask label.png "replace the label with the logo"
bananas image cutout <image> "the spoon"
bananas image layer add <image> "a croissant on a plate"
bananas image svg <image> "headline: Slow mornings"
bananas image upscale <image> --to 4K
bananas image export <image> -o poster.png --layers svg

bananas init my-ad --kind video --format 9:16
bananas video animate <clip> --prompt "slow push-in" --model draft --wait
bananas key <clip> --auto
bananas graphic add title.svg --at 0s --for 3s
bananas speech transcribe <clip>
bananas speech remove-fillers <clip>
bananas frame set camera "right: 48px; bottom: 48px; width: 22%; aspect-ratio: 1; border-radius: 50%; object-fit: cover"
bananas frame key camera --at 40s --over 0.6s "inset: 0; border-radius: 0"
bananas layout apply split --at 55s --over 0.5s left=camera right=screen
bananas snapshot --at 2.5s -o check.jpg
bananas render --sequence main -o out.mp4

bananas scene build kitchen.py
bananas scene render kitchen --shot orbit
bananas scene snapshot kitchen --shot orbit --at 2s -o look.jpg
bananas scene open kitchen
bananas image dress kitchen --shot orbit --element mia
bananas video direct kitchen --shot orbit --start <image> --prompt "morning light" --wait

bananas undo
bananas doctor
bananas clean --unused-takes
bananas pack
bananas mcp
```

`frame` names the box of an element ([frames and layout](../frames/TECH.md)). The command that renders a picture was called `frame` in earlier sketches and is `snapshot` now.

### Packaging and quality

| For | Tech | Status | Why |
|---|---|---|---|
| Shipping the CLI | The same binary inside the app bundle with an "install command-line tool" action, and as a standalone download | Proposed | The CLI works without the app |

## Choices that need a sentence more

**CLI first is a build rule.** A feature exists once it is a core command with a CLI subcommand and a test. The MCP tool is generated from it and the app calls it. The app links the core directly instead of launching the CLI, which keeps playback and dragging fast. Live preview is the one thing only the app does.

## Spikes

- Spike 8. **CLI and MCP end to end.** Run both first slices as CLI commands, then through `bananas mcp` from two different MCP clients: image results, a long job, undo of a batch.

## Facts to re-verify

- `rmcp` 3.12.0 lists a `transport-streamable-http-server` feature with `StreamableHttpService`. Serving it through `axum` is the expected setup but was not confirmed.
- Claude Desktop installs local servers as MCP Bundles (`.mcpb`, a zip with a stdio server and a manifest). Directory listings for bundles are deprecated in favour of plugins; installing a file by double-click still works.

## Sources

- [rmcp on docs.rs](https://docs.rs/crate/rmcp/3.12.0)
- [Building MCP Bundles — Claude docs](https://claude.com/docs/connectors/building/mcpb)
- [Getting started with local MCP servers on Claude Desktop](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop)
