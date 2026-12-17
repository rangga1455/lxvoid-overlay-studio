<p align="center">
  <img src="docs/images/lxvoid-logo.png" alt="Logo galaksi Lxvoid" width="112" height="112">
</p>

<h1 align="center">Lxvoid Overlay Studio</h1>

<p align="center"><strong>Overlay karakter 2D untuk OBS dan TikTok LIVE Studio.</strong><br>
Bawa karakter sendiri, atur rig lengannya, dan gerakkan dengan keyboard, mouse, dan mikrofon.</p>

<p align="center">
  <a href="https://github.com/rangga1455/lxvoid-overlay-studio/releases/tag/v0.2.1-beta.5"><img src="https://img.shields.io/badge/Beta-v0.2.1--beta.5-9c3949" alt="Versi 0.2.1-beta.5"></a>
  <img src="https://img.shields.io/badge/Windows-x64-2864a8" alt="Windows x64">
  <img src="https://img.shields.io/badge/Backend-Rust-383b45" alt="Backend Rust">
</p>

<p align="center">
  <a href="https://github.com/rangga1455/lxvoid-overlay-studio/releases/download/v0.2.1-beta.5/Lxvoid-Overlay-Studio-v0.2.1-beta.5-x64.msi"><strong>Unduh MSI (Windows x64)</strong></a> ·
  <a href="https://github.com/rangga1455/lxvoid-overlay-studio/releases/tag/v0.2.1-beta.5">Catatan Beta</a> ·
  <a href="https://github.com/rangga1455/lxvoid-overlay-studio/issues">Laporkan kendala</a>
</p>

![Lxvoid Overlay Studio dengan karakter contoh biru, keyboard, mouse, dan panel Karakter](docs/images/studio.png)

<p align="center"><sub>Karakter contoh biru siap dicoba di pratinjau. Untuk menampilkan karakter di siaran, pakai rig dari Lab atau impor proyek sendiri.</sub></p>

