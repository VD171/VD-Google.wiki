**Languages:** [English](CONTRIBUTING) | العربية | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](ar-CONTRIBUTING) · العربية · [Čeština](ar-CONTRIBUTING) · [Deutsch](ar-CONTRIBUTING) · [Español](ar-CONTRIBUTING) · [فارسی](ar-CONTRIBUTING) · [Français](ar-CONTRIBUTING) · [हिन्दी](ar-CONTRIBUTING) · [Bahasa Indonesia](ar-CONTRIBUTING) · [Italiano](ar-CONTRIBUTING) · [日本語](ar-CONTRIBUTING) · [한국어](ar-CONTRIBUTING) · [Nederlands](ar-CONTRIBUTING) · [Polski](ar-CONTRIBUTING) · [Português](ar-CONTRIBUTING) · [Русский](ar-CONTRIBUTING) · [Svenska](ar-CONTRIBUTING) · [ไทย](ar-CONTRIBUTING) · [Türkçe](ar-CONTRIBUTING) · [Українська](ar-CONTRIBUTING) · [Tiếng Việt](ar-CONTRIBUTING) · [中文](ar-CONTRIBUTING)

---

# المساهمة

شكرًا لاهتمامك بـ VD Google. المساهمات مُرحَّب بها: الترجمات، وبلاغات الأخطاء، والتوثيق،
والكود.

## القواعد الأساسية

- **يقرأ VD Google الحقيقة ولا يزيّف شيئًا أبدًا.** يجب أن تُبقي المساهمات الأمر كذلك.
  النتيجة السلبية الحقيقية تبقى سلبية؛ والذاكرة المؤقتة القديمة تُوسَم بأنها مخزّنة مؤقتًا؛
  والقيمة المفقودة تكون غير معروف. لا تليّن قراءة كي تبدو أجمل.
- **الخصوصية مطلقة.** لا يصرّح التطبيق بأي أذونات ولا تتصل WebUI بأي أصل بعيد. لا تضف أبدًا
  إذنًا، أو استدعاءً شبكيًا، أو أي شيء يرسل البيانات خارج الجهاز.
- **التطبيق وWebUI متطابقان.** أي تغيير فيما يُعرَض، أو في التقرير المُصدَّر، يجب أن يصل إلى
  كليهما، بالصياغة نفسها. ويجب ألا يتباعدا أبدًا.
- **العناوين تعيش مرة واحدة، في 21 لغة.** كل سلسلة نصية موجّهة للمستخدم مُعرَّفة للتطبيق
  (`res/values*/strings.xml`) ولـ WebUI (`webroot/lang/`). إذا أضفت عنوانًا أو غيّرته،
  فحدّث كل اللغات.

## الترجمات

الترجمات هي أسهل المساهمات وأثمنها. يُترجَم ملف الـ readme لكل لغة (`README.<lang>.md`)،
وسلاسل التطبيق وWebUI لكل لغة، وهذا التوثيق تحت `docs/<lang>/`. حافظ على اتساق المصطلحات
داخل اللغة الواحدة، وطابِق النبرة القائمة، ولا تترجم آليًا أبدًا مصطلحًا تقنيًا لست متأكدًا
منه.

## الإبلاغ عن خطأ

افتح issue مع طراز جهازك، وإصدار Android، وإذا كان الأمر يتعلق بقراءة، مع **تصدير** (فهو
لا يحتوي على أي بيانات شخصية). قسم التشخيص في التصدير مبنيّ لهذا الغرض بالضبط.

## الكود

- ابنِ بصيغة release، لا debug أبدًا. اختبر على جهاز حقيقي مُجذَّر (rooted).
- أبقِ التعليقات خارج الكود؛ فالأسماء تشرح المقصد. والترويسة الوحيدة هي راية الترخيص في
  أعلى كل ملف مصدري.
- طابِق الأسلوب القائم وأبقِ التغييرات مركّزة.

## الترخيص

بالمساهمة، فأنت توافق على أن مساهمتك مرخّصة بموجب **GNU AGPL-3.0-or-later** الخاص بالمشروع.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VD171. التصحيحات والتحسينات مرحّب بها؛ راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
