---
layout: post
title: >-
  rustyfiles: The Rust-Written File Manager That Never Freezes... and Is
  Preparing to Conquer Linux
category: foss
author: GNUTUX
excerpt: >-
  rustyfiles is not just another file manager. It is an application written from
  scratch in Rust, drawn on the GPU, and opens a folder of 100,000 files in 0.1
  seconds. It is currently available for Windows, with experimental builds for
  Linux and macOS in the pipeline.
image: rustyfiles-gnutux-en.png
tags:
  - rustyfiles
  - Rust
  - File Manager
  - Windows
  - Linux
  - macOS
  - Open Source
  - MIT
also_in:
  - tech-news
date: 2026-12-28T09:46:00.000Z
lang: en
slug: rustyfiles-rust-file-manager-linux-beta
---

## A File Manager That Never Waits on the Disk

In the world of operating systems, the file manager is the tool we use every day. But most of us have grown used to **File Explorer** on Windows or **Finder** on macOS, with their slowness and freezing when opening large folders or slow network shares.

**rustyfiles** comes to break that rule. It is a file manager written **from scratch in Rust**, and drawn entirely on the **GPU**. The result? A folder of **100,000 files** opens in **101 milliseconds**, compared to **1.15 seconds** with File Explorer .

More importantly: **the window never waits on the disk**. Listing, icons, thumbnails, the context menu, and every file operation run off the UI thread. A large folder or a slow network share cannot freeze it .

## Speed: Numbers That Speak

rustyfiles does not just claim speed; it offers verifiable numbers. The app includes a **built-in speed test** (Settings › Speed test) that any user can run on their own machine .

### Opening Folders

| Folder | rustyfiles (in background) | File Explorer | Files | Arke |
|---|---|---|---|---|
| Empty folder | **52 ms** | 972 ms | 700 ms | 74 ms |
| 100,000 files | **101 ms** | 1.15 s | 3.96 s | 111 ms |
| Memory (100,000 files) | **52 MB** | 87 MB | 278 MB | 73 MB |

### Copying: 17× Faster

Copying **10,000 small files** takes **1.0 second** with rustyfiles' parallel engine, compared to **17.0 seconds** with Windows' copy engine (the one Explorer uses) .

### ZIP Extraction: 8× Faster

Extracting a ZIP of **10,000 files** takes **3.2 seconds** with rustyfiles, compared to **26.2 seconds** with Windows' compressed folders .

### Delete to Recycle Bin: 0.02 Seconds

Sending **20,000 files (2.48 GB)** to the Recycle Bin takes **0.02 seconds** with rustyfiles, compared to **2.3 seconds** with Windows' own engine .

## Features: More Than Just Speed

rustyfiles is not just a fast file manager. It comes with a set of features that make it a real alternative to File Explorer :

### Tabs and Dual Pane
- Drag tabs to reorder, or pull one out into a new window
- Split the window into two panes to compare folders

### Archives Open Like Folders
- **ZIP, 7z, RAR, tar, tar.zst, ISO** open and browse like ordinary folders
- You can edit inside ZIP, 7z, and tar
- Password-protected archives are supported too

### DirectLook: Instant Preview
- Press **Space** to preview video, audio, images, PDFs, code, and archives
- Runs as its own program, so a heavy video never slows the file manager

### Ferry: Send Files Like AirDrop
- Send files and folders to rustyfiles on other computers on the same network
- Encrypted end to end (QUIC + TLS 1.3)
- No server, no account, nothing leaves your network

### Built-in Format Converter
- Right-click › Convert to turn pictures, sound, video, documents, tables, and archives into other formats
- Supported formats: JPEG, PNG, WebP, MP3, MP4, DOCX, XLSX, and more

### Add-ons
- **HyperDownload**: built-in download manager
- **HyperTask**: a task manager that never hangs
- **inalterm**: a GPU terminal for Windows (experimental)

## Platforms: Windows Now... Linux and macOS on the Way

### Windows: The Main Release

rustyfiles is currently available **for Windows** in full. You can download `rustyfiles-win-Setup.exe` (about 50 MB) and install it without administrator rights. Updates install quietly in the background .

**Important note**: The app is **not code-signed yet**, so Windows SmartScreen may warn you. Choose "More info", then "Run anyway". Microsoft Defender and some other antivirus programs may also flag the download as a "trojan" — this is a **false positive** about the small launcher the installer puts next to the app. Since version 1.1.6, that launcher is built by the team itself .

### macOS: Beta

