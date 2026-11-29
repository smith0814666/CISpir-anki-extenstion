# Privacy Policy for CISpir

**Last updated: November 2026**

CISpir does not run a backend or collect user data on its own servers. This page describes exactly what the extension stores and sends.

## What stays on your device

- **Cards you save** — sentence text, translation, readings, notes, audio clips (MP3), and the video title, link and timestamp — are sent only to your local Anki via AnkiConnect (`localhost:8765`).
- **Settings** — including the Anki deck name, learning language, interface language, AI and speech-to-text provider choices, and donation reminder state — are stored locally with Chrome's `storage.local` API.
- **API keys** are encrypted (AES-GCM) before being stored in `storage.local`. They are only ever sent to the provider they belong to.
- **Watch history** (video title, link and playback position) and **reading corrections** you make are stored locally.
- **AI results** (translations, analyses, summaries) are cached locally for 24 hours, and **AI-generated subtitles** for 7 days; expired data is deleted automatically. You can clear them at any time in Settings → Local data.

Uninstalling the extension removes all of this local data. Cards already saved in Anki stay in Anki.

## What is sent to the video site

To load captions and capture audio, CISpir requests subtitle and media data from the video site you are watching (YouTube or Bilibili), the same way the site's own player does. On Bilibili, AI subtitles are only available when you are logged in, so these requests use your existing Bilibili session. CISpir does not read or store your login details.

## What is sent to AI providers

When you use the AI features (translation, grammar analysis, chunk extraction, or video summary), the subtitle text or selected sentence is sent **directly from your browser** to the AI provider you configured — for example DeepSeek, OpenAI, Anthropic, Google Gemini, OpenRouter, xAI, Mistral, Groq, Moonshot, Alibaba Qwen, Zhipu, SiliconFlow, a local Ollama server, or a custom OpenAI-compatible endpoint you enter. CISpir has no server in between; your API key authorizes these requests.

## What is sent to speech-to-text services

When you generate **AI subtitles** for a video, or **re-recognize** a single line, the video's **audio** is sent directly from your browser to the speech-to-text service you configured (for example Groq, OpenAI, SiliconFlow, or a Whisper server on your own computer). Before sending, CISpir skips silent and music-only parts where it can. The service returns text, which is shown as subtitles and cached locally as described above.

If you do not configure a key or do not use these features, nothing is sent to AI or speech-to-text services. Each provider handles the data under its own privacy policy.

## Permissions

- **YouTube / Bilibili pages:** to read captions, control playback, and capture audio of the video you are watching.
- **localhost:8765:** to talk to AnkiConnect on your computer.
- **Other sites (optional):** requested only when you save settings, and only for the address of the AI or speech-to-text service you configured, so the extension can reach it.

## Anonymous usage telemetry (optional, off by default)

The extension contains an optional, anonymous usage counter (Google Analytics 4). It is **disabled by default** and only activates if the publisher configures a measurement ID. When active, it sends only aggregate, non-personal events — such as install/update, saving a card, and finishing a shadowing session — using a randomly generated identifier with no fingerprinting, and never your subtitle text, audio, API keys or account information.

## Remote code

CISpir does not load or execute any remotely hosted code. All extension code — the background service worker, side panel, settings page, content scripts, and the speech-detection model and its runtime — is bundled inside the extension and runs locally on your device. Network requests only fetch data (text, JSON, or media) from the video site and the services you configure; that data is never executed as code.

## Third-party services

CISpir does not integrate with any advertising or tracking services, and does not sell or share your data.

## Contact

For questions, open an issue at [github.com/smith0814666/CISpir-anki-extenstion](https://github.com/smith0814666/CISpir-anki-extenstion).
