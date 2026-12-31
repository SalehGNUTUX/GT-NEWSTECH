---
layout: post
title: >-
  Sadeem 45: An Atomic Linux Distribution Ready for Work and Creativity with a
  Distinctive Identity
category: gnulinux
author: GNUTUX
excerpt: >-
  Sadeem 45 is an atomic Linux distribution built on Fedora Silverblue 45 and
  GNOME 51, with a distinctive visual identity and full Arabic support. It comes
  ready for work, creativity, and gaming from the first boot, with native GTK4
  apps, a local AI manager, driver and container tools, and automatic updates
  with no setup.
image: sadeem-project-gnutux-en.jpg
tags:
  - Sadeem 45
  - Sadeem
  - Fedora Silverblue
  - GNOME
  - Linux Distributions
  - Atomic System
  - Arabic Identity
  - BlueBuild
also_in:
  - foss
date: 2026-12-31T10:45:00.000Z
lang: en
slug: sadeem-45-atomic-linux-distro
---

## An Atomic Distribution... with a Different Identity

In the world of Linux distributions, there are dozens of options. But **Sadeem 45** comes with a different idea: an **atomic** system built on **Fedora Silverblue 45** and **GNOME 51**, with a distinctive visual identity, full Arabic support, and complete readiness for work, creativity, and gaming from the first boot .

The project is built with the **BlueBuild** framework, and offers an integrated experience that combines the durability of an unbreakable atomic system, native **GTK4 / Libadwaita** apps automatically translated into **10 languages**, and integrated tools for screen capture, video editing, local AI, and driver and container management .

## Download and Install

### System Requirements
- **Storage**: At least **40 GB** free space (SSD strongly recommended)
- **Memory (RAM)**: 4 GB minimum (8 GB+ recommended)
- **USB Drive**: 8 GB or larger for installation media

### Download
You can download the single complete installation ISO (`sadeem-45.iso`) from **Hugging Face** or from the **official GitHub Releases page** .

### Flashing to USB
Use one of the following tools:
1. **Fedora Media Writer** (Recommended)
2. **BalenaEtcher** (Cross-platform)
3. **Rufus** (On Windows: choose **DD Image mode**)
4. **Ventoy** (Copy the ISO directly)

### Direct Rebase for Existing Fedora Atomic Users
If you already run **Fedora Silverblue 45** or another Fedora Atomic variant, you can switch to **Sadeem 45** while preserving your personal data and Flatpaks with one command :

```bash
rpm-ostree rebase ostree-unverified-registry:ghcr.io/saifdiv432/sadeem:latest
systemctl reboot
```

## The Sadeem Suite: Six Native Applications

Sadeem's apps are built with **GTK 4** and **Libadwaita**, following GNOME 51 HIG standards and automatically translating across **10 languages** (Arabic, English, French, Spanish, German, Turkish, Russian, Portuguese, Italian, Chinese) .

### 1. Sadeem System (`sadeem-system`)
A unified control center with **5 pages**:

- **Updates**: Graphical on-demand checker and updater for `rpm-ostree` system images, `Flathub` apps, and `sadeem-box` container packages, displaying package counts and download sizes, with the button automatically morphing into **"Install & Restart"** when staged, and triggering cleanup afterward.
- **Colors & Theme**: Live accent color switcher with 8 presets or a full color wheel syncing `GNOME Shell`, `Libadwaita (GTK4)`, and `GTK3`, plus a one-click reset to the signature color (`#7a1c33`).
- **Sadeem Menu**: Live configuration for `sadeem-menu@sadeem.os` (`Super` key binding, live background opacity `10%–100%`, tile icon size, All Apps sidebar, footer power buttons, separate **Most Used** and **Recently Installed** limits, per-group automatic smart-group toggles).
- **Drivers & Hardware**: Full hardware scanner (`pciutils`, `usbutils`, kernel modules, `fwupd` firmware updates, and `mokutil` Secure Boot MOK enrollment) supporting **NVIDIA** proprietary drivers & **CUDA** (`akmod`), **Intel** hardware video acceleration (`intel-media-driver`), **AMD** Freeworld codecs, **Broadcom Wi-Fi** (`akmod-wl`), **Intel IPU6/MIPI** webcams, **Sound Open Firmware (SOF)** , **fprintd** fingerprint readers, and automatic repository modalias matching.
- **Containers & Packages**: Quick management of the `sadeem-box` container, **BoxBuddy** , and runtime cache cleanup.

