**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | فارسی | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

---

<!--
  ======================================================================
   VD GOOGLE  ::  your Google services, read on-device
   RCS, Google Wallet and Play Integrity attestations, read on-device via root.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: AGPL-3.0-or-later

   Free software under the GNU AGPL v3 or later. NETWORK COPYLEFT: run a
   modified version, even as a service, and you MUST offer its source.

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-Google
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Google.4803837/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](fa-FILE-STRUCTURE) · [العربية](fa-FILE-STRUCTURE) · [Čeština](fa-FILE-STRUCTURE) · [Deutsch](fa-FILE-STRUCTURE) · [Español](fa-FILE-STRUCTURE) · فارسی · [Français](fa-FILE-STRUCTURE) · [हिन्दी](fa-FILE-STRUCTURE) · [Bahasa Indonesia](fa-FILE-STRUCTURE) · [Italiano](fa-FILE-STRUCTURE) · [日本語](fa-FILE-STRUCTURE) · [한국어](fa-FILE-STRUCTURE) · [Nederlands](fa-FILE-STRUCTURE) · [Polski](fa-FILE-STRUCTURE) · [Português](fa-FILE-STRUCTURE) · [Русский](fa-FILE-STRUCTURE) · [Svenska](fa-FILE-STRUCTURE) · [ไทย](fa-FILE-STRUCTURE) · [Türkçe](fa-FILE-STRUCTURE) · [Українська](fa-FILE-STRUCTURE) · [Tiếng Việt](fa-FILE-STRUCTURE) · [中文](fa-FILE-STRUCTURE)

---

# ساختار فایل‌ها

چیدمان مخزن VD Google چگونه است، تا بتوانید در کد منبع راه خود را بیابید.

```
VD-Google/
├── README.md, README.<lang>.md       # the readme, in 21 languages
├── LICENSE                           # GNU AGPL-3.0-or-later
├── CHANGELOG.md                      # user-facing release notes
├── images/                           # screenshots used by the readme
├── docs/                             # this documentation (source of the wiki)
│   ├── USER-GUIDE.md, ARCHITECTURE.md, PRIVACY.md, BINARIES.md, FILE-STRUCTURE.md
│   └── <lang>/                       # the same docs in each language
├── tools/                            # maintenance scripts (wiki, docs nav)
├── .github/                          # CI and the wiki-sync workflow
│   ├── workflows/
│   └── scripts/gen_wiki.sh
└── VDGoogle/                         # the Gradle project
    ├── app/                          # the Android app
    │   └── src/main/
    │       ├── java/ru/vd171/vdgoogle/
    │       │   ├── data/             # the readers and their data models
    │       │   ├── ui/               # Compose screens and view model
    │       │   ├── root/             # the libsu RootService bridge
    │       │   └── util/             # export, formatting, action log
    │       ├── res/                  # layouts and the 21-language strings
    │       └── assets/bin/           # the bundled sqlite3 (see BINARIES.md)
    └── webui/                        # the WebUI module
        ├── module.prop, customize.sh, update.json
        ├── bin/                      # the bundled sqlite3, per ABI
        └── webroot/                  # the HTML/JS/CSS WebUI
            ├── index.html, scripts.js
            └── lang/                 # the 21-language strings for the WebUI
```

## هر چیز کجا زندگی می‌کند

- **خواننده‌ها**: آنچه VD Google می‌خواند و شیوهٔ خواندن آن، تنها در `VDGoogle/app/src/main/java/ru/vd171/vdgoogle/data/` (اپلیکیشن) و `VDGoogle/webui/webroot/scripts.js` (WebUI) زندگی می‌کنند. این دو دقیقاً آینهٔ یکدیگرند.
- **رشته‌ها** منبع یگانهٔ هر برچسب‌اند، در ۲۱ زبان: اپلیکیشن زیر `res/values*/strings.xml`، و WebUI زیر `webroot/lang/`. یک برچسب هرگز دو بار نوشته نمی‌شود.
- **مستندات** در `docs/` زندگی می‌کنند. این‌ها منبع حقیقتِ ویکی پروژه‌اند؛ ویکی از روی آن‌ها تولید می‌شود (به `tools/` و `.github/scripts/gen_wiki.sh` مراجعه کنید).
- **ابزار همراه** (`sqlite3`) برای اپلیکیشن در `assets/bin/` و برای ماژول در `bin/` زندگی می‌کند، و در [باینری‌های همراه](fa-BINARIES) مستند شده است.

## خروجی ساخت

ساخت‌های release فایل APK و ZIP مربوط به WebUI را تولید می‌کنند. فرآورده‌های ساخت در مخزن ثبت نمی‌شوند. برای نحوهٔ ساخت به readme مراجعه کنید.

## وضعیت زمان اجرا

روی دستگاه، ماژول WebUI وضعیت خود را زیر `/data/adb/vdgoogle/` نگه می‌دارد:

- `scratch/`: نسخه‌های زودگذری از یک پایگاه داده، که کنار گذاشته می‌شوند تا یک پرس‌وجو هرگز به فایل زنده دست نزند. هر خواندن نسخه‌های خودش را حذف می‌کند، و هر باقی‌مانده از یک اجرای قطع‌شده دفعهٔ بعد که WebUI باز می‌شود پاک می‌شود. هیچ‌چیز در اینجا نگه داشته نمی‌شود.
- `actions.jsonl`: گزارش محلیِ کنش‌های تغییردهندهٔ وضعیت (پاک کردن حافظهٔ نهانِ Google Wallet)، هر کدام یک خط JSON، محدود به ۲۰۰ ورودیِ آخر. هرگز دستگاه را ترک نمی‌کند.

اپلیکیشن همان نسخه‌های زودگذرِ scratch را در عوض در حافظهٔ نهانِ خصوصیِ خودش نگه می‌دارد، و گزارش کنش خود را درون پوشهٔ فایل‌های خصوصیِ خودش می‌نویسد.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
