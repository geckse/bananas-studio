# P1-S02 — Assets, origin records, jobs and costs

> Phase 1 · First slices · Foundations · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P1-S01](P1-S01-core-skeleton.md) |
| Needed by | [P1-S03](P1-S03-provider-layer-nano-banana-client.md), [P1-S09](P1-S09-video-in-the-engine.md) and everything that generates or imports |
| Components | [Project core](../../ideas/project-core/IDEA.md), [AI providers](../../ideas/ai-providers/IDEA.md), [CLI and MCP](../../ideas/cli-and-mcp/TECH.md) |
| Size | M |

## Goal

A file can enter a project and is remembered with how it was made. Work that takes long runs as a job that survives the end of the command that started it. What a generation costs is estimated before and recorded after. No provider is called yet; a stand-in job proves the machinery.

## Scope

### Assets

1. An asset is a file in `assets/`, named by its content hash (`blake3`), with a small file beside it that records its origin.
2. The same content imported twice is one asset.
3. `bananas asset import <file>` copies a file into the project. Stills are stored as PNG. Video import comes in [P1-S09](P1-S09-video-in-the-engine.md); linking long footage instead of copying comes in [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md).
4. `bananas asset list` and `bananas asset show <asset>` read them back, with size, kind and dimensions.

### Origin records

5. Every asset remembers its origin: imported, generated or derived. For generated and derived assets: the prompt, the model, the settings, the parent asset or assets, the elements and reference versions used, the request as it was assembled, the cost, and the job that made it.
6. The chain stays readable: `asset show <asset> --lineage` walks from an asset up through its parents, so "image → layers → videos" can be seen.
7. Fields that later sprints fill (elements, reference versions, the assembled request) exist in the record from now on, empty.

### Jobs

8. A job is one JSON file in `jobs/`: what was asked, its state (queued, running, done, failed, cancelled), the provider's own id for the work if there is one, progress, the estimate, the cost, the assets it produced, and the change to apply to the project when it finishes.
9. A command that starts long work returns a job id at once. With `--wait` it blocks until the job is done.
10. A job started without `--wait` is carried on by a detached worker process that the CLI starts and that ends when its job ends. Any front end can also pick a job up again: after a restart, `job wait` continues from the provider's id in the job file.
11. `bananas job list`, `job show`, `job wait` and `job cancel`. Cancelling stops the work and, where the provider allows, the spending.
12. While a job runs, its target (a layer or a clip) carries a placeholder that points at the job. When the job finishes, the result fills in through an ordinary command, so it lands in the history and can be undone. When it fails, the placeholder is removed and the failure stays readable in the job file.
13. Waiting work runs on `tokio`. One cancellation token per job.

### Costs and the spending guard

14. Every finished generation appends a line to `costs.jsonl`: time, provider, model, what was billed, the amount, the job and the asset.
15. `bananas cost show` sums the spend of the project by provider, model and day.
16. Before a job that costs money starts, an estimate is worked out from the price table ([P1-S03](P1-S03-provider-layer-nano-banana-client.md)).
17. A budget cap per project: a job that would pass it is refused.
18. A threshold: above it, the command asks. At a terminal it asks the person. Without a terminal, which is how an agent calls it, it fails with a stable error that carries the estimate, and runs when called again with `--yes`.
19. `--dry-run` on a spending command shows the estimate, what would be sent to the provider and what would change in the project.

## Commands

| Command | Does |
|---|---|
| `asset import <file>` | Copies a file into the project as an asset |
| `asset list`, `asset show <asset> [--lineage]` | Read assets and their origin |
| `job list`, `job show <job>`, `job wait <job>`, `job cancel <job>` | Follow and stop long work |
| `cost show` | Shows what the project has spent |
| `budget set --cap <amount> --ask-above <amount>` | Sets the spending guard |

## Not in this sprint

- Any real provider call: [P1-S03](P1-S03-provider-layer-nano-banana-client.md).
- Takes. The origin record is ready for them; the commands come in [P2-S01](../phase-2-generation-toolset/P2-S01-takes.md).
- `status`, `clean` and `pack`: [P2-S15](../phase-2-generation-toolset/P2-S15-project-care.md).

## Done when

- [ ] Importing the same file twice gives one asset.
- [ ] A stand-in job started without `--wait` finishes after the CLI has exited, and its result appears in the project and in the history.
- [ ] A job whose worker is killed is finished by a later `job wait`.
- [ ] A cancelled job leaves no placeholder behind.
- [ ] A job above the threshold fails without `--yes` when there is no terminal, and the error carries the estimate.
- [ ] A job that would pass the cap is refused.
- [ ] `--dry-run` writes nothing and shows the estimate.

## Tests

- Snapshot tests of asset, job and cost files.
- A test that kills the worker in the middle of a job.
- A test of the spending guard for each case: under the threshold, above it, above the cap.

## Open points

- **Proposed by this plan:** the detached worker. The ideas documents say a command returns a job id at once and that any front end can pick a job up again; they do not say who does the work in between.
- **Proposed in the ideas documents, built here:** one JSON file per job, `costs.jsonl`, content hashes with `blake3`.
- **To settle here:** where the budget cap lives. Per project in `project.json` is proposed, so it travels with the project and an agent can read it.

## Risks

- **Orphaned workers.** A worker that hangs keeps a job "running" for ever. Each job file carries a heartbeat; a job without one for a set time is shown as stalled and can be picked up or cancelled.
