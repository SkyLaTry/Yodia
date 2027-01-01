# Yodia family — license & architecture split

Public product contract: **AGPL desktop + Apache engines** for **Yodia / YSR / evo-agent**.

## Mapping

| Unit | GitHub | Role | License |
|------|--------|------|---------|
| **Yodia** desktop | `SkyLaTry/Yodia` | Companion app, installers, privacy/security notices | **AGPL-3.0-or-later** |
| **EVO-AGENT** | `SkyLaTry/evo-agent` | Default agent **engine** | **Apache-2.0** (NOTICE retains **MIT** upstream lineage) |
| **Yodia Smart Router (YSR)** | `SkyLaTry/yodia-smart-router` | Local OpenAI-compat **router/engine** | **Apache-2.0** |

```text
┌─────────────────────────────────────────────┐
│  Yodia desktop (AGPL-3.0-or-later)          │
│  Companion shell + control plane            │
│  Embeds / drives engines over RPC / HTTP    │
└───────────────┬─────────────┬───────────────┘
                │             │
       ┌────────▼───┐   ┌─────▼──────────┐
       │ evo-agent  │   │ yodia-smart-   │
       │ Apache-2.0 │   │ router         │
       │ (+ MIT     │   │ Apache-2.0     │
       │  NOTICE)   │   │                │
       └────────────┘   └────────────────┘
```

## Why this split

- **Engines (Apache):** integrators may embed EVO / YSR in other products (retain NOTICE, mark modifications).
- **Desktop (AGPL):** the companion app + control plane stay open; a networked service built on modified Yodia must offer corresponding source under AGPL. The desktop source tree is maintained privately — the complete corresponding source for any released version is provided on written request (see the README's Source code section), which is the written-offer mechanism under AGPL § 6–§ 7.
- **Do not** call the desktop “proprietary source-available.” Do **not** call engines AGPL.
- **Trademarks:** Yodia / EVO-AGENT / YSR names and logos are not granted by these licenses — see [TRADEMARK.md](../TRADEMARK.md). Forks need their own branding.

## What ships with this product

- Root [LICENSE](../LICENSE) — AGPL-3.0-or-later  
- [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) + [notices/](notices/)  
- Engine repos keep their own `LICENSE` + `NOTICE` (and MIT upstream text for EVO)
