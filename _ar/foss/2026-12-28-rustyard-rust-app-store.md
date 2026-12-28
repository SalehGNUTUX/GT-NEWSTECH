---
layout: post
title: 'Rustyard: متجر التطبيقات المفتوح الذي يجد لك بدائل Rust لكل برنامج تستخدمه'
category: foss
author: GNUTUX
excerpt: >-
  Rustyard هو متجر تطبيقات مفتوح المصدر ومدير حزم للبرامج المكتوبة بلغة Rust.
  اكتب اسم برنامج تستخدمه مثل VS Code أو grep أو TeamViewer، وسيعرض لك بدائله
  المكتوبة بـ Rust مثل Zed وripgrep وRustDesk، مع مدى توافقها وما لا تستطيع فعله
  بعد. التثبيت بنقرة واحدة على ويندوز وماك ولينكس.
image: rustyard-gnutux-ar.png
tags:
  - Rustyard
  - Rust
  - متجر تطبيقات
  - بدائل
  - مفتوح المصدر
  - MIT
  - MCP
  - API
also_in:
  - tech-news
date: 2026-12-28T09:56:00.000Z
lang: ar
slug: rustyard-rust-app-store
---

## "هناك بديل Rust لكل شيء"

في عالم البرمجيات، لغة **Rust** لم تعد مجرد لغة برمجة. لقد أصبحت **حركة**، مع أدوات تُعاد كتابتها بها لأنها أسرع وأكثر أماناً. لكن المشكلة كانت دائماً: **كيف تعثر على هذه البدائل؟**

**Rustyard** يجيب على هذا السؤال. إنه **متجر تطبيقات مفتوح المصدر** ومدير حزم للتطبيقات المكتوبة بلغة Rust. الفكرة بسيطة: اكتب اسم برنامج تستخدمه، وسيعرض لك بدائله المكتوبة بـ Rust، مع مدى توافقها وما لا تستطيع فعله بعد. والتثبيت بنقرة واحدة .

يضم المتجر حالياً **737 تطبيقاً مجانياً** مكتوباً بلغة Rust، لأنظمة **ويندوز وماك ولينكس** .

## كيف يعمل؟

### ابحث بما تستخدمه
اكتب `vscode` أو `grep` أو `postman`. كل نتيجة تقول ما إذا كانت **بديلاً مباشراً (drop-in)** أو **مشابهاً**، وما الذي لا تستطيع فعله بعد .

### تثبيت موثّق
كل تنزيل يُفحص مقابل **بصمة (checksum)**، ويُثبَّت في حساب المستخدم، ويُزال بشكل نظيف. كل إصدار يُختبر على ويندوز وماك ولينكس .

### "أكسدة" حاسوبك (Oxidize)
Rustyard يجد البرامج المثبتة على جهازك التي يمكن لتطبيق Rust أن يستبدلها، ويمكنه جعل `ls` يفتح `eza` بدلاً منه .

## أمثلة على البدائل

| البرنامج الأصلي | بديل Rust |
|---|---|
| VS Code | **Zed** |
| TeamViewer | **RustDesk** |
| pip | **uv** |
| LaTeX | **Typst** |
| tmux | **Zellij** |
| Vim | **Helix** |
| iTerm2 | **Alacritty** |
| ls | **eza** |

## لماذا Rustyard؟

### بحث بما تستخدمه
اكتب اسم برنامج، واحصل على بدائله مع تقييم دقيق لمدى التوافق .

### تثبيت موثّق
كل تنزيل يُفحص مقابل بصمة، ويُثبَّت في حساب المستخدم، ويُزال بشكل نظيف .

### "أكسدة" حاسوبك
اكتشف البرامج التي يمكن استبدالها بتطبيقات Rust، وطبّق الاستبدال بنقرة .

### برنامج أصلي واحد
**لا Electron، لا محرك متصفح**. الواجهة تُرسم على **GPU**، وسطر الأوامر يفعل كل ما يفعله التطبيق .

### خصوصية افتراضياً
**لا حساب، لا تتبعات (telemetry)، لا خدمة في الخلفية**. يعمل دون اتصال بالإنترنت .

### مفتوح للوكلاء (Agents)
خوادم **MCP** محلية وبعيدة، و**REST API**، والسجل كاملاً بصيغة **JSON** .

## التثبيت: طرق متعددة

### ويندوز
```powershell
irm https://rustyard.store/install.ps1 | iex
```
في PowerShell، دون صلاحيات مسؤول. أو عبر **Scoop**:
```bash
scoop bucket add rustyard https://github.com/rustyardorg/scoop-bucket
scoop install rustyard/rustyard
```

### ماك
```bash
brew install --cask rustyardorg/tap/rustyard
```

### لينكس (سطر الأوامر فقط)
```bash
curl -fsSL https://rustyard.store/install.sh | sh
```

