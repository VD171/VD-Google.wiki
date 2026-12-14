**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | हिन्दी | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](hi-SECURITY) · [العربية](hi-SECURITY) · [Čeština](hi-SECURITY) · [Deutsch](hi-SECURITY) · [Español](hi-SECURITY) · [فارسی](hi-SECURITY) · [Français](hi-SECURITY) · हिन्दी · [Bahasa Indonesia](hi-SECURITY) · [Italiano](hi-SECURITY) · [日本語](hi-SECURITY) · [한국어](hi-SECURITY) · [Nederlands](hi-SECURITY) · [Polski](hi-SECURITY) · [Português](hi-SECURITY) · [Русский](hi-SECURITY) · [Svenska](hi-SECURITY) · [ไทย](hi-SECURITY) · [Türkçe](hi-SECURITY) · [Українська](hi-SECURITY) · [Tiếng Việt](hi-SECURITY) · [中文](hi-SECURITY)

---

# सुरक्षा नीति

VD Google एक निजता उपकरण है। यह root के रूप में चलता है और संवेदनशील स्थिति पढ़ता है, इसलिए सुरक्षा रिपोर्ट्स को गंभीरता से लिया जाता है।

## किसी भेद्यता की रिपोर्ट करना

कृपया सुरक्षा समस्याओं की रिपोर्ट **निजी रूप से** करें, किसी सार्वजनिक issue में नहीं:

- **vd.priv8@pm.me** पर ई-मेल करें।
- समस्या, प्रभावित संस्करण, और इसे पुनरुत्पादित कैसे करें, इसका वर्णन करें।
- यदि यह डेटा एक्सपोज़र से संबंधित है, तो समस्या की श्रेणी का वर्णन करें, आपको कोई काम करने वाला exploit संलग्न करने की ज़रूरत नहीं है।

आपको यथाशीघ्र प्रतिक्रिया मिलेगी। कृपया किसी भी सार्वजनिक प्रकटीकरण से पहले समस्या को ठीक करने के लिए एक उचित समय-सीमा दें।

## सुरक्षा समस्या किसे माना जाता है

VD Google जो वादा करता है उसके कारण, ये विशेष रूप से महत्वपूर्ण हैं:

- कुछ भी जो ऐप को नेटवर्क तक पहुँचाए, या डिवाइस से कोई डेटा बाहर भेजे।
- कुछ भी जो किसी **export** में व्यक्तिगत डेटा लीक करे (एक फ़ोन नंबर, क्रेडेंशियल, संदेश की सामग्री, संपर्क नाम, या कोई प्रति-पहचान फ़िंगरप्रिंट)।
- कुछ भी जो उस एकमात्र सैनिटाइज़िंग क्रिया को बिना पुष्टि के या बिना लॉग हुए स्थिति बदलने दे।

## सुरक्षा समस्या क्या नहीं है

- एक ऐसी रीडिंग जो "गलत" दिखती है लेकिन ईमानदार सच है (उदाहरण के लिए, कैरियर-साइड RCS लाइनें No पढ़ना जबकि RCS Google के बैकएंड पर चलता है)। [यूज़र गाइड](hi-USER-GUIDE) देखें।
- किसी Play Integrity फ़ैसले की अनुपस्थिति। वह फ़ैसला डिवाइस पर नहीं होता और VD Google उसे गढ़ेगा नहीं।

## समर्थित संस्करण

केवल नवीनतम जारी किया गया संस्करण समर्थित है। कृपया रिपोर्ट करने से पहले नवीनतम बिल्ड पर पुनरुत्पादित करें।

<!-- doc-footer -->

---

> _यह दस्तावेज़ Claude (Anthropic) से तैयार किया गया है और इसे VD171 द्वारा अनुरक्षित किया जाता है। सुधार और संशोधन का स्वागत है, देखें [CONTRIBUTING.md](hi-CONTRIBUTING)।_
