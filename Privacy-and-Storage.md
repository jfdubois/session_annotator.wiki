# Privacy and Storage

Session Annotator is designed as a private, self-hosted, single-owner service. It uses an owner password and signed session cookies. Keep it on a trusted private network or behind an authenticated private access layer; do not expose it through public port forwarding.

## Persistent storage

The application stores files and SQLite in separate locations:

- `DATA_PATH` is mounted at `/data`. It contains uploaded audio, source transcripts, and session media files.
- The Docker named volume `annotator_db` is mounted at `/database`. It contains SQLite annotations, progress, and catalog data.

SQLite is intentionally kept on local Docker storage. The media directory can be placed on host storage chosen by the operator. Preserve both storage locations when maintaining the service; backup policy and recovery are part of the host infrastructure.

Uploaded source files are not modified by annotation or export. Deleting a session removes that session's source files and application data from the server.

## Project scope

The app does not transcribe audio, perform automated speaker recognition or transcript correction, generate chapters, or integrate with a campaign vault. Speaker labels and review choices are supplied by the owner.
