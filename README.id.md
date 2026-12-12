<div align="center">

<!-- HEADER BANNER -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,35&height=220&section=header&text=Kazama%20Windows&fontSize=70&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Windows%20Server%20%7C%20RDP%20over%20Tailscale&descAlignY=58&descSize=19"/>

<!-- TYPING ANIMATION -->
<a href="https://github.com/kazamaofficial-git">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=61DAFB&center=true&vCenter=true&random=false&width=650&height=50&lines=Selamat+datang+di+Kazama+Windows+%F0%9F%AA%9F;Windows+Server+lewat+RDP+%F0%9F%96%A5%EF%B8%8F;Akses+privat+lewat+Tailscale+%F0%9F%94%92;Storage+Booster+%26+tuning+performa+%F0%9F%A7%B9" alt="Typing SVG" />
</a>

<br/><br/>

<!-- SOCIAL BADGES -->
<p align="center">
  <a href="https://www.kazamasite.biz.id" target="_blank">
    <img src="https://img.shields.io/badge/🌐_Website-4285F4?style=for-the-badge&logoColor=white" alt="Website"/>
  </a>
  <a href="https://www.instagram.com/kazamaofficial.ig" target="_blank">
    <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
  </a>
  <a href="https://t.me/DhilzzKZ" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/>
  </a>
  <a href="https://t.me/kazamachannel" target="_blank">
    <img src="https://img.shields.io/badge/Channel-Updates-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Channel"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-Server%202025%20%7C%202022-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server"/>
  <img src="https://img.shields.io/badge/access-RDP%20%2F%20Tailscale-6366f1?style=for-the-badge" alt="RDP"/>
  <img src="https://img.shields.io/badge/lisensi-MIT-blue?style=for-the-badge" alt="MIT License"/>
</p>

<p align="center">🇬🇧 <a href="README.md">English</a> &nbsp;·&nbsp; 🇮🇩 Bahasa Indonesia</p>

</div>

<p align="center">
  <img src="assets/wallpaper.png" alt="Kazama Windows" width="100%"/>
</p>

---

# 💫 Tentang Kazama Windows

- 🪟 **Apa ini**: **desktop Windows Server** yang diakses dengan **Windows App** lewat **RDP** — di **Railway**, runner **GitHub Actions**, **mesin Windows sendiri**, host **Docker**, atau panel **Pterodactyl**
- 🔒 **Privat sejak awal**: akses lewat **Tailscale**; tidak perlu port RDP publik
- 🧹 **Storage Booster** dengan batas waktu · ⚡ **tuning performa** · 🔎 **self-test koneksi**
- ⚠️ **Ini desktop RDP, bukan VPS.** Tentang pembuat dan tim: [Kazama.md](Kazama.md)

---

## 📺 Video tutorial

<p align="center">
  <a href="https://youtu.be/CgaTOSZYbLY">
    <img src="https://img.youtube.com/vi/CgaTOSZYbLY/hqdefault.jpg" alt="Kazama Windows — video tutorial" width="480"/>
  </a><br/>
  <a href="https://youtu.be/CgaTOSZYbLY"><b>▶ Tonton tutorial langkah demi langkah di YouTube</b></a>
</p>

## 📑 Daftar isi

