**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | Nederlands | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](nl-SECURITY) · [العربية](nl-SECURITY) · [Čeština](nl-SECURITY) · [Deutsch](nl-SECURITY) · [Español](nl-SECURITY) · [فارسی](nl-SECURITY) · [Français](nl-SECURITY) · [हिन्दी](nl-SECURITY) · [Bahasa Indonesia](nl-SECURITY) · [Italiano](nl-SECURITY) · [日本語](nl-SECURITY) · [한국어](nl-SECURITY) · Nederlands · [Polski](nl-SECURITY) · [Português](nl-SECURITY) · [Русский](nl-SECURITY) · [Svenska](nl-SECURITY) · [ไทย](nl-SECURITY) · [Türkçe](nl-SECURITY) · [Українська](nl-SECURITY) · [Tiếng Việt](nl-SECURITY) · [中文](nl-SECURITY)

---

# Beveiligingsbeleid

VD Google is een privacytool. Ze draait als root en leest gevoelige status, dus
beveiligingsmeldingen worden serieus genomen.

## Een kwetsbaarheid melden

Meld beveiligingsproblemen alsjeblieft **privaat**, niet in een openbare issue:

- E-mail **vd.priv8@pm.me**.
- Beschrijf het probleem, de getroffen versie, en hoe je het reproduceert.
- Als het om gegevensblootstelling gaat, beschrijf de klasse van het probleem, je hoeft geen
  werkende exploit mee te sturen.

Je krijgt zo snel mogelijk een reactie. Geef alsjeblieft een redelijk venster om het
probleem op te lossen voordat er iets openbaar wordt gemaakt.

## Wat telt als een beveiligingsprobleem

Vanwege wat VD Google belooft, zijn deze bijzonder belangrijk:

- Alles wat de app het netwerk zou laten bereiken, of enige gegevens van het toestel zou
  laten versturen.
- Alles wat persoonlijke gegevens zou laten lekken in een **export** (een telefoonnummer,
  inloggegevens, berichtinhoud, contactnaam, of een per-identiteit-vingerafdruk).
- Alles wat de enige opschonende actie de status laat wijzigen zonder bevestiging of zonder
  gelogd te worden.

## Wat geen beveiligingsprobleem is

- Een aflezing die er "verkeerd" uitziet maar de eerlijke waarheid is (bijvoorbeeld
  provider-zijde RCS-regels die No lezen terwijl RCS op Googles backend draait). Zie de
  [gebruikershandleiding](nl-USER-GUIDE).
- De afwezigheid van een Play Integrity-oordeel. Dat oordeel staat niet op het toestel en VD
  Google zal het niet verzinnen.

## Ondersteunde versies

Alleen de laatst uitgebrachte versie wordt ondersteund. Reproduceer alsjeblieft op de
nieuwste build voordat je meldt.

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VD171. Correcties en verbeteringen zijn welkom, zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
