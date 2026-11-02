# N Code releases

Official installer downloads for **N Code**, a desktop workspace for AI agents.

**[Download the latest release →](https://github.com/NextAI-Nova/ncode-release/releases/latest)**

| Platform | File |
| --- | --- |
| macOS Apple Silicon (arm64) | `N Code-<version>-arm64.dmg` |
| macOS Intel (x64) | `N Code-<version>-x64.dmg` |
| Windows x64 | `N Code-Setup-<version>.exe` |

Each release also carries the Windows updater feed (`latest.yml`) and the
installer blockmap.

## This repository is binaries only

N Code is proprietary software. This repository distributes compiled installers
only. It contains no application source code, and no source, Git history, build
logs, or internal release notes from the development repository are published
here. Releases are produced by an automated build pipeline and copied to this
repository after their size and SHA-256 checksums are verified.

## Before you install

The installers are unsigned. macOS apps use a certificate-free ad-hoc integrity
signature and are not notarized by Apple; Windows installers carry no code
signing certificate. You may need to confirm the app in **System Settings →
Privacy & Security → Open Anyway** on macOS, or choose **More info → Run anyway**
in the Windows SmartScreen prompt. Do not disable Gatekeeper or remove
quarantine attributes system-wide.

macOS builds require macOS 15 or later. Windows builds target x64 Windows 10 and
later. Linux packages are not published here.

## Support

Report problems with the installers through the support channel provided with
your N Code licence. Please do not open issues in this repository asking for
source code; none is distributed here.
