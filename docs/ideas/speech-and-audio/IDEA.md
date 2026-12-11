# Speech and audio — IDEA

> One of the core components of Bananas Studio, split out of the project-wide [IDEA.md](../../../IDEA.md) on 2026-12-11. Nothing here is built. The tech for it: [TECH.md](TECH.md). All components: [overview](../README.md).

## What it is

The speech track of timestamped words, which makes cutting by text, removing filler words and captions possible, together with the audio basics: volume, fades, mixing, music under speech and loudness on export.

## How it fits

- **Needs:** [project core](../project-core/IDEA.md), [AI providers](../ai-providers/IDEA.md), [timeline and editing](../timeline-and-editing/IDEA.md), [graphics](../graphics/IDEA.md), [media engine and export](../media-engine/IDEA.md)
- **Used by:** [desktop app](../desktop-app/IDEA.md)
- **Built in:** Stage 4, together with the import of long recordings.

Question numbers (Q1 to Q37) count across the whole project; the [overview](../README.md) says where each one lives.

## Decided so far

| Topic | Decision |
|---|---|
| Speech | A speech track of timestamped words for cutting by text, removing filler words and captions; transcription by ElevenLabs as the default, OpenAI Whisper as the alternative (decided 2026-12-11) |

## Speech track

Decided 2026-12-11. Any clip with spoken audio can be transcribed into words with timestamps. The words appear on their own track, aligned in time with the sound they belong to.

| Use | How |
|---|---|
| Cut by text | Select words or sentences on the speech track and delete them; picture and sound are cut at those times and the gap closes |
| Remove filler words | "Ehm", "uh" and long pauses are found and removed in one step |
| Captions | The same words become SVG captions on the graphics track |
| Agents | Through CLI or MCP an agent reads the transcript with its timings, cuts by meaning ("remove the part about pricing") or finds the moment something is said |

Transcription runs on the person's own key. ElevenLabs is the default because it keeps filler words in the transcript; OpenAI Whisper is the alternative (decided 2026-12-11).

Proposal: the speech track is linked to its audio and is not a fifth clip kind. Its words cannot be moved independently; editing them edits the clips they belong to.

Caveat: filler words can only be removed if the transcript contains them. Whisper tends to leave them out. When Whisper is used, fillers have to be found as sound between words that the transcript does not explain, which is less exact.

## Further decisions

| Topic | Decision |
|---|---|
| Audio basics | Volume with keyframes, fades, mute and solo. Music is lowered under speech automatically, using the word timings of the speech track. The final mix is brought to −14 LUFS on export. Later: equaliser, compressor, noise removal |

## Example flows

**Talking-head video.** Record yourself and transcribe the recording. Remove the filler words in one step, cut the rest by deleting sentences on the speech track, and add captions made from the same words.

## Risks

- **Filler words.** Removing them needs a transcript that contains them. Whisper tends to leave them out; ElevenLabs keeps them unless told otherwise.

## Questions, decided and open

- Q5. **Audio.** Decided 2026-12-11: a speech track with timestamped words, and captions from speech. Generated voiceover, music and sound effects were not chosen, so other audio comes from files.
- Q21. **Speech-to-text default.** Decided 2026-12-11: ElevenLabs is the default; Whisper remains the alternative.

## Facts to re-verify

- Speech to text: OpenAI's API returns word timestamps only in its `verbose_json` format, and research reports that Whisper drops many filler words. ElevenLabs Scribe offers precise word timestamps and keeps fillers unless its no-verbatim option is set. A verbatim Whisper variant, CrisperWhisper, exists; its licence was not checked.

## Sources

- [ElevenLabs speech to text — capabilities](https://elevenlabs.io/docs/overview/capabilities/speech-to-text)
- [OpenAI API reference: create transcription](https://developers.openai.com/api/docs/api-reference/audio/createTranscription)
- [CrisperWhisper — verbatim Whisper variant](https://github.com/nyrahealth/CrisperWhisper)
- [Paper: Whisper and disfluencies](https://arxiv.org/html/2408.16589v1)