The **macOS (beta)** build is available now. It is the same file manager, drawn natively with **AppKit** and **Liquid Glass** over the same Rust core. It supports:
- Tabs, dual pane, every view
- Quick Look on Space
- Archives as folders
- Bulk rename, disk usage
- Colour tags, Git status
- Ferry, and 49 languages

It requires **macOS 26 (Tahoe)** on Apple silicon and Intel Macs. It is signed and notarized by Apple .

### Linux: Experimental Builds

Here is the important news for Linux users. **rustyfiles has started shipping experimental Linux builds** .

Version **v1.3.1-beta.3** (December 2026) was the first release to include Linux files: **`.deb`** (Debian/Ubuntu), **`.rpm`** (Fedora/openSUSE), and an **AppImage** for the rest, for both **x86-64 and ARM** .

**What works in the Linux experimental build** :
- Opening files with desktop apps, with "Open with" and "Choose another app"
- Copy, cut, and paste between rustyfiles folders, tabs, and windows
- Rename, and undo rename
- Searching a folder and its subfolders
- Network places: SMB, WebDAV, NFS, AFP via GVfs, and SFTP with rustyfiles' own client
- Home page and sidebar: file system, recent desktop items
- Preview shows documents, image details, and recordings
- Disk usage shows where space goes
- Images to PDF, and sending to a removable drive or network

**What remains Windows-only for now** :
- The Dock, Start, and the desktop
- HyperSearch and DirectLook (on Linux, DirectLook works but not with the same integration)
- The other shell parts

**Note**: Linux builds are **experimental**, and you may hit problems. For example, on some Intel graphics, text shows as white squares (#4156). Reports are welcome .

## Why rustyfiles Matters

### 1. Speed Is Not a Luxury
In a world where data grows daily, a file manager that freezes when opening a large folder is not just an annoyance — it is a **productivity blocker**. rustyfiles proves that extreme speed is possible without sacrificing features.

### 2. Rust: The Language of the Future
rustyfiles is written entirely in **Rust**. This is not a casual choice. Rust gives:
- **Speed** without a garbage collector
- **Safety** that rules out whole classes of crashes before they ship
- **Portability** of the code to other platforms (which is exactly what is happening with Linux and macOS)

### 3. Fully Open Source
rustyfiles is licensed under the **MIT License**. Every line of code is available to read and audit. No accounts, no ads, no telemetry. Updates install quietly in the background .

### 4. Transparent Development
The sole developer (gelenmedya) does not hide that **AI coding tools are used to write much of the code**. But he explains: "One developer decides what gets built and how it should behave, tries each change on a real PC... The AI writes much of the code; it doesn't decide what ships" .

What keeps that honest:
- **More than 4,000 automated tests** run before every change
- **Measurements** from a built-in test that anyone can verify
- **Reports** from users, and every issue gets an answer

## Challenges and Concerns

### 1. False Positives from Antivirus
As mentioned, Microsoft Defender may flag the app as a "trojan". This is because of the small launcher the installer places. The team is working on getting a code-signing certificate from the **SignPath Foundation** .

### 2. Look-alike Sites
There is a site **rustyfiles.org** that is not owned by the team. That site serves a copy with a **hidden cryptocurrency miner**. The team warns: "Only download rustyfiles from this site, GitHub Releases, winget, Scoop, or SourceForge" .

### 3. Linux Builds Are Still Experimental
Despite the great progress, Linux builds are still **experimental**. Some features may not work, and you may hit problems. But the team is active in fixing them, and contributions are welcome .

### 4. The App Is "Young"
rustyfiles is a relatively recent release. Although the developer uses it daily in place of Explorer, there is still room for improvement. Some features may be incomplete, and some edge cases may not be covered .

## Conclusion

**rustyfiles** is not just another file manager. It is a **technical statement**: that a file manager can be fast, elegant, open source, and written in a modern language. With **101 milliseconds** to open 100,000 files, **17× faster** copying, and **0.02 seconds** to delete 20,000 files, it sets a new bar for what a file manager can be.

And most importantly for Linux users: **experimental builds are available now**. Although they are not perfect yet, they are a big step toward a modern file manager on Linux. As development continues, we may soon see a file manager that competes with File Explorer, Finder, Dolphin, and Nautilus — and perhaps beats them all.

## Quick Links

[Official Website: rustyfiles.com](https://rustyfiles.com)

[GitHub Repository: gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)

[Releases Page (direct download)](https://github.com/gelenmedya/rustyfiles/releases)

[Discord Channel](https://discord.gg/rustyfiles)

Published in Free and Open Source Software
