---
layout: post
title: >-
  Rustyard: The Open App Store That Finds Rust Alternatives for Every Program
  You Use
category: foss
author: GNUTUX
excerpt: >-
  Rustyard is an open-source app store and package manager for software written
  in Rust. Type the name of a program you use, such as VS Code, grep, or
  TeamViewer, and it shows you the Rust alternatives (Zed, ripgrep, RustDesk),
  how closely each one replaces it, and what it can't do yet. One click installs
  it on Windows, macOS, or Linux.
image: rustyard-gnutux-en.png
tags:
  - Rustyard
  - Rust
  - App Store
  - Alternatives
  - Open Source
  - MIT
  - MCP
  - API
also_in:
  - tech-news
date: 2026-12-28T09:57:00.000Z
lang: en
slug: rustyard-rust-app-store
---

## "There's a Rust Alternative for That"

In the software world, the **Rust** language is no longer just a programming language. It has become a **movement**, with tools being rewritten in it because they are faster and safer. But the problem has always been: **how do you find these alternatives?**

**Rustyard** answers that question. It is an **open-source app store** and package manager for applications written in Rust. The idea is simple: type the name of a program you use, and it shows you the Rust alternatives, how closely each one replaces it, and what it can't do yet. One click installs it .

The store currently holds **737 free apps** written in Rust, for **Windows, macOS, and Linux** .

## How It Works

### Search by What You Use
Type `vscode`, `grep`, or `postman`. Each match says whether it is a **drop-in** or **similar**, and what it can't do yet .

### Verified Installs
Every download is checked against a **checksum**, installed into your user account, and removed cleanly. Each release is test-installed on Windows, macOS, and Linux .

### Oxidize Your Computer
Rustyard finds programs you already have that a Rust app can replace, and can make `ls` open `eza` instead .

## Examples of Alternatives

| Original Program | Rust Alternative |
|---|---|
| VS Code | **Zed** |
| TeamViewer | **RustDesk** |
| pip | **uv** |
| LaTeX | **Typst** |
| tmux | **Zellij** |
| Vim | **Helix** |
| iTerm2 | **Alacritty** |
| ls | **eza** |

## Why Rustyard?

### Search by What You Use
Type a program name and get its Rust alternatives with an accurate compatibility assessment .

### Verified Installs
Every download is checked against a checksum, installed into your user account, and removed cleanly .

### Oxidize Your Computer
Find programs that can be replaced by Rust apps and apply the replacement in one click .

### One Native Program
**No Electron, no browser engine**. The GUI draws with the **GPU**, and the command line does everything the app does .

### Private by Default
**No account, no telemetry, no background service**. Works offline .

### Open to Agents
Local and remote **MCP** servers, a **REST API**, and the whole registry as **JSON** .

## Install: Multiple Methods

### Windows
```powershell
irm https://rustyard.store/install.ps1 | iex
```
In PowerShell, no administrator rights. Or via **Scoop**:
```bash
scoop bucket add rustyard https://github.com/rustyardorg/scoop-bucket
scoop install rustyard/rustyard
```

### macOS
```bash
brew install --cask rustyardorg/tap/rustyard
```

### Linux (command line only)
```bash
curl -fsSL https://rustyard.store/install.sh | sh
```

### Linux (packages)
- **Debian/Ubuntu**: `sudo apt install ./rustyard_*.deb`
- **Fedora/openSUSE**: `sudo dnf install ./rustyard-*.rpm`
- **Arch Linux**: download the tar.gz
- **Nix**: `nix profile install github:rustyardorg/rustyard`

### From Source
```bash
cargo install --git https://github.com/rustyardorg/rustyard --locked rustyard
```

## Usage: Everything in the Terminal Too

Everything the app does also works in a terminal, and the command-line edition has only the terminal part :

```bash
rustyard search vscode     # Rust alternatives to a program
rustyard search --need gpu # only apps known to have GPU rendering
rustyard features          # what apps can be searched and compared by
rustyard compare zed helix # feature by feature
rustyard install zed
rustyard update --all
rustyard oxidize           # programs on this computer that a Rust app can replace
rustyard replace eza       # `ls` opens eza; `rustyard restore eza` undoes it
rustyard uninstall zed
```

## Command-Line-Only Edition

For terminals, servers, and containers there is an edition **without the window**: the same commands, built without the GPU and display libraries. On Linux it is a **static build**, so it runs on any distribution, **Alpine** included .

```bash
curl -fsSL https://rustyard.store/install.sh | sh
```

## Build on Rustyard: Open Data

The catalog is **open data**. The **REST API** and the **JSON** files on rustyard.store need no key or account and allow any origin, and the API ranks results with the same search code as the app .

### Agents
Agents can use the read-only **MCP** server on the web, or `rustyard mcp` on your computer to install apps with your approval .

### Some Things You Can Build
- **A browser extension** that suggests a Rust alternative on the website of the program you are looking at
- **A comparison page** for the Rust apps that do one job, kept current from `apps.json`
- **An agent** that notices an old tool in a project, finds what replaces it, and offers to install it
- **A Linux distribution or launcher** that offers Rust software from the same catalog

## Contributing: Add an App

Rustyard grows through the people who add apps to it. Adding an app takes **a four-line file** in `registry/apps` and a **pull request** .

If you know a Rust app that belongs here and can't add it yourself, suggest it in an **issue** .

## Team

Rustyard is a team effort by **Einar Holt**, **Mikkel Skretteberg**, and **Oscar Westbye**, AI engineers at **Wybe Robotics**. They started the project together in **December 2026** .

## License

**MIT**. See `LICENSE`.

The Rust logo in `crates/rustyard/assets/` is © the **Rust Foundation**, from `rust-lang/rust-artwork`, under **CC-BY 4.0**. Rustyard is an independent project, not affiliated with or endorsed by the Rust Foundation .

## Conclusion

**Rustyard** is not just an app store. It is a **bridge** between the traditional software world and the rapidly growing Rust world. Instead of searching manually for alternatives, Rustyard gives you the answer in one click, with an honest assessment of compatibility.

And most importantly: **it is fully open source (MIT)**, its data is open, and its APIs (REST API, MCP) are available to everyone. This is not just a store — it is **infrastructure** for an entire ecosystem of Rust applications.

Whether you are a developer looking for a faster alternative to VS Code (Zed), a user wanting to replace TeamViewer (RustDesk), or an AI agent looking for tools for a project, Rustyard offers you a clear path.

## Quick Links

[Official Website: rustyard.store](https://rustyard.store)

[GitHub Repository: rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)

[Releases Page (direct download)](https://github.com/rustyardorg/rustyard/releases)

[Documentation: How Rustyard Works](https://rustyard.store/docs)

[Add an App to the Registry](https://rustyard.store/add)

Published in Free and Open Source Software
