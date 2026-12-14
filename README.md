<div align="center">

<img src="assets/logo.png" alt="Noomy" width="96" />

# Noomy

### One local-first AI desktop workspace for thinking, building, browsing, and shipping.

**Generative A2UI interfaces, a live built-in browser agent, a multi-engine code & file workbench, parallel Subagent teams, offline voice, remote SSH, and total model freedom — running natively on your machine.**

<br />

**[Official Website (noomy.bot)](https://www.noomy.bot)** &nbsp;·&nbsp;
**[Download `v0.3.0` →](https://www.noomy.bot/download)** &nbsp;·&nbsp;
**[GitHub Releases](https://github.com/NextAI-Nova/noomy-release/releases)** &nbsp;·&nbsp;
**[Capabilities](#what-noomy-can-do)** &nbsp;·&nbsp;
**[Install Guide](#first-launch--installation-guide)** &nbsp;·&nbsp;
**[简体中文](README.zh-CN.md)**

<br />

`AI Desktop Control` · `Office & PDF` · `A2UI Generative UI` · `Live Browser Agent` · `Multi-Engine Workbench` · `Agent / Plan / Goal` · `Subagent Teams` · `Offline Voice` · `Remote SSH` · `Plugin & MCP Platform` · `324+ Models`

</div>

---

## Why Noomy?

Most AI tools leave you copying Markdown between a narrow chat window, terminal tabs, a browser, and half a dozen SaaS dashboards.

**Noomy gives AI agents a complete native desktop operating environment of their own.** Instead of dumping walls of plain text, the agent renders interactive charts, maps, forms, and live HTML right inside the conversation, edits real files and diffs beside it, drives an embedded browser with one-click human takeover, delegates to specialist Subagent teams, works over SSH on remote servers, and keeps every project, credential, and transcript under your roof.

---

## What Noomy Can Do

<table>
<tr>
<td width="50%" valign="top">

### Interactive A2UI, Live HTML & Image Creation

Agents communicate with real interactive interfaces — not static text walls.

- **Rich A2UI Component Surfaces**: **12 chart types** (Line, Area, Bar, Pie, Scatter, Heatmap, Sparkline, Radar, Candlestick, Treemap, Sankey, Gauge), **interactive MapLibre maps & route planners** (`MapView`, `RouteMap`, `LocationCard`, `PlaceList`), `DataTable`, `ComparisonTable`, `StatGroup`, `Timeline`, `Agenda`, weather/stock/receipt/event cards, and interactive forms with action replay
- **Inline Live HTML Previews**: render, expand, and iterate on live web deliverables with quote-to-revise loops
- **Conversational Image Generation & Editing**: generate and refine images directly inside any task

</td>
<td width="50%" valign="top">

### Live Built-in Browser & Desktop Control

An embedded Chromium workbench and native desktop control that AI operates in plain sight — ready for you to step in anytime.

- **AI Desktop Control**: launch apps, click buttons, type text, and run multi-step desktop tasks with a live corner preview window, branded cursor focus, and clear permission confirmation prompts
- **Visible Browser Execution & 1-Click Takeover**: follows the agent with real-time cursor action bubbles and a flowing edge aura; take the wheel instantly for logins, 2FA, or CAPTCHAs
- **HTTPS-First & Inspectable**: element annotation (**Ask Noomy**), responsive device presets, isolated browser profiles, Chrome/Safari/local session import (cookies & LocalStorage), and live Console/Network diagnostics

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Native Multi-Engine File, Office & Diff Workbench

Inspect, edit, and verify deliverables alongside the conversation without juggling extra windows.

- **Office & PDF Preview & Chat Edits**: open Word (`.docx` / `.doc`), PowerPoint (`.pptx`), Excel (`.xlsx` / `.xls` / `.xlsm`), and PDF files in-app, and ask AI to edit documents or styled spreadsheets while preserving existing layouts
- **Multi-Engine Viewers**: virtualized workspace explorer, **Monaco code & Git diff viewer**, **TipTap rich Markdown**, CSV tables, Mermaid/SVG diagrams, and audio/video/image viewers
- **Precision Quoting & Review**: highlight passages or exact lines to attach **numbered citations** or **file quotes** into your next prompt, and review workspace diffs per session

</td>
<td width="50%" valign="top">

### Agent · Plan · Goal + Subagent Teams

Control how carefully an agent acts — and scale beyond a single context window.

- **Three Execution Contracts**: **Agent** for direct execution, **Plan** for read-only research into an immutable approval plan before any edit runs, and **Goal** for autonomous work against agreed acceptance criteria
- **Subagent Teams**: 5 built-in specialist roles plus custom roles with per-role model routing, avatars, and isolated tool grants running in parallel
- **Queueing & Crash Recovery**: queue follow-ups mid-run, interrupt cleanly, or resume interrupted sessions across restarts

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Scheduled Tasks, Memory & Offline Voice

Turn one-off prompts into repeatable daily workflows and capture ideas hands-free.

- **Scheduled Tasks**: run prompts automatically on daily, weekly, or custom schedules with inspectable run history and full transcripts
- **Scoped Local Memory**: inspectable personal global memory paired with isolated per-project memory that stays cleanly separated
- **Offline Speech-to-Text**: local voice input powered by `transcribe-cpp` with Apple Silicon Metal acceleration — zero audio leaves your device

</td>
<td width="50%" valign="top">

### 1-Click Migration, Remote SSH & Encrypted Sync

Bring your existing workflows in seconds and carry your setup anywhere.

- **Drop-in Import**: import local sessions, model configs, Skills, and MCP servers from **Claude Code, Codex, OpenCode, and Pi**
- **Remote SSH Workspaces (RACP)**: connect to remote Linux/dev servers and work with the same native file, diff, and agent workbench
- **Encrypted S3 Config Vault**: sync portable settings, providers, Skills, and plugins across devices with end-to-end encryption — without uploading private chats or source code

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 324+ Models & Total Provider Freedom

The model is a swappable engine — never a lock-in trap.

- **Bundled 324+ Provider Catalog**: connect **OpenAI, Anthropic, Gemini, DeepSeek, Ollama, LM Studio**, or any OpenAI/Anthropic-compatible custom gateway
- **Per-Turn Controls**: swap models and tune **reasoning / thinking effort** mid-session with automatic up-to-10x retry recovery and per-request context usage telemetry

</td>
<td width="50%" valign="top">

### Full-Stack Plugins, Rust Core & OS Security

Built from the ground up as an extensible, high-speed local platform.

- **`.piplug` Plugin & MCP Platform**: extend tools, Skills, Slash Commands, MCP Servers, Work Panel tabs, Floating Widgets, Quick Launcher (`Option+Space`), Themes, and background services
- **Native Rust Host Core + SQLite**: snappy responsiveness across hundreds of sessions, **OS Keychain** secret isolation, explicit **Allow / Ask / Deny** permission gates, **Luminous** themes, and **9 shipped UI languages**

</td>
</tr>
</table>

---

## Download `v0.3.0`

> **Official Download & Updates (Recommended):** **[www.noomy.bot/download](https://www.noomy.bot/download)** ([Official Website](https://www.noomy.bot))
> **GitHub Mirror:** [`v0.3.0`](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.3.0) (`0.3.x`) · Supports **macOS 15+** & **Windows 10+ (x64)**

| Platform | Architecture | Installer | Official Mirror (GitHub) |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (`M1`–`M4` / `arm64`) | `.dmg` | [Noomy-0.3.0-arm64.dmg](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.3.0/Noomy-0.3.0-arm64.dmg) |
| **macOS** | Intel (`x64`) | `.dmg` | [Noomy-0.3.0-x64.dmg](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.3.0/Noomy-0.3.0-x64.dmg) |
| **Windows** | `x64` | Setup `.exe` | [Noomy-Setup-0.3.0.exe](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.3.0/Noomy-Setup-0.3.0.exe) |

> **Which file should I download?**
> End users are recommended to download from **[noomy.bot/download](https://www.noomy.bot/download)**, or pick the `.dmg` (macOS) / `Noomy-Setup-0.3.0.exe` (Windows) mirror above.
> `*-mac.zip`, `latest-mac.yml`, `*.blockmap`, and `latest.yml` on the Releases page are updater metadata files used automatically by Noomy's in-app updater.

---

## First-Launch & Installation Guide

Noomy is currently in the **`0.3.x`** release line. At this stage, installers carry **no paid Apple Developer ID notarization or Windows Authenticode certificate** (macOS bundles use an `ad-hoc` integrity signature).

Because of this, macOS and Windows display a standard first-launch trust prompt. Only download installers from [noomy.bot/download](https://www.noomy.bot/download) or [NextAI-Nova/noomy-release](https://github.com/NextAI-Nova/noomy-release/releases), where SHA-256 checksums are published for every asset.

### macOS (`macOS 15 Sequoia` and later)

1. Open the downloaded `.dmg` and drag **Noomy** into your **Applications** folder.
2. Double-click **Noomy** in Applications once, then follow whichever prompt macOS shows:

<details open>
<summary><strong>Situation A: "Apple could not verify Noomy is free of malware"</strong></summary>

1. Click **Done** on the popup.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to **Security** and click **Open Anyway** next to Noomy.
4. Confirm with Touch ID or your Mac password. You only need to do this once.

</details>

<details open>
<summary><strong>Situation B: macOS 15+ says "Noomy is damaged and can’t be opened"</strong></summary>

On macOS 15 (Sequoia)+, unnotarized apps downloaded through a browser carry the `com.apple.quarantine` extended attribute and are commonly reported as *"damaged"* without offering an *"Open Anyway"* button.

The installer is **not corrupted** — clear the quarantine flag on **Noomy.app only** in Terminal:

```bash
xattr -cr /Applications/Noomy.app
```

Then launch **Noomy** normally from Applications or Spotlight.

> Do **not** disable Gatekeeper globally (`spctl --master-disable`). Clearing quarantine on `/Applications/Noomy.app` preserves full macOS protection for every other app.

</details>

### Windows (`Windows 10 / 11 x64`)

1. Run `Noomy-Setup-<version>.exe`.
2. If **Windows Defender SmartScreen** appears (*"Windows protected your PC"*), click **More info** → **Run anyway**.

---

## What's New in `v0.3.0`

- **Let AI Operate Apps on Your Desktop**: AI can now launch apps, click buttons, type text, and run multi-step desktop tasks, with a live corner preview window, one-click switching back to the active app, and clear permission prompts.
- **Preview and Edit Office & PDF Files Inside Noomy**: Open Word (`.docx` / `.doc`), PowerPoint (`.pptx`), Excel (`.xlsx` / `.xls` / `.xlsm`), and PDF files right inside Noomy, ask AI to edit documents while keeping existing layouts, and attach numbered citations from selected text.
- **Clearer Permissions & Faster Updates**: Installer downloads and automatic updates now run through [`noomy.bot`](https://www.noomy.bot); local plugins display a clear permission summary before trust, and turning on full access requires explicit confirmation.
- **Smarter Preferences & Everyday Polish**: Adds a work-preferences setup guide, remembers preferred model context and thinking settings, keeps private details like local file paths and keys out of memory, and polishes the expandable composer, localized menus, Settings speed, and remembered window states.

Full release details: [`v0.3.0`](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.3.0).

---

## About This Repository

Official website and download portal: **[https://www.noomy.bot](https://www.noomy.bot)** ([noomy.bot/download](https://www.noomy.bot/download)).

This public repository serves as the GitHub mirror for **official compiled installers and auto-updater feeds** of **Noomy** — source code is not hosted here. Every asset is verified before upload, with SHA-256 checksums published directly in each release's **Assets**.

<div align="center">

**[Official Website (noomy.bot)](https://www.noomy.bot)** &nbsp;·&nbsp; **[Download `v0.3.0` →](https://www.noomy.bot/download)** &nbsp;·&nbsp; **[GitHub Release `v0.3.0`](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.3.0)** &nbsp;·&nbsp; **[简体中文](README.zh-CN.md)**

</div>
