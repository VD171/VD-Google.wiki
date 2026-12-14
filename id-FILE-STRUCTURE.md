**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | Bahasa Indonesia | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](id-FILE-STRUCTURE) · [العربية](id-FILE-STRUCTURE) · [Čeština](id-FILE-STRUCTURE) · [Deutsch](id-FILE-STRUCTURE) · [Español](id-FILE-STRUCTURE) · [فارسی](id-FILE-STRUCTURE) · [Français](id-FILE-STRUCTURE) · [हिन्दी](id-FILE-STRUCTURE) · Bahasa Indonesia · [Italiano](id-FILE-STRUCTURE) · [日本語](id-FILE-STRUCTURE) · [한국어](id-FILE-STRUCTURE) · [Nederlands](id-FILE-STRUCTURE) · [Polski](id-FILE-STRUCTURE) · [Português](id-FILE-STRUCTURE) · [Русский](id-FILE-STRUCTURE) · [Svenska](id-FILE-STRUCTURE) · [ไทย](id-FILE-STRUCTURE) · [Türkçe](id-FILE-STRUCTURE) · [Українська](id-FILE-STRUCTURE) · [Tiếng Việt](id-FILE-STRUCTURE) · [中文](id-FILE-STRUCTURE)

---

# Struktur berkas

Bagaimana repositori VD Google ditata, agar Anda bisa menemukan jalan di dalam sumber.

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

## Di mana segala sesuatu berada

- **Para pembaca (readers)**: apa yang dibaca VD Google dan bagaimana ia membacanya, hanya berada di `VDGoogle/app/src/main/java/ru/vd171/vdgoogle/data/` (aplikasi) dan `VDGoogle/webui/webroot/scripts.js` (WebUI). Keduanya saling mencerminkan dengan persis.
- **String** adalah satu-satunya sumber setiap label, dalam 21 bahasa: aplikasi di bawah `res/values*/strings.xml`, WebUI di bawah `webroot/lang/`. Sebuah label tidak pernah ditulis dua kali.
- **Dokumentasi** berada di `docs/`. Ia adalah sumber kebenaran untuk wiki proyek, wiki dihasilkan darinya (lihat `tools/` dan `.github/scripts/gen_wiki.sh`).
- **Alat yang disertakan** (`sqlite3`) berada di `assets/bin/` untuk aplikasi dan `bin/` untuk modul, dan didokumentasikan di [Biner yang disertakan](id-BINARIES).

## Keluaran build

Build release menghasilkan APK dan ZIP WebUI. Artefak build tidak di-commit. Lihat readme untuk cara membangun.

## Status runtime

Di perangkat, modul WebUI menyimpan statusnya di bawah `/data/adb/vdgoogle/`:

- `scratch/`: salinan berumur-pendek dari sebuah basis data, diambil ke samping agar sebuah kueri tidak pernah menyentuh berkas langsung. Setiap pembacaan menghapus salinannya sendiri, dan sisa apa pun dari proses yang terhenti akan dibersihkan pada kali berikutnya WebUI dibuka. Tidak ada yang disimpan di sini.
- `actions.jsonl`: log lokal tindakan yang mengubah status (penghapusan cache Google Wallet), masing-masing satu baris JSON, dibatasi hingga 200 entri terakhir. Ia tidak pernah meninggalkan perangkat.

Sebagai gantinya, aplikasi menyimpan salinan scratch berumur-pendek yang sama di cache privatnya sendiri, dan menulis log tindakannya di dalam direktori berkas privatnya sendiri.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