### 2. Sadeem Gallery (`sadeem-gallery`)
A chronological photo and video gallery with fast image & **RAW / HEIF / WebP / animated GIF** viewing, EXIF inspection, wallpaper setter, integrated `Gtk.Video` playback, and a clean 5-section vertical-rail photo editor (**Crop, Rotate, Draw** with PangoCairo Arabic/English text & blur, **Light** , **Filters**) .

### 3. Sadeem Video Editor (`sadeem-video-editor`)
A fast, single-page FFmpeg-backed editor (`org.sadeem.VideoEditor`) with:
- Multi-window support
- Timeline splitting, lossless stream-copy trimming for single segments
- Per-segment playback speed (`0.5x–4.0x`)
- Aspect-ratio presets (`Free, 16:9, 9:16, 1:1, 4:3`)
- Timed Cairo vector annotations (freehand, arrow, rectangle, ellipse, text)
- Temporal blur regions (`Pixelate`, `Frosted Glass`, `Solid Fill`)
- External audio mixing/replacement with fade-in/out and mute ranges
- Video and animated `GIF` export

### 4. Sadeem AI Manager (`sadeem-ai-manager`)
A local offline AI model hub powered by `llama.cpp` (`llama-server` auto-installed in CUDA or CPU builds). Profiles RAM, CPU, and GPU/VRAM (`nvidia-smi` / DRM) to score compatibility across a curated **7-model catalog** (`gemma-4-e2b`, `gemma-4-e4b`, `qwen-3.5-2b`, `qwen-3.5-9b`, `qwen-3-14b`, `phi-4-mini`, `deepseek-r1-14b`), downloads Hugging Face `GGUF` / `mmproj` weights with live speed & cancel controls, and provides built-in offline streaming chat .

### 5. Rumman (`rumman`)
_"Drag. Drop. Done."_ Hold `Shift` while dragging any file in Files (via `rumman-helper@rumman.app` on GNOME Wayland) or launch directly to open a radial format wheel under the cursor with format-aware compression, scaling, rotation, audio normalization/silence trim, and archive options .

### 6. Welcome to Sadeem (`sadeem-welcome`)
An interactive 10-language onboarding tour highlighting desktop customization, bundled tools, and quick app launching .

## Built-in System Handlers and File Processors

- **Sadeem Package Installer (`sadeem-pkg-installer`)**: Double-click external `.rpm` and `.deb` packages in Files to provision isolated `Distrobox` sandboxes automatically, resolve dependencies, export icons to the app menu, and clean temporary caches (`dnf` / `apt-get`).
- **Windows App Runner (`sadeem-windows-exe-handler`)**: Double-click `.exe` and `.msi` files to set up the `Sadeem-Windows` container in **Bottles** automatically and sync installed Windows app shortcuts and extracted PE/ICO icons cleanly into the GNOME app menu (`shortcut_sync.py`).
- **Sadeem Uninstaller (`sadeem-uninstaller`)**: A unified uninstaller handling **Flatpak** apps, **Distrobox / user desktop / AppImage** apps, and layered `rpm-ostree` packages (while protecting core system components).
- **Automatic Housekeeping (`sadeem-housekeeping`)**: A silent systemd user timer and post-update hook pruning unused Flatpak runtimes (`flatpak uninstall --unused`) and `sadeem-box` caches, paired with `sadeem-store-check.timer`.

## Desktop Experience and Extensions

