**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | فارسی | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](fa-SECURITY) · [العربية](fa-SECURITY) · [Čeština](fa-SECURITY) · [Deutsch](fa-SECURITY) · [Español](fa-SECURITY) · فارسی · [Français](fa-SECURITY) · [हिन्दी](fa-SECURITY) · [Bahasa Indonesia](fa-SECURITY) · [Italiano](fa-SECURITY) · [日本語](fa-SECURITY) · [한국어](fa-SECURITY) · [Nederlands](fa-SECURITY) · [Polski](fa-SECURITY) · [Português](fa-SECURITY) · [Русский](fa-SECURITY) · [Svenska](fa-SECURITY) · [ไทย](fa-SECURITY) · [Türkçe](fa-SECURITY) · [Українська](fa-SECURITY) · [Tiếng Việt](fa-SECURITY) · [中文](fa-SECURITY)

---

# سیاست امنیتی

VD Google یک ابزار حریم خصوصی است. به‌صورت root اجرا می‌شود و وضعیت حساس را می‌خواند، پس گزارش‌های امنیتی جدی گرفته می‌شوند.

## گزارش یک آسیب‌پذیری

لطفاً مسائل امنیتی را **به‌صورت خصوصی** گزارش دهید، نه در یک issue عمومی:

- به **vd.priv8@pm.me** ایمیل بزنید.
- مشکل، نسخهٔ متأثر، و نحوهٔ بازتولید آن را شرح دهید.
- اگر به افشای داده مربوط است، دستهٔ مشکل را شرح دهید؛ لازم نیست یک اکسپلویتِ کارآمد پیوست کنید.

هرچه زودتر پاسخی دریافت خواهید کرد. لطفاً پیش از هر افشای عمومی، بازهٔ زمانیِ معقولی برای رفع مشکل در نظر بگیرید.

## چه چیزی مسئلهٔ امنیتی به‌شمار می‌آید

به‌دلیل آنچه VD Google قول می‌دهد، موارد زیر به‌ویژه مهم‌اند:

- هر چیزی که باعث شود اپلیکیشن به شبکه برسد، یا هر داده‌ای را از دستگاه بیرون بفرستد.
- هر چیزی که باعث شود داده‌های شخصی به یک **خروجی** نشت کند (یک شمارهٔ تلفن، اعتبارنامه، محتوای پیام، نام مخاطب، یا یک اثرانگشتِ مختص به یک هویت).
- هر چیزی که به تنها کنشِ پاک‌سازی اجازه دهد وضعیت را بدون تأیید یا بدون ثبت‌شدن تغییر دهد.

## چه چیزی مسئلهٔ امنیتی نیست

- یک خوانش که «نادرست» به‌نظر می‌رسد اما حقیقتِ صادقانه است (برای نمونه، خطوط RCS سمتِ اپراتور که خیر می‌خوانند در حالی که RCS روی backend گوگل اجرا می‌شود). به [راهنمای کاربر](fa-USER-GUIDE) مراجعه کنید.
- نبودِ یک حکم Play Integrity. آن حکم روی دستگاه نیست و VD Google آن را از خود نمی‌سازد.

## نسخه‌های پشتیبانی‌شده

تنها آخرین نسخهٔ منتشرشده پشتیبانی می‌شود. لطفاً پیش از گزارش، مشکل را روی آخرین ساخت بازتولید کنید.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
