# Settings

Settings contain reusable speaker tags and workspace-wide playback, speech recognition, and interface language preferences.

## Speaker tags

Create a reusable speaker tag with a name and an optional description. These tags are available in every session. Existing entries can be edited, reordered, assigned a button color, or marked unavailable in the player. Making a tag unavailable preserves its historical annotations and its definition in exports.

Creating a speaker from the session player makes it specific to that session. It does not add the speaker to the reusable workspace list.

![Reusable speaker tag settings with descriptions, colors, availability, and ordering controls](images/speaker-settings.png)

*Reusable tags can be edited and arranged for use across sessions.*

**Unknown** and **Irrelevant** are fixed system review choices. They are available in every session and are not managed as speaker definitions.

## Playback

The **Skip to the next sentence after assigning a speaker** preference is off by default. When enabled, assigning a speaker during playback jumps to the next sentence. At an automatic unreviewed-line gate, an explicit review choice resumes from the line boundary. A manual pause remains paused.

![Playback preference setting](images/playback-settings.png)

*The optional sentence advance preference is off by default.*

## Speech recognition

The default recognition method is **None (text only)**. Choose one of these methods:

- **None (text only):** the player opens the correction editor for keyboard input, including Gboard voice typing when available on the device.
- **Browser speech service:** uses browser-provided speech recognition. Grant microphone access when prompted. The browser may use an online service to process audio; behavior and availability vary by browser.
- **Self-hosted:** records in the browser and sends the audio to the separate Speaches container in the private Docker stack. Browser microphone access still requires permission and a secure context (HTTPS or localhost).

![Speech recognition method and language settings](images/speech-settings.png)

*The method, recognition language, model readiness, and interface language have separate controls.*

Self-hosted recognition uses one multilingual Whisper model, downloaded on demand the first time it is prepared. The app displays checking, preparing, ready, or unavailable status. Wait for **Ready** before recording. One model supports the 100 recognition languages offered by the app, including English and French; changing languages does not download another pack. The browser provider may support a different set of languages.

## Interface language

Choose **English** or **Français (international)** in **Settings → Language**. This setting changes interface labels and messages, not the language used to recognize speech. Select recognition language separately.

![Interface language setting](images/language-settings.png)
