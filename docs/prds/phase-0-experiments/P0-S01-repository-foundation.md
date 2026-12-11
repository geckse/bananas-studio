# P0-S01 — Repository foundation

> Phase 0 · Experiments · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | nothing |
| Needed by | every other sprint |
| Components | Project-wide: [TECH.md](../../../TECH.md), section 3; [project core](../../ideas/project-core/TECH.md) |
| Size | S |

## Goal

The repository is ready to take experiments first and product code after them. The licence, the contribution rules and the checks that run on every change are in place, so they never have to be retrofitted.

## Scope

### Workspace

1. One Cargo workspace, as decided: a core library, the CLI binary, and a reserved place for the Tauri app. In this sprint the core and the CLI are empty crates that build.
2. A `spikes/` folder outside the shipped crates. Each experiment gets its own folder or crate there. Nothing in the shipped crates may depend on it.
3. A `docs/spikes/` folder with a report template: question, setup, what was done, numbers, answer, what changes in the ideas documents, what was spent.
4. A `fixtures/` folder for recorded provider answers. A small script or test removes keys and account details before anything is committed.
5. A pinned Rust toolchain, and the minimum system written down: macOS 14, Apple silicon.

### Licence and contributions

6. Dual licence, MIT or Apache 2.0 at the user's choice: both licence files, and the licence expression in every crate.
7. A sign-off line on each commit in place of a contributor agreement, checked in CI.
8. A contributor guide and a code of conduct.
9. A licence check on dependencies (for example `cargo-deny`) that fails on anything that does not fit MIT or Apache 2.0. The known exceptions are written into its configuration when they arrive: ffmpeg as a separate LGPL helper program, and the Blender scripts in a GPL folder of their own.
10. `PRIVACY.md` as a skeleton: no telemetry, no account, no server of ours, and an empty table "command → what is sent → to which provider" that later sprints fill.

### Continuous integration

11. GitHub Actions on macOS runners: build, format check, lints, unit tests.
12. One check that answers an open fact: whether the macOS runners offer a GPU that `wgpu` can use. A tiny program asks for an adapter and draws one triangle to a texture.
13. The result decides how golden-frame tests will run from [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md) on: on GitHub's runners, on a Mac of our own, or locally before a merge. The choice is written into the contributor guide.

### Experiments

14. A spend cap for phase 0, split over the experiments that cost money ([P0-S02](P0-S02-spike-nano-banana-api.md), [P0-S05](P0-S05-spike-key-colour-video.md), [P0-S07](P0-S07-spike-blockout-to-video.md)). Keys are read from environment variables only and are never written to a file in the repository.
15. A short checklist for every experiment: the question is written down before code is, the report is written before the next experiment starts.

## Not in this sprint

- Any product code. The project folder, the commands and the CLI start in [P1-S01](../phase-1-first-slices/P1-S01-core-skeleton.md).
- Release tooling: signing, notarising, the Homebrew tap. They come in [P2-S17](../phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) and [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md).
- The Tauri app. Its place in the workspace is reserved; it is created in [P3-S01](../phase-3-desktop-app/P3-S01-app-shell.md).

## Done when

- [ ] `cargo build` and `cargo test` pass in CI on a macOS runner.
- [ ] A commit without a sign-off line fails the check.
- [ ] A dependency with a licence outside the allowed set fails the check.
- [ ] The GPU check has run in CI and its result is written down, together with the choice for golden-frame tests.
- [ ] The spike report template and the fixtures folder exist, and the key-removal step is shown to work on a sample.
- [ ] The spend cap is written down.

## Open points

- **Fact to check:** whether GitHub's macOS runners offer a GPU that `wgpu` can use ([media engine TECH](../../ideas/media-engine/TECH.md), facts to re-verify).
- **Before a public release, not now:** the trademark check on the name and a read of the providers' terms. They are on the checklists of [P2-S17](../phase-2-generation-toolset/P2-S17-setup-sample-distribution.md), [P3-S06](../phase-3-desktop-app/P3-S06-packaging-and-image-release.md) and [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md).

## Risks

- **No usable GPU in CI.** Golden frames then run on a self-hosted Mac or locally. This slows review and is better known now than in [P1-S05](../phase-1-first-slices/P1-S05-compositor-and-frames.md).
