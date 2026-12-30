---
layout: post
title: >-
  Open Skydive: The Open-Source Desktop Assistant That Controls Your Computer by
  Voice... with an Esc Button for Rescue
category: ai
author: GNUTUX
excerpt: >-
  Open Skydive is an open-source alternative to OpenAI Skydive for macOS,
  Windows, and Linux. Speak or type across any app, watch the blue pointer aim,
  approve sensitive steps, or press Esc to take back control instantly. With
  local speech recognition, OCR, click approval, and private-by-default design.
image: open-skydive-gnutux-en.jpg
tags:
  - Open Skydive
  - AI
  - Desktop Assistant
  - Valen Team
  - Apache 2.0
  - MCP
  - Windows
  - Linux
  - macOS
also_in:
  - tech-news
date: 2026-12-30T10:13:00.000Z
lang: en
slug: open-skydive-ai-desktop-assistant
---

## A Desktop Assistant That Talks... and Stops When You Want

In a world where AI agents that control your computer are appearing rapidly, **Open Skydive** answers two questions: **Can I control my computer by voice?** and **Can I stop that control at any moment?**

Open Skydive is an **open-source alternative** to OpenAI Skydive, developed by **Valen Team**. It runs on **macOS, Windows, and Linux**, and lets you speak or type across any app, with a **blue virtual pointer** that previews click targets before touching your cursor, and an **Esc key** that takes back control instantly .

The project is licensed under **Apache 2.0** and is fully independent of OpenAI .

## What Does Open Skydive Do?

### Speak or Type Across Any App
- **Local speech recognition**: a **134 MB** pack (Apache-2.0) for Mandarin/English is bundled in the app
- **Scrolling, 1–48 control numbers, point-and-speak, quick math, URL opens, and local OCR** — all run on device
- **No terminal, no runtime setup, and no API key required to try**

### See Every Click... and Keep a Hard Safety Floor
- A **blue virtual pointer** previews targets before touching your cursor
- **Guide only** mode: highlight steps without clicking
- **Ask every time**, **Smart**, or session-only **Turbo**
- **Payments, deletions, publishing, permissions, terminal commands, sensitive fields, and multiline text** always require explicit approval
- **Esc** interrupts instantly

### Optional Dual-Brain Verification with Valen-Decision 4B
- **Single** mode: fast planning with one vision model
- **Dual** mode: **Valen-Decision 4B** independently checks voice intent, click coordinates on unmarked screenshots, risk, and visible outcomes — blocking the click on any disagreement

### Private by Default
- **Zero telemetry**
- **Excluded apps** are blacked out from screenshots, Accessibility, OCR, and MCP
- **Optional local Excel, CSV, Word, PowerPoint, and PDF tools** run in an isolated Python venv with API keys stripped, open originals read-only, block macro writes, and save edits as a separate copy after approval

## Examples of What It Can Do

| Goal | Example instruction |
|---|---|
| **Compare & fill across apps** | Compare quotes for 8 kits under $400 shipped within 2 business days, fill in the Decision Log, and save as draft |
| **Learn an app (Guide only)** | Show me where to export this chart as SVG — highlight the next step only, don't click |
| **Edit office files locally** | Highlight overdue rows in `budget.xlsx`, add a summary sheet, preview the diff, and save a copy |
| **Extract calendar drafts** | Read the meeting time from this email and prepare a calendar draft with the right timezone |
| **Interrupt & change course** | Wait — keep the title, switch to the evening session instead, and stop before sending |

## Floating Capsule & Skywing Companion

### Floating Capsule
- **Compact / standard / large** sizes
- **Light & dark** themes
- **Live reply bubble**, step history drawer
- **One-click hide to tray** (immediately stops mic, capture, Live Voice, and MCP bridge)

### Skywing Companion (Optional)
- **Original artwork** across 7 live states
- **Automatic cursor avoidance**
- **Static mode**, click-through toggle
- **Custom local skin import**

## Download & Quick Start

| Platform | Get v0.6.7 | Notes |
|---|---|---|
| **macOS · Apple silicon** | DMG · PKG | Signed and Apple notarized. Grant Screen Recording & Accessibility for control |
| **Windows · x64** | EXE | Per-user installer (no admin needed). Unsigned while SignPath review is pending. Verify SHA-256 |
| **Linux · x64** | DEB · Portable `.tar.gz` | Full control on **X11** (`libX11`, `libXtst`). Wayland uses XDG Desktop Portal (annotations by default) |
| **Browser (no install)** | Try online · Offline HTML | Practice canvas with zero desktop permissions or API key needed |

### One-Line Install
```bash
# macOS (Apple silicon) or Linux (x64) — verifies SHA-256 before installing
curl -fsSL https://raw.githubusercontent.com/Valen-Team/open-skydive/main/scripts/install.sh | sh

# macOS with Homebrew
brew tap valen-team/skydive https://github.com/Valen-Team/open-skydive
brew install --cask valen-team/skydive/open-skydive

# Windows (64-bit PowerShell)
irm https://raw.githubusercontent.com/Valen-Team/open-skydive/main/scripts/install.ps1 | iex
```

