<div align="center">

<img src="assets/botrix-banner.svg" alt="BOTRIX Android WhatsApp Automation" width="100%" />

<img src="https://img.shields.io/badge/ANDROID-Automation-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
<img src="https://img.shields.io/badge/WHATSAPP-Connected-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" />
<img src="https://img.shields.io/badge/BOTRIX-Official%20Project-172A24?style=for-the-badge&logo=github&logoColor=white" />

### ⚡ Otomatisasi WhatsApp dari Android.

Kelola bot, atur fitur, dan pantau aktivitas melalui aplikasi BOTRIX dan dashboard lokal.

[🚀 UNDUH BOTRIX](https://github.com/itsme-cuya/botrix/releases) · [📝 Changelog](CHANGELOG.md) · [📖 Panduan](#-cara-menggunakan) · [🐞 Bantuan](https://wa.me/628172300004)

</div>

---

## ✨ Kenalan dengan BOTRIX

BOTRIX adalah proyek aplikasi Android independen untuk membantu pengelolaan bot WhatsApp. Fitur yang tersedia mengikuti versi aplikasi yang benar-benar diterbitkan.

<div align="center">
<img src="assets/botrix-whatsapp-flow.svg" alt="Ilustrasi alur chat WhatsApp ke dashboard BOTRIX" width="96%" />
<sub>Ilustrasi alur penggunaan dengan animasi aksen — bukan screenshot aplikasi.</sub>
</div>

## 🌟 Area fitur

| Fitur | Kegunaan | Status |
|---|---|---|
| 🤖 Otomatisasi WhatsApp | Fungsi bot sesuai versi aplikasi | Mengikuti versi rilis |
| 🎛️ Dashboard lokal | Ringkasan bot dan pengaturan saklar fitur | Build dengan modul dashboard |
| 📬 Tujuan pesan | Penerusan ke pribadi, nomor, atau grup | Mengikuti versi rilis |
| 👥 Multi-akun | Pengelolaan akun yang didukung | Mengikuti versi rilis |
| 📢 Informasi BOTRIX | Pengumuman dan informasi aplikasi | Bertahap |
| 🔐 Backup & restore | Menjaga dan memulihkan data | Periksa catatan versi |
| 🔄 Pembaruan | Informasi versi dan update | Dalam penyempurnaan |

> Status fitur tidak selalu sama di setiap build. Periksa changelog rilis untuk memastikan fitur yang sudah tersedia.

## 📲 Cara menggunakan

### 1. Unduh dan pasang

Buka [GitHub Releases](https://github.com/itsme-cuya/botrix/releases), pilih versi stabil terbaru, unduh APK yang dilampirkan, lalu ikuti petunjuk instalasi Android.

<div align="center">

[![Download BOTRIX](https://img.shields.io/badge/⬇️%20DOWNLOAD-GitHub%20Releases-176B45?style=for-the-badge&logo=github&logoColor=white)](https://github.com/itsme-cuya/botrix/releases)

</div>

**Belum ada APK di halaman Releases?** Berarti rilis publik belum tersedia. Hindari APK dari mirror atau sumber yang tidak dapat diverifikasi.

### 2. Hubungkan WhatsApp

Buka BOTRIX dan ikuti proses konfigurasi/penautan yang ditampilkan aplikasi. Jangan pernah membagikan OTP, QR, atau kode penautan kepada orang lain.

### 3. Contoh perintah chat WhatsApp

Perintah dashboard yang sudah diverifikasi pada source BOTRIX:

<div align="center">

<code style="font-size:1.4em">#dasbor</code>

**Kirim pesan <code>#dasbor</code> ke chat WhatsApp bot BOTRIX.**

</div>

Langkah berikutnya:

1. Buka chat dengan akun WhatsApp bot yang sudah terhubung.
2. Kirim <code>#dasbor</code>.
3. BOTRIX akan menampilkan alamat dashboard lokal dan token akses.
4. Buka browser **di HP Android yang sama** dengan BOTRIX.
5. Masukkan alamat lokal yang diberikan dan gunakan token akses tersebut.

<details>
<summary><strong>Contoh alur chat</strong></summary>

| Pengguna | Pesan |
|---|---|
| Kamu | <code>#dasbor</code> |
| BOTRIX | Menampilkan alamat dashboard lokal dan token akses |

Setelah itu, buka dashboard dari browser HP yang menjalankan BOTRIX.

</details>

⚠️ **Keamanan dashboard:** secara default port dashboard adalah <code>3900</code> (dapat diubah di konfigurasi). Server hanya mendengarkan <code>127.0.0.1</code>, jadi dashboard dibuka dari perangkat yang sama, bukan perangkat lain. Jangan bagikan token dashboard.

**Catatan:** <code>#dasbor</code> adalah perintah yang sudah diverifikasi. Kami tidak mencantumkan contoh command lain sebagai command bawaan sebelum daftar perintah versi rilis final dikonfirmasi.

### 4. Atur BOTRIX

Gunakan dashboard untuk melihat ringkasan bot, mengatur saklar fitur yang tersedia, serta menentukan tujuan penerusan pesan (pribadi, nomor, atau grup). Pilihan yang muncul bergantung pada versi dan konfigurasi aplikasi.

## 🧰 Persyaratan

- 📱 Android yang memenuhi persyaratan pada catatan rilis.
- 💬 WhatsApp aktif untuk fungsi yang didukung.
- 🌐 Internet untuk fitur yang memerlukannya.
- 💾 Ruang penyimpanan yang cukup.
- 🔒 Kendali atas akun WhatsApp dan perangkat.

## 🔄 Update dengan aman

1. Baca changelog versi tujuan.
2. Buat backup melalui fitur yang tersedia.
3. Unduh APK dari [GitHub Releases resmi](https://github.com/itsme-cuya/botrix/releases).
4. Verifikasi versi/integritas jika informasinya disediakan.
5. Pasang pembaruan dan periksa fungsi utama.

Jangan hapus data aplikasi atau uninstall untuk update rutin kecuali instruksi rilis mengharuskannya dan backup sudah diverifikasi.

## 🛡️ Keamanan & privasi

- ✅ Unduh hanya dari repository resmi BOTRIX.
- 🔑 Jangan bagikan password, OTP, QR, kode penautan, atau token dashboard.
- 💾 Simpan backup di tempat aman.
- 🔍 Tinjau izin Android secara berkala.
- 🚫 Hindari APK modifikasi.
- 🧹 Sanitasi log sebelum mengirim laporan bug.

Jangan unggah database WhatsApp, backup pribadi, keystore, private key, atau kredensial ke issue publik.

## 🆘 Bantuan & FAQ

Laporkan bug melalui [GitHub Issues](https://github.com/itsme-cuya/botrix/issues). Sertakan versi BOTRIX, Android, model perangkat, langkah reproduksi, dan log yang sudah disanitasi.

<details>
<summary><strong>Apakah BOTRIX aplikasi resmi WhatsApp?</strong></summary>

Bukan. BOTRIX adalah proyek independen dan tidak berafiliasi dengan, didukung oleh, atau disponsori WhatsApp maupun Meta Platforms, Inc.
</details>

<details>
<summary><strong>Di mana mengunduh pembaruan?</strong></summary>

Hanya melalui [GitHub Releases BOTRIX](https://github.com/itsme-cuya/botrix/releases).
</details>

## 🔗 Tautan resmi

- 📦 [Unduhan](https://github.com/itsme-cuya/botrix/releases)
- 📝 [Changelog](CHANGELOG.md)
- 🏠 [Repository publik](https://github.com/itsme-cuya/botrix)
- 🐞 [Laporkan masalah](https://github.com/itsme-cuya/botrix/issues)

---

<div align="center">

## 👨‍💻 PENGEMBANG

# SURYA ALFARIZKY - BANDAR LAMPUNG,INDONESIA

**Independent Developer · BOTRIX Project**

*Dibangun dan dikembangkan secara independen.*

<sub>WhatsApp adalah merek dagang milik Meta Platforms, Inc. BOTRIX bukan produk resmi atau afiliasi Meta/WhatsApp.</sub>

</div>
