<div align="center">

<img src="assets/logo.png" alt="Noomy" width="96" />

# Noomy

### The local-first AI desktop workspace built to actually finish the job.

**A live built-in browser your agent drives in plain sight. A native multi-engine work panel. Multi-agent teams, total model freedom, and local data ownership.**

<br />

**[Download Latest (`v0.1.9`) →](https://github.com/NextAI-Nova/noomy-release/releases/latest)** &nbsp;·&nbsp;
**[All Releases](https://github.com/NextAI-Nova/noomy-release/releases)** &nbsp;·&nbsp;
**[Install Guide](#first-launch--installation-guide)** &nbsp;·&nbsp;
**[简体中文](README.zh-CN.md)**

<br />

`Local-first` · `Built-in Browser Agent` · `Model-agnostic` · `Plugin-powered` · `macOS & Windows`

</div>

---

## Not another chat wrapper

Most AI tools trap real work inside a narrow chat box or lock you to one vendor's model and cloud.

**Noomy gives AI agents a dedicated, persistent desktop workspace of their own** — pairing an autonomous execution engine with a real interactive browser, multi-engine file and diff workbenches, live HTML/UI previews, parallel Subagent teams, and native Rust persistence on your machine.

<table>
<tr>
<td width="50%" valign="top">

### Live Built-in Browser Agent

Watch your agent browse, click, fill forms, scroll, and debug inside an embedded browser with a **live action cursor bubble & flowing edge aura**.

- **1-Click Takeover & Pause** whenever login, 2FA, or manual verification needs you
- **HTTPS-first loading**, element annotation (**Ask Noomy**), and live Console/Network diagnostics
- **Isolated browser profiles** and local browser session import

</td>
<td width="50%" valign="top">

### Native Multi-Engine Work Panel

Stop squinting at raw text walls. Review, edit, and verify deliverables right beside the conversation.

- Virtualized workspace explorer + **Monaco code & diff viewer**
- **TipTap Markdown**, CSV tables, Mermaid/SVG diagrams, and media viewers
- **Inline live HTML previews** and interactive **A2UI surfaces** (forms, charts, cards)
- **Numbered file quotes** attached straight back into chat

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Agent · Plan · Goal + Subagent Teams

Match the workflow to the stakes of the task — and scale beyond a single context window.

- **Agent** for direct execution, **Plan** for review-first edits, **Goal** for target-locked runs
- Delegate research, implementation, and review to **parallel Subagents**
- **Scheduled Tasks**, cross-session **local Memory**, and automatic crash recovery

</td>
<td width="50%" valign="top">

### Total Model Freedom

Never rebuild your workflow around a single provider.

- Connect **OpenAI, Anthropic, Gemini, DeepSeek, Ollama, LM Studio**, or any custom compatible gateway
- Switch models and adjust **reasoning / thinking effort** mid-session
- Automatic retries, context accounting, and **OS Keychain** credential isolation

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Plugin & MCP Architecture

Extend what the agent knows and what the desktop can do.

- Tools, Skills, custom Slash Commands, **MCP Servers**, Work Panel views, **Floating Widgets**, Themes, Voice workflows, and background Services
- Modular `.piplug` extensions cleanly sandboxed with explicit permissions

</td>
<td width="50%" valign="top">

### Local-First Native Core

Fast startup, responsive UI even across hundreds of sessions, and zero mandatory cloud lock-in.

- Powered by a native **Rust Host Core** + local **SQLite** database
- Projects, transcripts, settings, and logs remain on your machine
- Granular **Allow / Ask / Deny** permission gate for sensitive operations

</td>
</tr>
</table>

---

## Download `v0.1.9`

> **Current Release:** [`v0.1.9`](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.1.9) (`0.1.x` Early Preview) · Supports **macOS 15+** & **Windows 10+ (x64)**

| Platform | Architecture | Installer | Direct Download |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (`M1`–`M4` / `arm64`) | `.dmg` | [Noomy-0.1.9-arm64.dmg](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-0.1.9-arm64.dmg) |
| **macOS** | Intel (`x64`) | `.dmg` | [Noomy-0.1.9-x64.dmg](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-0.1.9-x64.dmg) |
| **Windows** | `x64` | Setup `.exe` | [Noomy-Setup-0.1.9.exe](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-Setup-0.1.9.exe) |

> **Which files do I need?**
> You only need the `.dmg` (macOS) or `Noomy-Setup-<version>.exe` (Windows) above.
> `*-mac.zip`, `latest-mac.yml`, `*.blockmap`, and `latest.yml` on the Releases page are metadata and delta files used automatically by Noomy's built-in updater.

---

## First-Launch & Installation Guide

Noomy is currently in **Early Preview (`0.1.x`)**. At this stage, installers are **not yet signed with a paid Apple Developer ID notarization or Windows Authenticode certificate** (macOS builds use an ad-hoc integrity signature).

Because of this, macOS and Windows will show a standard first-launch security prompt. Only download installers from [NextAI-Nova/noomy-release](https://github.com/NextAI-Nova/noomy-release/releases), where GitHub publishes the SHA-256 digest for every asset.

### macOS (`macOS 15 Sequoia` and later)

1. Open the downloaded `.dmg` and drag **Noomy** into your **Applications** folder.
2. Double-click **Noomy** in Applications once, then handle the prompt depending on which dialog macOS shows:

<details open>
<summary><strong>Situation A: "Apple could not verify Noomy is free of malware"</strong></summary>

1. Click **Done** on the popup.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the **Security** section and click **Open Anyway** next to Noomy.
4. Confirm with Touch ID or your Mac password. You only need to do this once.

</details>

<details open>
<summary><strong>Situation B: macOS 15+ says "Noomy is damaged and can’t be opened"</strong></summary>

Starting with macOS 15 (Sequoia), unnotarized apps downloaded by a browser carry macOS's `com.apple.quarantine` attribute and are often shown as *"damaged"* instead of offering the *"Open Anyway"* option.

The package is **not corrupted** — clear the download quarantine flag on **Noomy.app only** in Terminal:

```bash
xattr -cr /Applications/Noomy.app
```

Then open **Noomy** normally from Applications or Spotlight.

> Do **not** disable Gatekeeper system-wide (`spctl --master-disable`). Clearing quarantine on `/Applications/Noomy.app` leaves macOS protection intact for every other app.

</details>

### Windows (`Windows 10 / 11 x64`)

1. Run `Noomy-Setup-<version>.exe`.
2. If **Windows Defender SmartScreen** appears (*"Windows protected your PC"*), click **More info** → **Run anyway**.

---

## What's New in `v0.1.9`

- **Luminous Visual Refresh**: Updated desktop themes, fluid brand identity, model picker with provider logos and effort controls, hold-to-quit HUD, and selectable startup animations.
- **Built-in Browser Agent Upgrades**: Hardened attachment/redirect recovery, HTTPS-first loading for public domains, and live Agent takeover pointer bubbles with a flowing edge aura.
- **Native Multi-Engine File Workbench**: Virtualized explorer, Monaco code/diff viewer, TipTap Markdown, CSV, Mermaid/SVG, media viewers, and numbered file quotes to chat.
- **Identity & Keychain Isolation**: Complete Noomy workspace identity with isolated macOS development Keychain storage.

See the full release notes on [`v0.1.9`](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.1.9).

---

## About This Repository

This public repository distributes **official compiled installers and auto-updater feeds** for **Noomy** only — application source code is not hosted here. Each release is verified before publication, with SHA-256 checksums available directly under each release's **Assets**.

<div align="center">

**[Download Noomy `v0.1.9` →](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.1.9)** &nbsp;·&nbsp; **[简体中文](README.zh-CN.md)**

</div>
