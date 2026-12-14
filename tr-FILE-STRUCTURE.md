**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | Türkçe | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](tr-FILE-STRUCTURE) · [العربية](tr-FILE-STRUCTURE) · [Čeština](tr-FILE-STRUCTURE) · [Deutsch](tr-FILE-STRUCTURE) · [Español](tr-FILE-STRUCTURE) · [فارسی](tr-FILE-STRUCTURE) · [Français](tr-FILE-STRUCTURE) · [हिन्दी](tr-FILE-STRUCTURE) · [Bahasa Indonesia](tr-FILE-STRUCTURE) · [Italiano](tr-FILE-STRUCTURE) · [日本語](tr-FILE-STRUCTURE) · [한국어](tr-FILE-STRUCTURE) · [Nederlands](tr-FILE-STRUCTURE) · [Polski](tr-FILE-STRUCTURE) · [Português](tr-FILE-STRUCTURE) · [Русский](tr-FILE-STRUCTURE) · [Svenska](tr-FILE-STRUCTURE) · [ไทย](tr-FILE-STRUCTURE) · Türkçe · [Українська](tr-FILE-STRUCTURE) · [Tiếng Việt](tr-FILE-STRUCTURE) · [中文](tr-FILE-STRUCTURE)

---

# Dosya yapısı

VD Google deposunun (repository) nasıl düzenlendiği, böylece kaynak içinde yolunuzu
bulabilirsiniz.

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

## Her şeyin yeri

- **Okuyucular (readers)**: VD Google'ın ne okuduğu ve nasıl okuduğu, yalnızca
  `VDGoogle/app/src/main/java/ru/vd171/vdgoogle/data/` (uygulama) ve
  `VDGoogle/webui/webroot/scripts.js` (WebUI) içinde yaşar. İkisi birbirini tam olarak
  yansıtır.
- **Dizeler**, 21 dilde her etiketin tek kaynağıdır: uygulama `res/values*/strings.xml`
  altında, WebUI `webroot/lang/` altında. Bir etiket asla iki kez yazılmaz.
- **Belgeler**, `docs/` içinde yaşar. Proje wiki'sinin doğruluk kaynağıdır, wiki ondan
  üretilir (bkz. `tools/` ve `.github/scripts/gen_wiki.sh`).
- **Paket içindeki araç** (`sqlite3`), uygulama için `assets/bin/` ve modül için `bin/`
  içinde yaşar ve [Paket içindeki ikililer](tr-BINARIES) belgesinde belgelenmiştir.

## Derleme çıktısı

Release derlemeleri, APK'yi ve WebUI ZIP'ini üretir. Derleme yapıtları işlenmez (commit
edilmez). Nasıl derleneceği için benioku dosyasına bakın.

## Çalışma zamanı durumu

Cihazda, WebUI modülü durumunu `/data/adb/vdgoogle/` altında tutar:

- `scratch/`: bir veritabanının kısa ömürlü kopyaları, bir sorgunun canlı dosyaya asla
  dokunmaması için kenara alınır. Her okuma kendi kopyalarını siler ve kesintiye uğramış
  bir çalıştırmadan kalan her şey, WebUI bir sonraki açılışında temizlenir. Burada hiçbir
  şey saklanmaz.
- `actions.jsonl`: durumu değiştiren eylemlerin (Google Wallet önbellek temizleme) yerel
  günlüğü, her biri bir JSON satırı, son 200 girdiyle sınırlı. Cihazdan asla çıkmaz.

Uygulama ise aynı kısa ömürlü scratch kopyalarını kendi özel önbelleğinde tutar ve eylem
günlüğünü kendi özel dosyalar dizininin içine yazar.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
