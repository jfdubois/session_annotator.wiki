# Session Player

The session player combines synchronized transcript context, audio controls, and speaker review.

## Transcript context

The previous, current, and next transcript lines follow the audio's media time. When playback reaches the end of an unreviewed line, it pauses and holds that line as the active annotation target. Transcript gaps remain part of the recording and are not skipped automatically.

## Playback controls

- **Previous line** and **Next line** navigate between transcript lines.
- **Replay current line** returns to the current line's beginning.
- **Play/Pause** controls playback.
- The scrubber seeks through the recording; the speed menu supports 0.75× through 2×.
- **Next unreviewed segment** searches for the next line without a saved review, starting from the current position and wrapping when necessary. Seeking does not mark a line reviewed.

## Speaker review

Tap a reusable speaker tag to assign it. **Add speaker** creates a speaker that belongs to the current session. **Unknown** records that the voice cannot be identified; **Irrelevant** records that the line does not need a speaker tag. Both are distinct from each other and from an unreviewed line.

Each explicit choice is saved by the server. If the line was stopped at an automatic review gate, playback resumes from the line boundary. The optional persistent assignment mode can apply the selected speaker or Irrelevant to subsequent unreviewed lines; turn it off to return to the normal review gate.

The saved position and annotations can be restored by reloading or opening the session on another signed-in device. Restored playback remains paused.

![Session player with synthetic transcript context, playback controls, progress, and speaker choices](images/session-player.png)

*An unreviewed line is held for an explicit speaker or system-tag choice.*