**Sadeem 45** runs **GNOME 51** configured out of the box with custom Sadeem extensions and cohesive extensions tuned for both `RTL` and `LTR` workflows :

### Sadeem Menu (`sadeem-menu@sadeem.os`)
A custom-built GNOME 51 launcher featuring:
- A unified 2D free-placement tile board
- Inline collapsible foldable groups resizeable cleanly
- Full 2D drag-and-drop & edge-handle menu resizing
- Live `10%–100%` background opacity
- Individually toggleable automatic smart groups (**Sadeem Apps** , **Office** , **Games** , **Social**)
- Instant search
- Optional `Super`-key binding
- Collapsible All Apps sidebar with jump grid
- Footer power actions
- Per-app **Uninstall** right-click integration in 10 languages

### Sadeem Capture (`sadeem-capture`)
Instant screen-freeze capture overlay (`Print` key) for **Selection, Screen, and Window** modes:

- **Photo**: Zero-latency capture directly from the frozen Wayland compositor frame (`Shell.Screenshot.composite_to_stream`) with cursor/halo toggles, collision-safe filenames, clipboard copy, and notification actions to open/edit immediately in **Sadeem Gallery**.
- **Video**: Hardware-accelerated PipeWire/Portal recording (`VA-API` zero-copy DMA-BUF on screen mode / `vapostproc` + `NVENC` / software `x264`/`x265` fallback) supporting `H.264` & `H.265`, `Native / 1080p / 720p`, `30 / 60 FPS`, synchronized `System Audio / Microphone / Both` stereo mixing (`48 kHz` AAC), silent `Print` screenshots during active recordings, `Shift+Print` stop shortcut, and direct notification handoff to **Sadeem Video Editor**.

### Sadeem Desktop Helper (`sadeem-desktop-helper@sadeem.os`)
Automatically flips **Dash to Panel** layout orientation between `RTL` and `LTR`, opens **Clipboard Indicator** (`Super+V`) and **Emoji Copy** (`Super+.`) directly at the mouse cursor, injects localized **Take Screenshot** actions into GNOME window menus, and adds localized **Uninstall** actions to GNOME app context menus .

### Adwaita 24H Lockscreen Clock & Weather (`adwaita-lock-clock@saifeldin.osama`)
A custom Libadwaita lock-screen interface with a **sticky real-time preview** (15 UI languages) and extensive customization:

- **Hybrid 24H / 12H Clock & Positioning**: Sculpted analog-digital hands with orbiting digits, circular halo clipping, toggleable seconds hand (power-saving mode), adjustable UI scale (`75%–135%`), card opacity (`0%–100%`), and vertical screen position (`30%–70%`).
- **Weather & Metrics Card (`Open-Meteo`)**: Live temperature with high/low and yesterday comparison, **3-day forecast** , 4 toggleable metrics (**Humidity, Wind Speed, Feels Like, UV Index**), auto/manual regional units (`°C/°F`, `km/h / m/s / mph`), and auto geolocation or searchable city/country/timezone picker.
- **Calendars, Numerals & Accent Sync**: Gregorian + local secondary calendars (**Hijri Umm al-Qura** , Persian, Chinese, Japanese, Buddhist, Indian, Ethiopic, or **ISO Week**), single weekday or **7-day strip** with configurable week start (`Auto / Sat / Sun / Mon`), **22 numeral systems** , and automatic **system accent color** & theme (`System / Dark / Light`) synchronization.

### Pre-enabled Companion Extensions
- `dash-to-panel@jderose9.github.com` (unified bottom panel & taskbar)
- `clipboard-indicator@tudmotu.com` (`Super+V` clipboard history at cursor)
- `emoji-copy@felipeftn` (`Super+.` emoji picker at cursor)
- `rumman-helper@rumman.app` (GNOME Wayland `Shift`+drag bridge for Rumman)
- `user-theme@gnome-shell-extensions.gcampax.github.com` & `light-style@gnome-shell-extensions.gcampax.github.com`

