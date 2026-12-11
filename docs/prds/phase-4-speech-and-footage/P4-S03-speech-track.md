# P4-S03 — Speech track and transcription

> Phase 4 · Speech and own footage · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P4-S01](P4-S01-long-footage.md), [P4-S02](P4-S02-audio-basics.md) |
| Needed by | [P4-S04](P4-S04-cutting-by-text.md), [P4-S05](P4-S05-captions-and-ducking.md), [P7-S03](../phase-7-ai-first-editing/P7-S03-speakers-and-angle-picking.md) |
| Components | [Speech and audio](../../ideas/speech-and-audio/IDEA.md), [AI providers](../../ideas/ai-providers/IDEA.md) |
| Size | L |

## Goal

Any clip with spoken audio can be transcribed into words with timestamps. The words appear on a track of their own, in step with the sound they belong to, and can be read by a person and by an agent. Cutting by them, removing fillers and making captions follow in the next sprints. The sprint starts with spike 11.

## Scope

### Spike 11: filler words

1. Transcribe a recording full of fillers ("ehm", "uh", false starts, long pauses) with ElevenLabs Scribe and with OpenAI Whisper.
2. Compare which fillers each transcript contains, and how exact the word timings are against the sound.
3. For Whisper, try the other route: finding fillers as sound between words that the transcript does not explain.
4. The report says how well each route works, sets the thresholds [P4-S04](P4-S04-cutting-by-text.md) will use, and confirms or changes the default provider.

### Speech providers

5. Two implementations of the `SpeechProvider` trait declared in [P1-S03](../phase-1-first-slices/P1-S03-provider-layer-nano-banana-client.md): ElevenLabs Scribe as the default and OpenAI Whisper as the alternative, over REST, with word timestamps, on the person's own key.
6. `keys set elevenlabs` and `keys set openai`. `doctor` knows both; a speech key is needed only for transcription.
7. ElevenLabs is asked for a verbatim transcript, so fillers are kept. Whisper is asked for its format that carries word timestamps.
8. The capability and price table gets the speech rows: price per minute, the longest file, the languages.

### Transcribing

9. `speech transcribe <clip|asset> [--provider] [--language]` sends the sound and stores the result.
10. Only sound is sent, never the picture. It is taken out of the clip, mixed down to one channel and compressed to a small file first. Long recordings are sent in pieces where the provider's limit asks for it, and the timings are joined.
11. It is a job with an estimate from the length, under the spending guard.
12. The transcript belongs to the audio source, not to the clip. Two clips cut from one recording share one transcript, and a recording is paid for once.
13. `PRIVACY.md` gets its line: the sound of the clip goes to the chosen speech provider.

### Speech track data

14. One JSON file per audio source in `transcripts/`: each word with its start, its end and its kind (word, filler, pause), plus the language, the provider and the model.
15. Pauses above a length are stored as entries of their own, so they can be found and removed like words.
16. Sentences are worked out from punctuation and pauses, and stored as ranges over the words.

### Reading

17. `speech show <clip> [--from <time>] [--to <time>]` returns the words with their timings on the timeline, as JSON, and as plain text with a time at the start of each sentence.
18. `speech find <clip|--sequence> "<text>"` returns the moments at which something is said.
19. Timings are given in timeline time: a word of a clip that was trimmed or moved is reported where it now sounds. Words that were cut away are left out, or listed apart with `--all`.
20. This is what lets an agent cut by meaning: it reads the transcript, decides what the part about pricing is, and names the range.

### The speech track

21. The speech track is linked to its audio and is not a fifth clip kind. Its words cannot be moved by themselves; editing them edits the clips they belong to.
22. In the app the speech track is a row under the audio track it belongs to. Zoomed in, each word sits under its sound; zoomed out, sentences are shown as blocks.
23. Fillers and pauses are drawn in another colour.
24. Clicking a word moves the playhead there. While playing, the word being spoken is lit.
25. A transcript panel shows the same words as running text. It follows the playhead, and a click in it moves the playhead.
26. "Transcribe" is an AI action: a button and a right-click entry on any clip with sound, with the estimate on it.

### Correcting

27. A word that was heard wrongly can be corrected: `speech fix <clip> <word> "<text>"`, and by double-click in the transcript panel. The timing stays; the text changes. Captions will use the corrected text.

## Commands

| Command | Does |
|---|---|
| `keys set elevenlabs\|openai` | Stores a speech key |
| `speech transcribe <clip> [--provider] [--language]` | Transcribes a clip's sound |
| `speech show <clip> [--from] [--to] [--all]` | The words with their timings |
| `speech find <target> "<text>"` | The moments something is said |
| `speech fix <clip> <word> "<text>"` | Corrects a word |

## Not in this sprint

- Deleting words and removing fillers: [P4-S04](P4-S04-cutting-by-text.md).
- Captions: [P4-S05](P4-S05-captions-and-ducking.md).
- Transcription on the machine, without a key. Not planned; see the [plan overview](../README.md#what-became-of-the-later-items).
- Translated captions. Not planned: IDEA.md, section 8, leaves them without a decision.

## Done when

- [ ] The spike 11 report is written, and the default provider is confirmed.
- [ ] A ten-minute talking head is transcribed, and each word sits under its sound on the timeline.
- [ ] After the clip is trimmed and moved, `speech show` reports the words at their new times.
- [ ] Two clips cut from one recording show the right parts of one transcript, and it was paid for once.
- [ ] `speech find` returns the moment a phrase is said.
- [ ] A click on a word in the transcript panel moves the playhead to it.
- [ ] Only a small sound file left the machine, shown by `--dry-run`.

## Tests

- Tests against recorded answers of both providers.
- A test of timings through trims, moves and splits.
- A test that joining the pieces of a long recording keeps the timings exact at the joins.

## Open points

- **Q5, Q21, decided 2026-12-11:** a speech track of timestamped words; ElevenLabs as the default, Whisper as the alternative.
- **Proposed in the ideas documents, built here:** the speech track linked to its audio and not a clip kind; one JSON file per audio source.
- **Facts to check in spike 11:** that ElevenLabs Scribe keeps fillers unless its no-verbatim option is set; that OpenAI returns word timestamps only in its `verbose_json` format.

## Risks

- **Word timings that are slightly off.** A cut placed by a word's timestamp can clip the start of the next word. Spike 11 measures how exact the timings are, and [P4-S04](P4-S04-cutting-by-text.md) places its cuts with a small margin and at the quietest point nearby.
