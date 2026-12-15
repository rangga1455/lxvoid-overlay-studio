<img src="docs/images/lxvoid-logo.png" alt="Logo galaksi Lxvoid" width="80" height="80">

# Lxvoid Overlay Studio

Overlay karakter 2D untuk OBS dan TikTok LIVE Studio. Impor gambar karakter, atur rig lengannya, lalu gunakan keyboard, mouse, dan mikrofon untuk menggerakkannya. Studio berjalan lokal di Windows.

**Windows x64 · Beta · by rasyhz**

[**Unduh Setup.exe (39 MB)**](https://github.com/rangga1455/lxvoid-overlay-studio/releases/download/v0.2.0-beta.2/Lxvoid-Overlay-Studio-v0.2.0-beta.2-Setup.exe) · [Catatan Beta v0.2.0-beta.2](https://github.com/rangga1455/lxvoid-overlay-studio/releases/tag/v0.2.0-beta.2) · [Laporkan kendala](https://github.com/rangga1455/lxvoid-overlay-studio/issues)

![Pratinjau Lxvoid Overlay Studio dengan karakter contoh biru di depan keyboard dan mouse, serta panel Karakter di kanan](docs/images/studio.png)

*Studio: karakter contoh biru bisa dipakai untuk mencoba kontrol di pratinjau tanpa menyiapkan proyek.*

## Mulai dalam tiga langkah

1. **Pasang.** Jalankan `Setup.exe`, lalu buka **Lxvoid Overlay Studio Rust Beta** dari menu Start. Tidak perlu membuka file `.cmd`. Studio menggunakan Microsoft Edge; TikTok Capture menggunakan WebView2.
2. **Siapkan karakter.** Buka **Karakter → Auto-Rig Lab**, lalu pilih gambar PNG/JPG atau coba gambar contoh Lab. Gunakan Auto Rig untuk titik awal, sesuaikan sendi bila perlu, uji gerak, lalu pilih **Pakai di Studio**. Simpan sebagai preset jika ingin memakainya lagi.
3. **Siapkan input dan output.** Di **Audio**, pilih dan aktifkan mikrofon untuk lip-sync. Di **Input game**, pilih jendela game kalau ingin menguji respons keyboard dan mouse saat bermain. Buka **Siaran → Nyalakan server** untuk mengirim output.

## Auto-Rig Lab

![Auto-Rig Lab di langkah Uji gerak, dengan pratinjau karakter dan kontrol sendi lengan](docs/images/auto-rig-lab.png)

*Contoh bawaan Auto-Rig Lab: cek bahu, siku, dan pergelangan di beberapa pose sebelum memakai rig. Preset yang disimpan bisa dipakai lagi di Studio.*

Lab mendukung deteksi awal sendi, penyetelan manual, pencerminan sendi, perbandingan preset, penyimpanan draf, dan cadangan preset lokal. Studio juga menyediakan lip-sync vokal **A/I/U/E/O** serta **Tes Suara Langsung**. Analisis suara dan tes mic berjalan di perangkat, tanpa merekam atau mengunggah audio.

## Pasang ke OBS atau TikTok LIVE Studio

![Menu Siaran dengan server output nonaktif, pemeriksaan sambungan, tombol salin URL OBS, dan tombol TikTok Capture](docs/images/siaran.png)

*Siaran: server output mati setiap Studio baru dibuka. Menyalakannya hanya menyiapkan output lokal, bukan memulai live.*

| Aplikasi | Cara menambahkan overlay |
| --- | --- |
| **OBS Studio** | Setelah server dinyalakan, klik **Salin URL OBS**. Buat [Browser Source](https://obsproject.com/kb/browser-source), tempel URL, lalu atur ukuran **900 × 700**. Output mendukung latar transparan. |
| **TikTok LIVE Studio** | Setelah server dinyalakan, klik **Buka TikTok Capture**. Di TikTok LIVE Studio pilih **Window Capture**, bukan **Add Link**, lalu pilih jendela **Lxvoid TikTok Capture**. Gunakan Chroma Key untuk menghilangkan latar hijau. |

Biarkan Studio terbuka selama output dipakai. Kalau OBS kosong, periksa apakah server aktif dan salin ulang URL yang sekarang ditampilkan Studio. Kalau yang tampil hanya meja, gunakan rig dari Lab atau impor proyek `.lxrig.json`: karakter contoh saat pertama membuka Studio hanya untuk pratinjau.

## Catatan Beta

- Installer Windows belum ditandatangani dan kanal update otomatis belum aktif. Unduh versi terbaru hanya dari [GitHub Releases](https://github.com/rangga1455/lxvoid-overlay-studio/releases).
- Jika menemukan bug, sertakan versi aplikasi, langkah untuk mengulangnya, serta hasil yang seharusnya dan yang muncul. Jangan sertakan aset privat, data akun, atau rekaman mic di laporan publik.

Dibuat oleh **rasyhz**.

