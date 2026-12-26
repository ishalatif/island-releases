# Island for Windows

**Island** adalah overlay **Dynamic Island** minimalis untuk Windows 10 & 11 — menggabungkan kontrol musik live, iOS-style Split Pill, indikator privasi Kamera & Mikrofon, Command Palette (`Ctrl+K`), File Shelf & PDF Tools offline, pengingat kerja fleksibel, hingga 15 desktop pet interaktif dalam satu pill ringan di bagian atas layar.

[![Download Latest](https://img.shields.io/github/v/release/ishalatif/island-releases?label=Download%20Latest&color=2563eb&style=for-the-badge)](https://github.com/ishalatif/island-releases/releases/latest)
[![Windows 10 / 11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=for-the-badge)](https://github.com/ishalatif/island-releases/releases/latest)

<p align="center">
  <img src="docs/screenshots/01-compact-split-pill.png" alt="Island Split Pill — Focus Timer & Media Live Activity" width="620" />
</p>

> **Tentang Repository Ini:** `ishalatif/island-releases` adalah repository rilis publik resmi **Island** untuk mengunduh installer Windows (`.exe`) dan menyediakan pembaruan otomatis (*auto-update*) langsung di dalam aplikasi.

---

## Cara Download & Install (Windows 10 / 11)

### Langkah 1 — Download Installer
1. Buka halaman rilis terbaru: **[Download Island Latest Release](https://github.com/ishalatif/island-releases/releases/latest)**.
2. Gulir ke bagian **Assets** di paling bawah halaman rilis.
3. Klik dan download file installer:
   - **`Island_0.3.0_x64-setup.exe`** *(atau versi terbaru `Island_*_x64-setup.exe` yang tersedia)*.

### Langkah 2 — Install di Windows
1. Klik dua kali file `Island_*_x64-setup.exe` yang sudah selesai diunduh.
2. Jika muncul jendela biru **Windows Defender SmartScreen** (*"Windows protected your PC"*):
   - Klik **More info** (Informasi selengkapnya)
   - Klik **Run anyway** (Tetap jalankan)
   - *(Peringatan ini wajar muncul pada aplikasi indie/open-source Windows yang belum menggunakan sertifikat EV berbayar. Seluruh installer di sini di-build otomatis melalui GitHub Actions.)*
3. Ikuti proses instalasi sampai selesai.
4. Setelah terbuka, **Island** akan muncul di bagian atas tengah layar dan ikonnya berada di **System Tray** (pojok kanan bawah taskbar).

### Langkah 3 — Update Otomatis di Dalam Aplikasi
Setelah terpasang, kamu tidak perlu download ulang secara manual saat ada versi baru:
1. Buka Island (klik pill atau tekan **`Alt + Space`**).
2. Klik ikon **Settings** (ikon slider di bar atas) → pilih tab **System**.
3. Klik tombol **Check Update**. Island akan otomatis mengunduh, memverifikasi tanda tangan file, dan memasang versi terbaru.

<p align="center">
  <img src="docs/screenshots/05-settings-update.png" alt="Settings System — Global Shortcuts, Check Update, dan 1-File Backup" width="560" />
</p>

---

## Tampilan Aplikasi (Screenshots)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/02-media-expanded.png" alt="Kontrol Media Now Playing" />
      <br />
      <sub><strong>Now Playing & Lyrics</strong> — Kontrol Spotify, Chrome, Edge, YouTube, Apple Music, VLC + lirik tersinkronisasi</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/03-pet-color-studio.png" alt="15 Desktop Pets & Color Studio" />
      <br />
      <sub><strong>15 Desktop Pets & Color Studio</strong> — Pilih pet favorit, kustomisasi warna, blush, XP & mini-game</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/04-command-palette.png" alt="Command Palette Ctrl+K" />
      <br />
      <sub><strong>Command Palette (<code>Ctrl+K</code>)</strong> — Cari aplikasi, hitung cepat/persen, konversi unit & zona waktu, buat QR/password</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/05-settings-update.png" alt="Auto-Update & Backup" />
      <br />
      <sub><strong>Auto-Update & 1-File Backup</strong> — Update 1 klik langsung dari aplikasi & cadangkan semua pengaturan/catatan</sub>
    </td>
  </tr>
</table>

---

## Shortcut Keyboard Utama

| Shortcut | Fungsi |
| --- | --- |
| **`Alt + Space`** | Buka / tutup Island dari aplikasi mana pun |
| **`Ctrl + K`** | Buka **Command Palette** (pencarian cepat, kalkulator, konverter, generator) |
| **`Alt + M`** | **Hardware Mic Mute / Unmute** global 1 klik |
| **`Alt + P`** | **Screen-Share Privacy Shield** (sembunyikan ikon desktop & samarkan Notes/Clipboard saat presentasi) |
| **`Alt + T`** | **Pin Any Window** (sematkan jendela aktif selalu di paling atas / Always-on-Top) |

---

## Fitur Utama

- **iOS-Style Dynamic Island & Split Pill**: Mendukung mode **Notch** maupun **Floating Pill** (4 tema: *Matte*, *Glass*, *Midnight*, *Light*), otomatis membelah jadi 2 pill saat 2 aktivitas berjalan bersamaan, dilengkapi kontrol Play/Pause/Next saat hover & Progress Ring untuk Focus Timer.
- **Live Camera (🟢) & Mic (🟠) Privacy Dots**: Mendeteksi aplikasi yang sedang memakai kamera/mikrofon (Zoom, Google Meet, Teams, Discord, OBS) lengkap dengan durasi panggilan dan tombol Mute instan.
- **Weather "At a Glance"**: Menampilkan suhu & cuaca kota pilihan (`☀️ 29°`) langsung di Idle Pill (bisa diaktifkan di **Settings → System**).
- **Kontrol Media & Lirik**: Terintegrasi native dengan Windows Media (Spotify, Browser, VLC, dll.), efek *album-art glow*, dan lirik live.
- **Produktivitas Kerja Fleksibel**:
  - **Focus Timer, Shift Tracker & World Clocks**: Timer fokus kustom, ambient sound, absen Clock-In/Break/Clock-Out dengan estimasi jam selesai, jam dunia lintas zona waktu, serta jadwal `.ics`.
  - **Apps Launcher & 1-Click Work Modes**: Jalankan preset kerja (*Cafe WFA*, *Deep Work*, *Client Call*) dalam 1 klik.
  - **Magic Drop Zone, File Shelf, PDF Pro & Phone QR AirDrop**: Tarik file langsung ke Notch untuk kompres/gabung/pisah PDF, konversi gambar/dokumen 100% offline, atau kirim file HP ↔ PC lewat QR Wi-Fi lokal.
  - **Clipboard 2.0, Snippets, Notes & Tasks**: Riwayat teks & gambar clipboard, catatan cepat, checklist harian, serta 1-klik **Copy Daily Standup**.
  - **Caffeine (Keep Awake)**: Tahan layar tetap menyala dengan timer kustom atau otomatis saat download/ekstrak file berlangsung.
- **Wellness & 15 Desktop Pets**: Pengingat minum air, istirahat mata 20-20-20, latihan napas *Box Breathing*, *Spin the Wheel*, serta 15 pet interaktif lengkap dengan **Color Studio** dan mini-game.

---

## Tanya Jawab (FAQ)

- **Apakah aplikasi ini gratis dan aman?**
  Ya, 100% gratis. Fitur File Shelf, PDF Pro, Clipboard, Notes, dan konverter bekerja lokal (offline) di perangkat kamu.
- **Kenapa muncul Windows SmartScreen saat install pertama kali?**
  Karena installer belum menggunakan sertifikat *EV Code Signing* berbayar. Klik **More info** → **Run anyway** untuk melanjutkan instalasi.
- **Bagaimana cara backup data sebelum ganti laptop?**
  Buka **Settings → System** → klik **Export** untuk menyimpan seluruh pengaturan, catatan, tugas, shortcut, dan XP pet ke dalam 1 file JSON, lalu **Import** di perangkat baru.
- **Ingin lapor bug atau usul fitur?**
  Silakan buka tab [Issues](https://github.com/ishalatif/island-releases/issues) di repository ini.