**[Fitur](#fitur) · [Instalasi](#instalasi) · [Auto-Rig Lab](#auto-rig-lab) · [OBS & TikTok](#obs-dan-tiktok-live-studio) · [Pemecahan masalah](#pemecahan-masalah)**

## Fitur

| Fitur | Yang bisa dilakukan |
| --- | --- |
| **Auto-Rig Lab** | Mulai dari PNG/JPG, deteksi titik sendi awal, atau atur bahu, siku, dan pergelangan secara manual. Cerminkan sendi dan bandingkan preset di pose yang sama. |
| **Keyboard dan mouse** | Coba gerakan tangan di pratinjau. Untuk input saat bermain, pilih jendela game di menu **Input game**. |
| **Lip-sync lokal** | Pilih mikrofon, uji suara langsung, dan atur respons mulut untuk vokal A/I/U/E/O. Fitur tes suara tidak merekam atau mengunggah audio. |
| **Preset dan draf** | Simpan rig sebagai preset, pilih preset pembuka, lanjutkan draf, atau ekspor cadangan preset. Proyek rig bisa diimpor lagi sebagai `.lxrig.json`. |
| **Output siaran** | Gunakan Browser Source transparan untuk OBS, atau jendela TikTok Capture dengan chroma key. Server output baru aktif saat lo menyalakannya. |

## Instalasi

**Yang dibutuhkan:** Windows x64 dan Microsoft Edge. TikTok Capture menggunakan WebView2. OBS atau TikTok LIVE Studio hanya diperlukan kalau lo ingin menambahkan overlay ke aplikasi tersebut.

1. Unduh [MSI untuk Windows x64](https://github.com/rangga1455/lxvoid-overlay-studio/releases/download/v0.2.1-beta.5/Lxvoid-Overlay-Studio-v0.2.1-beta.5-x64.msi) dari GitHub Releases dan jalankan. Tidak perlu membuka `.cmd`.
2. Buka **Lxvoid Overlay Studio Rust Beta** dari menu Start. Instalasi Rust Beta terpisah dari Beta desktop lama.
3. Coba karakter contoh di pratinjau. Kalau mau pakai karakter sendiri, lanjut ke **Karakter → Buka Auto-Rig Lab**. Untuk mencoba suara, buka **Audio**, pilih mic, lalu aktifkan.

> Installer MSI belum ditandatangani untuk Windows. Pengguna v0.2.1 beta.3 bisa memperbarui lewat **Cek Update → Unduh & Restart**. Kalau Windows memblokir installer, pakai edisi Microsoft Store tanpa mengubah pengaturan keamanan.

## Auto-Rig Lab

![Auto-Rig Lab pada tahap Uji gerak, dengan titik bahu, siku, dan pergelangan pada karakter contoh bawaan](docs/images/auto-rig-lab.png)

**Buka gambar → Atur sendi → Uji gerak.** Untuk pertama kali, pilih **Pakai Contoh** di Lab atau buka PNG/JPG sendiri. Gunakan Auto Rig sebagai titik awal, rapikan sendi yang belum pas, lalu cek beberapa pose. Pilih **Simpan preset** kalau mau melanjutkan nanti atau **Pakai di Studio** kalau hasilnya sudah siap. Kalau pratinjau terlihat bagus saat diam, tetap cek bahu dan pergelangan saat lengan menekuk.

## OBS dan TikTok LIVE Studio

![Panel Siaran dengan tombol Nyalakan server, daftar pemeriksaan koneksi, URL OBS, dan kontrol TikTok Capture](docs/images/siaran.png)

1. Pastikan rig sudah dipakai di Studio. Dari menu **Siaran**, klik **Nyalakan server**. Ini hanya menyiapkan output lokal, bukan memulai live.
2. Tambahkan sumber sesuai aplikasi:

   | Aplikasi | Jenis sumber | Pengaturan |
   | --- | --- | --- |
   | **OBS Studio** | [Browser Source](https://obsproject.com/kb/browser-source) | Klik **Salin URL OBS**, tempel URL, lalu atur ukuran **900 × 700**. Latar transparan didukung. |
   | **TikTok LIVE Studio** | **Window Capture** | Klik **Buka TikTok Capture**, pilih jendela **Lxvoid TikTok Capture**, lalu pakai **Chroma Key** hanya kalau memilih layar hijau. Warna, preset, dan gambar latar kustom dari Studio juga tampil di Capture. Jangan gunakan **Add Link**. |

3. Biarkan Studio terbuka selama output dipakai. Gunakan **Cek siap siaran** untuk lihat apakah rig, input game, dan sambungan output lokal terdeteksi. Status terhubung bukan tanda sedang live.

## Pemecahan masalah

| Gejala | Yang perlu dicek |
| --- | --- |
| **OBS kosong atau URL lama tidak berfungsi** | Tutup dan buka Studio beta.4 sekali, nyalakan server, lalu salin URL OBS baru. Setelah itu, alamatnya tetap selama port lokal tidak bentrok. |
| **Yang muncul cuma meja** | Contoh biru saat startup hanya untuk pratinjau. Buka rig sendiri atau pilih **Pakai di Studio** dari Lab. |
| **Tangan tidak merespons saat main** | Di **Input game**, pilih jendela game yang sedang dipakai. Cek apakah inputnya terdeteksi di **Siaran**. |
| **TikTok menolak URL atau masih ada latar hijau** | Pakai **Window Capture**, bukan **Add Link**. Pilih jendela Capture yang masih terbuka. Jika memakai layar hijau, atur Chroma Key di TikTok LIVE Studio. |
| **Mulut tidak bereaksi atau mic salah** | Pilih perangkat yang benar di **Audio**, aktifkan kembali, dan lihat meter suara. Pakai headset saat mencoba **Tes Suara Langsung** agar suara tidak memantul ke mic. |

## Status Beta dan bantuan

Repo ini berisi dokumentasi dan unduhan Beta, bukan kode sumber Studio. Backend Studio dan deteksi awal rig berjalan lokal. Aset karakter privat tidak disertakan di installer publik.

Kalau ada masalah, [buka issue](https://github.com/rangga1455/lxvoid-overlay-studio/issues) dan sertakan versi Beta, versi Windows, langkah untuk mengulangi masalah, serta hasil yang muncul. Tambahkan screenshot bila membantu, tanpa data akun, rekaman mic, atau aset privat.

Dibuat oleh **rasyhz**.
