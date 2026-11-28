<div align="center">

# 🎨 BOTRIX · CHANGELOG

<img src="assets/botrix-banner.svg" alt="BOTRIX" width="100%" />

![Status](https://img.shields.io/badge/STATUS-UNRELEASED%20PREVIEW-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/PLATFORM-ANDROID-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Project](https://img.shields.io/badge/PROJECT-BOTRIX-172A24?style=for-the-badge)

**Catatan perubahan resmi BOTRIX**

</div>

---

> 🚧 **PREVIEW — BELUM DIRILIS**
>
> Dokumen ini merangkum peningkatan yang sedang dipersiapkan untuk rilis publik berikutnya. Fitur di bawah belum boleh dianggap tersedia pada APK publik sampai proses review, pengujian, dan penerbitan selesai.

## ✨ Berikutnya · Peningkatan yang dipersiapkan

| Area | Ringkasan |
|---|---|
| 🛡️ **Keamanan broadcast** | Verifikasi pengumuman jarak jauh menggunakan tanda tangan digital Ed25519 dan trust key yang terikat fingerprint. |
| 🔔 **Notifikasi sekali kirim** | Pencegahan notifikasi duplikat secara persisten berdasarkan ID unik; perubahan isi dengan ID yang sama tidak memicu pengiriman ulang. |
| 📡 **Remote information** | Integrasi feed informasi aplikasi dari repository dengan validasi data sebelum ditampilkan. |
| 🧰 **Remote Config Worker** | Penguatan validasi konfigurasi, batas ukuran data, dan perilaku gagal-aman (*fail closed*). |
| 📚 **Dokumentasi** | Panduan penggunaan, keamanan, backup, serta kesiapan pembaruan dibuat lebih jelas. |

## 🔍 Catatan kualitas

- 🔐 Kunci privat penandatanganan tidak disimpan di repository atau APK.
- ♻️ Data aplikasi dan sesi WhatsApp harus tetap terjaga saat pembaruan normal.
- 🧪 Perubahan wajib melewati pengujian Android dan Worker sebelum dinyatakan siap.
- 📦 APK rilis harus diverifikasi terhadap package name, versi, SHA-256, dan sertifikat signing BOTRIX.

## 📥 Unduhan

Belum ada APK untuk catatan preview ini. Setelah rilis stabil diterbitkan, file APK dan changelog final akan tersedia di:

**[🚀 BOTRIX GitHub Releases](https://github.com/itsme-cuya/botrix/releases)**

---

<div align="center">

**SURYA ALFARIZKY · Independent Developer**

*BOTRIX — Android WhatsApp Automation*

</div>
