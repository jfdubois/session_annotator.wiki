# Getting Started

## Sign in

Open the address configured for your installation and sign in with the owner password configured for the service. Session data and export endpoints require an authenticated session.

## Import a session

1. In **Sessions**, choose **Import JSON + FLAC**.
2. Select the segmented timestamped transcript JSON and its matching FLAC recording.
3. Give the session a recognizable name and import it.
4. The player opens the imported session.

The application validates transcript segments and the audio pairing. It retains the uploaded source files; annotations are stored separately.

![Import form for a session name, transcript JSON, and FLAC recording](images/import-form.png)

*Choose the matching transcript and recording, then give the session a name.*

## Review a line

The player follows the recording and shows the current transcript line with surrounding context. Playback stops at an unreviewed line. Choose a speaker, **Unknown**, or **Irrelevant** to record the review. An explicit choice saves to the server and guided playback resumes from the end of the line unless playback was manually paused.

Use the session card in **Sessions** to return to the saved session later. Playback and annotation state are shared across signed-in devices.
