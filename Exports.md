# Exports

The session library provides JSON and readable text downloads. Both include all transcript lines, including lines that are still unreviewed.

![Workspace session card with JSON and text export controls](images/workspace.png)

*Choose either download action on a session card to generate its export.*

## Annotated JSON

The JSON export contains three top-level fields:

- `speaker_tags`: reusable and session-specific tag names, descriptions, and scope.
- `system_tags`: definitions for **Irrelevant** and **Unknown**.
- `segments`: every transcript segment with its original order, text, and timing fields.

For reviewed lines, `speaker` contains the selected speaker name, `Irrelevant`, or `Unknown`. For unreviewed lines, `speaker` is omitted so the original automated diarization value is not mistaken for a human review. The original uploaded transcript remains stored unchanged.

## Readable text

The text export has one line per segment in source order:

```text
[HH:MM:SS] Speaker name: Transcript text
```

Unreviewed, Irrelevant, and Unknown lines are written with those explicit status names. Timestamps are calculated from each segment's numeric start time.
