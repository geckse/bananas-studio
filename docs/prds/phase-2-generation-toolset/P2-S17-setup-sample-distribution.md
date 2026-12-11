# P2-S17 — Setup, sample project and CLI distribution

> Phase 2 · Full generation toolset · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P2-S16](P2-S16-guide-and-agent-tasks.md) |
| Needed by | [P3-S01](../phase-3-desktop-app/P3-S01-app-shell.md), [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md) |
| Components | [CLI and MCP](../../ideas/cli-and-mcp/TECH.md), project-wide: [TECH.md](../../../TECH.md), section 3 |
| Size | M |

## Goal

A first run works. A check command says what is missing, keys are stored with one command, a sample project renders without any key, and one command connects the product to an agent. The CLI can be installed through Homebrew. This closes phase 2 and is the point at which a CLI preview can be released.

## Scope

### Doctor

1. `doctor` checks the system (macOS version, Apple silicon, a GPU that `wgpu` can use), the keys (present, and accepted by a free call to each provider where one exists), and the helper programs: `ffmpeg` and `ffprobe`, the headless browser at its pinned version, and Blender with its version.
2. For each line it says whether it is fine, optional, or missing, and what to do. Blender is optional; the Higgsfield key is optional for image projects; a speech key is optional until phase 4.
3. `doctor --fix` fetches what the product can fetch itself: the headless browser and the helper programs.
4. `doctor --json` is what the app's first-run screen will read.

### Keys

5. `keys set <provider>` exists since [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md). It now covers Gemini and Higgsfield, with the speech providers reserved, and reads the key from a prompt that does not echo, from standard input, or from an environment variable.
6. `keys test <provider>` makes the cheapest call that proves a key works.

### The sample project

7. `init --sample <name>` creates a video project with free media that ships with the product: a layered image, a short transparent clip, a title graphic from a template, a filled snippet, and a grey scene render.
8. `render` on the sample works without any key and without Blender. Every command that needs no provider works on it.
9. The media is made for the product or is free to ship, and its licence is written down beside it.
10. `init --sample --kind image` gives the image-project sample.

### Connecting an agent

11. `setup agent` registers the MCP server with common clients and installs the skill pack. It lists what it found, asks before changing a client's configuration, and prints the lines to add by hand for clients it does not know.
12. An MCP Bundle (`.mcpb`) for Claude Desktop is built from the same binary, for installing by double-click.
13. `mcp --http` serves Streamable HTTP on `127.0.0.1` as an option beside stdio. Access is limited to the loopback address, a random token is required, and the `Origin` header is checked, so other local programs and web pages cannot drive the editor.

### Helper programs

14. `ffmpeg` and `ffprobe` ship as separate helper programs in an LGPL build, with their licence texts and a note on how the build was made.
15. The headless browser is not shipped; it is downloaded on first use or by `doctor --fix`, at a pinned version.
16. Blender is neither shipped nor downloaded.

### Distribution

17. The `bananas` binary is built for Apple silicon, signed with a Developer ID and notarised.
18. It is published on GitHub Releases as a download, and through a Homebrew tap.
19. Version numbers follow semantic versioning. A preview release is marked as one.
20. `bananas --version` prints the version and the format version of the projects it writes.

### Privacy and the release checklist

21. `PRIVACY.md` is complete for every command that exists: what is sent, to which provider, and when. It states that there is no telemetry, no account and no server of ours.
22. The checklist for a public release is worked through if the CLI preview is to be published: a trademark check on the name, a read of the providers' terms, no provider logos anywhere, licence texts of everything shipped, the Blender scripts in their GPL folder.

## Commands

| Command | Does |
|---|---|
| `doctor [--fix] [--json]` | Checks keys, helper programs and the system |
| `keys set\|test\|list <provider>` | Store and test keys |
| `init --sample <name> [--kind image]` | Creates the sample project |
| `setup agent` | Registers the MCP server and installs the skill pack |
| `mcp --http [--port]` | Serves MCP over Streamable HTTP on the loopback address |

## Not in this sprint

- The app bundle, its signing and its updater: [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md).
- The first-run screen in the app: [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md).
- The "install command-line tool" action of the app: [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md).

## Done when

- [ ] On a clean Mac: install through Homebrew, `bananas doctor --fix`, `bananas init --sample demo`, `bananas render`, and a video file exists. No key was entered.
- [ ] `doctor` names a missing key, a wrong Blender version and a missing browser correctly, each with what to do.
- [ ] `setup agent` connects one MCP client, and the agent there completes the poster task of [P2-S16](P2-S16-guide-and-agent-tasks.md).
- [ ] The MCP Bundle installs in Claude Desktop by double-click.
- [ ] A request to the HTTP server without the token, or from a web page's origin, is refused.
- [ ] The signed binary runs on a second Mac without a warning from the system.
- [ ] `PRIVACY.md` has a line for every command that sends data, and the walk of [P2-S16](P2-S16-guide-and-agent-tasks.md) proves it.
- [ ] The done-list of the [phase](README.md) is ticked.

## Tests

- The clean-machine run, in a fresh user account or a virtual machine, by hand before a release.
- Tests of `doctor` against made-up system states.
- Tests of the HTTP server's access checks.
- A test that the sample project renders with the network switched off.

## Open points

- **Decided (delegated):** `doctor`, `keys set`, `init --sample`, `setup agent`; releases on GitHub as signed and notarised builds, the CLI also through Homebrew.
- **Q2, still open in the ideas documents:** how a non-technical person installs the product and adds keys in under five minutes. For the CLI the answer is the four commands above. For everyone else the answer is the app's first run, in [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md).
- **Facts to check here:** that `rmcp` serves Streamable HTTP as expected (through `axum`); how Claude Desktop installs `.mcpb` files at the time of release.
- **The user's call:** whether the CLI preview is published.

## Risks

- **A first impression made by a command line.** The first people to try the product will meet a terminal and three keys. The sample project is there so that the first five minutes show a result before any key is asked for.