### Typography & Localization
Bundled Arabic and global fonts (`Vazirmatn` as default UI font, `Noto Sans Arabic` as default document font, `Amiri`, `Carlito`, `Caladea`, `Liberation`, `Noto Nastaliq Urdu`, `Noto Sans Devanagari`, `Noto Sans CJK`) plus **12 Fedora language packs** (`en, ar, ru, es, tr, fr, it, hi, zh_CN, ur, ms, id`) .

## App Ecosystem, Containers & Automated CI

### Unfiltered Flathub Enabled by Default
Fedora's filtered Flatpak remotes are removed at build time, full **Flathub** (`dl.flathub.org`) is configured system-wide, and `flatpak-configure-languages.service` keeps installed Flatpak locales synchronized .

### Pre-installed Flathub Apps
`Firefox`, `GNOME Text Editor`, `LibreOffice`, `VLC`, `Extension Manager`, `Refine`, `Flatseal`, `Bottles`, `ProtonUp-Qt`, `BoxBuddy`, and `Gear Lever` (AppImage integration) .

### Ready-to-Use Isolated Containers (`Distrobox` + `BoxBuddy`)
Background initialization of the `sadeem-box` container (`sadeem-init-sandbox.service`) for external software and CLI workflows without modifying the immutable base image .

### Bundled Daily External Apps (Auto-Synced)
- **ZapFast (`crmne/zapfast`)**: Fast native Rust desktop WhatsApp client (`v0.21.3`).
- **Mister Download Manager (`anefzaoui/misterdownloadmanager`)**: High-speed multi-connection download and torrent manager (`v0.5.2`) pre-integrated with both Firefox and Chromium native-messaging hosts.

### GitHub Actions CI & Daily App Sync
- `.github/workflows/build.yml` builds and signs fresh OCI images automatically via BlueBuild twice weekly (`06:00 UTC` Mondays & Thursdays) and on repository pushes.
- `.github/workflows/sync-external-apps.yml` checks upstream GitHub releases for **ZapFast** and **Mister Download Manager** daily at `03:00 UTC`, validates downloaded archives, updates bundled companion extensions/assets cleanly, commits version updates, and dispatches a fresh image build automatically .

## Codecs & Hardware Acceleration

- **RPM Fusion (Free & Nonfree)** repositories enabled out of the box.
- Hardware-accelerated video pipelines and full multimedia codecs (`intel-media-driver`, `mesa-va-drivers-freeworld`, `libavcodec-freeworld`, `gstreamer1-plugins-bad-freeworld`, `gstreamer1-plugins-ugly`, `gstreamer1-plugin-libav`, `pipewire-gstreamer`).
- Out-of-the-box image/thumbnail loaders and archive support: `HEIF/HEIC` (`libheif-freeworld`, `heif-pixbuf-loader`), `WebP` (`webp-pixbuf-loader`), `ffmpegthumbnailer`, `unrar`, and `p7zip` / `p7zip-plugins` .

## Conclusion

**Sadeem 45** is not just another Linux distribution. It is an **integrated system** that combines:
- **Durability**: an atomic, unbreakable system with automatic updates and no reinstallation
- **Identity**: a distinctive visual identity and full Arabic support in every detail
- **Readiness**: native apps for work and creativity, a local AI manager, and driver and container tools
- **Privacy**: no telemetry, and everything runs locally

Whether you are an Arabic user looking for a distribution that understands your language, a developer wanting a ready atomic system, or a content creator needing integrated editing and screen capture tools, **Sadeem 45** offers all of that from the first boot.

## Quick Links

[GitHub Repository: saifdiv432/sadeem](https://github.com/saifdiv432/sadeem)

[Releases Page (direct download)](https://github.com/saifdiv432/sadeem/releases)

[Direct download of sadeem-45.iso (Hugging Face)](https://huggingface.co/saifdiv432/sadeem)

[DESIGN.md (design details)](https://github.com/saifdiv432/sadeem/blob/main/DESIGN.md)

Published in Linux Distributions
