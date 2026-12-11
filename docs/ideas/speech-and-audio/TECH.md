# Speech and audio — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### AI providers

| For | Tech | Status | Why |
|---|---|---|---|
| Speech to text | ElevenLabs Scribe as the default, OpenAI Whisper as the alternative; over REST with word timestamps, on the person's own key | Decided (2026-12-11) | Feeds the speech track; ElevenLabs keeps filler words in the transcript |

### Audio

| For | Tech | Status | Why |
|---|---|---|---|
| Decode and encode | Same as video: AVFoundation, `ffmpeg` helper for Opus in WebM | Proposed | |
| Mixing and resampling | Mixer in Rust; `rubato` for resampling | Proposed | |
| Playback | `cpal`; the audio clock sets playback timing | Proposed | Picture follows sound, which hides small hitches |
| Waveforms | Peak files computed on import, kept in `cache/` | Proposed | Fast timeline drawing |
| Speech track data | One JSON file per audio source in `transcripts/`: each word with start, end and kind (word, filler, pause) | Proposed | Readable by the CLI and by agents |
| Cutting by text | Deleting words becomes ordinary cut-and-close-gap commands on the linked clips | Proposed | No second editing model |
| Finding filler words | Taken from the transcript where it contains them; otherwise sound between words that the transcript does not explain | Proposed | Whisper tends to leave fillers out |
| Captions | SVG graphics generated from the words, with the timings as parameters | Proposed | Captions are ordinary graphics clips |
| Volume and fades | Volume per clip with keyframes; fade handles; mute and solo per track | Decided (delegated) | |
| Music under speech | Volume keyframes written automatically from the word timings of the speech track | Decided (delegated) | No audio analysis needed; the timings already exist |
| Loudness | The final mix is measured with the `ebur128` crate and brought to −14 LUFS with one gain change, peaks kept under −1 dB | Decided (delegated) | The level the large platforms play at |
| Later | Equaliser, compressor, noise removal | Later | |

## Spikes

- Spike 11. **Filler words.** Transcribe a recording full of fillers with ElevenLabs and with Whisper. Compare which fillers appear and how exact the word timings are.

## Later

- **Speech on the machine**: a local transcription model, so the speech track works without a key.

## Facts to re-verify

- Speech to text: OpenAI's API returns word timestamps only in its `verbose_json` format, and research reports that Whisper drops many filler words. ElevenLabs Scribe offers precise word timestamps and keeps fillers unless its no-verbatim option is set.

## Sources

- [ElevenLabs speech to text — capabilities](https://elevenlabs.io/docs/overview/capabilities/speech-to-text)
- [OpenAI API reference: create transcription](https://developers.openai.com/api/docs/api-reference/audio/createTranscription)
- [Paper: Whisper and disfluencies](https://arxiv.org/html/2408.16589v1)
