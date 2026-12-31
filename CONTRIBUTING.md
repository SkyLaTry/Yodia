# Contributing to Yodia — landing & releases

This repo is Yodia's consumer-facing face: the product README, the release
assets, and the updater-channel JSON. The desktop app's source lives in
[yodia-dev](https://github.com/SkyLaTry/yodia-dev); the engines are
[evo-agent](https://github.com/SkyLaTry/evo-agent) and
[yodia-smart-router](https://github.com/SkyLaTry/yodia-smart-router).

## What belongs here

- **Product feedback and bug reports** against released installers — open an
  issue with the Yodia version, platform, and install format (AppImage, deb,
  rpm, NSIS, MSI).
- **README, docs, and brand fixes** — small, focused PRs.
- **Updater-channel corrections** — the channel JSON must match the release
  assets exactly, so such a change only makes sense together with a re-upload
  of the affected assets.

## What doesn't

- App code → `yodia-dev`. Engine code → the engine repos.
- New features → open an issue describing the problem and your approach
  before writing code anywhere.

## Releases (maintainers)

Cut tag `vX.Y.Z`, then publish the GitHub release with the platform binaries
plus `latest.json` / `latest-rolling.json` / `latest-ubuntu22.json` /
`linux-update-lanes.json` / `SHA256SUMS`. The channel JSON points at the
release's own asset URLs; `linux-update-lanes.json` routes glibc lanes.
Published assets are never edited in place — a correction is a new release or
an explicitly noted re-upload.

## License

Yodia (desktop and this repo) is **AGPL-3.0-or-later** — see
[LICENSE](./LICENSE). The companion engines are separate products under
Apache-2.0.
