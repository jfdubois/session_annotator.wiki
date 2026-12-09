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

## Correct a transcript line

1. While the target line is active, use the correction button beside the playback speed control. Its icon follows the configured recognition method.
2. Speak the replacement when browser or self-hosted recognition is selected, or type the correction when **None (text only)** is selected.
3. Review the draft and choose **Accept correction**. Recognition never changes transcript text automatically.
4. Assign a speaker tag to finish reviewing the line and resume guided playback.

An edit badge marks lines that have a saved correction, including when you revisit them. You can reopen a correction and replace it again. The correction is saved as additive annotation data; the original transcript file stays unchanged and the annotated export includes the accepted value.

## Recognition languages

Choose the speech recognition language in **Settings → Speech recognition**. The self-hosted multilingual model supports the 100 languages listed by the app; English and French are included. Selecting a language does not require a separate language pack. With self-hosted recognition, the first model download can take time; the settings and player show model readiness before you record. The interface language is set separately under **Settings → Language** and currently supports English and French (international).
