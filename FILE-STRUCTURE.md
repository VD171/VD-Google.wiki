**Languages:** English | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** English · [العربية](FILE-STRUCTURE) · [Čeština](FILE-STRUCTURE) · [Deutsch](FILE-STRUCTURE) · [Español](FILE-STRUCTURE) · [فارسی](FILE-STRUCTURE) · [Français](FILE-STRUCTURE) · [हिन्दी](FILE-STRUCTURE) · [Bahasa Indonesia](FILE-STRUCTURE) · [Italiano](FILE-STRUCTURE) · [日本語](FILE-STRUCTURE) · [한국어](FILE-STRUCTURE) · [Nederlands](FILE-STRUCTURE) · [Polski](FILE-STRUCTURE) · [Português](FILE-STRUCTURE) · [Русский](FILE-STRUCTURE) · [Svenska](FILE-STRUCTURE) · [ไทย](FILE-STRUCTURE) · [Türkçe](FILE-STRUCTURE) · [Українська](FILE-STRUCTURE) · [Tiếng Việt](FILE-STRUCTURE) · [中文](FILE-STRUCTURE)

---

# File structure

How the VD Google repository is laid out, so you can find your way around the source.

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

## Where things live

- **The readers**, what VD Google reads and how it reads it, live only in
  `VDGoogle/app/src/main/java/ru/vd171/vdgoogle/data/` (the app) and
  `VDGoogle/webui/webroot/scripts.js` (the WebUI). The two mirror each other exactly.
- **The strings** are the single source of every label, in 21 languages: the app under
  `res/values*/strings.xml`, the WebUI under `webroot/lang/`. A label is never written
  twice.
- **The documentation** lives in `docs/`. It is the source of truth for the project
  wiki, the wiki is generated from it (see `tools/` and `.github/scripts/gen_wiki.sh`).
- **The bundled tool** (`sqlite3`) lives in `assets/bin/` for the app and `bin/` for the
  module, and is documented in [Bundled binaries](BINARIES).

## Build output

Release builds produce the APK and the WebUI ZIP. Build artifacts are not committed.
See the readme for how to build.

## Runtime state

On the device, the WebUI module keeps its state under `/data/adb/vdgoogle/`:

- `scratch/`: short-lived copies of a database, taken aside so a query never touches the
  live file. Each read deletes its own copies, and any leftover from an interrupted run is
  cleared the next time the WebUI opens. Nothing here is kept.
- `actions.jsonl`: the local log of state-changing actions (the Google Wallet cache
  clear), one JSON line each, capped to the last 200 entries. It never leaves the device.

The app keeps the same short-lived scratch copies in its own private cache instead, and
writes its action log inside its own private files directory.

<!-- doc-footer -->

---

> _This documentation was generated with Claude (Anthropic) and is maintained by VD171. Corrections and improvements are welcome, see [CONTRIBUTING.md](CONTRIBUTING)._
