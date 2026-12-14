**Languages:** [English](FILE-STRUCTURE) | العربية | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](ar-FILE-STRUCTURE) · العربية · [Čeština](ar-FILE-STRUCTURE) · [Deutsch](ar-FILE-STRUCTURE) · [Español](ar-FILE-STRUCTURE) · [فارسی](ar-FILE-STRUCTURE) · [Français](ar-FILE-STRUCTURE) · [हिन्दी](ar-FILE-STRUCTURE) · [Bahasa Indonesia](ar-FILE-STRUCTURE) · [Italiano](ar-FILE-STRUCTURE) · [日本語](ar-FILE-STRUCTURE) · [한국어](ar-FILE-STRUCTURE) · [Nederlands](ar-FILE-STRUCTURE) · [Polski](ar-FILE-STRUCTURE) · [Português](ar-FILE-STRUCTURE) · [Русский](ar-FILE-STRUCTURE) · [Svenska](ar-FILE-STRUCTURE) · [ไทย](ar-FILE-STRUCTURE) · [Türkçe](ar-FILE-STRUCTURE) · [Українська](ar-FILE-STRUCTURE) · [Tiếng Việt](ar-FILE-STRUCTURE) · [中文](ar-FILE-STRUCTURE)

---

# بنية الملفات

كيف يُنظَّم مستودع VD Google، كي تجد طريقك في الكود المصدري.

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

## أين يعيش كل شيء

- **القارئات**: ما يقرأه VD Google وكيف يقرأه، تعيش فقط في
  `VDGoogle/app/src/main/java/ru/vd171/vdgoogle/data/` (التطبيق) و
  `VDGoogle/webui/webroot/scripts.js` (WebUI). والاثنان يعكسان أحدهما الآخر تمامًا.
- **السلاسل النصية** هي المصدر الوحيد لكل عنوان، في 21 لغة: التطبيق تحت
  `res/values*/strings.xml`، وWebUI تحت `webroot/lang/`. ولا يُكتَب عنوان مرتين أبدًا.
- **التوثيق** يعيش في `docs/`. وهو مصدر الحقيقة لويكي المشروع؛ وتُولَّد الويكي منه (راجع
  `tools/` و`.github/scripts/gen_wiki.sh`).
- **الأداة المرفقة** (`sqlite3`) تعيش في `assets/bin/` للتطبيق و`bin/` للموديول، وهي
  موثّقة في [الثنائيات المرفقة](ar-BINARIES).

## مُخرَج البناء

تنتج عمليات بناء release ملف الـ APK وأرشيف ZIP الخاص بـ WebUI. ولا تُلتزَم (commit)
مخرجات البناء. راجع الـ readme لمعرفة كيفية البناء.

## الحالة في وقت التشغيل

على الجهاز، يحتفظ موديول WebUI بحالته تحت `/data/adb/vdgoogle/`:

- `scratch/`: نسخ قصيرة العمر من قاعدة بيانات، مأخوذة جانبًا كي لا يمسّ أي استعلام الملف
  الحيّ أبدًا. وتحذف كل قراءة نسخها الخاصة، ويُمسَح أي بقايا من تشغيل متوقّف في المرة
  التالية التي تُفتَح فيها WebUI. ولا يُحتفَظ هنا بأي شيء.
- `actions.jsonl`: السجل المحلي للإجراءات المغيّرة للحالة (مسح ذاكرة Google Wallet
  المؤقتة)، كلٌّ في سطر JSON واحد، محدودًا بآخر 200 مُدخَل. وهو لا يغادر الجهاز أبدًا.

أما التطبيق فيحتفظ بنسخ scratch القصيرة العمر نفسها في ذاكرته المؤقتة الخاصة بدلًا من ذلك،
ويكتب سجل إجراءاته داخل دليل ملفاته الخاص.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VD171. التصحيحات والتحسينات مرحّب بها؛ راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
