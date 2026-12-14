**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | فارسی | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](fa-CONTRIBUTING) · [العربية](fa-CONTRIBUTING) · [Čeština](fa-CONTRIBUTING) · [Deutsch](fa-CONTRIBUTING) · [Español](fa-CONTRIBUTING) · فارسی · [Français](fa-CONTRIBUTING) · [हिन्दी](fa-CONTRIBUTING) · [Bahasa Indonesia](fa-CONTRIBUTING) · [Italiano](fa-CONTRIBUTING) · [日本語](fa-CONTRIBUTING) · [한국어](fa-CONTRIBUTING) · [Nederlands](fa-CONTRIBUTING) · [Polski](fa-CONTRIBUTING) · [Português](fa-CONTRIBUTING) · [Русский](fa-CONTRIBUTING) · [Svenska](fa-CONTRIBUTING) · [ไทย](fa-CONTRIBUTING) · [Türkçe](fa-CONTRIBUTING) · [Українська](fa-CONTRIBUTING) · [Tiếng Việt](fa-CONTRIBUTING) · [中文](fa-CONTRIBUTING)

---

# مشارکت

از علاقه‌ای که به VD Google دارید سپاسگزاریم. مشارکت‌ها خوشامد است: ترجمه‌ها، گزارش‌های اشکال، مستندات و کد.

## قواعد پایه

- **VD Google حقیقت را می‌خواند و هرگز چیزی را جعل نمی‌کند.** مشارکت‌ها باید این را حفظ کنند. یک منفیِ واقعی منفی می‌ماند؛ یک حافظهٔ نهانِ کهنه به‌عنوان نهان‌شده برچسب می‌خورد؛ یک مقدار غایب نامشخص است. یک خوانش را برای زیباتر به‌نظر رساندن نرم نکنید.
- **حریم خصوصی مطلق است.** اپلیکیشن هیچ مجوزی اعلام نمی‌کند و WebUI با هیچ مبدأ راه‌دوری تماس نمی‌گیرد. هرگز مجوزی، فراخوان شبکه‌ای، یا هر چیزی را که داده را از دستگاه بیرون بفرستد اضافه نکنید.
- **اپلیکیشن و WebUI یکسان‌اند.** هر تغییر در آنچه نشان داده می‌شود، یا در گزارش صادرشده، باید در هر دو، با همان واژگان، اعمال شود. آن‌ها هرگز نباید از هم فاصله بگیرند.
- **برچسب‌ها یک بار زندگی می‌کنند، در ۲۱ زبان.** هر رشتهٔ روبه‌کاربر برای اپلیکیشن (`res/values*/strings.xml`) و WebUI (`webroot/lang/`) تعریف می‌شود. اگر برچسبی اضافه یا تغییر دادید، همهٔ زبان‌ها را به‌روز کنید.

## ترجمه‌ها

ترجمه‌ها آسان‌ترین و ارزشمندترین مشارکت‌اند. فایل readme برای هر زبان (`README.<lang>.md`)، رشته‌های اپلیکیشن و WebUI برای هر زبان، و این مستندات زیر `docs/<lang>/` ترجمه می‌شوند. اصطلاحات را درون یک زبان یکدست نگه دارید، لحن موجود را رعایت کنید، و هرگز یک اصطلاح فنی را که از آن مطمئن نیستید ماشینی ترجمه نکنید.

## گزارش یک اشکال

یک issue با مدل دستگاه، نسخهٔ اندروید، و، اگر دربارهٔ یک خوانش است، یک **خروجی** باز کنید (خروجی هیچ دادهٔ شخصی ندارد). بخش تشخیصِ خروجی دقیقاً برای همین ساخته شده است.

## کد

- در حالت release بسازید، هرگز debug. روی یک دستگاه واقعیِ روت‌شده آزمایش کنید.
- توضیحات را از کد بیرون نگه دارید؛ نام‌ها نیت را توضیح می‌دهند. تنها سرآیند، بنر مجوز در بالای هر فایل منبع است.
- سبک موجود را رعایت کنید و تغییرها را متمرکز نگه دارید.

## مجوز

با مشارکت می‌پذیرید که مشارکت شما تحت **GNU AGPL-3.0-or-later** پروژه منتشر می‌شود.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
