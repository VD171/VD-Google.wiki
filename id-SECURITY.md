**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | Bahasa Indonesia | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](id-SECURITY) · [العربية](id-SECURITY) · [Čeština](id-SECURITY) · [Deutsch](id-SECURITY) · [Español](id-SECURITY) · [فارسی](id-SECURITY) · [Français](id-SECURITY) · [हिन्दी](id-SECURITY) · Bahasa Indonesia · [Italiano](id-SECURITY) · [日本語](id-SECURITY) · [한국어](id-SECURITY) · [Nederlands](id-SECURITY) · [Polski](id-SECURITY) · [Português](id-SECURITY) · [Русский](id-SECURITY) · [Svenska](id-SECURITY) · [ไทย](id-SECURITY) · [Türkçe](id-SECURITY) · [Українська](id-SECURITY) · [Tiếng Việt](id-SECURITY) · [中文](id-SECURITY)

---

# Kebijakan keamanan

VD Google adalah alat privasi. Ia berjalan sebagai root dan membaca status sensitif, sehingga laporan keamanan ditanggapi dengan serius.

## Melaporkan kerentanan

Harap laporkan masalah keamanan **secara pribadi**, bukan di issue publik:

- Kirim e-mail ke **vd.priv8@pm.me**.
- Jelaskan masalahnya, versi yang terdampak, dan cara mereproduksinya.
- Jika menyangkut paparan data, jelaskan kelas masalahnya, Anda tidak perlu melampirkan eksploit yang berfungsi.

Anda akan mendapat tanggapan secepat mungkin. Harap beri tenggang waktu yang wajar untuk memperbaiki masalah sebelum pengungkapan publik apa pun.

## Apa yang dihitung sebagai masalah keamanan

Karena apa yang dijanjikan VD Google, hal-hal berikut sangat penting:

- Apa pun yang akan membuat aplikasi mencapai jaringan, atau mengirim data apa pun keluar dari perangkat.
- Apa pun yang akan membocorkan data pribadi ke dalam sebuah **export** (nomor telepon, kredensial, isi pesan, nama kontak, atau sidik jari per-identitas).
- Apa pun yang memungkinkan satu-satunya tindakan penyanitasian itu mengubah status tanpa konfirmasi atau tanpa dicatat.

## Apa yang bukan masalah keamanan

- Sebuah pembacaan yang tampak "salah" tetapi merupakan kebenaran yang jujur (misalnya, baris RCS sisi-operator terbaca No padahal RCS berjalan di backend Google). Lihat [panduan pengguna](id-USER-GUIDE).
- Ketiadaan putusan Play Integrity. Putusan itu tidak ada di perangkat dan VD Google tidak akan mengarangnya.

## Versi yang didukung

Hanya versi rilis terbaru yang didukung. Harap reproduksi pada build terbaru sebelum melaporkan.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
