**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | Українська | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](uk-SECURITY) · [العربية](uk-SECURITY) · [Čeština](uk-SECURITY) · [Deutsch](uk-SECURITY) · [Español](uk-SECURITY) · [فارسی](uk-SECURITY) · [Français](uk-SECURITY) · [हिन्दी](uk-SECURITY) · [Bahasa Indonesia](uk-SECURITY) · [Italiano](uk-SECURITY) · [日本語](uk-SECURITY) · [한국어](uk-SECURITY) · [Nederlands](uk-SECURITY) · [Polski](uk-SECURITY) · [Português](uk-SECURITY) · [Русский](uk-SECURITY) · [Svenska](uk-SECURITY) · [ไทย](uk-SECURITY) · [Türkçe](uk-SECURITY) · Українська · [Tiếng Việt](uk-SECURITY) · [中文](uk-SECURITY)

---

# Політика безпеки

VD Google: інструмент приватності. Він працює як root і читає чутливий стан, тож повідомлення
про безпеку сприймаються серйозно.

## Повідомлення про вразливість

Будь ласка, повідомляйте про проблеми безпеки **приватно**, не в публічному issue:

- Напишіть на **vd.priv8@pm.me**.
- Опишіть проблему, уражену версію та як її відтворити.
- Якщо вона стосується розкриття даних, опишіть клас проблеми, вам не потрібно додавати робочий
  експлойт.

Ви отримаєте відповідь якомога швидше. Будь ласка, дайте розумний проміжок часу на виправлення
проблеми перед будь-яким публічним розкриттям.

## Що вважається проблемою безпеки

Через те, що VD Google обіцяє, ці є особливо важливими:

- Будь-що, що змусило б застосунок звернутися до мережі або надіслати будь-які дані з пристрою.
- Будь-що, що просочило б персональні дані в **експорт** (номер телефону, облікові дані, вміст
  повідомлення, ім'я контакту або відбиток на окрему особистість).
- Будь-що, що дозволяє одній санітизуючій дії змінювати стан без підтвердження або без
  занесення в журнал.

## Що не є проблемою безпеки

- Читання, яке виглядає "неправильним", але є чесною правдою (наприклад, рядки RCS з боку
  оператора читаються як Ні, тоді як RCS працює на бекенді Google). Дивіться
  [посібник користувача](uk-USER-GUIDE).
- Відсутність вердикту Play Integrity. Цей вердикт не знаходиться на пристрої, і VD Google не
  буде його вигадувати.

## Підтримувані версії

Підтримується лише остання випущена версія. Будь ласка, відтворіть на найновішій збірці перед
повідомленням.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