## Models, Privacy & Controls

| Mode / Provider | Setup | What leaves your device |
|---|---|---|
| **Offline practice, local commands & speech** | Built in (no account or key) | **Nothing.** Speech, control numbers, point-and-speak, and local OCR stay on device |
| **Local vision (Ollama / LM Studio)** | One-click `127.0.0.1` scan in **Single** mode | **Nothing** when cloud features are off |
| **ChatGPT / Codex account** | Official Codex CLI login (isolated `HOME`) | Selected screenshots and task context via your ChatGPT/Codex quota in a read-only session |
| **OpenAI · DeepSeek · Gemini · Claude · OpenRouter · NVIDIA NIM · Custom** | API key (optional OS-encrypted storage) | Selected screenshots, instructions, and recent actions sent only to the provider you chose |
| **Dual brain (Valen 4B)** | Optional toggle in Execution mode | Unmarked screenshots and transcripts sent to hosted `Valen 4B` (or your `VALEN_API_URL`) |
| **Live Voice (Gemini Live · OpenAI Realtime · Qwen Live)** | Off by default (Settings → Live Voice) | Streams mic audio to the chosen voice engine; screen sharing requires a separate opt-in |

## Daily Shortcuts & Slash Commands

| Action | How |
|---|---|
| **Speak or type** | Click the capsule/bar, hold global push-to-talk (`Cmd/Ctrl+Shift+Space` on macOS/X11, `Ctrl+Alt+Space` on Windows), or type |
| **Interrupt / Exit** | `Esc` once (or **Stop**) interrupts; `Esc` twice within 1 second exits desktop control |
| **Revise or inspect** | Pause and say what to change, or ask "What did you just click?" before continuing |
| **Control numbers & grid** | `Cmd/Ctrl+Shift+G` (or `show numbers`) for `1–48` labels, or `show grid` for recursive aiming |
| **Slash commands** | `/budget`, `/undo`, `/watch`, `/window`, `/handoff`, `/mcp`, `/prefs` |
| **Interface languages** | Switch between **English**, **简体中文**, **Español**, and **Português (Brasil)** in the header |

## For Developers: Private Local MCP Bridge

Connect **Claude Code**, **Codex**, **Cursor**, or **OpenCode** over a user-private Unix domain socket (macOS/Linux) or named pipe (Windows) with **zero listening TCP ports**. Coding agents only see your shared region and act through your desktop approval gate .

```bash
node desktop/mcp.mjs --status
node desktop/mcp.mjs --print-config claude   # or: codex | cursor | opencode
```

Enable **Settings → Speech and action options → Allow local MCP auto-discovery** (or set `SKYDIVE_MCP_BRIDGE_ONLY=1` to lock capture strictly to the shared region). Packaged v0.6.5+ apps also ship `--skydive-mcp` and `/mcp` registration.

### Run from Source (Node.js 22.12+ & npm)
```bash
git clone https://github.com/Valen-Team/open-skydive.git
cd open-skydive
npm ci
npx install-electron
npm start

# Diagnostics (never captures screen or prints secrets)
node tools/doctor.mjs --json
```

## More from Valen Team

Valen Team (万澜) builds an open-source stack for fast decisions and self-evolving agents — spanning **decision models**, **trajectory infrastructure**, and **everyday desktop agents** .

- **Valen-Decision**: the open-weight System One decision model behind Open Skydive's Dual-Brain click verification
- **Roller**: using Claude Code or Codex? Import your local sessions in one command to replay tool calls and export SFT data

## Conclusion

**Open Skydive** is not just another desktop assistant. It is a **statement** that AI control of your computer can be:
- **Open source** (Apache 2.0)
- **Interruptible** (Esc at any moment)
- **Private by default** (zero telemetry, excluded apps blacked out)
- **Safe** (explicit approval for sensitive steps, optional dual-brain verification)

And the **blue pointer** that previews clicks before they happen is a stroke of genius: it gives you **visibility** into what the assistant intends to do, instead of discovering it after the fact. And **Skywing**, the illustrated companion that dodges your cursor, adds a rare human touch to AI tools.

Whether you are on macOS, Windows, or Linux, Open Skydive offers you a **desktop assistant** you can trust — because you can stop it at any moment.

## Quick Links

[Official Website: valen-team.github.io/open-skydive](https://valen-team.github.io/open-skydive/)

[GitHub Repository: Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive)

[Full Documentation](https://valen-team.github.io/open-skydive/docs)

[Technical Report (PDF)](https://valen-team.github.io/open-skydive/assets/open-skydive-technical-report.pdf)

[Discord Community](https://discord.gg/valen-team)

Published in Artificial Intelligence
