**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | Türkçe | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](tr-PRIVACY) · [العربية](tr-PRIVACY) · [Čeština](tr-PRIVACY) · [Deutsch](tr-PRIVACY) · [Español](tr-PRIVACY) · [فارسی](tr-PRIVACY) · [Français](tr-PRIVACY) · [हिन्दी](tr-PRIVACY) · [Bahasa Indonesia](tr-PRIVACY) · [Italiano](tr-PRIVACY) · [日本語](tr-PRIVACY) · [한국어](tr-PRIVACY) · [Nederlands](tr-PRIVACY) · [Polski](tr-PRIVACY) · [Português](tr-PRIVACY) · [Русский](tr-PRIVACY) · [Svenska](tr-PRIVACY) · [ไทย](tr-PRIVACY) · Türkçe · [Українська](tr-PRIVACY) · [Tiếng Việt](tr-PRIVACY) · [中文](tr-PRIVACY)

---

# Gizlilik

Gizlilik, VD Google'ın bir özelliği değildir: tüm amacı budur. Bu sayfa, uygulamanın
verilerinizle ne yapıp ne yapmadığını, doğrulayabileceğiniz açık terimlerle tam olarak
belirtir.

## Söz

- **Hiçbir internet izni verilmez.** Uygulamanın manifestosu hiçbir izin beyan etmez: ne
  internet, ne depolama, ne kişiler, hiçbir şey. İzin verilecek bir şey yoktur.
- **Okuduğunuz hiçbir şey saklanmaz, gönderilmez veya iletilmez**: cihazınızın dışındaki hiçbir dosyaya veya sunucuya. WebUI modülü kendi imzalı güncellemelerini indirebilir, ama sizin hakkınızda hiçbir şey göndermez.
- Her okuma **yerel olarak, root aracılığıyla** gerçekleşir ve cihazda kalır.

## Neden izinler yerine root'a ihtiyaç duyar

VD Google'ın açıkladığı RCS, Wallet ve doğrulama durumu, Android'in normal uygulamaların
göremediği, korumalı, yalnızca sisteme özel alanlarında yaşar. VD Google bunları, sizden
geniş izinler isteyerek değil, root ile okur. Root, dar ve denetlenebilir giriş yoludur;
bir yığın çalışma zamanı izni ise geniş ve sızıntılı yol olurdu. Uygulama dar olanı seçer.

## Dışa aktarma temizlenir

Bir rapor dışa aktardığınızda, VD Google onu yazmadan önce temizler:

- **Asla dahil edilmez:** telefon numaranız, herhangi bir kimlik bilgisi, çerez veya
  jeton, mesaj içeriği, kişi adları ya da ham yetenek blobları.
- **Karartılır:** uzun rakam dizileri ve sır gibi görünen değerler bir yer tutucuyla
  (placeholder) değiştirilir.
- **Tanılama** yalnızca yapıyı taşır (şema adları, sayılar, boyutlar, sürümler). Bir ad
  içinde tesadüfen beliren herhangi bir kimlik başına parmak izi çökertilerek kaldırılır.

Rapor sizindir. Seçtiğiniz yere yazılır, yalnızca siz paylaşırsanız paylaşılır ve sizi
tanımlayan hiçbir şey içermez.

## Eylemler açıktır ve günlüğe kaydedilir

VD Google, gelecekteki bir yeniden denetimin sıfırdan başlaması için Google Wallet'ın
önbelleklenmiş doğrulama sonucunu temizleyebilir. Durumu değiştiren herhangi bir eylem:

1. önce onaylamanızı ister ve
2. cihazdaki yerel bir JSON günlüğüne yazılır.

Böyle bir eylem asla ağa ulaşmaz ve yaptığı hiçbir şey telefonunuzdan çıkmaz.

## Kendiniz doğrulayın

Bunların hiçbirine güvenerek kabul etmek zorunda değilsiniz:

- Kaynak herkese açıktır: <https://github.com/VD171/VD-Google>.
- Manifesto kaynaktadır, hiçbir izin beyan etmediğini doğrulayın.
- WebUI'nin Content-Security-Policy'si kaynaktadır, yalnızca güncelleme akışı kaynağına izin verip diğer tümünü engellediğini doğrulayın.
- Paket içindeki ikililer, sağlama toplamlarıyla birlikte
  [Paket içindeki ikililer](tr-BINARIES) belgesinde belgelenmiştir.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
