# Chrome Web Store — Privacy practices

Text for the **Privacy** tab of the Chrome Web Store developer dashboard. Each section heading matches a field on that page; paste the text inside the code block.

## Single purpose description

```
CISpir helps language learners turn the subtitles of videos they watch (YouTube and Bilibili) into Anki flashcards. It shows the video's subtitles in a side panel, synced with playback, and saves a chosen sentence — with its audio clip, translation and readings — to the user's local Anki through AnkiConnect. Optional AI features (translation, grammar explanations, phrase extraction, summaries, and speech-to-text subtitles for videos without captions) all serve this same purpose of studying a video's language and turning it into flashcards.
```

## Permission justification

### sidePanel justification

```
The side panel is the extension's main interface. It shows the current video's subtitles next to the player, synced with playback, so the user can click a line to replay it, loop it, see its translation or grammar notes, and save it to Anki without leaving the video.
```

### storage justification

```
Used to keep the user's data on their own device: settings (Anki deck name, learning language, interface language, chosen AI and speech-to-text provider and model), API keys (encrypted with AES-GCM), watch history, reading corrections, and short-lived caches of AI results (24 hours) and AI-generated subtitles (7 days). Nothing is sent to any server operated by the developer.
```

### Host permission justification

```
https://www.youtube.com/* (plus content scripts on www.bilibili.com and www.youtube-nocookie.com): read the video's caption tracks, control playback (play, seek, loop, speed) and capture the audio clip of the sentence the user saves to Anki.

http://localhost:8765/*: send cards to AnkiConnect, the Anki add-on running on the user's own computer. This is how cards reach Anki.

Optional https://*/* and http://*/*: not granted at install. When the user saves their settings, the extension requests access only to the address of the AI or speech-to-text provider the user chose (for example https://api.deepseek.com, or a local Ollama/Whisper server). A broad optional pattern is needed because users can pick from many providers or enter their own self-hosted endpoint.
```

## Are you using remote code?

**No, I am not using remote code.**

All code, including the speech-detection model and its runtime, is bundled in the package.

## Data usage

Check these data types:

- **Website content**: subtitle text, and video audio when AI subtitles are used, is sent to the AI or speech-to-text service the user configures.
- **Authentication information**: the user's API keys are sent to the provider they belong to.

Leave everything else unchecked. Watch history never leaves the device, and telemetry is off by default.

Tick all three certifications:

- I do not sell or transfer user data to third parties, outside of the approved use cases
- I do not use or transfer user data for purposes that are unrelated to my item's single purpose
- I do not use or transfer user data to determine creditworthiness or for lending purposes

## Privacy policy URL

```
https://github.com/smith0814666/CISpir-anki-extenstion/blob/main/PRIVACY.md
```
