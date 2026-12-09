# Session Annotator

Session Annotator is a private, self-hosted web application for reviewing tabletop role-playing game recordings alongside segmented, timestamped transcripts. Version 1.1.0 adds reviewed speech-assisted transcript corrections, selectable recognition providers, and English and French (international) interface languages to guided playback, speaker annotation, saved progress, and annotated exports.

## Documentation

- [Installation](Installation) — Docker Compose and Portainer deployment
- [Getting Started](Getting-Started) — sign in and import a session
- [Workspace](Workspace) — sessions, progress, downloads, and project deletion
- [Settings](Settings) — reusable speaker tags and playback preferences
- [Session Player](Session-Player) — synchronized playback and annotation controls
- [Exports](Exports) — JSON and readable text formats
- [Privacy and Storage](Privacy-and-Storage) — authentication and persistent data locations

Session Annotator is intended for a single owner. Speech recognition creates a correction draft; the owner reviews and accepts replacement text and assigns the speaker. The uploaded source transcript and recording remain unchanged. The app does not identify speakers automatically, generate chapters, or integrate with a campaign vault.
