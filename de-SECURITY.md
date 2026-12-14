**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | Deutsch | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](de-SECURITY) · [العربية](de-SECURITY) · [Čeština](de-SECURITY) · Deutsch · [Español](de-SECURITY) · [فارسی](de-SECURITY) · [Français](de-SECURITY) · [हिन्दी](de-SECURITY) · [Bahasa Indonesia](de-SECURITY) · [Italiano](de-SECURITY) · [日本語](de-SECURITY) · [한국어](de-SECURITY) · [Nederlands](de-SECURITY) · [Polski](de-SECURITY) · [Português](de-SECURITY) · [Русский](de-SECURITY) · [Svenska](de-SECURITY) · [ไทย](de-SECURITY) · [Türkçe](de-SECURITY) · [Українська](de-SECURITY) · [Tiếng Việt](de-SECURITY) · [中文](de-SECURITY)

---

# Sicherheitsrichtlinie

VD Google ist ein Datenschutzwerkzeug. Es läuft als Root und liest sensiblen Zustand, daher werden
Sicherheitsmeldungen ernst genommen.

## Eine Schwachstelle melden

Bitte melde Sicherheitsprobleme **privat**, nicht in einem öffentlichen Issue:

- E-Mail an **vd.priv8@pm.me**.
- Beschreibe das Problem, die betroffene Version und wie man es reproduziert.
- Wenn es um eine Datenoffenlegung geht, beschreibe die Problemklasse, du musst keinen funktionierenden
  Exploit anhängen.

Du erhältst so schnell wie möglich eine Antwort. Bitte gib ein angemessenes Zeitfenster, um das
Problem zu beheben, bevor eine öffentliche Offenlegung erfolgt.

## Was als Sicherheitsproblem zählt

Wegen dem, was VD Google verspricht, sind diese besonders wichtig:

- Alles, was die App dazu bringen würde, das Netzwerk zu erreichen oder irgendwelche Daten vom Gerät
  zu senden.
- Alles, was persönliche Daten in einen **Export** durchsickern ließe (eine Telefonnummer,
  Anmeldedaten, Nachrichteninhalte, einen Kontaktnamen oder einen pro-Identität-Fingerabdruck).
- Alles, was die eine bereinigende Aktion den Zustand ändern lässt, ohne Bestätigung oder ohne
  protokolliert zu werden.

## Was kein Sicherheitsproblem ist

- Eine Lesung, die "falsch" aussieht, aber die ehrliche Wahrheit ist (zum Beispiel
  mobilfunkanbieterseitige RCS-Zeilen, die Nein anzeigen, während RCS über Googles Backend läuft).
  Siehe die [Bedienungsanleitung](de-USER-GUIDE).
- Das Fehlen eines Play-Integrity-Urteils. Dieses Urteil liegt nicht auf dem Gerät, und VD Google
  wird es nicht erfinden.

## Unterstützte Versionen

Nur die zuletzt veröffentlichte Version wird unterstützt. Bitte reproduziere auf dem neuesten Build,
bevor du meldest.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen, siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
