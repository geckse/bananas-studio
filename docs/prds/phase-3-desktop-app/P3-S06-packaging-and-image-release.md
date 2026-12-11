# P3-S06 — Packaging and the image-project release

> Phase 3 · Desktop app · Image side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S04](P3-S04-image-editor-selections-and-notes.md), [P3-S05](P3-S05-image-editor-library-text-export.md) |
| Needed by | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md) |
| Components | [Desktop app](../../ideas/desktop-app/TECH.md), project-wide: [TECH.md](../../../TECH.md), section 3 |
| Size | M |

## Goal

The app installs on a clean Mac, runs without a warning, and updates itself. A person who has never seen a terminal can install it, add one key and make a first image. With that, a release for image projects alone is possible, as the build order allows: an image project needs one key and no video model.

## Scope

### The bundle

1. The app is bundled with Tauri's bundler, signed with a Developer ID and notarised. It is distributed outside the Mac App Store, because helper programs and a downloaded browser do not fit its sandbox.
2. The bundle holds the `bananas` binary and the `ffmpeg` and `ffprobe` helpers, with their licence texts.
3. The headless browser is downloaded on first need, with a progress display and a sentence on what it is for.
4. A disk image with the usual drag-to-Applications window.

### Updates

5. Tauri's updater plugin: the app checks for a new version, says what changed, and installs it on request. Updates are signed.
6. The check contacts GitHub Releases and nothing else. This is the only request the app makes that is not to a provider, and `PRIVACY.md` says so. The check can be switched off.

### The command-line tool

7. A menu action "Install command-line tool" links the bundled `bananas` binary into the person's path, and says where.
8. The standalone download and the Homebrew tap of [P2-S17](../phase-2-generation-toolset/P2-S17-setup-sample-distribution.md) stay. All three carry the same version.

### The first run

9. The first start shows a short welcome with three ways on: open the sample project, make an image project, or connect an agent.
10. The sample opens and shows a finished layered image with no key entered.
11. Making an image project leads to the key screen if no Gemini key is stored: where to get one, a field to paste it, a test, and a plain sentence that the key stays in the Keychain and that generations are billed to the person's own account.
12. "Connect an agent" runs `setup agent` with its questions asked in a dialog.
13. A system check behind the scenes, `doctor --json`, shows a notice only when something needed is missing.
14. Target for Q2: from the first start to a first generated image in under five minutes for a person who already has a key. This is measured with people who did not build the app.

### Video projects behind a switch

15. Until phase 3 ends, making and opening video projects in the app is behind a setting marked as unfinished. The CLI is not affected.

### Release

16. Releases are built by a script and by CI from a tagged commit: build, sign, notarise, attach to a GitHub Release, update the updater's feed and the Homebrew tap.
17. Version numbers are semantic. The app, the CLI and the project format each say their version in an "About" window.
18. The checklist for a public release:
    - A trademark check on the name.
    - A read of the providers' terms: Gemini, and Higgsfield for when video follows.
    - No provider logos anywhere in the app or its pages.
    - `PRIVACY.md` complete and shown from the app's help menu.
    - Licence texts for everything shipped; the licence check of [P0-S01](../phase-0-experiments/P0-S01-repository-foundation.md) passes.
    - The five agent test tasks of [P2-S16](../phase-2-generation-toolset/P2-S16-guide-and-agent-tasks.md) run by hand.
    - The stored projects of older format versions open.
    - The poster flow done by hand on the release build.
19. Whether the image-project release is published is the user's decision. Everything is ready for it either way.

## Not in this sprint

- Windows and Linux: phase 9, with the app in [P9-S04](../phase-9-windows-and-linux/P9-S04-the-app-on-windows-and-linux.md).
- The Blender scripts' licence check, which matters when scenes ship in the app: [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md).

## Done when

- [ ] The disk image installs on a clean Mac, and the app starts without a warning from the system.
- [ ] An older build updates itself to a newer one.
- [ ] With the network off, the app starts and the sample opens.
- [ ] "Install command-line tool" makes `bananas --version` work in a new terminal.
- [ ] Three people who did not build the app each get from first start to a first generated image in under five minutes, key in hand. Where they stumbled is written down and fixed.
- [ ] The release checklist is ticked, or the open items are named with who decides them.

## Tests

- The clean-machine install, by hand, on the oldest supported system (macOS 14) and the newest.
- An update test between two test builds.
- The release script run end to end on a test tag.

## Open points

- **Decided (delegated):** GitHub Releases with signed and notarised builds; semantic versions; no telemetry, no account, no server of ours.
- **Proposed in the ideas documents, built here:** the Tauri bundler and updater; distribution outside the App Store; the same binary inside the bundle with an install action.
- **Q2, open, answered here for the app:** how a non-technical person installs it and adds keys in under five minutes.
- **The user's call:** whether to publish at this point, and under which version number.

## Risks

- **Getting a key is the slow part.** The five minutes assume a key in hand. Getting a paid-tier Gemini key takes longer and is outside the product. The key screen links to the right page and says what it will cost; it cannot do more.
- **The updater is the one thing that phones home.** It is off-switchable, documented, and contacts only the release page.
