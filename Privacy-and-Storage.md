# Privacy and Storage

Session Annotator is designed as a private, self-hosted, single-owner service. It uses an owner password and signed session cookies. Keep it on a trusted private network or behind an authenticated private access layer; do not expose it through public port forwarding.

## Speech recognition and audio privacy

Speech recognition is disabled by default (**None (text only)**). Typed corrections remain in the Session Annotator app. Browser speech recognition requires microphone permission and may send audio to an online speech service selected by the browser. Self-hosted recognition sends the short recording from the browser to the separately deployed Speaches container on the private Docker network. It does not send the audio to a public speech API. The self-hosted Whisper model is downloaded from its model source on first preparation and cached in a Docker volume.

Microphone capture in the browser requires a secure context: use HTTPS, or localhost for local testing. Permission and browser-specific speech recognition availability still apply. Do not select a browser provider if its audio processing path is unsuitable for your privacy requirements.

## Persistent storage

The application stores files and SQLite in separate locations:

- `DATA_PATH` is mounted at `/data`. It contains uploaded audio, source transcripts, and session media files.
- The Docker named volume `annotator_db` is mounted at `/database`. It contains SQLite annotations, progress, and catalog data.

SQLite is intentionally kept on local Docker storage. The media directory can be placed on host storage chosen by the operator. Preserve both storage locations when maintaining the service; backup policy and recovery are part of the host infrastructure.

Uploaded source files are not modified by annotation or export. Deleting a session removes that session's source files and application data from the server.

## Project scope

Speech recognition creates a draft correction only. The owner decides whether to accept it and supplies speaker labels and review choices. Accepted corrections are additive annotation data; the uploaded source transcript and recording remain unchanged.
