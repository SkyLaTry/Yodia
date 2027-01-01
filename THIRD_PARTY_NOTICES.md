# Third-party notices

The **Yodia desktop application** is licensed under **AGPL-3.0-or-later** —
see [LICENSE](LICENSE). Family license split:
[docs/LICENSE-ARCHITECTURE.md](docs/LICENSE-ARCHITECTURE.md).

Components below retain their original licenses. This list is a product-facing
summary; installers also ship dependency metadata from the build. Full Apache-2.0
text: [notices/Apache-2.0.txt](notices/Apache-2.0.txt).

## Frontend

- React, Vite, TypeScript — MIT
- Three.js, @pixiv/three-vrm — MIT
- Framer Motion — MIT
- Tauri JavaScript API & plugins — MIT / Apache-2.0 (see respective packages)

## Desktop shell

- Tauri 2 — MIT / Apache-2.0
- Other crates — see each crate’s license

## Speech / ML runtimes

- faster-whisper, torch, and other packages — see licenses in the runtime
  environment created on first launch

## Bundled assets

- Workspace agent templates (DOX lineage) — MIT

## First-party engines (separate products)

- **EVO-AGENT** ([SkyLaTry/evo-agent](https://github.com/SkyLaTry/evo-agent)) —
  **Apache-2.0** packaging; upstream lineage remains **MIT**
  (OpenCode fork base — see that product's NOTICE.md and
  [notices/MIT-OpenCode.txt](notices/MIT-OpenCode.txt)).
  Not AGPL; not the desktop.
- **Yodia Smart Router (YSR)**
  ([SkyLaTry/yodia-smart-router](https://github.com/SkyLaTry/yodia-smart-router)) —
  **Apache-2.0**. Optional local OpenAI-compatible router; not AGPL.

## Optional peer engines (Apache / MIT — not AGPL desktop)

Yodia may offer additional peer agent engines. Yodia does **not** ship, bundle,
or vendor any third-party AGPL desktop code.

- **WCore** — **Apache-2.0**
- **Fuigo** — **Apache-2.0**

## Local TTS runtimes (downloaded on demand)

- **Breeze / audio.cpp** — [0xShug0/audio.cpp](https://github.com/0xShug0/audio.cpp)
  prebuilts + Breeze GGUF (upstream license with the artifacts)
- **Fish S2 (s2.cpp)** — GGUF / optional runtime from upstream Fish S2 projects
- **Fish Audio cloud** — optional paid API when you paste your own key (not bundled)

## Inspiration

Historical companion UX notes may appear in archived docs; they are not licenses.