[Keunggulan](#highlights) · [Pilih cara menjalankan](#pick-your-way) · [Batasan](#limits) · [Mulai cepat](#quick-start) ·
[Hubungkan dengan Windows App](#connect) · [Storage Booster](#booster) · [Tuning performa](#tuning) · [Konfigurasi](#configuration) ·
[Keamanan](#security) · [Pemecahan masalah](#troubleshooting) · [FAQ](#faq) · [Struktur proyek](#structure) · [Lisensi](#license)

---

<a id="highlights"></a>
## ✨ Keunggulan

- 🪟 **Windows Server 2025 / 2022** — pilih `windows-latest`, `windows-2025`, atau `windows-2022`
- 🔐 **`RDP_PASSWORD` wajib** — divalidasi sebelum apa pun dijalankan
- 🔒 **Akses privat dengan Tailscale** — tidak perlu membuka port RDP publik
- 🧹 **Storage Booster** — membebaskan ruang disk (`safe` / `deep` / `max`), Chrome dipertahankan, ada **batas waktu**, dan berjalan *setelah* koneksi siap
- ⚡ **Tuning performa** untuk Windows yang diemulasi (Railway tanpa KVM)
- 🔎 **Self-test koneksi** di job summary — menunjukkan persis pemeriksaan mana yang gagal
- 🌍 Pesan English + Indonesia · 🎨 Wallpaper Kazama · 🧩 paket Chocolatey opsional

---

<a id="pick-your-way"></a>
## 🧭 Pilih cara menjalankan

| Di mana | Windows berjalan… | Kecepatan | GPU | Persisten | Mulai dari |
|---|---|---|---|---|---|
| **A · Railway** | di dalam QEMU, **emulasi software** | lambat | ❌ | ✅ Volume `/storage` | [Railway](#railway) |
| **B · GitHub Actions** | VM runner asli | cepat | ❌ | ❌ maks 6 jam, terhapus setelahnya | [Actions](#actions) |
| **C · Mesin Windows milik Anda** (Server, 10/11 Pro, VM Windows di cloud) | **native — tanpa VM** | penuh | ✅ GPU asli | ✅ mesin Anda sendiri | [Native](#native) |
| **D · Host Linux dengan KVM + Docker** | di dalam QEMU **dengan KVM** | hampir native | hanya dengan passthrough sendiri | ✅ volume Docker | [Docker](#docker) |
| **E · Panel Pterodactyl** | di dalam QEMU (node dedicated yang dilonggarkan) | lambat tanpa KVM | ❌ | ✅ Mount `/storage` | [pterodactyl/](pterodactyl/README.id.md) |
| **macOS** | tidak bisa menjadi host (Docker Desktop tanpa KVM) | — | — | — | pakai Mac sebagai **klien RDP** |

> **Cepat dan tanpa risiko GitHub?** Pilih **C** (mesin Windows yang Anda kuasai) atau **D** (server Linux dengan KVM).

---

<a id="limits"></a>
## ⚠️ Batasan yang jujur

- **Railway lambat.** Tanpa `/dev/kvm` → emulasi software: instalasi pertama bisa **berjam-jam**. Butuh juga **Volume di `/storage`** (sekitar 20–30 GB) dan **RAM ≥ 4 GB** — cek plan Anda.
- **GitHub Actions tidak dimaksudkan untuk ini.** Syarat GitHub membatasi Actions untuk build/test/deploy proyek Anda; memakainya sebagai remote desktop bisa membuat repo atau akun **disuspend**. Pakai repo privat yang siap dikorbankan — atau pilih C / D.
- **Bukan VPS.** Satu desktop Windows lewat RDP; tanpa jaminan server persisten.
- Lisensi dan aktivasi Windows adalah tanggung jawab Anda.

---

<a id="quick-start"></a>
## 🚀 Mulai cepat

<a id="railway"></a>
### 🚂 A · Railway

1. **Fork** repository ini lalu hubungkan ke project Railway baru.
2. **Variables:** isi `RDP_PASSWORD` (wajib). Opsional: `WINDOWS_VERSION`, `TAILSCALE_AUTHKEY`.
3. **Settings → Volumes:** tambahkan Volume di **`/storage`**.
4. **Pilih cara terhubung:**
   - **Tailscale (disarankan, privat):** isi `TAILSCALE_AUTHKEY` — tidak ada yang dibuka ke publik.
   - **TCP Proxy publik:** **Settings → Networking → TCP Proxy**, port **`3389`** (bukan `22` seperti di screenshot).

   <img src="assets/tcp-port.png" alt="Tambah TCP Proxy" width="420"/>
5. Isi `RAILWAY_DEPLOYMENT_DRAINING_SECONDS=60` agar Windows bisa mati dengan bersih saat redeploy.
6. **Deploy** dan pantau **Deploy Logs** sampai Windows selesai terinstal dan menyala.

> 🔴 Baris merah seperti *"KVM acceleration is not available"* atau *"failed to create bridge … NET_ADMIN"* adalah **peringatan normal** di Railway — instalasi tetap lanjut.

<a id="actions"></a>
### ⚙️ B · GitHub Actions (Tailscale)

1. Buat repository **privat** dari repo ini.
2. Buat auth key Tailscale (**Reusable** + **Ephemeral**) → <https://login.tailscale.com/admin/settings/keys>.
3. **Settings → Secrets and variables → Actions → Secrets:** `RDP_PASSWORD` dan `TAILSCALE_AUTHKEY`. (Variables dengan nama sama bisa jadi cadangan tetapi **tidak disamarkan**.)
4. **Actions → "Kazama Windows RDP (Tailscale)" → Run workflow** → pilih **windows-latest**, **windows-2025**, atau **windows-2022**.
5. Buka log/summary run untuk alamatnya, pastikan Tailscale aktif di perangkat **Anda**, lalu [hubungkan](#connect).

**Urutan kerja workflow:** siapkan RDP dan user → pasang Tailscale → cetak detail koneksi → **jalankan self-test RDP** → **baru** jalankan Storage Booster (Anda sudah bisa terhubung selagi ia bekerja) → jaga sesi tetap hidup sampai batas waktu, idle timeout, atau Anda membatalkan run.

| Input | Default | Arti |
|---|---|---|
| `windows` | `windows-latest` | `windows-latest` · `windows-2025` · `windows-2022` |
| `boost` | `max` | Storage Booster: `off` · `safe` · `deep` · `max` |
| `boost_max_minutes` | `20` | Batas waktu booster; langkah berikutnya dilewati (`0` = tanpa batas) |
| `slow_cleanup` | `false` | Booster `deep`/`max`: juga pembersihan DISM + hapus event log (lambat, hasil kecil) |
| `keep` | `chrome` | Aplikasi yang **tidak** boleh dihapus `max` (id dipisah koma, lihat `windows/kazama-catalog.psd1`) |
| `nla` | `true` | Network Level Authentication. **Matikan** hanya untuk mengatasi "kredensial ditolak" (aman hanya lewat Tailscale) |
| `duration` | `330` | Lama sesi dalam menit, **dihitung sejak awal job** (maks 345) |
| `idle_timeout` | `30` | Berhenti setelah N menit tanpa sesi RDP aktif (`0` = tidak pernah) |
| `username` | `kazama` | User RDP (`runneradmin` adalah akun bawaan runner — lihat [Pemecahan masalah](#troubleshooting)) |
| `tailscale_hostname` | `kazama-win-<run id>` | Nama mesin di tailnet Anda |
| `packages` | — | Paket Chocolatey tambahan, mis. `googlechrome,vscode` |
| `save_files` | `false` | Unggah Desktop + Documents sebagai artifact saat sesi selesai |
| `language` | `en` | `en` atau `id` |

<a id="native"></a>
### 🪟 C · Mesin Windows sendiri (tanpa VM)

Di Windows Server / Windows 10-11 **Pro** asli **tidak ada virtual machine dan tidak ada emulasi** — kecepatan penuh dan GPU asli host.

1. Unduh repository ini (ZIP atau `git clone`) ke mesin tersebut.
2. Buka **PowerShell sebagai Administrator** di foldernya lalu jalankan:

   ```powershell
   powershell -ExecutionPolicy Bypass -File windows\install-windows.ps1 -Username kazama -TailscaleAuthKey tskey-auth-xxxx -Booster safe
   ```
3. Masukkan password saat diminta (tidak pernah muncul di command line), lalu hubungkan dengan **Windows App** ke PC name yang dicetak di akhir.

Opsi: `-Booster off|safe|deep|max` · `-Tune off|light|max` · `-Language en|id` · `-Keep chrome,…` · `-SkipWallpaper` (hilangkan `-TailscaleAuthKey` untuk melewati Tailscale). Windows **Home** tidak bisa menjadi host Remote Desktop.

<a id="docker"></a>
### 🐳 D · Docker di host Linux dengan KVM

```bash
git clone https://github.com/kazamaofficial-git/kazama-windows && cd kazama-windows
RDP_PASSWORD='Str0ng#Pass9' docker compose up --build
# web viewer: http://localhost:8006   ·   RDP: localhost:3389
```

Cek KVM dulu (`kvm-ok` / `ls /dev/kvm`); banyak VPS murah tanpa nested KVM. Opsional: `TAILSCALE_AUTHKEY`, `BOOSTER_MODE`, `KAZAMA_TUNE`, `WINDOWS_VERSION`.

### 🦅 E · Pterodactyl

Egg dan panduan lengkap ada di **[pterodactyl/](pterodactyl/README.id.md)**. Wings standar tidak bisa menjalankan Windows-di-QEMU; panduannya menjelaskan persis apa yang harus diizinkan node dedicated.

---

<a id="connect"></a>
## 🔌 Hubungkan dengan Windows App

1. Jika memakai Tailscale, pastikan aktif di perangkat Anda dan masuk ke **tailnet yang sama**.
2. **Windows App → + → PC.**
3. **PC name:** IP / nama mesin Tailscale — atau, untuk TCP Proxy Railway, `<domain-proxy>:<port-proxy>`.
4. **User account → Add user account:** username = `RDP_USERNAME` (default `kazama`), password = `RDP_PASSWORD`.
5. Simpan, hubungkan, setujui peringatan sertifikat.

> 💡 Jika Windows App bilang **kredensial salah**, masuk sebagai `NAMA_KOMPUTER\kazama` (nama komputer dicetak di job summary) atau `.\kazama`.

---

<a id="booster"></a>
## 🧹 Storage Booster

Membebaskan ruang `C:` dan menampilkan **ruang kosong sebelum → sesudah** beserta **lama tiap langkah**.

| Mode | Yang dilakukan |
|---|---|
| **safe** | file sementara, crash dump, cache Windows Update + Delivery Optimization, laporan error, log CBS, cache Edge/Chrome, cache npm/pip, Recycle Bin |
| **deep** | *safe* + file hibernasi, shadow copy, `Windows.old`, cache paket installer |
| **max** | *deep* + **menghapus aplikasi/SDK di [`windows/kazama-catalog.psd1`](windows/kazama-catalog.psd1)**: Visual Studio, Android SDK, Haskell, Miniconda, MSYS2, R + Rtools, Julia, Unity, Rust, MySQL, PostgreSQL, MongoDB, Cosmos DB Emulator, Edge, Firefox |

- 🟢 **Google Chrome selalu dipertahankan** (dipasang dulu jika Edge akan dihapus). Lindungi yang lain dengan `keep` / `BOOSTER_KEEP`, mis. `chrome,visualstudio`.
- ⏱️ **Batas waktu** (`boost_max_minutes`, default 20): langkah yang akan mulai setelahnya dilewati dan dicantumkan. Katalog diurutkan **hasil terbesar dulu**, jadi hanya item kecil yang lambat yang terpotong.
- 🚀 **Hapus lebih cepat:** folder dihapus paralel dengan `rd`, dan scanning real-time Defender + Search indexing **dijeda selama booster berjalan** (dipulihkan di akhir).
- 🐌 **Tambahan opsional:** pembersihan DISM dan hapus event log lambat dengan hasil kecil → `slow_cleanup` / `KZ_SLOW_CLEANUP=true` (`KZ_DISM_RESETBASE=true` menambah `/ResetBase`).
- 🧭 Tiap entri katalog hanya jalan bila benar-benar terpasang; folder berversi (`R-4.3.x`, `Visual Studio\2022`) dicocokkan dengan wildcard, jadi satu katalog cocok untuk semua versi Windows. Windows 2022 / 2025 terdeteksi dari nomor build.
- `safe` hanya membersihkan cache — hasilnya kecil. Hasil besar datang dari `max`. `deep` / `max` untuk desktop **sekali pakai**.
- Railway/native: shortcut desktop **Kazama Storage Booster** dan jadwal opsional; log di `C:\Kazama\booster.log`, pengaturan di `C:\Kazama\kazama.conf`.

<a id="tuning"></a>
## ⚡ Tuning performa (`KAZAMA_TUNE`)

Di Windows yang diemulasi (Railway) sebagian besar CPU terbuang untuk pekerjaan latar belakang. `windows/kazama-tune.ps1` mematikannya:

| Level | Yang dilakukan |
|---|---|
| `off` | tidak ada |
| `light` *(default Railway)* | power plan High performance, Server Manager tidak dibuka saat logon, service telemetri/indexing/SysMain/error reporting mati, tanpa task maintenance, efek visual minimal, tanpa update timestamp akses NTFS |
| `max` | `light` + Defender real-time dan Windows Update **mati** (kurang aman — hanya desktop sekali pakai) |

---

<a id="configuration"></a>
## 🌱 Konfigurasi

### Variabel Railway (dan environment Docker / Pterodactyl)

| Variabel | Default | Keterangan |
|---|---|---|
| `RDP_PASSWORD` ✅ | — | Min 8 karakter, 3 dari huruf kecil/BESAR/angka/simbol, **tanpa spasi atau `< > & " '`**, tidak boleh memuat username |
| `RDP_USERNAME` | `kazama` | Akun administrator yang dibuat saat instalasi |
| `WINDOWS_VERSION` | `windows-latest` | `windows-latest` (Server 2025), `windows-2025`, `windows-2022` |
| `TAILSCALE_AUTHKEY` | — | Key reusable + ephemeral → RDP privat lewat Tailscale |
| `TAILSCALE_HOSTNAME` | `kazama-windows` | Nama mesin di tailnet Anda |
| `BOOSTER_MODE` | `safe` | `off` · `safe` · `deep` · `max` |
| `BOOSTER_SCHEDULE` | `weekly` | `off` · `daily` · `weekly` (03:00, di dalam Windows) |
| `BOOSTER_KEEP` | `chrome` | Id katalog yang tidak boleh dihapus `max` |
| `KAZAMA_TUNE` | `light` | `off` · `light` · `max` |
| `KAZAMA_WALLPAPER` | `true` | Terapkan wallpaper Kazama saat logon pertama tiap user |
| `RAM_SIZE` / `CPU_CORES` / `DISK_SIZE` | `4G` / `2` / `40G` | Resource VM (harus muat di plan / Volume) |
| `APP_LANG` | `en` | Bahasa log: `en` atau `id` |
| `RAILWAY_DEPLOYMENT_DRAINING_SECONDS` | — | Isi `60` agar Windows mati dengan bersih saat redeploy |

> ℹ️ `RDP_PASSWORD`, `RDP_USERNAME`, `WINDOWS_VERSION`, dan pengaturan booster/tune/wallpaper hanya berlaku saat **instalasi pertama**. Ganti password nanti di dalam Windows; untuk mengganti versi Windows, hapus isi Volume.

### Secrets GitHub Actions

| Secret | Wajib | Keterangan |
|---|---|---|
| `RDP_PASSWORD` | ✅ | Aturan sama seperti di atas |
| `TAILSCALE_AUTHKEY` | ✅ | Auth key Tailscale reusable + ephemeral |

Pengaturan upstream lain (`LANGUAGE`, `KEYBOARD`, `REGION`, …) diteruskan apa adanya — lihat [dockur/windows](https://github.com/dockur/windows).

---

<a id="security"></a>
## 🔒 Keamanan

- RDP publik terus dipindai orang — pakai **password panjang dan unik** dan utamakan **Tailscale**. NLA tetap aktif kecuali Anda mematikannya.
- Web viewer (port 8006) **tanpa password**: jangan beri domain publik. Lewat Tailscale ia privat.
- Simpan key dan password di Variables Railway / **Secrets** GitHub, jangan di repository.
- `KAZAMA_TUNE=max`, booster `deep`/`max`, dan jeda Defender untuk desktop **sekali pakai**.

---

<a id="troubleshooting"></a>
## 🩺 Pemecahan masalah

| Masalah | Yang dilakukan |
|---|---|
| **Windows App tidak bisa terhubung / "login failed"** (Actions) | 1) Buka job summary → **RDP self-test**: baris pertama berstatus `FAIL` adalah penyebabnya. 2) Tailscale harus aktif di perangkat **Anda**, tailnet yang sama. 3) Masuk sebagai `NAMA_KOMPUTER\kazama` atau `.\kazama`. 4) Coba `username: runneradmin` — akun bawaan runner — dengan `RDP_PASSWORD` Anda (workflow hanya mereset password-nya). 5) Pilihan terakhir: jalankan dengan `nla` **mati**. |
| Pembuatan user gagal di log | Error mencantumkan **setiap** metode yang dicoba (`New-LocalUser`, `net user`, ADSI) beserta pesan Windows yang persis — biasanya aturan kebijakan password. Pakai password yang lebih kuat. |
| Booster terlalu lama | Turunkan `boost_max_minutes`, pakai `boost: safe`/`deep`, atau lindungi entri besar dengan `keep`. Kolom **Time** di job summary menunjukkan langkah mana yang lambat. |
| Baris merah di log Railway | Normal: tanpa KVM / `NET_ADMIN` — lihat [FAQ](#faq). Khawatir hanya jika container restart. |
| Container langsung berhenti (Railway) | Log menjelaskan penyebabnya — `RDP_PASSWORD` kosong/lemah atau `WINDOWS_VERSION` tidak didukung. |
| Windows diinstal ulang tiap deploy (Railway) | Belum ada Volume di `/storage`. |
| `RDP_PASSWORD is missing` (Actions) | Tambahkan di **Settings → Secrets and variables → Actions**. |
| Mengganti password tidak berpengaruh | Hanya berlaku saat instalasi pertama — ubah di dalam Windows. |

---

<a id="faq"></a>
## ❓ FAQ

**Kenapa ada baris merah di log Railway tapi container tetap jalan?** Itu peringatan dari image upstream: *"KVM acceleration is not available"* (Railway tidak punya `/dev/kvm`) dan *"failed to create bridge … NET_ADMIN"* (container tanpa hak istimewa). Windows lanjut dengan emulasi software dan jaringan user-mode; port RDP 3389 tetap diteruskan.

**Bisa menambah GPU di Railway?** Tidak. Railway menjalankan container tanpa hak istimewa (dukungan mereka menyatakan tidak ada `/dev/kvm`, container privileged, atau nested virtualization). GPU butuh host yang mengeksposnya — opsi **C** (Windows native) atau host Linux sendiri.

**Bisa menghilangkan virtual machine-nya?** Tidak di Railway: Windows butuh kernelnya sendiri. Hanya opsi **C** yang *tanpa* VM.

**Kenapa booster berjalan setelah koneksi siap?** Agar Anda bisa langsung terhubung; booster bekerja di latar belakang sesi dan dibatasi `boost_max_minutes`.

**Bagaimana membuat Railway tidak terlalu lambat?** `KAZAMA_TUNE=light|max`, aplikasi lebih sedikit, `BOOSTER_MODE=max` untuk ruang. Tetap lambat tanpa KVM.

---

<a id="structure"></a>
## 🗂️ Struktur proyek

```text
.
├── Kazama.md                        # tentang Kazama Tech (profil)
├── Dockerfile                       # image Railway / Docker / Pterodactyl (dockurr/windows + Kazama + Tailscale)
├── compose.yml                      # Docker di host Linux dengan KVM
├── railway.json · railway-template.json
├── rootfs/usr/local/
│   ├── bin/kazama-entrypoint        # validasi, pemetaan versi, Tailscale, konfigurasi OEM
│   └── lib/kazama/common.sh         # i18n (en/id) + logging
├── windows/                         # berjalan DI DALAM Windows
│   ├── install.bat                  # Railway: dijalankan dockur di akhir instalasi
│   ├── install-windows.ps1          # pasang di mesin Windows sendiri (tanpa VM)
│   ├── kazama-setup.ps1             # task wallpaper, shortcut + jadwal booster, tuning
│   ├── kazama-booster.ps1           # Storage Booster (safe / deep / max)
│   ├── kazama-catalog.psd1          # aplikasi & SDK yang dihapus `max` (bisa diedit, berurutan)
│   ├── kazama-tune.ps1              # tuning performa untuk Windows emulasi
│   └── kazama-wallpaper.ps1         # wallpaper per user
├── scripts/                         # skrip runner GitHub Actions
│   ├── Kazama.psm1                  # helper bersama (i18n, peringatan, user lokal, grup)
│   ├── setup-rdp.ps1 · tunnel-tailscale.ps1 · show-connection.ps1
│   ├── diagnose-rdp.ps1             # self-test koneksi RDP
│   └── keepalive.ps1 · cleanup.ps1 · install-packages.ps1
├── pterodactyl/                     # egg + panduan lengkap (EN / ID)
├── assets/                          # wallpaper + screenshot
└── .github/workflows/
    ├── rdp.yml                      # workflow Actions (Tailscale)
    ├── ci.yml                       # ShellCheck + sintaks PowerShell + cek egg + build Docker
    └── publish.yml                  # publikasi image ke GHCR
```

---

# 🌐 Lainnya dari Kazama

<p align="center">
  <a href="https://github.com/kazamaofficial-git/kazama-macos">
    <img src="https://github-readme-stats.shion.dev/api/pin/?username=kazamaofficial-git&repo=kazama-macos&theme=tokyonight&hide_border=false" alt="Kazama macOS" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/kazamaofficial-git/railway-ubuntu-ssh">
    <img src="https://github-readme-stats.shion.dev/api/pin/?username=kazamaofficial-git&repo=railway-ubuntu-ssh&theme=tokyonight&hide_border=false" alt="Kazama Ubuntu SSH" />
  </a>
</p>

---

# 💳 Dukungan & Pembayaran (QRIS)

<div align="center">
  <p>Dukung proyek open-source dan layanan Kazama Tech dengan kode QRIS All Payment di bawah ini:</p>
  <br/>
  <img src="https://www.kazamasite.biz.id/images/qris.jpg" alt="Kazama Tech QRIS Payment" width="300px" style="border-radius: 12px; box-shadow: 0px 4px 12px rgba(0,0,0,0.3);"/>
  <br/><br/>
  <p><i>Scan dengan GoPay, OVO, Dana, ShopeePay, LinkAja, atau aplikasi mobile banking pilihan Anda.</i></p>
</div>


<a id="license"></a>
## 📄 Lisensi

MIT — lihat [LICENSE](LICENSE). Image container dibangun di atas [dockur/windows](https://github.com/dockur/windows) (MIT).

---

<div align="center">

### 👁️ Jumlah Pengunjung

[![Profile Views](https://komarev.com/ghpvc/?username=kazamaofficial-git&icon=0&color=0077B5&style=for-the-badge)](https://github.com/kazamaofficial-git)

<br/>

<sub><i>Dibuat dengan bangga, penuh semangat & kode — <b>Kazama Tech</b> ⚡ · <a href="https://github.com/kazamaofficial-git/kazama-windows">Repository</a> · <a href="https://youtu.be/CgaTOSZYbLY">Video tutorial</a></i></sub>

</div>
