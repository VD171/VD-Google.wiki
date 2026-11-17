**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | Bahasa Indonesia | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | Bahasa Indonesia | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Kebijakan keamanan

VD Google adalah alat privasi. Ia berjalan sebagai root dan membaca status sensitif, sehingga laporan keamanan ditanggapi dengan serius.

## Melaporkan kerentanan

Harap laporkan masalah keamanan **secara pribadi**, bukan di issue publik:

- Kirim e-mail ke **vd.priv8@pm.me**.
- Jelaskan masalahnya, versi yang terdampak, dan cara mereproduksinya.
- Jika menyangkut paparan data, jelaskan kelas masalahnya; Anda tidak perlu melampirkan eksploit yang berfungsi.

Anda akan mendapat tanggapan secepat mungkin. Harap beri tenggang waktu yang wajar untuk memperbaiki masalah sebelum pengungkapan publik apa pun.

## Apa yang dihitung sebagai masalah keamanan

Karena apa yang dijanjikan VD Google, hal-hal berikut sangat penting:

- Apa pun yang akan membuat aplikasi mencapai jaringan, atau mengirim data apa pun keluar dari perangkat.
- Apa pun yang akan membocorkan data pribadi ke dalam sebuah **export** (nomor telepon, kredensial, isi pesan, nama kontak, atau sidik jari per-identitas).
- Apa pun yang memungkinkan satu-satunya tindakan penyanitasian itu mengubah status tanpa konfirmasi atau tanpa dicatat.

## Apa yang bukan masalah keamanan

- Sebuah pembacaan yang tampak "salah" tetapi merupakan kebenaran yang jujur (misalnya, baris RCS sisi-operator terbaca No padahal RCS berjalan di backend Google). Lihat [panduan pengguna](in-USER-GUIDE).
- Ketiadaan putusan Play Integrity. Putusan itu tidak ada di perangkat dan VD Google tidak akan mengarangnya.

## Versi yang didukung

Hanya versi rilis terbaru yang didukung. Harap reproduksi pada build terbaru sebelum melaporkan.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan; lihat [CONTRIBUTING.md](in-CONTRIBUTING)._
