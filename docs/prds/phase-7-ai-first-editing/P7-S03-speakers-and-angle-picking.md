# P7-S03 — Speakers and angle picking

> Phase 7 · AI-first editing · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P6-S02](../phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) for multicam cutting, [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md) for the speech track |
| Needed by | nothing in the plan |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/IDEA.md), [speech and audio](../../ideas/speech-and-audio/TECH.md), [CLI and MCP](../../ideas/cli-and-mcp/TECH.md) |
| Size | M |

## Goal

An agent picks the multicam angle by who is speaking. The product has no language model, so the picking stays with the agent. What the product adds is what the agent lacks today: who speaks when, which angle shows whom, and a first cut by rule that the agent or a person can correct.

## Scope

### The check first

1. Which of the two speech providers returns speaker labels with its word timings, and how good they are on a recording of two and of three people who interrupt each other. Recorded: the request, the price, and the mistakes.

### Who speaks when

2. `speech speakers <clip>` adds a speaker to each word of a transcript. The transcript file of [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md) has had room for the field since [P4-S05](../phase-4-speech-and-footage/P4-S05-captions-and-ducking.md); this sprint fills it.
3. Where the transcript's provider returns labels, they are taken from there. A clip transcribed before this sprint is sent again only on request, with the cost shown.
4. Speakers arrive as numbers. `speech speaker rename <clip> <n> <name>` names one, and `speech speaker set <clip> --words <from>..<to> <name>` corrects a stretch by hand.
5. In a multicam group whose people each have their own microphone or camera, there is a second source that costs nothing: at each moment, the angle with the loudest sound. `speech speakers <clip> --by loudness` labels from that.
6. `speech show` of [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md) returns the speaker with each word, and `speech find` can be limited to one speaker.

### Which angle shows whom

7. `multicam who <group> <speaker>=<angle> … [--wide <angle>]` records which angle shows which speaker, and which angle is the wide shot. One speaker can be seen in several angles.
8. It is set once per group, by the person or by an agent that looked at a grid render of [P6-S02](../phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md).

### A first cut by rule

9. `multicam suggest <clip> [--min-shot <duration>] [--lead <duration>] -o <plan>` writes a cut plan: show the angle of whoever speaks; never a shot shorter than the minimum; cut a little before a speaker begins; go to the wide shot at long pauses and when two speak at once.
10. The plan is the file that `multicam cut --plan` of [P6-S02](../phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md) already takes: a list of times and angles. It is something to read and change, not an action.
11. `multicam suggest --apply` writes the plan and applies it, as one undo step.
12. The rule has no taste. It gives a cut that is not wrong; the agent or the person makes it good.

### The agent's way

13. A guide recipe: read the transcript with its speakers; render the grid at a few moments; decide where a reaction is worth showing; start from the suggested plan; change it; apply it; check with a contact sheet along the cut.
14. A new agent test task, added to the seven of [P4-S08](../phase-4-speech-and-footage/P4-S08-first-version-release.md): "Cut a talk between two people on three angles." Checked by rule on the project folder: the speaker is on screen for most of each sentence, and no shot is shorter than asked.

### In the app

15. On the speech track, words are tinted by speaker, with the names in the track header. A stretch is given to another speaker from the right-click menu.
16. In the multicam viewer of [P6-S02](../phase-6-multicam-and-effects/P6-S02-multicam-viewing-and-cutting.md): a row that assigns speakers to angles, and "Suggest a cut", which draws the plan on the multicam clip before it is applied.
17. The suggested cut is applied with one button and undone in one step.

## Commands

| Command | Does |
|---|---|
| `speech speakers <clip> [--by provider\|loudness]` | Labels the words by speaker |
| `speech speaker rename\|set <clip> …` | Names a speaker; corrects a stretch |
| `multicam who <group> <speaker>=<angle> … [--wide <angle>]` | Which angle shows whom |
| `multicam suggest <clip> [--min-shot] [--lead] [-o <plan>] [--apply]` | A first cut plan by rule |

## Not in this sprint

- Speaker names in captions. The data is there after this sprint; captions that use it were not asked for.
- Recognising a face and tying it to a voice. The person or the agent says which angle shows whom.
- A model of the product's own that cuts.

## Done when

- [ ] The check on speaker labels is written.
- [ ] A recording of two people has each word labelled, and a wrong stretch is corrected by one command.
- [ ] In a group where each person has a microphone, labels by loudness agree with the provider's for most words.
- [ ] `multicam suggest` on a three-minute talk gives a plan with the speaker on screen and no shot shorter than asked.
- [ ] An agent finishes the new test task against recorded answers.
- [ ] A person applies the suggested cut in the app, changes two cuts by hand, and undoes all of it in steps.

## Tests

- Recorded provider answers with speaker labels.
- Unit tests of the rule against made transcripts: interruptions, long pauses, a speaker seen in two angles.
- A test of labelling by loudness with made sound.

## Open points

- **Proposed in the ideas documents:** an agent picks the angle, for example by who is speaking, as the AI-first idea beside multicam.
- **Fact to check first:** speaker labels from ElevenLabs Scribe and from OpenAI's transcription.
- **Proposed by this plan:** speaker labels in the transcript; labels by loudness; the mapping of speakers to angles; the cut plan by rule; the eighth agent test task.

## Risks

- **Labels that swap.** Two similar voices are confused, and a whole stretch goes to the wrong person. The correction by hand is one command, and labels by loudness are a second opinion where microphones are separate.
