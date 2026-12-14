**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | Čeština | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](cs-SECURITY) · [العربية](cs-SECURITY) · Čeština · [Deutsch](cs-SECURITY) · [Español](cs-SECURITY) · [فارسی](cs-SECURITY) · [Français](cs-SECURITY) · [हिन्दी](cs-SECURITY) · [Bahasa Indonesia](cs-SECURITY) · [Italiano](cs-SECURITY) · [日本語](cs-SECURITY) · [한국어](cs-SECURITY) · [Nederlands](cs-SECURITY) · [Polski](cs-SECURITY) · [Português](cs-SECURITY) · [Русский](cs-SECURITY) · [Svenska](cs-SECURITY) · [ไทย](cs-SECURITY) · [Türkçe](cs-SECURITY) · [Українська](cs-SECURITY) · [Tiếng Việt](cs-SECURITY) · [中文](cs-SECURITY)

---

# Bezpečnostní zásady

VD Google je nástroj na ochranu soukromí. Běží jako root a čte citlivý stav, takže
bezpečnostní hlášení bereme vážně.

## Hlášení zranitelnosti

Bezpečnostní problémy prosím hlaste **soukromě**, ne ve veřejném issue:

- Pošlete e-mail na **vd.priv8@pm.me**.
- Popište problém, dotčenou verzi a jak jej reprodukovat.
- Pokud se týká vystavení dat, popište třídu problému, nemusíte přikládat funkční exploit.

Odpověď dostanete co nejdříve. Prosíme, dejte rozumné okno na opravu problému před
jakýmkoli veřejným zveřejněním.

## Co se počítá jako bezpečnostní problém

Vzhledem k tomu, co VD Google slibuje, jsou tyto obzvlášť důležité:

- Cokoli, co by způsobilo, že se aplikace dostane na síť nebo odešle jakákoli data mimo
  zařízení.
- Cokoli, co by do **exportu** prolilo osobní data (telefonní číslo, přihlašovací údaje,
  obsah zprávy, jméno kontaktu nebo otisk vázaný na konkrétní identitu).
- Cokoli, co umožní té jediné očišťovací akci změnit stav bez potvrzení nebo bez zalogování.

## Co není bezpečnostní problém

- Čtení, které vypadá "špatně", ale je upřímnou pravdou (například linky RCS na straně
  operátora hlásící Ne, zatímco RCS běží přes backend Google). Viz
  [uživatelská příručka](cs-USER-GUIDE).
- Nepřítomnost verdiktu Play Integrity. Ten verdikt na zařízení není a VD Google si jej
  nevymyslí.

## Podporované verze

Podporována je pouze nejnovější vydaná verze. Před nahlášením prosím reprodukujte na
nejnovějším sestavení.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
