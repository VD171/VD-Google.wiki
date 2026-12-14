**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | Español | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](es-SECURITY) · [العربية](es-SECURITY) · [Čeština](es-SECURITY) · [Deutsch](es-SECURITY) · Español · [فارسی](es-SECURITY) · [Français](es-SECURITY) · [हिन्दी](es-SECURITY) · [Bahasa Indonesia](es-SECURITY) · [Italiano](es-SECURITY) · [日本語](es-SECURITY) · [한국어](es-SECURITY) · [Nederlands](es-SECURITY) · [Polski](es-SECURITY) · [Português](es-SECURITY) · [Русский](es-SECURITY) · [Svenska](es-SECURITY) · [ไทย](es-SECURITY) · [Türkçe](es-SECURITY) · [Українська](es-SECURITY) · [Tiếng Việt](es-SECURITY) · [中文](es-SECURITY)

---

# Política de seguridad

VD Google es una herramienta de privacidad. Se ejecuta como root y lee estado sensible, así que los
informes de seguridad se toman en serio.

## Reportar una vulnerabilidad

Por favor reporta los problemas de seguridad **en privado**, no en una incidencia pública:

- Envía un correo a **vd.priv8@pm.me**.
- Describe el problema, la versión afectada y cómo reproducirlo.
- Si se trata de una exposición de datos, describe la clase de problema, no necesitas adjuntar un
  exploit funcional.

Recibirás una respuesta tan pronto como sea posible. Por favor concede un plazo razonable para
corregir el problema antes de cualquier divulgación pública.

## Qué cuenta como un problema de seguridad

Debido a lo que promete VD Google, estos son especialmente importantes:

- Cualquier cosa que hiciera que la app alcanzara la red, o enviara algún dato fuera del dispositivo.
- Cualquier cosa que filtrara datos personales a una **exportación** (un número de teléfono, una
  credencial, el contenido de un mensaje, el nombre de un contacto o una huella por identidad).
- Cualquier cosa que permitiera que la única acción de saneamiento cambie el estado sin confirmación
  o sin quedar registrada.

## Qué no es un problema de seguridad

- Una lectura que parece "incorrecta" pero es la verdad honesta (por ejemplo, líneas de RCS del lado
  de la operadora que leen No mientras RCS corre sobre el backend de Google). Consulta la [guía del
  usuario](es-USER-GUIDE).
- La ausencia de un veredicto de Play Integrity. Ese veredicto no está en el dispositivo y VD Google
  no lo inventará.

## Versiones compatibles

Solo se admite la última versión publicada. Por favor reproduce en la compilación más reciente antes
de reportar.

<!-- doc-footer -->

---

> _Esta documentación se generó con Claude (Anthropic) y la mantiene VD171. Las correcciones y mejoras son bienvenidas, consulta [CONTRIBUTING.md](es-CONTRIBUTING)._
