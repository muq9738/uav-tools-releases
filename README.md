# UAV Tools desktop releases

[Download the latest release](https://github.com/muq9738/uav-tools-releases/releases/latest) · [Engine catalog](https://github.com/muq9738/uav-tools-engines)

Choose `*-setup-*-amd64.exe` for Windows x64 or `*-arm64.dmg` for Apple Silicon. Verify the installer against `SHA256SUMS` in the same release. GitHub's automatically generated source archives contain distribution documentation only.

## Automatic updates

| Platform | Stable feed |
| --- | --- |
| Windows x64 | [update-windows-amd64.json](https://github.com/muq9738/uav-tools-releases/releases/latest/download/update-windows-amd64.json) |
| macOS Apple Silicon | [update-darwin-arm64.json](https://github.com/muq9738/uav-tools-releases/releases/latest/download/update-darwin-arm64.json) |

The desktop updater checks Ed25519 signatures on full archives and delta packages. Each delta applies to its listed starting version. No GitHub account or token is required for this feed.

**Migration** — v0.6.58 is an archived JingGou build. Its binaries still check the original endpoint. Existing installations need a one-time manual installation of a build configured for this feed when available.
