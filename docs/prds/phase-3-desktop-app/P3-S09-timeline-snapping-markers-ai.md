# P3-S09 — Timeline II: snapping, markers, ripple delete, takes, AI actions

> Phase 3 · Desktop app · Video side · [phase overview](README.md) · [plan overview](../README.md)

| | |
|---|---|
| Builds on | [P3-S08](P3-S08-timeline-drawing-and-handling.md) |
| Needed by | [P3-S11](P3-S11-editing-speed-and-transitions.md), [P3-S13](P3-S13-graphics-and-scenes-in-the-app.md), [P4-S04](../phase-4-speech-and-footage/P4-S04-cutting-by-text.md), [P8-S04](../phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md) |
| Components | [Timeline and editing](../../ideas/timeline-and-editing/TECH.md), [desktop app](../../ideas/desktop-app/IDEA.md), [image editor](../../ideas/image-editor/IDEA.md) |
| Size | L |

## Goal

The timeline handling of the first version is complete: snapping, markers and ripple delete. Generated clips behave as such on the timeline: they show their job, their takes and whether they are out of date. The AI actions for video are buttons and right-click entries, and an image opens in the image editor from the timeline.

## Scope

### Snapping

1. While moving or trimming, a clip snaps to the edges of other clips, to the playhead and to markers. A line shows what it snapped to.
2. A switch turns snapping on and off, and a held key reverses it for one drag.
3. The playhead snaps the same way while it is dragged.

### Markers

4. Markers on the sequence: a time, a name, a colour. `marker add`, `marker list`, `marker move`, `marker rename`, `marker remove` as core commands.
5. In the app: add at the playhead with a key, name by double-click, drag to move, jump to the previous and next one.
6. Agents use markers to leave notes at a time and to find places again.

### Ripple delete

7. `clip remove <clip> --ripple` removes a clip and closes the gap: everything after it on every track that is not locked moves forward by the clip's length.
8. `sequence cut --from <time> --to <time> --ripple` removes a range of time across all tracks and closes the gap. Clips that span an edge of the range are split there first.
9. Both are one undo step. In the app: a key for the selected clip, and a key for the range between the in and the out point.
10. Linked clips stay in step: a video clip and its detached sound move together.
11. Ripple delete is needed for cutting by text in [P4-S04](../phase-4-speech-and-footage/P4-S04-cutting-by-text.md), which is why it is in the first version.

### Generated clips on the timeline

12. A clip with a running job shows a placeholder with progress. It keeps its place and length, so the edit can go on around it. Clicking it offers to cancel.
13. The inspector shows the takes of the selected clip as small pictures or short loops. A click switches; the clip keeps its place, length and properties.
14. "More takes" with the cost on the button, and "Finalise" for a draft take, which adds a take from the quality model.
15. The inspector shows how the active take was made: prompt, model, elements, cost.
16. Clips that are out of date carry their mark. A banner over the timeline says what changed and how many clips are affected, and offers to regenerate the selected ones or all of them, with the cost first.

### AI actions on clips

17. Buttons and right-click entries with a small prompt popover, each calling the core command.

    | Action | On | Calls |
    |---|---|---|
    | Animate | An image clip. A picker offers the three ways: keyframes only, this layer by a video model, the whole frame by a video model. A prompt, a model slot and a length for the last two | `video animate` |
    | Extend | A generated video clip | `video extend` |
    | Loop | A short video clip, with a length | `clip loop` |
    | Key | A clip on a solid colour | `key --auto` |
    | Cut out subject | Any video clip | `matte --above` |
    | Regenerate | Anything out of date | `regenerate` |

18. The picker says in a line which shot wants which way: camera movement or contact between layers means whole frame; motion inside one layer means per layer; a sharp subject with a sense of depth means keyframes. The product does not choose by itself.
19. Every button that spends shows its estimate, as in [P3-S03](P3-S03-image-editor-prompt-takes-ai.md).

### Between image and video

20. Right-clicking an image clip, or an image in the library, offers "Open in image editor". The image document opens in a new tab beside the sequence tabs. It is the same editor with the same commands as in an image project.
21. An edit made there shows on the timeline at once, because the clip points at the document. A video that was generated from a layer that has since changed is marked out of date.
22. "Send frame to image editor" turns the picture under the playhead into a new image document, to repair it or to start a new shot from it. It is a core command, `image new --from-sequence <sequence> --at <time>`.

## Commands

| Command | Does |
|---|---|
| `marker add\|list\|move\|rename\|remove` | Manage markers |
| `clip remove <clip> --ripple` | Removes a clip and closes the gap |
| `sequence cut --from <time> --to <time> --ripple` | Removes a range of time and closes the gap |
| `image new --from-sequence <sequence> --at <time>` | An image document from a picture of the timeline |

## Not in this sprint

- "Turn a scene into a finished shot": [P3-S13](P3-S13-graphics-and-scenes-in-the-app.md). "Transcribe": [P4-S03](../phase-4-speech-and-footage/P4-S03-speech-track.md).
- Speed, transitions, colour, masks and the keying sliders: [P3-S11](P3-S11-editing-speed-and-transitions.md) and [P3-S12](P3-S12-editing-colour-masks-keying.md).
- Roll, slip and slide: [P8-S04](../phase-8-rounding-out-the-editor/P8-S04-roll-slip-slide.md).

## Done when

- [ ] A clip dragged near another clip's edge, the playhead or a marker lands exactly on it.
- [ ] Ripple delete of a range closes the gap on every unlocked track, and one undo restores everything.
- [ ] A marker set by an agent through the CLI appears on the timeline.
- [ ] An image clip is animated from its right-click menu; the placeholder shows, the video arrives in place, and the still is kept as a take.
- [ ] The flow "fixing an image from the timeline" is done by hand: open in the image editor, change the mug layer, pick a take, see the still updated and the animated clip marked out of date.
- [ ] "Send frame to image editor" opens a new document with that picture.
- [ ] The banner counts the right clips after a reference was replaced.

## Tests

- Interface tests of snapping at several zoom levels.
- Tests of ripple delete with clips that span the range, locked tracks and linked clips.
- An end-to-end test of the fixing flow against recorded answers.

## Open points

- **Decided (delegated):** snapping to clip edges, playhead and markers; markers; ripple delete.
- **Q28, confirmed in [P1-S08](../phase-1-first-slices/P1-S08-video-project-model.md), shown here:** a clip is linked to its image document.
- **Proposed in the ideas documents, built here:** "Send frame to image editor".
- **To settle here:** whether ripple delete moves locked tracks. Proposed: no, and a notice says which tracks were left as they were.

## Risks

- **Ripple delete across many tracks surprises.** Things move that the person was not looking at. The moved clips flash briefly, and one undo brings everything back.
