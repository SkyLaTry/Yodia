# Security Policy

## Supported versions

| Version | Supported |
|---------|-----------|
| Latest GitHub Release (`v*`) | Yes |
| Older releases | Best-effort only |

Report issues against the **latest** official installer when possible.

## Reporting a vulnerability

**Do not** open a public GitHub issue for security-sensitive bugs (credential leaks, RCE, privilege escalation, secret exposure).

Preferred options:

1. **GitHub Security Advisories** — open a private advisory on **`SkyLaTry/Yodia`** (Security → Advisories → New draft advisory), or
2. Email **[support@yodia.org](mailto:support@yodia.org)** with “Security” in the subject

Include:

- YODIA version (`About` / release tag)
- OS and installer type (AppImage / deb / MSI / …)
- Steps to reproduce
- Impact assessment (what an attacker gains)
- Whether you have a suggested fix

We aim to acknowledge reports within a reasonable time and will coordinate disclosure after a fix or mitigation is available.

## Secrets and local data

- API keys and channel tokens belong in the **in-app vault** / OS keyring — see [PRIVACY.md](PRIVACY.md)
- Never share vault backups, keyring exports, or installer signing material in public issues
- If a secret may have leaked, rotate it immediately and contact support

## Scope notes

Yodia integrates external agent engines (Hermes, Pi, OpenClaw, and others). Bugs in **upstream** engines should also be reported to those projects. Yodia-specific allowlist, bridge, or UI issues belong here.
