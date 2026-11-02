<div align="center">

<img src="docs/media/yodia-mark.png" alt="YODIA" width="148" />

# YODIA

### Your local-first desktop AI companion

Presence. Voice. Avatars. Real agent harnesses.  
One native app — not a Docker puzzle, not a chat wrapper.

[Download](#-download) · [Local-first](#-local-first--offline) · [Features](#-features) · [Avatars](#-avatars--companion) · [Harnesses](#-agent-harnesses) · [Contribute](#-looking-for-experienced-contributors) · [License](#-license)

[![License](https://img.shields.io/badge/license-Source--available%20proprietary-8B5CF6?style=flat-square)](LICENSE)
[![Local-first](https://img.shields.io/badge/focus-local--first%20%2F%20offline--capable-22C55E?style=flat-square)](#-local-first--offline)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20macOS*-111827?style=flat-square)](#-download)
[![Stack](https://img.shields.io/badge/stack-Tauri%202%20%2B%20React%20%2B%20Rust-0EA5E9?style=flat-square)](#-architecture)
[![Contributors](https://img.shields.io/badge/help%20wanted-experienced%20devs-F59E0B?style=flat-square)](#-looking-for-experienced-contributors)

\*macOS builds are experimental (not notarized / not in default release CI yet).

</div>

---

> [!IMPORTANT]
> **Solo developer — looking for experienced help.**  
> YODIA is built by one person. If you have shipped **Tauri/Rust**, **React UX**, **agent harnesses / MCP**, **desktop packaging**, or **local LLM / voice** stacks and want to push a serious consumer companion forward, see [Looking for experienced contributors](#-looking-for-experienced-contributors). Quality over noise.

---

## What is Yodia?

YODIA is a **consumer desktop AI companion** for people who want:

1. A **living presence** on the desktop (avatars, voice, companion window)  
2. **Local-first** intelligence when they choose it (models, Whisper, TTS, data on-device)  
3. **Real agent work** through production harnesses (Hermes, Pi, OpenClaw, …) — without rebuilding the tool loop yourself  

Yodia owns the **companion shell**, chat UI, modes, policy (Manual / Auto / Yolo), allowlists, workspace ops, and gateway keep-alive.  
The active harness owns the **tool loop**, slash commands, MCP, and native agent runtime.

> Install → onboard → chat with presence → flip to agentic when you need tools.

---

## Why Yodia (at a glance)

| Pillar | What you get |
|--------|----------------|
| **Local-first** | Chat, settings, managed harness homes, and local models stay on your machine by default. Cloud is opt-in. |
| **Companion presence** | VRM · Live2D · Others (FBX/GLB) · desktop companion overlay · stage · expressions · lip-sync |
| **Real agents** | External harnesses with policy, allowlists, and a clean chat surface — not fake “tools” chrome |
| **Modes that match intent** | Roleplay · Casual · Planning · Agentic — each with clear tool boundaries |
| **Native product** | Linux + Windows installers (macOS experimental). First-run bootstraps voice sidecars. |
| **Honest license** | Source-available. Contribute under CLA. Commercial rights stay with YODIA. |

---

## Download

**Prefer official installers.** Building from source is for contributors.

| Platform | Artifacts | Status |
|----------|-----------|--------|
| **Linux** | `.deb` · AppImage | Primary ship path |
| **Windows** | MSI / EXE | Ship-ready (unsigned OK for early public builds) |
| **macOS** | `.app` / DMG | Experimental — `docs/MACOS.md` with full source |

**[→ Latest release](../../releases/latest)**

**Updates:** in-app checks use GitHub Releases (`latest.json` + signed installers).
Until the first signed Release ships, “Check for updates” may show nothing — that
is expected. — installer assets will appear here when the first public build ships (not stored as git blobs).

After install: launch → finish onboarding → pick a harness → start a conversation.

Maintainer builds (when source is published): `docs/BUILD.md` · `docs/RELEASE.md`

---

## Local-first / offline

Yodia is designed so **your machine is the default home** for the companion.

### What stays local by default

- Chat history, assistants, lorebooks, settings, app data  
- **Managed harness homes** under app data (isolated instances)  
- Local model files you download or point at (GGUF / local OpenAI-compatible servers)  
- Microphone audio for **Whisper** STT (on-device) unless you configure a remote STT path  
- Secrets in a local vault (encrypted at rest; OS keyring when available)

Yodia does **not** phone home by default. Optional update checks only run when a release build enables them.

### Local AI stack (when you enable it)

| Capability | What’s available |
|-----------|------------------|
| **Local LLMs** | Ornith brain / llama.cpp paths · LM Studio · Ollama · OpenAI-compatible local URLs · Models Hub (download / load / unload) |
| **Speech-to-text** | Faster-Whisper sidecar (`tiny` / `base` / `small`) |
| **Offline TTS** | Breeze (recommended local neural) · Silero · Voicebox · optional RVC on Edge / Silero / Voicebox |
| **Online TTS (opt-in)** | Edge TTS · ElevenLabs |
| **Search sidecar** | SearXNG (Docker/Podman on demand) with DuckDuckGo MCP fallback |
| **Document OCR** | Digital PDF always; advanced GPU OCR when CUDA / weights allow |
| **Smart memory** | Local MiniLM + TF-IDF degrade path |

### Cloud when *you* choose

OpenAI-compatible APIs, OpenRouter, Character.AI, cloud TTS, marketplace catalogs, and **attached** external harness homes (`~/.hermes`, …) only leave the device when you turn those paths on.

Full notice: `PRIVACY.md` (ships with full source).

---

## Features

### Documents & files (AnythingLLM-style)

- **Attach in chat** — `+` button, **drag & drop** onto the composer, or **paste** files from the clipboard  
- **Formats** — PDF · DOCX · XLSX/XLS · PPTX · ODT/ODS/ODP · EPUB · text/markdown/code · images · audio · video  
- **Extract pipeline** — digital text extract (PyMuPDF / Office parsers); Advanced OCR for scanned PDFs when CUDA is ready  
- **Overflow dialog** — when attachments would fill the context window: Cancel · Continue full text · **Save to Knowledge** (RAG excerpts)  
- **Knowledge library** — per-assistant document store with pin, TF-IDF chunk retrieval, and **source citations** in prompts  
- Limits: up to **5** attachments per message; images ≤8 MiB; text ≤512 KiB; other files ≤32 MiB  

### Companion & chat

- Frameless native window with a companion-first shell  
- Assistant hub: create, import (JSON / PNG chara_card), Character.AI ID import  
- Multi-session tabs · regenerate / swipe · edit / delete / continue  
- Author notes · chat summary / story memory · auto-summarize interval  
- Chat wallpaper vs stage backdrop · translator · context / pipeline panel  
- Tool-call activity cards (real harness executions — not decorative fluff)  
- Slash autocomplete from the **effective** harness  
- Themes (light / dark) · UI languages: `en` · `de` · `fr` · `ja` · `zh` · `uk` · `ru`

### Interaction modes

| Mode | Intent | Tools |
|------|--------|--------|
| **Roleplay** | In-character presence | No agentic harness tools; optional workspace for lore/assets |
| **Casual** | Light conversation | Full harness tools; Manual / Auto / YOLO same as agentic |
| **Planning** | Plan-first work | Read / search oriented; workspace + DOX can bootstrap |
| **Agentic** | Real work | Active harness runs tools under Manual / Auto / **Yolo** policy |
| **GitHub** (sticky) | Repo hub while connected | Purple confirms; Autopilot / ops MCP when enabled |
| **Video Editor** (sticky) | Remotion timeline only | Blue 12s confirm before Remotion writes — **not** a phone/video call |

Connected Apps (Cursor · Windsurf · Claude Code) are available as **tools/subagents** in planning/agentic — never as a second “chat harness” in roleplay.

### Voice & calls

Local voice / video **share** inside chat (no WebRTC peer call, no separate call app):

- **Master switch:** Settings → Voice call → Enable voice & video calls (`yodia_modules.voice_call_enabled`)
- **Voice loop:** Whisper + Silero VAD via native `voice_stack` (Tauri) · mic / speaker pickers · STT language auto or pinned  
- **Video / share:** optional webcam and/or desktop stills attached as hidden vision frames each turn (Linux webcam may fall back to native `capture_webcam` stills)
- **Agent request:** harness `request_call_media` → WhatsApp-style Accept / Decline (never auto-accept in Manual / Auto / YOLO)
- **TTS in call:** streaming sentence TTS while on a call · long non-call replies can speak a short coda instead of the full write-up when chat TTS is on  
- **Proactive call speech (optional):** unprompted short lines in quiet moments of an **active** call (~1.5–4 min); optional LLM lines; tray mute/unmute; not idle desktop chat  
- Lip-sync from TTS · companion overlay mirrors call chrome and incoming Accept / Decline  

**Not the same as Video Editor mode** (`interaction_mode: "video"` / Remotion timeline).

### Knowledge & memory

- **Lorebooks** (sticky / cooldown / probability)  
- Personas · system prompt presets · memory bases  
- **Graphs** — Graphify folders + Obsidian vaults  
- Workspace cues for **DOX** (`AGENTS.md`) in planning / agentic  
- Assistant ACL for tools / capabilities

### Marketplace & tools

| Surface | Contents |
|---------|----------|
| **Character Gateway** | Character Registry · Character.AI · Cards / Chub (NSFW gateway toggle) |
| **Avatars** | Orb · VRM · Live2D · Others catalogs + local import |
| **Motions** | Motion assets for compatible avatars |
| **LLM Models** | Hub for local model download / management |
| **Plugins & Tools** | Plugin discovery |
| **Skills** | Skills hub (harness-dependent) |
| **MCPs** | Discovery catalog + Tools → MCP admin |
| **Tools tab** | Harnesses · Connected Apps · Plugins · Security allowlist (blocked / ask / allowlisted / trusted) |

### Desktop companion extras

- Transparent **desktop companion** overlay (per-character + global toggle)  
- Pet interactions · mood · SFX · system reactions · optional playlets  
- Call controls + incoming-call Accept / Decline mirrored from the main chat  
- Optional **proactive call speech** (quiet moments during an active call only)  
- Stage objects · pan / zoom · **Fullscreen stage** (theater mode)  
- Render modes: with GUI / without GUI (narrow desktop-chat window)  
- Ambient sound · target FPS · stage background gallery  

---

## Avatars & companion

Yodia treats avatars as a **first-class companion surface**, not a sticker.

### Avatar types

| Type | What it is | Highlights |
|-------|------------|------------|
| **Orb** | Full-stage teal neon presence | Default-on backdrop · speak/tool/think/listen states · pan/zoom like Live2D/VRM |
| **VRM** | 3D VRM models (WebGL / `@pixiv/three-vrm`) | Open catalogs + local `.vrm` import · optional emotion FBX pack |
| **Live2D** | Cubism / Purism Live2D | Gallery / zip install · expressions & motions · lip-sync (`mouthOpen` from TTS) |
| **Others** | Humanoid FBX / GLB | Import path · Mixamo idle / emotions · PhysBone-class springs · optional Unity convert sidecar → `*.yodia.glb` / best-effort `*.yodia.vrm` |

Gallery lives under **Marketplace → Avatars** and the in-chat avatar gallery.

### Expression & stage control

- Expression / animation tags (`[expr:]` · `[anim:]`) with configurable profiles  
- Avatar Expression Config modal · emotion sidecar (keyword fallback)  
- Harness handoff for expression / anim / pose / look / limb / outfit / fx when an avatar is present  
- Stage backdrop separate from chat wallpaper · 2D stage objects · GLB/GLTF on VRM / Others  

### Not marketed as ready yet

| Item | Status |
|-------|--------|
| Companion **roam** (OS-window drift) | Gated off until walk / idle is stable |
| **Odysseus** harness | Registry only — ship-gated |
| VRM emotion pack | Code path exists; assets opt-in, not bundled by default |

---

## Agent harnesses

Yodia **delegates** agentic work. It does not reimplement Hermes / Pi tool loops.

| Harness | Role | Notes |
|---------|------|--------|
| **EVO-AGENT** | **Default system harness** | Yodia’s Prime fork (`evo` / `~/.evo/agent`); AppData id `yodia-builtin`; Pi-lineage RPC |
| **Hermes** | First-class peer (messaging hubs) | Auto-install · config injection · gateway · richest admin (skills / cron / channels / memory ops) |
| **Pi** | Lean install / roleplay fallback | Auto-install · RPC bridge · never forced over the assistant’s harness |
| **OpenClaw** | Messaging hub peer | Config injection · bilateral bridge when attached · messaging channels |
| **OpenCode** | Coding peer | HTTP MCP / policy sync |
| **Claude Code** | CLI peer | Auto-install CLI · needs Anthropic auth |
| **Prime Agent** | Production peer | Upstream Pi-lineage RPC (`prime-agent` / `~/.prime/agent`); isolated from EVO |
| **Agent Zero** | Production peer | Yodia-managed Docker + HTTP External API; MCP via host SSE; no native pause-and-approve |

**Also user-visible (where supported):** slash commands · thinking streams · tool confirm bar · managed vs attached homes · multi-instance homes · Soft Branch session ops · channel hub keep-alive · close-to-tray · OS login autostart for hubs.

### Server Node (optional always-on host)

Self-hosted **yodia-server-node** Docker image (NAS / VPS / LAN peer) runs **Node Agent Runtime** turns + remote FS/git/exec — not nested Hermes/EVO gateways. Desktop Connect / Scan LAN / WAN invite: Settings → Server Node. Ship doc: [docker/yodia-server-node/README.md](docker/yodia-server-node/README.md) · contracts: [src/node/AGENTS.md](src/node/AGENTS.md).

Guide: [docs/HARNESS-ONBOARDING.md](docs/HARNESS-ONBOARDING.md) · Control plane: [docs/HARNESS-CONTROL-PLANE.md](docs/HARNESS-CONTROL-PLANE.md)

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│  Companion shell (React)                                  │
│  Chat · modes · avatars · voice UI · marketplace · settings │
├──────────────────────────────────────────────────────────┤
│  Brain map (TypeScript)                                   │
│  Orchestration · policy · harness handoff · DOX cues     │
├──────────────────────────────────────────────────────────┤
│  Tauri 2 + Rust IPC                                       │
│  Models · Whisper · secrets · windows · sidecars         │
├──────────────────────────────────────────────────────────┤
│  External harnesses                                      │
│  EVO (default) · Hermes · Pi · OpenClaw · OpenCode · …    │
└──────────────────────────────────────────────────────────┘
```

| Layer | Stack | Path |
|-------|-------|------|
| UI | Bun · Vite · React 19 | `src/` |
| Brain | TypeScript | `src/brain/` |
| Backend | Rust · Tauri 2 | `src-tauri/` |
| Sidecars | Python venv | `.venv/` (dev) or app-data (installed) |

Editor contracts: [AGENTS.md](AGENTS.md) (DOX). Feature flags: `src/config/shippedFeatures.ts`.

---

## Develop from source

```bash
git clone https://github.com/SkyLaTry/Yodia.git
cd Yodia
bun install --frozen-lockfile
bun run env:init          # copy .env.example → .env (optional VITE_* fallbacks)
bun run tauri:dev
```

> **Note:** Full application source lands in a later publish. This repository
> currently hosts the consumer landing page, license, and brand mark — installer
> **Releases** and the complete tree follow the YSR → EVO → Yodia ship order.

```bash
bun run setup:python   # optional: pre-warm voice sidecars
bun run env:check      # template ↔ code drift (does not read .env)
bun run typecheck
bun test src/
bun run build:linux && bun run smoke:linux-ship
```

Secrets: end-user keys go in the **app vault** (AI → Providers). Contributor `.env` is build/dev only — see [docs/SECRETS.md](docs/SECRETS.md).

| Do | Don’t |
|----|--------|
| Use `tauri:dev` for harness / IPC work | Run `bun run dev` and `tauri:dev` together (port `1420`) |
| Prefer official installers for daily use | Commit installers, `.env*`, updater keys, or `credentials.json` |
| Set API keys in-app (vault + keyring) | Ship a `.env` of user secrets inside installers |
| Read nearest `AGENTS.md` before editing | Assume browser preview covers desktop features |

---

## Looking for experienced contributors

YODIA is a **solo project** with a large surface area. Help from people who have **already shipped** similar systems is the highest leverage.

### Especially needed

| Area | Examples |
|------|----------|
| **Tauri / desktop** | Packaging · updater · Linux/Windows edge cases · permissions |
| **Harness bridges** | Hermes / Pi / OpenClaw / OpenCode · MCP sync reliability |
| **Avatars** | VRM / Live2D / Others polish · expression pipelines · companion overlay |
| **Voice / local AI** | Whisper · TTS · llama paths · first-run reliability |
| **React UX** | Chat · onboarding · marketplace · accessibility |
| **Release engineering** | CI · smoke tests · signing · docs that match reality |
| **Security / privacy** | Secret storage · threat modeling · sandbox review |

### How to contribute well

1. Read [LICENSE](LICENSE) + `CONTRIBUTING.md` (with source) — **CLA required**  
2. Open an issue before large design changes  
3. Prefer small, focused PRs that match existing conventions  
4. Run typecheck / tests / `cargo check` before opening a PR  
5. Update the nearest `AGENTS.md` when behavior changes (DOX)

Want deeper collaboration (own a subsystem)? Open an issue titled **`[collab]`** with your background and what you’d like to own.

---

## Documentation

Full docs ship with the source tree. Until then, the intended set is:

| Doc | Purpose |
|-----|---------|
| [CONTRIBUTING.md](CONTRIBUTING.md) | CLA · setup · PR rules |
| [PRIVACY.md](PRIVACY.md) | Local-first privacy notice |
| [SECURITY.md](SECURITY.md) | Vulnerability reporting |
| [AGENTS.md](AGENTS.md) | DOX contracts for editors / agents |
| [docs/BUILD.md](docs/BUILD.md) | Installer builds |
| [docs/RELEASE.md](docs/RELEASE.md) | Release + updater workflow |
| [docs/HARNESS-ONBOARDING.md](docs/HARNESS-ONBOARDING.md) | Harness install & readiness |
| [docs/WINDOWS-QA.md](docs/WINDOWS-QA.md) | Windows hardware QA |
| [CHANGELOG.md](CHANGELOG.md) | Release notes |
| [docs/PUBLISH-READY.md](docs/PUBLISH-READY.md) | Three-track publish prep (no push) |

---

## Related repositories

This repository is the **Yodia desktop** (source-available proprietary). Installers ship as GitHub Release **assets**, never as git blobs.

| Repo | What it is | License |
|------|------------|---------|
| **[Yodia](https://github.com/SkyLaTry/Yodia)** (this) | Desktop companion app + future installer Releases | [YODIA Proprietary](LICENSE) |
| **[evo-agent](https://github.com/SkyLaTry/evo-agent)** | Default harness fork (CLI `evo`, home `~/.evo/agent`) | MIT |
| **[yodia-smart-router](https://github.com/SkyLaTry/yodia-smart-router)** | Local-first OpenAI-compat Smart Router + Engine | Proprietary free-use |

**EVO** is Yodia's MIT fork of [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent). Never push Yodia or EVO into Prime Intellect's repo.

---

## License

**Source-available under the [YODIA Proprietary Software License](LICENSE).**  
Not Apache-2.0 · MIT · GPL · or other OSI open source.

| You may | You may not (without a commercial agreement) |
|---------|-----------------------------------------------|
| Use official installers for personal, non-commercial use | Sell, sublicense, or redistribute for profit |
| Read and study the source | Ship a competing product or paid service on this code |
| Contribute under the CLA | Relicense Yodia as open source |

Commercial licensing: contact the repository owner.  
Third-party components: `THIRD_PARTY_NOTICES.md` (ships with full source).

---

## Project status

| Track | Status |
|-------|--------|
| Linux installers | Primary |
| Windows installers | Next / ship-ready |
| macOS | Experimental |
| In-app updater | Optional (needs signing keys) |
| Public phase | Early public · source-available |

Incomplete integrations are marked `early_access` or feature-flagged off — see `src/config/shippedFeatures.ts`.

---

<div align="center">

**Star the repo to follow releases.**  
Local-first companion. Real harnesses. Built solo — looking for the right collaborators.

[Download](../../releases/latest) · License · Privacy & Security docs ship with source

Copyright © 2026 YODIA. All rights reserved.

</div>
