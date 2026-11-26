**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | Bahasa Indonesia | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

---

# Agen AI

VD Google mengubah catatan milik Google di perangkat menjadi sesuatu yang **dapat dibaca agen AI dalam satu langkah**. Alih-alih membuka beberapa aplikasi dan basis data Google lalu menebak maknanya, agen membaca satu **ekspor** terstruktur dan tahu persis apa yang dilaporkan perangkat tentang RCS, Google Wallet, dan Play Integrity.

Halaman ini memperluas gagasan yang diperkenalkan di README.

## Ekspor

Baik aplikasi maupun WebUI menghasilkan ekspor JSON yang sama:

- **Aplikasi**: tindakan **Ekspor** membagikan atau menyimpan laporan.
- **WebUI**: tindakan **Ekspor** menuliskannya ke `/sdcard/Download/VDGoogle/vdgoogle-<timestamp>.json`.

Keduanya memiliki skema yang sama, karena aplikasi dan WebUI dijaga tetap identik. Tidak ada yang dikirim ke mana pun: ekspor ditulis di perangkat dan tetap di sana.

## Apa isinya

Ekspor adalah satu objek JSON dengan kunci tingkat atas berikut:

- `app`, `version`, `exportedAt`, `timezone` - apa yang menghasilkan laporan dan kapan, dalam zona waktu berlabel perangkat.
- `device` - produsen, model, versi Android, dan level SDK.
- `rcs` - ketersediaan, status, versi konfigurasi, kontak yang kompatibel, otorisasi operator, kehadiran (UCE), dan stempel waktu terkait.
- `wallet` - atestasi pembayaran, perangkat keras NFC, status tap-to-pay, penerimaan kunci layar, dan apakah kartu pernah ditambahkan.
- `diagnostics` - bagian pemeriksaan mandiri, dibuat untuk laporan bug.

Ekspor tidak membawa **data pribadi apa pun**: tidak ada nomor telepon, tidak ada kredensial, tidak ada isi pesan, tidak ada nama kontak. Setiap nilai adalah pembacaan yang jujur - sebuah negatif yang nyata tetap negatif, cache usang diberi label sebagai tersimpan, nilai yang hilang adalah Tidak diketahui.

## Hanya-baca, dengan satu tindakan tercatat

VD Google membaca. Satu-satunya pengecualian adalah tindakan sanitasi (menghapus hasil atestasi Google Wallet yang tersimpan di cache untuk memaksa pemeriksaan ulang). Setiap tindakan yang mengubah status meminta konfirmasi di perangkat dan ditulis ke log tindakan lokal dalam JSON. Agen yang mengendalikan WebUI melihat konfirmasi yang sama dan log yang sama, tidak ada jalur tersembunyi atau tak tercatat.

## Tanpa kontrak jaringan

VD Google tidak mengekspos API jaringan maupun soket: ia tidak mendeklarasikan izin apa pun. Agen mengonsumsi **berkas ekspor**, bukan memanggil layanan. Itulah jaminan privasi, yang dipertahankan bahkan untuk otomatisasi.

<!-- doc-footer -->

---

> _Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan, lihat [CONTRIBUTING.md](id-CONTRIBUTING)._
