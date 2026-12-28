---
layout: post
title: >-
  GNUTUX OS: An Atomic System with an Arabic Identity, Promising to Redefine the
  Linux Experience
category: gnulinux
author: GNUTUX
excerpt: >-
  GNUTUX OS is not just another Linux distribution. It is an atomic system built
  on Fedora Kinoite with a full Arabic identity in black and gold, aiming to
  deliver a ready-to-use experience for work, study, and gaming from the very
  first moment, with automatic updates that require no reinstallation.
image: gnutuxos-gnutux-en.png
tags:
  - GNUTUX OS
  - Fedora Kinoite
  - KDE Plasma
  - Atomic System
  - Linux Distributions
  - Arabic Identity
also_in:
  - gnutux-projects
date: 2026-12-28T09:13:00.000Z
lang: en
slug: gnutux-os-atomic-arabic-distro
---

## An Atomic System... But with a Different Identity

In the world of Linux distributions, there are dozens of options. But **GNUTUX OS** comes with a different idea: an **atomic** system that cannot break, built on **Fedora Kinoite 45** and the **KDE Plasma** desktop, yet with a full Arabic identity in black and gold .

The current stable release is named **"Salé 26.12.27"**, and it is available in three editions: Lite, Standard, and Pro .

## Why "Atomic"? What Is the Difference?

An atomic system means the entire system is one complete image. You cannot modify parts of it arbitrarily. And if a problem occurs after an update, you can return to the previous version directly from the boot menu .

This model, inspired by Fedora Silverblue and Kinoite, offers a fundamental advantage: **the system does not break**. Updates are applied as a complete new image, and if something fails, rolling back is simple.

## Updates: No New ISO Files

One of the most prominent features of GNUTUX OS is the **GNUTUX Updater**. Every update and every new release is downloaded in the background without the need for a new installation file. You receive a notification when the update is ready, and it is applied at the next restart with no installation screen and no waiting .

From the "GNUTUX Updater" you can see the download size and what is new, choose the stable or beta channel, and return to the previous system with one click.

## Arabic Identity: Not Just a Translation

Many distributions offer "Arabic support," but GNUTUX OS goes further. The Arabic identity here is **integrated into everything**:

- **Boot menu, boot splash, and login screen** in black and gold
- **Arabic keyboard** ready alongside yours (Alt+Shift)
- **Default Arabic font** is Markazi Text, with Cairo, Tajawal, and Almarai included in the system
- **Numerals** 0123456789 by default in the Arabic interface

This is not just a font or interface language change. It is an integrated design that gives the Arabic user a natural experience from the very first moment .

## Three Editions... and Endless Options

GNUTUX OS comes in three editions, each suited to a different use :

### GNUTUX OS Lite
The smallest (3.4 GB). It includes the base, identity, welcome screen, all media formats, **GT-STACER**, **GT-SALAT**, **GMD**, and the GNUTUX Store. Everything else is one click away from the welcome screen: the Essentials bundle (ONLYOFFICE, VLC, Okular, Bottles), and the production, gaming, and Wine bundles.

### GNUTUX OS Standard
For work, study, and everyday use (6.8 GB). It includes Android apps with F-Droid, Windows programs through Bottles, and extra bundles installed with one click.

### GNUTUX OS Pro
Standard plus **native Wine 11**, **Proton**, **Steam**, **Lutris**, and **Heroic**, and the production apps **Kdenlive**, **OBS**, **Audacity**, **GIMP**, and **Inkscape** (7.6 GB).

And most importantly: **switching between editions takes one click** from the "Editions" page of the welcome screen, without reinstalling, and your files and settings stay as they are .

## Gaming and Windows Programs: Ready

GNUTUX OS does not forget gamers. The Pro edition comes with **Wine 11**, **DXVK**, **Steam**, **Proton**, **Lutris**, and **Heroic**, plus **ntsync**, **GameMode**, **MangoHud**, and **Gamescope** with ready-made settings .

And Android apps? **Waydroid** sets itself up automatically on first boot, with the **F-Droid** store .

## Hardware and Drivers: A Smart Tool

The "Hardware and Drivers" tool shows every part of your computer and its driver (free or proprietary), and installs the right **NVIDIA** driver for your card with one click. After login, the system checks the hardware: when a part needs a driver or firmware, it notifies you and suggests the solution .

For NVIDIA cards: Standard and Pro each have an image with the proprietary driver for RTX 20, GTX 16, and newer, and one with driver 580 for GTX 900 and GTX 10.

## Built-in GNUTUX Apps

From the GNUTUX projects integrated into the system :

- **GT-STACER** · System monitoring and cleaning
- **GT-SALAT** · Prayer times and remembrances
- **GMD** · Media downloading and conversion
- **Mishkat Child** · Children's education
- **GT-IpNet** · Network control
- **GT-MARKDAWIN** · Markdown editor

Along with selected independent apps: **ArtCraft Launcher**, **Gear Lever**, **Rumman (Sadeem)** for file conversion and compression, and **Sadeem Atomic Tools** for installing .rpm and .deb packages in a container.

## Installation: Multiple Methods

### Direct Download
- **Lite** (3.4 GB): from SourceForge or GitHub in parts
- **Standard** (6.8 GB): from SourceForge or GitHub in parts
- **Pro** (7.6 GB): from SourceForge or GitHub in parts

### One Command
On Linux:
```bash
curl -fsSL https://salehgnutux.github.io/GNUTUX-OS/get-iso.sh | sh
```

### Switching from an Installed Fedora Atomic System
If you use Fedora Kinoite or Silverblue, you can switch directly:
```bash
rpm-ostree rebase ostree-unverified-registry:ghcr.io/salehgnutux/gnutux-os:latest
systemctl reboot
```
Then after the first boot:
```bash
rpm-ostree rebase ostree-image-signed:docker://ghcr.io/salehgnutux/gnutux-os:latest
systemctl reboot
```

## Requirements

- 64-bit processor
- 8 GB of RAM (4 GB minimum)
- At least 64 GB of disk space
- UEFI boot (Secure Boot supported) or legacy BIOS 

## Conclusion

GNUTUX OS is not just another distribution. It is a serious attempt to build an **atomic** system with a genuine Arabic identity, combining the stability of Fedora Kinoite with the flexibility of KDE Plasma, and delivering a ready-to-use experience for work, study, and gaming from the very first moment. Automatic updates without reinstallation, one-click switching between editions, and an Arabic identity integrated into every detail — these are not small features, but a different vision of what a Linux system can be for the Arabic user.

## Quick Links

[Official Website: gnutux-os.sourceforge.io](https://gnutux-os.sourceforge.io)

[Project Page: salehgnutux.github.io/GNUTUX-OS](https://salehgnutux.github.io/GNUTUX-OS/)

[GitHub Repository: SalehGNUTUX/GNUTUX-OS](https://github.com/SalehGNUTUX/GNUTUX-OS)

[GNUTUX Store](https://salehgnutux.github.io/GNUTUX-STORE/)

Published in Tech News – Linux Distributions
