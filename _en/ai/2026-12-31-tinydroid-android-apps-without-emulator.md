---
layout: post
title: >-
  Tinydroid: Run Android Apps on Your Computer in 50 MB of RAM... Without an
  Emulator
slug: tinydroid-android-apps-without-emulator
lang: en
category: ai
date: 2026-12-31T10:07:00.000Z
author: GNUTUX
excerpt: >-
  Tinydroid is not an Android emulator. It is a compatibility layer like Wine,
  but for Android apps: it runs Android 11 apps in one process, with no virtual
  machine, on Windows, Linux, and in the browser. The same app: 2,962 MB in
  Android Studio's emulator, 6 MB in Tinydroid.
image: tinydroid-gnutux-en.jpg
tags:
  - Tinydroid
  - Android
  - Rust
  - Emulator
  - Compatibility Layer
  - Windows
  - Linux
  - WebAssembly
  - Open Source
also_in:
  - tech-news
---

## Not an Emulator... a Compatibility Layer

In the world of running Android apps on a computer, we have grown used to **emulators**: programs that run a whole phone — a kernel, drivers, and hundreds of processes — and consume gigabytes of memory.

**Tinydroid** comes to break that rule. It is **not an emulator**. It is a **compatibility layer**, like **Wine**, but for Android apps. It runs **Android 11** apps in **one process**, with no virtual machine, on **Windows, Linux, and in the browser** .

And the numbers speak: the same app (Markor from F-Droid) on the same Android 11:
- **Android Studio's emulator**: 2,962 MB of RAM, 3.2 GB on disk
- **Tinydroid**: **6 MB** of RAM, **120 MB** on disk

## How It Fits into 50 MB

Emulators run a whole phone: a kernel, its drivers, some hundred processes. Tinydroid **leaves the phone away** and keeps what apps see of it :

- **One process**: the framework of AOSP 11 runs on its own virtual machine for DEX code with a JIT, next to the app.
- **ARM64 libraries** are translated to x86-64 while they run. There is no guest kernel: their system calls are answered by Tinydroid.
- **System services** (windows, text, OpenGL ES, video decoders) are written anew in **Rust** and **Java**, and take memory only when an app uses them.
- **Memory that nobody touches** is packed after a moment and unpacked when it is needed again.

## Download and Install

### Windows (64-bit, Windows 10 1803 or newer)
Download the ZIP from **Releases**, unpack it, run `tinydroid-v<version>.exe`, and drag an APK into the window .

**Note**: The program is **not signed**, so Windows may warn that the publisher is unknown, and Windows Defender may flag the download. You can read the source, build the program yourself, or have the file checked by a scanner of your choice .

### Linux (x86-64)
Unpack the `.tar.xz` archive, then:
```bash
./tinydroid --serve 8080 --net
```
And open `http://localhost:8080`. Versions after 0.11.5 also have a window: run `./tinydroid` and drag an APK into it .

### Browser
The same runtime works as **WebAssembly**, slower, and without a JIT .

## For Developers: It Works with Your Tools Like Any Other Device

```bash
adb connect localhost:5555
adb install app-debug.apk
adb logcat
```

**Android Studio**, **Gradle**, **Flutter**, and **React Native** find the device like any other. On Linux, start Tinydroid with `--adb` for that. `logcat`, `am instrument`, `run-as`, `forward`, and `reverse` work, and your app reaches the computer as `10.0.2.2`, as in the official emulator. Only a **debugger (JDWP)** is missing so far .

## One Device per Computer

Tinydroid is made for trying and developing apps, so it **cannot be used to run a farm of phones**. This is **part of the source code**, not a setting :

- A computer runs one Tinydroid. Starting it again shows the window that is already open.
- It runs on the computer itself. In a virtual machine, an emulator, or a container such as Docker it **does not start**.
- `adb` and scripts can tap, type, and read the views **only in apps that you are developing** (debuggable ones).
- **No replacement for Google's services**, no root, and it says honestly that it is Tinydroid. Apps that insist on a certified phone **will not run**.

## What Works?

Apps made with Android's own views, **Jetpack Compose**, **Flutter**, **React Native**, web pages inside, or **C and C++**. **OpenGL ES 3**, video in **H.264 and H.265**, sound, files, the clipboard, **split APKs**, and the network .

### 368 free apps from F-Droid were tried
- **152 work**
- **17 work, with limits**
- **179 start, but mostly want an account, a server, or a second device**
- **20 do not work**

### What is not there
- **Camera**
- **Bluetooth**
- **Google Play** and everything that needs it
- **32-bit libraries**
- Heavy 3D games **stutter** without a graphics card
- Web pages inside apps need **Chrome** or **Chromium** on the computer

## License: Free for Individuals... Paid for Companies

Tinydroid is under the **PolyForm Noncommercial License 1.0.0**, with one more permission for developers who work alone .

**Free**:
- Personal and other noncommercial use
- **Individual developers** who work alone may use Tinydroid to develop and test their own apps, also if those apps cost money or earn some
- Charities, schools, universities, public research, and the other organizations the license names

**A paid license is needed** if:
- A **company** uses Tinydroid, whether the app it works on is free or paid
- **Tinydroid becomes a part or a feature** of another product

For a paid license: `fadla@biome.id` .

## Privacy and Data

**Does it send anything?** Once a day the packages report how well Tinydroid ran, which apps crashed, and what kind of computer it runs on. The home screen says so before anything is sent, and you can **turn it off**. If you build Tinydroid yourself, it **sends nothing** .

## Important Warning: No Connection to Cryptocurrencies

Tinydroid is **not affiliated with any token, coin, or crypto community**. If anyone uses the name Tinydroid for one, **it is not us**. That includes the token on **Solana** .

## Conclusion

**Tinydroid** is not just another emulator. It is a **complete rethink** of how Android apps run on a computer. Instead of running a whole phone (a kernel, drivers, hundreds of processes), it offers a **compatibility layer** like Wine, keeping only what apps see .

The result: **6 MB** instead of **2,962 MB**. **120 MB** on disk instead of **3.2 GB**. **No virtualization needed**. And it runs on **Windows, Linux, and in the browser** .

But it is **experimental**: of 368 apps, 152 work, 17 with limits, 179 want an account or a server, and 20 do not work. And there is no camera, no Bluetooth, and no Google Play.

And most importantly: **one device per computer**, and **it cannot be used for botting or mass account creation**. These are not technical limits — they are **principles** built into the source code.

Whether you are a developer wanting to test an Android app quickly without a heavy emulator, or a user wanting to try an F-Droid app on your computer, **Tinydroid** offers that in just **50 MB**.

## Quick Links

[GitHub Repository: zhinea/tinydroid](https://github.com/zhinea/tinydroid)

[Official Website: tinydroid.biome.id](https://tinydroid.biome.id)

[Releases Page (direct download)](https://github.com/zhinea/tinydroid/releases)

[Architecture Document](https://github.com/zhinea/tinydroid/blob/main/docs/architecture.md)

[Contributing Guide](https://github.com/zhinea/tinydroid/blob/main/CONTRIBUTING.md)

Published in Artificial Intelligence
