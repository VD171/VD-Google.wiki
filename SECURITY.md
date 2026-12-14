**Languages:** English | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

<!--
  ======================================================================
   VD GOOGLE  ::  your Google services, read on-device
   RCS, Google Wallet and Play Integrity attestations, read on-device via root.
   Security policy.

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

> **Languages:** English · [العربية](SECURITY) · [Čeština](SECURITY) · [Deutsch](SECURITY) · [Español](SECURITY) · [فارسی](SECURITY) · [Français](SECURITY) · [हिन्दी](SECURITY) · [Bahasa Indonesia](SECURITY) · [Italiano](SECURITY) · [日本語](SECURITY) · [한국어](SECURITY) · [Nederlands](SECURITY) · [Polski](SECURITY) · [Português](SECURITY) · [Русский](SECURITY) · [Svenska](SECURITY) · [ไทย](SECURITY) · [Türkçe](SECURITY) · [Українська](SECURITY) · [Tiếng Việt](SECURITY) · [中文](SECURITY)

---

# Security policy

VD Google is a privacy tool. It runs as root and reads sensitive state, so security
reports are taken seriously.

## Reporting a vulnerability

Please report security issues **privately**, not in a public issue:

- E-mail **vd.priv8@pm.me**.
- Describe the problem, the affected version, and how to reproduce it.
- If it concerns data exposure, describe the class of problem, you do not need to attach
  a working exploit.

You will get a response as soon as possible. Please give a reasonable window to fix the
issue before any public disclosure.

## What counts as a security issue

Because of what VD Google promises, these are especially important:

- Anything that would make the app reach the network, or send any data off the device.
- Anything that would leak personal data into an **export** (a phone number, credential,
  message content, contact name, or a per-identity fingerprint).
- Anything that lets the one sanitizing action change state without confirmation or
  without being logged.

## What is not a security issue

- A reading that looks "wrong" but is the honest truth (for example, carrier-side RCS
  lines reading No while RCS runs on Google's backend). See the
  [user guide](USER-GUIDE).
- The absence of a Play Integrity verdict. That verdict is not on the device and VD
  Google will not invent it.

## Supported versions

Only the latest released version is supported. Please reproduce on the latest build
before reporting.

<!-- doc-footer -->

---

> _This documentation was generated with Claude (Anthropic) and is maintained by VD171. Corrections and improvements are welcome, see [CONTRIBUTING.md](CONTRIBUTING)._
