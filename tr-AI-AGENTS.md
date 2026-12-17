**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | Türkçe | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](tr-AI-AGENTS) · [العربية](tr-AI-AGENTS) · [Čeština](tr-AI-AGENTS) · [Deutsch](tr-AI-AGENTS) · [Español](tr-AI-AGENTS) · [فارسی](tr-AI-AGENTS) · [Français](tr-AI-AGENTS) · [हिन्दी](tr-AI-AGENTS) · [Bahasa Indonesia](tr-AI-AGENTS) · [Italiano](tr-AI-AGENTS) · [日本語](tr-AI-AGENTS) · [한국어](tr-AI-AGENTS) · [Nederlands](tr-AI-AGENTS) · [Polski](tr-AI-AGENTS) · [Português](tr-AI-AGENTS) · [Русский](tr-AI-AGENTS) · [Svenska](tr-AI-AGENTS) · [ไทย](tr-AI-AGENTS) · Türkçe · [Українська](tr-AI-AGENTS) · [Tiếng Việt](tr-AI-AGENTS) · [中文](tr-AI-AGENTS)

---

# Yapay zekâ ajanları

VD Google, Google'ın cihazdaki kendi kayıtlarını bir **yapay zekâ ajanının tek adımda okuyabileceği** bir şeye dönüştürür. Birkaç Google uygulamasını ve veritabanını açıp anlamlarını tahmin etmek yerine, bir ajan tek bir yapılandırılmış **dışa aktarımı** okur ve cihazın RCS, Google Wallet ve Play Integrity hakkında tam olarak ne bildirdiğini bilir.

Bu sayfa README'de tanıtılan fikri genişletir.

## Dışa aktarım

Hem uygulama hem de WebUI aynı JSON dışa aktarımını üretir:

- **Uygulama**: **Dışa aktar** eylemi raporu paylaşır veya kaydeder.
- **WebUI**: **Dışa aktar** eylemi onu `/sdcard/Download/VDGoogle/vdgoogle-<timestamp>.json` konumuna yazar.

İkisi de aynı şemaya sahiptir, çünkü uygulama ve WebUI özdeş tutulur. Hiçbir yere hiçbir şey gönderilmez: dışa aktarım cihaza yazılır ve orada kalır.

## İçinde ne var

Dışa aktarım, şu üst düzey anahtarlara sahip tek bir JSON nesnesidir:

- `app`, `surface`, `schemaVersion`, `version`, `exportedAt`, `timezone` - raporu neyin ürettiği, hangi yüzeyden (uygulama veya WebUI), şema sürümü ve ne zaman, cihazın etiketli saat diliminde.
- `rcsConnected`, `walletAttested`, `paymentAllowlisted` - ana kararları düz bir true veya false olarak, ya da cihaz yanıt vermediğinde null olarak verir, böylece bir ajan yanıtı aşağıdaki ayrıntılardan türetmeden okur.
- `device` - üretici, model, Android sürümü ve SDK düzeyi.
- `rcs` - kullanılabilirlik, durum, yapılandırma sürümü, uyumlu kişiler, operatör yetkilendirmesi, varlık (UCE) ve ilgili zaman damgaları.
- `wallet` - hangi ödeme uygulamasının yüklü olduğu (Google Wallet ve Google Pay), ödeme beyanı, ödeme izin listesi özeti (bu cihazda Google'dan ödeme kararı isteyen uygulamalardan kaçına izin verildiği), NFC donanımı, temassız ödeme durumu, ekran kilidinin kabulü ve hiç kart eklenip eklenmediği.
- `diagnostics` - hata raporları için hazırlanmış bir öz denetim bölümü.

Dışa aktarım **hiçbir kişisel veri** taşımaz: telefon numarası yok, kimlik bilgisi yok, mesaj içeriği yok, kişi adı yok. Her değer dürüst okumadır, gerçek bir hayır hayır olarak kalır, eski bir önbellek önbellekli olarak etiketlenir, eksik bir değer Bilinmiyor olur.

## Salt okunur, tek bir kayıtlı eylemle

VD Google okur. Tek istisna bir temizleme eylemidir (yeniden denetimi zorlamak için Google Wallet'ın önbelleğe alınmış beyan sonucunu silmek). Durumu değiştiren her eylem cihazda bir onay ister ve yerel bir JSON eylem günlüğüne yazılır. WebUI'yi yöneten bir ajan aynı onayı ve aynı günlüğü görür, gizli veya kaydı tutulmayan hiçbir yol yoktur.

## Dosya, ağ hizmeti değil

VD Google verileriniz için hiçbir ağ API'si ve soket sunmaz: uygulama hiçbir izin beyan etmez ve WebUI ağa yalnızca kendi imzalı güncellemeleri için erişir. Bir ajan **dışa aktarım dosyasını** kullanır, bir hizmeti çağırmaz. Bu, otomasyonda bile korunan gizlilik güvencesidir.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
