<div align="center">

<img src="docs/media/yodia-hero-card.png" alt="YODIA — One seat. Every AI Agent." width="720" />

# YODIA

### One seat. Every AI Agent.

Local-first desktop companion for chats, tools, channels, and avatars —  
you choose the agent engines (**default: EVO-AGENT**), on your keys or fully offline.

[Website](https://yodia.ai) · [Download](#download) · [Local-first](#local-first) · [Features](#features) · [Plans](#plans--account) · [License](#license)

[![License](https://img.shields.io/badge/license-AGPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![Local-first](https://img.shields.io/badge/focus-local--first%20%2F%20offline--capable-22C55E?style=flat-square)](#local-first)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20macOS*-111827?style=flat-square)](#download)
[![Release](https://img.shields.io/github/v/release/SkyLaTry/Yodia?style=flat-square&label=release)](https://github.com/SkyLaTry/Yodia/releases/latest)

\*macOS builds are experimental (not notarized yet).

</div>

---

## What is Yodia?

YODIA is a **desktop AI companion** for people who want:

1. A **living presence** on the desktop (avatars, voice, companion window)
2. **Local-first** intelligence when you choose it (models, Whisper, TTS, data on-device)
3. **Real agent work** through production agent engines — without juggling a pile of separate apps

Yodia is the **companion shell**: chat, modes, policy (Manual / Auto / YOLO), allowlists, workspace ops, and messaging keep-alive.  
The active agent engine runs the tool loop. **Default engine: EVO-AGENT.**

> Install → onboard → chat with presence → flip to agentic when you need tools.

| | |
|---|---|
| ✓ | Companion data stays on your device by default |
| ✓ | Fully usable offline — no internet required after install |
| ✓ | No tracking, no analytics SDK, no ads |
| ✓ | Guest / Free can start locally — no forced cloud account |

---

## Download

**Prefer official installers** from this repository’s [Releases](https://github.com/SkyLaTry/Yodia/releases).  
Current channel: **[`v0.1.11`](https://github.com/SkyLaTry/Yodia/releases/tag/v0.1.11)** · [all releases](https://github.com/SkyLaTry/Yodia/releases)

### Pick your platform

| Platform | Recommended | Also available |
|----------|-------------|----------------|
| **Linux (most users)** | [AppImage · ubuntu22](https://github.com/SkyLaTry/Yodia/releases/latest/download/YODIA_0.1.11_amd64-ubuntu22.AppImage) · [`.deb` · ubuntu22](https://github.com/SkyLaTry/Yodia/releases/latest/download/YODIA_0.1.11_amd64-ubuntu22.deb) | [`.rpm` · ubuntu22](https://github.com/SkyLaTry/Yodia/releases/latest/download/YODIA-0.1.11-1.x86_64-ubuntu22.rpm) |
| **Linux (newer hosts)** | [AppImage · rolling](https://github.com/SkyLaTry/Yodia/releases/latest/download/YODIA_0.1.11_amd64.AppImage) | [`.deb`](https://github.com/SkyLaTry/Yodia/releases/latest/download/YODIA_0.1.11_amd64.deb) · [`.rpm`](https://github.com/SkyLaTry/Yodia/releases/latest/download/YODIA-0.1.11-1.x86_64.rpm) |
| **Windows** | **Coming soon** — installer rebuild in progress | *(stale v0.1.8 binaries removed 2027-01-01; nothing to download yet)* | — | — |
| **macOS** | Experimental — see Releases when published | — |

Each installer ships with a matching **`.sig`** for the in-app updater.

#### Linux lanes (honest)

| Lane | Filename hint | Who should use it |
|------|---------------|-------------------|
| **ubuntu22** (safe default) | `*-ubuntu22.*` | Ubuntu 22.04+, Debian, and most “older glibc” hosts — **start here** |
| **rolling** | no `-ubuntu22` suffix | Newer rolling distros / hosts whose glibc meets `linux-update-lanes.json` |

In-app Update reads this repo’s Releases: default **`latest.json`** (Linux **compat/ubuntu22** lane; the Windows entry returns with the Windows follow-up), plus `latest-rolling.json` and `linux-update-lanes.json` so lane-aware builds pick a binary your glibc can run. It installs the **same package type** you used (AppImage / deb / rpm / NSIS / MSI).

### After install

1. Launch Yodia and finish onboarding  
2. Pick an agent engine (**EVO-AGENT** is the default)  
3. Start a conversation — add an avatar, voice, or channels when you are ready  

Website & plans: **[yodia.ai](https://yodia.ai)** · Support: [support@yodia.org](mailto:support@yodia.org)

---

## Local-first

Yodia is designed so **your machine is the default home** for the companion.

### What stays local by default

- Chat history, assistants, lorebooks, settings, app data  
- Managed agent homes under app data (isolated instances)  
- Local model files you download or point at (GGUF / local OpenAI-compatible servers)  
- Microphone audio for **Whisper** STT (on-device) unless you configure a remote STT path  
- Secrets in a local vault (encrypted at rest; OS keyring when available)

Yodia does **not** phone home by default. Optional update checks only run when a release build enables them.

### Local AI stack (when you enable it)

| Capability | What’s available |
|-----------|------------------|
| **Local LLMs** | **Yodia Smart Router** · llama.cpp / Ornith · LM Studio · Ollama · Models Hub |
| **Speech-to-text** | Faster-Whisper sidecar (`tiny` / `base` / `small`) |
| **Offline TTS** | Breeze (recommended) · Silero · Voicebox · optional RVC |
| **Online TTS (opt-in)** | Edge TTS · ElevenLabs |
| **Search** | SearXNG (Docker/Podman on demand) with DuckDuckGo MCP fallback |
| **Document OCR** | Digital PDF always; advanced GPU OCR when CUDA / weights allow |

### Cloud when *you* choose

OpenAI-compatible APIs, OpenRouter, Character.AI, cloud TTS, marketplace catalogs, and attached external agent homes only leave the device when you turn those paths on.

Privacy: [PRIVACY.md](PRIVACY.md).

---

## Plans & account

Billing lives on **[yodia.ai](https://yodia.ai)** — the desktop stays usable as **Guest / Free** without a paid cloud account.

| | Free | Plus | Pro |
|---|:---:|:---:|:---:|
| Local-first companion & local LLMs | ✓ | ✓ | ✓ |
| Agent engines (EVO-AGENT + peers) | ✓ | ✓ | ✓ |
| Video Editor (Remotion) | ✓ | ✓ | ✓ |
| GitHub connect + manual hub | ✓ | ✓ | ✓ |
| Internal 3D CAD | — | ✓ | ✓ |
| GitHub Autopilot & Outreach | — | — | ✓ |
| Antivirus (Experimental) | — | — | ✓ |

Exact quotas (channels, avatars, computer-use) and current pricing: **[yodia.ai](https://yodia.ai)**.  
Site account is for billing / sync — not required to start locally.

---

## Features

### Documents & files

- **Attach in chat** — `+` button, **drag & drop**, or **paste** from the clipboard  
- **Formats** — PDF · DOCX · XLSX/XLS · PPTX · ODT/ODS/ODP · EPUB · text/markdown/code · images · audio · video  
- **Extract pipeline** — digital text extract; Advanced OCR for scanned PDFs when CUDA is ready  
- **Overflow dialog** — Cancel · Continue full text · **Save to Knowledge** (RAG excerpts)  
- **Knowledge library** — per-assistant document store with pin, chunk retrieval, and **source citations**

### Companion & chat

- Frameless native window with a companion-first shell  
- Assistant hub: create, import (JSON / PNG chara_card), Character.AI ID import  
- Multi-session tabs · regenerate / swipe · edit / delete / continue  
- Author notes · chat summary / story memory · auto-summarize  
- Tool-call activity cards (real agent executions)  
- Themes (light / dark) · UI languages: `en` · `de` · `fr` · `ja` · `zh` · `uk` · `ru`

### Interaction modes

| Mode | Intent | Tools |
|------|--------|--------|
| **Roleplay** | In-character presence | No agentic tools |
| **Casual** | Light conversation | Full agent tools; Manual / Auto / YOLO |
| **Planning** | Plan-first work | Read / search oriented |
| **Agentic** | Real work | Active engine under Manual / Auto / **YOLO** |
| **GitHub** (sticky) | Repo hub while connected | Purple confirms; Autopilot when enabled (Pro) |
| **Video Editor** (sticky) | Remotion timeline | Blue confirm before Remotion writes — **not** a phone call |
| **3D** (sticky) | Local CAD workspace (Plus+) | Teal confirm; white-label CAD — not a commercial CAD clone |

### Voice & calls

Local voice / video **share** inside chat (no WebRTC peer call):

- Whisper + Silero VAD · optional webcam / desktop stills as vision frames  
- Media share requests → Accept / Decline (never auto-accept)  
- Streaming TTS · optional proactive lines only during an **active** call  

**Not the same as Video Editor mode** (Remotion timeline).

### Messaging, marketplace & extras

Telegram · Discord · Slack · Matrix · Signal · WhatsApp (transport) as first-class channels · Character Gateway · Avatars · Motions · LLM Models · Skills · MCPs · Tools (Connected Apps, security allowlist) · transparent desktop companion overlay · stage / theater mode.

---

## Avatars & companion

Yodia treats avatars as a **first-class companion surface**, not a sticker.

| Type | Highlights |
|------|------------|
| **Orb** | Full-stage teal neon presence · speak / tool / think / listen states |
| **VRM** | 3D VRM (WebGL) · catalogs + local `.vrm` import · lip-sync |
| **Live2D** | Cubism / Purism · gallery / zip · expressions & motions |
| **Others** | Humanoid FBX / GLB · Mixamo · PhysBone-class springs |

Expression tags (`[expr:]` · `[anim:]` …), stage backdrops, and companion overlay ship in-product.

---

## Agent engines

Yodia **delegates** agentic work to the Agents you select. It does not reinvent each agent’s native tool loop.

| Engine | Role |
|--------|------|
| **[EVO-AGENT](https://github.com/SkyLaTry/evo-agent)** | Yodia’s production agent engine |
| **Hermes** | First-class peer (messaging hubs) |
| **Pi** | Lean install / roleplay fallback |
| **OpenClaw** | Messaging hub peer |
| **OpenCode** / **Claude Code** | Coding peers |
| **Prime Agent** | Production peer (separate from EVO) |
| **WCore** / **Fuigo** | Optional production peers |
| **Agent Zero** / **Odysseus** | Early-access peers in some builds |

Optional always-on **Server Node** (Docker on NAS/VPS): remote agent runtime + files.
---

## How it fits together

```
┌──────────────────────────────────────────────────────────┐
│  Companion shell                                          │
│  Chat · modes · avatars · voice · marketplace · settings │
├──────────────────────────────────────────────────────────┤
│  Brain map                                                │
│  Orchestration · policy · engine handoff                 │
├──────────────────────────────────────────────────────────┤
│  Desktop runtime                                          │
│  Models · Whisper · secrets · windows · sidecars         │
├──────────────────────────────────────────────────────────┤
│  Agent engines                                           │
│  EVO (default) · Hermes · Pi · OpenClaw · OpenCode · …   │
└──────────────────────────────────────────────────────────┘
```

---

## License

**Yodia desktop** is **[AGPL-3.0-or-later](LICENSE)**.  
Related engines are separate products under **Apache-2.0**.

| Unit | License |
|------|---------|
| Yodia desktop (this product) | AGPL-3.0-or-later |
| [evo-agent](https://github.com/SkyLaTry/evo-agent) | Apache-2.0 (+ MIT upstream NOTICE) |
| [yodia-smart-router](https://github.com/SkyLaTry/yodia-smart-router) | Apache-2.0 |

This repository hosts the **product face**, privacy/security notices, and **signed installer Releases** (auto-update).  
Corresponding source for the desktop is available under AGPL — contact [support@yodia.org](mailto:support@yodia.org) if you need a source distribution.

License split details: [docs/LICENSE-ARCHITECTURE.md](docs/LICENSE-ARCHITECTURE.md).  
Trademarks: [TRADEMARK.md](TRADEMARK.md).  
Third-party notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · [notices/](notices/).  
Privacy: [PRIVACY.md](PRIVACY.md). Security: [SECURITY.md](SECURITY.md).

---

## Availability

| Track | Status |
|-------|--------|
| Linux installers | **Shipped** — AppImage / deb / rpm + `.sig`, ubuntu22 + rolling (`v0.1.11`) |
| Windows installers | **Coming soon** — stale `v0.1.8` binaries removed 2027-01-01; fresh rebuild pending |
| macOS | --- |
| In-app updater | Wired to this repo’s Releases (`latest.json` + Linux lanes) |
| Website | [yodia.ai](https://yodia.ai) |

## Source code (AGPL-3.0)

YODIA Desktop is free software, licensed **AGPL-3.0-or-later**. The complete corresponding source code for any released version is available on written request: email **support@yodia.org** with the subject `AGPL source request` and the version you need. This notice, together with the license text, serves as the written offer required by AGPL-3.0 §6–§7 and remains valid for three years from the date a binary was made available.

Engine components are Apache-2.0: [EVO-AGENT](https://github.com/SkyLaTry/evo-agent) · [Yodia Smart Router](https://github.com/SkyLaTry/yodia-smart-router).

---

<div align="center">

**[Download the latest release](https://github.com/SkyLaTry/Yodia/releases/latest)** · **[yodia.ai](https://yodia.ai)**

One seat. Every AI agent. Local-first.

[Privacy](PRIVACY.md) · [Security](SECURITY.md) · [License](LICENSE) · [Notices](THIRD_PARTY_NOTICES.md)

© 2026 YODIA — trademark reserved. Desktop: AGPL-3.0-or-later · engines: Apache-2.0.

</div>
