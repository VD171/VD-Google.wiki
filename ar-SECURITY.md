**Languages:** [English](SECURITY) | العربية | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](ar-SECURITY) · العربية · [Čeština](ar-SECURITY) · [Deutsch](ar-SECURITY) · [Español](ar-SECURITY) · [فارسی](ar-SECURITY) · [Français](ar-SECURITY) · [हिन्दी](ar-SECURITY) · [Bahasa Indonesia](ar-SECURITY) · [Italiano](ar-SECURITY) · [日本語](ar-SECURITY) · [한국어](ar-SECURITY) · [Nederlands](ar-SECURITY) · [Polski](ar-SECURITY) · [Português](ar-SECURITY) · [Русский](ar-SECURITY) · [Svenska](ar-SECURITY) · [ไทย](ar-SECURITY) · [Türkçe](ar-SECURITY) · [Українська](ar-SECURITY) · [Tiếng Việt](ar-SECURITY) · [中文](ar-SECURITY)

---

# سياسة الأمان

VD Google أداة للخصوصية. يعمل بصلاحيات الـ root ويقرأ حالة حساسة، لذا تؤخذ بلاغات الأمان
على محمل الجد.

## الإبلاغ عن ثغرة

يُرجى الإبلاغ عن المشكلات الأمنية **بشكل خاص**، لا في issue علني:

- أرسل بريدًا إلكترونيًا إلى **vd.priv8@pm.me**.
- صِف المشكلة، والإصدار المتأثر، وكيفية إعادة إنتاجها.
- إذا كانت تتعلق بكشف بيانات، فصِف فئة المشكلة؛ ولست بحاجة إلى إرفاق استغلال عامل.

ستحصل على رد في أقرب وقت ممكن. ويُرجى إتاحة مهلة معقولة لإصلاح المشكلة قبل أي إفصاح علني.

## ما يُعدّ مشكلة أمنية

نظرًا لما يَعِد به VD Google، فإن هذه الأمور مهمة بوجه خاص:

- أي شيء يجعل التطبيق يصل إلى الشبكة، أو يرسل أي بيانات خارج الجهاز.
- أي شيء يُسرِّب بيانات شخصية إلى **تصدير** (رقم هاتف، أو بيانات اعتماد، أو محتوى رسالة، أو
  اسم جهة اتصال، أو بصمة مرتبطة بهوية معيّنة).
- أي شيء يتيح لإجراء التطهير الوحيد أن يغيّر الحالة دون تأكيد أو دون تسجيل.

## ما لا يُعدّ مشكلة أمنية

- قراءة تبدو "خاطئة" لكنها الحقيقة الصادقة (مثلًا خطوط RCS على جانب شركة الاتصالات تظهر
  "لا" بينما يعمل RCS عبر خلفية Google). راجع [دليل المستخدم](ar-USER-GUIDE).
- غياب حُكم Play Integrity. فذلك الحُكم ليس على الجهاز، ولن يختلقه VD Google.

## الإصدارات المدعومة

يُدعَم أحدث إصدار صادر فقط. يُرجى إعادة الإنتاج على أحدث بناء قبل الإبلاغ.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VD171. التصحيحات والتحسينات مرحّب بها؛ راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
