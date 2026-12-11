# P8-S05 — Voice clean-up

> Phase 8 · Rounding out the editor · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md) for the finished mix with ducking, [P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md) for the audio basics |
| Needed by | nothing in the plan |
| Components | [Speech and audio](../../ideas/speech-and-audio/TECH.md), [media engine and export](../../ideas/media-engine/TECH.md) |
| Size | L |

## Goal

A voice recorded in an ordinary room sounds clean. The three tools the ideas documents name for later are built: noise removal, an equaliser and a compressor. One command sets all three for a voice, because the person the product is for does not want to learn what a threshold is.

## Scope

### Processors and their place in the mix

1. A clip and a track can carry a chain of sound processors. The mix as a whole can carry one too.
2. The order in the signal is fixed and written down: the clip's chain, then the clip's volume and fades ([P4-S02](../phase-4-speech-and-footage/P4-S02-audio-basics.md)), then the track's chain and volume, then ducking ([P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md)), then the mix chain, then the loudness step of the export.
3. A processor has a kind, settings and an on-off switch. Chains are stored in the sequence file with the clip or track.
4. Three kinds ship. The list is closed for now, in the same way as the effects of [P6-S03](../phase-6-multicam-and-effects/P6-S03-effects.md).
5. Processing happens in the Rust mixer, on the machine. Preview and export use the same code, so they sound the same.

### Equaliser

6. Bands of the usual kinds: low cut, high cut, low shelf, high shelf and bell, each with frequency, gain and width.
7. Up to eight bands per equaliser.

### Compressor

8. Threshold, ratio, attack, release and make-up gain, with a soft knee.
9. A limiter is the same processor with fixed settings, offered as a preset for the mix chain.
10. The compressor reports how much it turned down, for the meter in the app.

### Noise removal

11. Steady background noise, such as a fan, hiss or room tone, is taken out of a voice.
12. The method is chosen by a spike at the start of the sprint, between two routes:
    - a small, permissively licensed voice model run on the machine;
    - Apple's voice processing, where it can be used on a file and not only on a live microphone.
13. The spike judges both on three recordings: a laptop microphone in a room with a fan, a headset, and a good microphone in a quiet room, where the result must not be worse than the input.
14. One setting, the amount. At zero the sound passes untouched.
15. Noise removal is too slow to trust in live playback on every machine. Where it is, it is baked: the cleaned sound is written as a derived file beside the asset, and the chain reads that. The decision is taken on the measurement from the spike.
16. A baked result is marked out of date when the source or the amount changes, by the rule that exists for every derived file.

### One command for a voice

17. `audio clean <clip|track>` sets a chain for speech: noise removal, a low cut, a gentle lift for clarity, a compressor. It reads the recording first and sets the amounts from what it finds: the noise floor, the level and how much the level varies.
18. `--strength light|normal|strong` scales it. The result is an ordinary chain that can be opened and changed.
19. `audio clean --sequence` cleans every clip that has a speech track ([P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md)).
20. The step is local and costs no money.

### Presets

21. A chain can be saved under a name in the project and applied elsewhere: `audio preset save|apply|list|remove`.
22. A few ship: "voice", "voice, strong", "music under voice", "limiter".

### Commands

23. `audio fx add <target> eq|compressor|denoise [--<setting> <value> …]`, `audio fx set`, `audio fx remove`, `audio fx move`, `audio fx on|off`, `audio fx list <target>`. The target is a clip, a track or `mix`.
24. `audio check <target> -o <file>` writes a short excerpt with and without the chain, one after the other, for an agent to send to a model that can listen, or for a person.
25. `audio show <target>` reports the measured level, the noise floor and the peak, before and after the chain.

### In the app

26. A sound section in the inspector with the chain as a list. Each processor opens to its controls.
27. The equaliser shows its curve over a live spectrum; bands are dragged on the curve.
28. The compressor shows its meter.
29. A "clean voice" button on clips and tracks with speech, with the strength as three steps and a before-and-after switch.
30. Changes are heard while playing. A baked noise removal shows its progress on the clip.

### Guide

31. A section on sound, with one rule for agents first: run `audio clean` and listen to the check before touching single settings.

## Commands

| Command | Does |
|---|---|
| `audio clean <clip\|track> [--strength]` | Sets a chain for speech from what the recording needs |
| `audio fx add\|set\|remove\|move\|on\|off\|list <target> …` | The chain of processors on a clip, a track or the mix |
| `audio preset save\|apply\|list\|remove` | Named chains |
| `audio check <target> -o <file>` | An excerpt before and after |
| `audio show <target>` | Level, noise floor and peak |

## Not in this sprint

- Reverb, de-essing, pitch and time correction, and plug-ins in the formats of other programs.
- Removing music or a second voice from a recording.
- Transcription on the machine. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).

## Done when

- [ ] The recording with a fan has clearly less noise after `audio clean`, and the voice does not sound hollow or warble, as judged by three listeners on the three test recordings.
- [ ] The good recording in the quiet room is not made worse.
- [ ] Preview and export of a processed clip are identical sample for sample, apart from the loudness step.
- [ ] Each processor matches a reference on measured signals: the equaliser's curve, the compressor's gain at given levels.
- [ ] A sequence with processors on eight clips plays without dropouts on the reference Mac.
- [ ] A chain is saved as a preset and applied to another clip.
- [ ] The export still lands on −14 LUFS with processors in the mix.

## Tests

- Measured signals through each processor: sine sweeps for the equaliser, steps in level for the compressor.
- A noise test: a clean voice with added noise goes in, and the difference to the clean voice is smaller after than before.
- A test that an empty chain and a chain that is switched off leave the samples untouched.

## Open points

- **Proposed in the ideas documents:** equaliser, compressor, noise removal, listed under later in speech and audio.
- **Proposed by this plan:** chains on clip, track and mix with a fixed order; `audio clean` as the main way in; presets; baking of noise removal; the before-and-after excerpt.
- **Facts to check first:** which voice models for noise removal have a licence that fits MIT or Apache 2.0, including their weights; whether Apple's voice processing can be run over a file; how fast each runs.

## Risks

- **Noise removal that damages the voice.** A cleaned voice with artefacts is worse than a noisy one. The default amount is moderate, the quiet-room recording is part of the acceptance, and the before-and-after excerpt is part of the recipe.
- **No model with a fitting licence.** Then noise removal ships on Apple's processing alone or not at all, and the equaliser and compressor ship without it. The sprint says which.
