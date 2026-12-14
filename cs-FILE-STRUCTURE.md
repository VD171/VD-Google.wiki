**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | Čeština | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](cs-FILE-STRUCTURE) · [العربية](cs-FILE-STRUCTURE) · Čeština · [Deutsch](cs-FILE-STRUCTURE) · [Español](cs-FILE-STRUCTURE) · [فارسی](cs-FILE-STRUCTURE) · [Français](cs-FILE-STRUCTURE) · [हिन्दी](cs-FILE-STRUCTURE) · [Bahasa Indonesia](cs-FILE-STRUCTURE) · [Italiano](cs-FILE-STRUCTURE) · [日本語](cs-FILE-STRUCTURE) · [한국어](cs-FILE-STRUCTURE) · [Nederlands](cs-FILE-STRUCTURE) · [Polski](cs-FILE-STRUCTURE) · [Português](cs-FILE-STRUCTURE) · [Русский](cs-FILE-STRUCTURE) · [Svenska](cs-FILE-STRUCTURE) · [ไทย](cs-FILE-STRUCTURE) · [Türkçe](cs-FILE-STRUCTURE) · [Українська](cs-FILE-STRUCTURE) · [Tiếng Việt](cs-FILE-STRUCTURE) · [中文](cs-FILE-STRUCTURE)

---

# Struktura souborů

Jak je rozvržené úložiště VD Google, abyste se ve zdrojovém kódu vyznali.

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

## Kde co žije

- **Čtečky**: co VD Google čte a jak to čte, žijí jen v
  `VDGoogle/app/src/main/java/ru/vd171/vdgoogle/data/` (aplikace) a
  `VDGoogle/webui/webroot/scripts.js` (WebUI). Obě se navzájem přesně zrcadlí.
- **Řetězce** jsou jediným zdrojem každého popisku, ve 21 jazycích: aplikace pod
  `res/values*/strings.xml`, WebUI pod `webroot/lang/`. Popisek se nikdy nepíše dvakrát.
- **Dokumentace** žije v `docs/`. Je zdrojem pravdy pro projektovou wiki, wiki se z ní
  generuje (viz `tools/` a `.github/scripts/gen_wiki.sh`).
- **Přibalený nástroj** (`sqlite3`) žije v `assets/bin/` pro aplikaci a v `bin/` pro
  modul a je zdokumentován v [Přibalené binárky](cs-BINARIES).

## Výstup sestavení

Release sestavení produkují APK a ZIP WebUI. Artefakty sestavení se necommitují. Jak
sestavovat, viz readme.

## Stav za běhu

Na zařízení si modul WebUI drží svůj stav pod `/data/adb/vdgoogle/`:

- `scratch/`: krátkodobé kopie databáze, vzaté stranou, aby se dotaz nikdy nedotkl živého
  souboru. Každé čtení své vlastní kopie smaže a jakýkoli zbytek z přerušeného běhu se
  vyčistí při příštím otevření WebUI. Nic se zde neuchovává.
- `actions.jsonl`: lokální log akcí měnících stav (vymazání mezipaměti Google Wallet),
  každá na jednom řádku JSON, omezeno na posledních 200 záznamů. Nikdy neopouští zařízení.

Aplikace si drží stejné krátkodobé scratch kopie místo toho ve své vlastní soukromé
mezipaměti a svůj log akcí zapisuje do svého vlastního soukromého adresáře souborů.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