### لينكس (حزم)
- **Debian/Ubuntu**: `sudo apt install ./rustyard_*.deb`
- **Fedora/openSUSE**: `sudo dnf install ./rustyard-*.rpm`
- **Arch Linux**: تنزيل tar.gz
- **Nix**: `nix profile install github:rustyardorg/rustyard`

### من المصدر
```bash
cargo install --git https://github.com/rustyardorg/rustyard --locked rustyard
```

## الاستخدام: كل شيء في الطرفية أيضاً

كل ما يفعله التطبيق يعمل في الطرفية، والنسخة الطرفية تحتوي على الجزء الطرفي فقط :

```bash
rustyard search vscode     # بدائل Rust لبرنامج
rustyard search --need gpu # فقط التطبيقات التي تدعم GPU
rustyard features          # ما يمكن البحث والمقارنة به
rustyard compare zed helix # مقارنة ميزة بميزة
rustyard install zed
rustyard update --all
rustyard oxidize           # البرامج على جهازك التي يمكن استبدالها
rustyard replace eza       # `ls` يفتح eza
rustyard uninstall zed
```

## نسخة سطر الأوامر فقط

للطرفيات والخوادم والحاويات، هناك **نسخة بدون نافذة**: نفس الأوامر، لكن مبنية بدون مكتبات GPU والعرض. على لينكس، إنها **بناء ثابت (static)**، لذا تعمل على أي توزيعة، بما في ذلك **Alpine** .

```bash
curl -fsSL https://rustyard.store/install.sh | sh
```

## البناء على Rustyard: بيانات مفتوحة

السجل (catalog) هو **بيانات مفتوحة**. **REST API** وملفات **JSON** على rustyard.store لا تحتاج مفتاحاً أو حساباً، وتسمح بأي أصل (origin). والـ API يرتب النتائج بنفس شيفرة البحث التي يستخدمها التطبيق .

### الوكلاء (Agents)
يمكن للوكلاء استخدام خادم **MCP** للقراءة فقط على الويب، أو `rustyard mcp` على جهازك لتثبيت التطبيقات بموافقتك .

### بعض ما يمكن بناؤه
- **إضافة متصفح** تقترح بديل Rust على موقع البرنامج الذي تشاهده
- **صفحة مقارنة** لتطبيقات Rust التي تؤدي نفس الوظيفة
- **وكيل** يلاحظ أداة قديمة في مشروع، يجد بديلها، ويعرض تثبيتها
- **توزيعة لينكس أو مشغّل** يقدم برامج Rust من نفس السجل

## المساهمة: أضف تطبيقاً

Rustyard ينمو من خلال الأشخاص الذين يضيفون تطبيقات إليه. إضافة تطبيق تستغرق **ملفاً من أربعة أسطر** في `registry/apps` و**طلب سحب (pull request)** .

إذا كنت تعرف تطبيق Rust يستحق أن يكون هنا ولا تستطيع إضافته بنفسك، اقترحه في **issue** .

## الفريق

Rustyard هو جهد جماعي من **Einar Holt** و**Mikkel Skretteberg** و**Oscar Westbye**، مهندسي ذكاء اصطناعي في **Wybe Robotics**. بدأوا المشروع معاً في **ديسمبر 2026** .

## الترخيص

**MIT**. انظر `LICENSE`.

شعار Rust في `crates/rustyard/assets/` هو © **مؤسسة Rust**، من `rust-lang/rust-artwork`، تحت **CC-BY 4.0**. Rustyard مشروع مستقل، غير تابع أو معتمد من مؤسسة Rust .

## خلاصة

**Rustyard** ليس مجرد متجر تطبيقات. إنه **جسر** بين عالم البرمجيات التقليدية وعالم Rust سريع التوسع. بدلاً من البحث اليدوي عن بدائل، يقدم لك Rustyard الإجابة بنقرة واحدة، مع تقييم صادق لمدى التوافق.

والأهم: **إنه مفتوح المصدر بالكامل (MIT)**، وبياناته مفتوحة، وواجهاته البرمجية (REST API، MCP) متاحة للجميع. هذا ليس مجرد متجر — إنه **بنية تحتية** لنظام بيئي كامل من تطبيقات Rust.

سواء كنت مطوراً يبحث عن بديل أسرع لـ VS Code (Zed)، أو مستخدماً يريد استبدال TeamViewer (RustDesk)، أو وكيل ذكاء اصطناعي يبحث عن أدوات لمشروع، فإن Rustyard يقدم لك طريقاً واضحاً.

## روابط سريعة

[الموقع الرسمي: rustyard.store](https://rustyard.store)

[المستودع على GitHub: rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)

[صفحة الإصدارات (تحميل مباشر)](https://github.com/rustyardorg/rustyard/releases)

[التوثيق: كيف يعمل Rustyard](https://rustyard.store/docs)

[إضافة تطبيق إلى السجل](https://rustyard.store/add)

نشر في البرمجيات الحرة والمفتوحة المصدر
