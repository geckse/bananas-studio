# P6-S01 — Multicam I: groups and sync by sound

> Phase 6 · Multicam and effects · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md), and [P4-S01](../phase-4-speech-and-footage/P4-S01-long-footage.md) for long footage |
| Needed by | [P6-S02](P6-S02-multicam-viewing-and-cutting.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [speech and audio](../../ideas/speech-and-audio/TECH.md), [project core](../../ideas/project-core/TECH.md) |
| Size | L |

## Goal

Up to four recordings of the same moment are put together as one group and lined up by their sound. No timecode is needed. The sprint starts with the first half of spike 10.

## Scope

### Spike 10, first half: sync

1. Line up four long recordings by cross-correlation of their sound with `rustfft`, with the files' timestamps as a first guess.
2. Measure how exact the result is against a clap that is visible in all four, how long the work takes for recordings of ten and of thirty minutes, and where it fails: quiet sound, loud rooms, a camera far from the speaker.
3. Check drift: two devices rarely run at exactly the same speed, and after half an hour they may be several video frames apart.

### The group

4. A multicam group is a new part of a video project: a named set of up to four angles. Each angle is an asset with an offset and, where drift was found, a small speed correction.
5. The group has one clock of its own, which starts where the earliest angle starts.
6. Groups are stored as files in the project, typed, with their own JSON Schema, and every change to one goes into the history.
7. A fifth angle is refused with the reason. The limit is a decision, not a technical one, and sits in one place.

### Sync by sound

8. `multicam sync <group>` finds the offsets. It works on the sound taken down to a low sample rate and to one channel, which is enough and fast.
9. The first guess comes from the files' recording times. The search then looks around the guess first and widens only when it finds nothing.
10. Each angle receives a confidence value from the height of its correlation peak against the rest. A low value is reported plainly, not hidden.
11. Drift is measured by lining up the start and the end separately. Where they differ, the angle gets a speed correction, and its sound is stretched with its pitch kept.
12. Sync is a job with progress. It costs no money and sends nothing anywhere.
13. `multicam offset <group> <angle> <time>` sets an offset by hand, and `multicam nudge` moves it by video frames. A hand-set offset is marked as such and is not overwritten by a later sync unless asked.
14. A marker can serve as a sync point for recordings without usable sound: the same moment marked in each angle, then `multicam sync --by markers`.

### Which sound is used

15. A group has one sound source: one of the angles, or a separate recording added to the group as a sound-only member. Other angles' sound is muted by default and can be mixed in.
16. A separate sound recording does not count as one of the four angles.

### Checking the sync

17. `multicam check <group> --at <time>` renders one picture with the angles side by side at the same moment, with the sound waveforms beneath, for an agent or a person to look at.
18. `multicam show <group>` returns the angles, offsets, corrections, confidence values and the range of time all angles cover.

### In the app

19. A "new multicam group" action on two to four selected assets in the library. The group appears in the library with its own symbol.
20. A sync dialog shows the waveforms of the angles above each other, lined up, with the confidence of each and handles to move one by hand while listening.

## Commands

| Command | Does |
|---|---|
| `multicam new <name> <asset…> [--sound <asset>]` | Makes a group |
| `multicam add\|remove <group> <asset>` | Changes its angles |
| `multicam sync <group> [--by sound\|markers] [--redo]` | Lines the angles up |
| `multicam offset <group> <angle> <time>`, `multicam nudge <group> <angle> <±frames>` | Sets an offset by hand |
| `multicam sound <group> <angle\|asset>` | Chooses the sound source |
| `multicam show <group>`, `multicam check <group> --at <time>` | Read and check a group |

## Not in this sprint

- Viewing the angles as a grid during playback and cutting between them: [P6-S02](P6-S02-multicam-viewing-and-cutting.md).
- Sync by timecode. Decided against for now (Q19).
- More than four angles.

## Done when

- [ ] The spike 10 report has its sync half.
- [ ] Four recordings of several minutes, started at different times on different devices, are lined up within one video frame, checked against a clap.
- [ ] A recording with poor sound gets a low confidence value, and the command says so.
- [ ] An offset set by hand survives a later sync.
- [ ] Drift over a long recording is found and corrected.
- [ ] A separate sound recording is lined up with the cameras and used as the group's sound.
- [ ] `multicam check` gives a picture from which a wrong sync can be seen.

## Tests

- Unit tests of the cross-correlation with made sound: a known offset is found, with and without noise.
- A test of the drift measure with a recording that was stretched by a known amount.
- Schema and round-trip tests for group files.

## Open points

- **Decided 2026-12-11 (Q19):** at most four angles for now, synced by sound; no timecode.
- **Proposed in the ideas documents, built here:** audio cross-correlation with `rustfft`, with file timestamps as a first guess.
- **Proposed by this plan:** the group as its own file; the confidence value; drift correction; markers as sync points; a separate sound recording in a group.

## Risks

- **Sound that does not match.** A camera across the room hears the echo, not the voice. The correlation is then weak. The confidence value and the hand correction are the answer; the product never pretends to be sure.
