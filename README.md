# MusPro Hub

Workspace multi-akun Muse lintas platform untuk **macOS (Apple Silicon)**, **Windows (64-bit)**, **Android (APK)**, dan **VPS Linux 24/7**.

## 📦 Download Terbaru (v1.2.4)

| Platform | File | Download |
| --- | --- | --- |
| **macOS (Apple Silicon)** | `MusPro.Hub-1.2.4-arm64.dmg` | [Unduh macOS (.dmg)](https://github.com/muspro-hub/MusPro-Hub/releases/download/MusPro-Hub-v1.2.4/MusPro.Hub-1.2.4-arm64.dmg) |
| **Windows (64-bit)** | `MusPro.Hub.Setup.1.2.4.exe` | [Unduh Windows (.exe)](https://github.com/muspro-hub/MusPro-Hub/releases/download/MusPro-Hub-v1.2.4/MusPro.Hub.Setup.1.2.4.exe) |
| **Android** | `MusPro-Hub-1.2.4-android.apk` | [Unduh Android (.apk)](https://github.com/muspro-hub/MusPro-Hub/releases/download/MusPro-Hub-v1.2.4/MusPro-Hub-1.2.4-android.apk) |
| **VPS Linux (24/7)** | `MusPro-Hub-1.2.4-vps.tar.gz` | [Cara pasang di VPS](#%EF%B8%8F-pasang-di-vps-sendiri-247) |
| **Checksum** | `SHA256SUMS-1.2.4.txt` | [Lihat SHA-256](https://github.com/muspro-hub/MusPro-Hub/releases/download/MusPro-Hub-v1.2.4/SHA256SUMS-1.2.4.txt) |

👉 Lihat catatan rilis lengkap di halaman [Releases](https://github.com/muspro-hub/MusPro-Hub/releases).

## ✨ Fitur Utama
- **Multi-Akun Terisolasi** + pantau kuota (`% terpakai`) & sisa **Additional tokens**, plus **Pin** akun favorit di urutan teratas
- **Auto-Failover & Oper 1 Klik** otomatis saat kuota akun mendekati limit
- **Batch Prompt Queue (Antrean Massal)** — kirim 10–50 prompt sekaligus dibagi otomatis ke akun aktif
- **Mode Teks Hemat Data** (gambar, video asli, lampiran file, riwayat offline SQLite & pencarian global `⌘K` / `Ctrl+K`)
- **Browser Muse dari Mode Teks** — buka browser Muse sebagai popup interaktif 1 tap tanpa pindah ke tampilan asli
- **Live View (Tampilan Asli)** ramah layar sentuh Android & iOS + bar keyboard (Paste, Tab, Enter, Hapus, Esc), tersambung ulang otomatis setelah pindah tab
- **Proxy Global, Per-Akun, & Proxy Massal** (`SOCKS5` + Auth, `HTTP/HTTPS`, WireGuard `.conf`, SSH Tunnel), **WireGuard `.conf` per akun** + **Cek Semua IP/Kuota** (beberapa akun sekaligus) & Mode Direct
- **Spoofing Zona Waktu, Wilayah, & Bahasa** native di engine Chromium
- **Broadcast Side-by-Side**, **Galeri Media + Unduh ZIP**, Library Prompt/Skill, & **Grup Multi-AI** dengan Preset 1-Klik (Parallel, Review, Relay, Debate, **Diskusi Bebas N Ronde**) + **@mention** akun
- **Auto-Sleep Akun (Mode Hemat RAM)** + penanda **Browser aktif** di kartu akun, **Multi-Server Switcher**, **Log Aktivitas & Statistik Harian**
- **Backup Terenkripsi** (`.mhb`) AES-256-GCM & **Laporan/Auto-Alert Telegram**

## 🖥️ Pasang di VPS Sendiri (24/7)

Jalankan MusPro Hub nonstop di VPS milikmu, lalu buka dari HP/laptop kapan saja.

**Syarat:** Ubuntu 22.04/24.04 atau Debian 12 (amd64/arm64), RAM minimal 1 GB (disarankan 2 GB+), akses `root`/`sudo`.

**Pasang (satu perintah, salin ke terminal VPS):**
```bash
curl -fsSL https://github.com/muspro-hub/MusPro-Hub/releases/latest/download/install-muspro-hub-vps.sh | sudo bash
```

Pemasang otomatis: memasang Chrome & Node.js 22, mengatur **batas browser sesuai RAM**, membuat **swap 2 GB** bila RAM kecil, mengecek checksum paket, menyalakan server sebagai service, menyiapkan **Tailscale** (akses HTTPS aman, gratis), lalu menampilkan **Kode Pairing**.

- **Buka dari HP/laptop:** pasang aplikasi Tailscale dengan akun yang sama, lalu buka alamat yang muncul di akhir pemasangan (atau di aplikasi MusPro Hub Android/desktop: isi *Alamat server* & *Kode Pairing* di layar pairing).
- **Update:** jalankan lagi perintah yang sama. Data akun di `/var/lib/musprohub` tetap aman.
- **Kode pairing baru:** `sudo systemctl restart musprohub && sudo journalctl -u musprohub -n 20 --no-pager`
- **Tanpa Tailscale:** tambahkan `MUSEHUB_NO_TAILSCALE=1` sebelum `bash`, lalu akses lewat `ssh -L 7878:127.0.0.1:7878 root@IP-VPS` dan buka `http://localhost:7878`.

## 🛠️ Catatan Instalasi
- **macOS:** Buka `.dmg` → tarik **MusPro Hub** ke folder *Applications*. Jika muncul peringatan *unidentified developer*, klik kanan `MusPro Hub.app` → **Open** → **Open** (atau buka *System Settings → Privacy & Security → Open Anyway*).
- **Windows:** Jalankan `.exe`. Jika muncul peringatan *Windows SmartScreen*, klik **More info** → **Run anyway**.
- **Android:** Unduh `.apk`, aktifkan izin *Install unknown apps*, lalu instal.

---

> *MusPro Hub adalah proyek independen dan tidak berafiliasi dengan Meta.*
