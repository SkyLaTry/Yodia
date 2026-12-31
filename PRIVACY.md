# Privacy

YODIA is a **local-first** desktop companion. This notice describes what stays on your machine and what may leave it when you use optional features.

## What stays local

- Chat history, assistants, lorebooks, settings, and app data under your OS app-data folder
- Local model files (GGUF, Whisper, TTS caches) you download or point Yodia at
- Managed agent homes under app data when you use Yodia-managed engines
- Microphone audio processed for speech-to-text on your device (Whisper sidecar) unless you configure a remote STT path
- Voice/video **call** media: mic capture, webcam, and screen stills stay on-device unless you send a turn to a **cloud** LLM (then frames/transcripts follow that provider’s path like any other chat attachment)

## What may leave your device

You choose these integrations; Yodia does not phone home by default.

| Feature | Data that may be sent |
|---------|------------------------|
| Cloud LLM providers (OpenAI-compatible, OpenRouter, Character.AI, …) | Chat prompts, system/persona text, optional images/attachments you send |
| Hugging Face / model downloads | Model IDs and download requests (optional HF token for gated models) |
| ElevenLabs / other cloud TTS | Text you ask to speak, plus your API token |
| External agent engines you attach | Whatever that engine already sends (messaging bots, its own LLM, skills) |
| Marketplace catalogs (Character Registry / Chub / Character.AI / MCP discovery) | Public catalog fetches; imports you start |
| Optional in-app updates | Version check against your configured GitHub release feed (off unless enabled in a release build) |
| Evolve Connect / telemetry (opt-in) | **Off** in current builds. When offered in Settings: encrypted local outbox only after you enable it and a network endpoint is configured. Nothing is sent by default. |
| Yodia account (optional) | Email and display name stay in local app data when you register/sign in. Password is stored only as a salted hash in the OS keyring / secrets vault (`yodia:account:*`). With empty `VITE_ACCOUNT_API_BASE`, nothing is sent to a Yodia account server. When a billing API is configured later, session tokens stay in the vault; plan snapshots may refresh over that API. |

API keys and harness tokens are stored in a local SQLite vault (`app_secrets`) in app data. Values are **encrypted at rest** (AES-256-GCM) with the master key in your OS credential store when available (macOS Keychain, Windows Credential Manager, Linux Secret Service). If the keyring is unavailable, Yodia may store secrets as plaintext in SQLite — protect your user account and disk encryption as you would for any desktop app that holds secrets.

## Managed vs attached engines

- **Managed:** Yodia isolates engine data under app data and can inject the LLM you configured.
- **Attached:** Yodia uses an engine home you already have on disk (channels, sessions, plugins). Yodia does not rewrite that engine’s own LLM settings; restart after attach so Yodia’s bridge picks up the link.

## Uninstall / reset

Settings → Runtime offers reset (wipe app data + relaunch) and uninstall (wipe + remove the package). Attached third-party engine homes on disk are **not** deleted; only Yodia’s bridge plugin is removed from them.

## Contact

For privacy questions about official builds, use the support channel published with your release. This file applies to the YODIA desktop app source and official installers under the [LICENSE](./LICENSE).
