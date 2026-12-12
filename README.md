<div align="center">

<!-- HEADER BANNER -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,35&height=220&section=header&text=Kazama%20Windows&fontSize=70&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Windows%20Server%20%7C%20RDP%20over%20Tailscale&descAlignY=58&descSize=19"/>

<!-- TYPING ANIMATION -->
<a href="https://github.com/kazamaofficial-git">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=61DAFB&center=true&vCenter=true&random=false&width=650&height=50&lines=Welcome+to+Kazama+Windows+%F0%9F%AA%9F;Windows+Server+over+RDP+%F0%9F%96%A5%EF%B8%8F;Private+access+over+Tailscale+%F0%9F%94%92;Storage+Booster+%26+performance+tuning+%F0%9F%A7%B9" alt="Typing SVG" />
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
  <img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="MIT License"/>
</p>

<p align="center">🇬🇧 English &nbsp;·&nbsp; 🇮🇩 <a href="README.id.md">Bahasa Indonesia</a></p>

</div>

<p align="center">
  <img src="assets/wallpaper.png" alt="Kazama Windows" width="100%"/>
</p>

---

# 💫 About Kazama Windows

- 🪟 **What it is**: a **Windows Server desktop** you reach with **Windows App** over **RDP** — on **Railway**, a **GitHub Actions** runner, your **own Windows machine**, a **Docker** host or a **Pterodactyl** panel
- 🔒 **Private by design**: access through **Tailscale**; no public RDP port needed
- 🧹 **Storage Booster** with a time limit · ⚡ **performance tuning** · 🔎 **connection self-test**
- ⚠️ **This is an RDP desktop, not a VPS.** About the author and the team: [Kazama.md](Kazama.md)

---

## 📺 Video tutorial

<p align="center">
  <a href="https://youtu.be/CgaTOSZYbLY">
    <img src="https://img.youtube.com/vi/CgaTOSZYbLY/hqdefault.jpg" alt="Kazama Windows — video tutorial" width="480"/>
  </a><br/>
  <a href="https://youtu.be/CgaTOSZYbLY"><b>▶ Watch the step-by-step tutorial on YouTube</b></a>
</p>

## 📑 Contents

[Highlights](#highlights) · [Pick your way to run it](#pick-your-way) · [Honest limits](#limits) · [Quick start](#quick-start) ·
[Connect with Windows App](#connect) · [Storage Booster](#booster) · [Performance tuning](#tuning) · [Configuration](#configuration) ·
[Security](#security) · [Troubleshooting](#troubleshooting) · [FAQ](#faq) · [Project structure](#structure) · [License](#license)

---

<a id="highlights"></a>
## ✨ Highlights

- 🪟 **Windows Server 2025 / 2022** — pick `windows-latest`, `windows-2025` or `windows-2022`
- 🔐 **Mandatory `RDP_PASSWORD`** — validated before anything starts
- 🔒 **Private access with Tailscale** — no public RDP port needed
- 🧹 **Storage Booster** — frees disk space (`safe` / `deep` / `max`), keeps Chrome, has a **time limit**, and runs *after* your connection is ready
- ⚡ **Performance tuning** for emulated Windows (Railway has no KVM)
- 🔎 **Connection self-test** in the job summary — shows exactly which check failed
- 🌍 English + Indonesian messages · 🎨 Kazama wallpaper · 🧩 optional Chocolatey packages

---

<a id="pick-your-way"></a>
## 🧭 Pick your way to run it

| Where | Windows runs… | Speed | GPU | Persistent | Start here |
|---|---|---|---|---|---|
| **A · Railway** | inside QEMU, **software emulation** | slow | ❌ | ✅ Volume `/storage` | [Railway](#railway) |
| **B · GitHub Actions** | real runner VM | fast | ❌ | ❌ max 6 h, wiped after | [Actions](#actions) |
| **C · Your own Windows machine** (Server, 10/11 Pro, cloud Windows VM) | **natively — no VM** | full | ✅ real GPU | ✅ it is your machine | [Native](#native) |
| **D · Linux host with KVM + Docker** | inside QEMU **with KVM** | near-native | only with your own passthrough | ✅ Docker volume | [Docker](#docker) |
| **E · Pterodactyl panel** | inside QEMU (relaxed dedicated node) | slow without KVM | ❌ | ✅ Mount `/storage` | [pterodactyl/](pterodactyl/README.md) |
| **macOS** | cannot host it (no KVM in Docker Desktop) | — | — | — | use the Mac as the **RDP client** |

> **Fast and without GitHub risk?** Choose **C** (a Windows machine you control) or **D** (a Linux box with KVM).

---

<a id="limits"></a>
## ⚠️ Honest limits

- **Railway is slow.** No `/dev/kvm` → software emulation: the first install can take **hours**. It also needs a **Volume at `/storage`** (about 20–30 GB) and **≥ 4 GB RAM** — check your plan.
- **GitHub Actions is not meant for this.** GitHub's terms limit Actions to building/testing/deploying your project; using it as a remote desktop can get the repository or account **suspended**. Use a private repo you can afford to lose — or pick C / D.
- **Not a VPS.** One Windows desktop over RDP; no persistent server guarantees.
- Windows licensing and activation are your responsibility.

---

<a id="quick-start"></a>
## 🚀 Quick start

<a id="railway"></a>
### 🚂 A · Railway

1. **Fork** this repository and connect it to a new Railway project.
2. **Variables:** set `RDP_PASSWORD` (required). Optional: `WINDOWS_VERSION`, `TAILSCALE_AUTHKEY`.
3. **Settings → Volumes:** add a Volume mounted at **`/storage`**.
4. **Choose how to connect:**
   - **Tailscale (recommended, private):** set `TAILSCALE_AUTHKEY` — nothing is exposed publicly.
   - **Public TCP Proxy:** **Settings → Networking → TCP Proxy**, port **`3389`** (not `22` as in the screenshot).

   <img src="assets/tcp-port.png" alt="Add TCP Proxy" width="420"/>
5. Add `RAILWAY_DEPLOYMENT_DRAINING_SECONDS=60` so Windows can shut down cleanly on redeploy.
6. **Deploy** and follow the **Deploy Logs** until Windows has installed and booted.

> 🔴 Red lines such as *"KVM acceleration is not available"* or *"failed to create bridge … NET_ADMIN"* are **normal warnings** on Railway — the install continues.

<a id="actions"></a>
### ⚙️ B · GitHub Actions (Tailscale)

1. Create a **private** repository from this one.
2. Create a Tailscale auth key (**Reusable** + **Ephemeral**) → <https://login.tailscale.com/admin/settings/keys>.
3. **Settings → Secrets and variables → Actions → Secrets:** `RDP_PASSWORD` and `TAILSCALE_AUTHKEY`. (Variables with the same names work as a fallback but are **not masked**.)
4. **Actions → "Kazama Windows RDP (Tailscale)" → Run workflow** → choose **windows-latest**, **windows-2025** or **windows-2022**.
5. Open the run's log/summary for the address, make sure Tailscale runs on **your** device, then [connect](#connect).

**What the workflow does, in this order:** set up RDP and the user → install Tailscale → print the connection details → **run the RDP self-test** → **then** run the Storage Booster (you can already connect while it works) → keep the session alive until the time limit, an idle timeout or you cancel the run.

| Input | Default | Meaning |
|---|---|---|
| `windows` | `windows-latest` | `windows-latest` · `windows-2025` · `windows-2022` |
| `boost` | `max` | Storage Booster: `off` · `safe` · `deep` · `max` |
| `boost_max_minutes` | `20` | Booster time limit; later steps are skipped (`0` = unlimited) |
| `slow_cleanup` | `false` | Booster `deep`/`max`: also DISM component cleanup + clear event logs (slow, small gain) |
| `keep` | `chrome` | Apps `max` must **not** remove (comma separated ids, see `windows/kazama-catalog.psd1`) |
| `nla` | `true` | Network Level Authentication. Turn **off** only to troubleshoot "credentials rejected" (safe only over Tailscale) |
| `duration` | `330` | Session length in minutes, **counted from the start of the job** (max 345) |
| `idle_timeout` | `30` | Stop after N minutes without an active RDP session (`0` = never) |
| `username` | `kazama` | RDP user (`runneradmin` is the runner's built-in account — see [Troubleshooting](#troubleshooting)) |
| `tailscale_hostname` | `kazama-win-<run id>` | Machine name in your tailnet |
| `packages` | — | Extra Chocolatey packages, e.g. `googlechrome,vscode` |
| `save_files` | `false` | Upload Desktop + Documents as an artifact when the session ends |
| `language` | `en` | `en` or `id` |

<a id="native"></a>
### 🪟 C · Your own Windows machine (no VM)

On a real Windows Server / Windows 10-11 **Pro** there is **no virtual machine and no emulation** — full speed and the host's real GPU.

1. Download this repository (ZIP or `git clone`) onto the machine.
2. Open **PowerShell as Administrator** in the folder and run:

   ```powershell
   powershell -ExecutionPolicy Bypass -File windows\install-windows.ps1 -Username kazama -TailscaleAuthKey tskey-auth-xxxx -Booster safe
   ```
3. Enter the password when asked (it never appears on the command line), then connect with **Windows App** to the PC name printed at the end.

Options: `-Booster off|safe|deep|max` · `-Tune off|light|max` · `-Language en|id` · `-Keep chrome,…` · `-SkipWallpaper` (omit `-TailscaleAuthKey` to skip Tailscale). Windows **Home** cannot host Remote Desktop.

<a id="docker"></a>
### 🐳 D · Docker on a Linux host with KVM

```bash
git clone https://github.com/kazamaofficial-git/kazama-windows && cd kazama-windows
RDP_PASSWORD='Str0ng#Pass9' docker compose up --build
# web viewer: http://localhost:8006   ·   RDP: localhost:3389
```

Check KVM first (`kvm-ok` / `ls /dev/kvm`); many cheap VPSes have no nested KVM. Optional: `TAILSCALE_AUTHKEY`, `BOOSTER_MODE`, `KAZAMA_TUNE`, `WINDOWS_VERSION`.

### 🦅 E · Pterodactyl

An egg and a complete guide are in **[pterodactyl/](pterodactyl/README.md)**. Stock Wings cannot run Windows-in-QEMU; the guide lists exactly what a dedicated node must allow.

---

<a id="connect"></a>
## 🔌 Connect with Windows App

1. If you use Tailscale, make sure it is running on your device and signed in to the **same tailnet**.
2. **Windows App → + → PC.**
3. **PC name:** the Tailscale IP / machine name — or, for the Railway TCP Proxy, `<proxy-domain>:<proxy-port>`.
4. **User account → Add user account:** username = `RDP_USERNAME` (default `kazama`), password = `RDP_PASSWORD`.
5. Save, connect, accept the certificate prompt.

> 💡 If Windows App says the **credentials are wrong**, sign in as `COMPUTERNAME\kazama` (the computer name is printed in the job summary) or `.\kazama`.

---

<a id="booster"></a>
## 🧹 Storage Booster

Frees disk space on `C:` and prints **free space before → after** with the **time each step took**.

| Mode | What it does |
|---|---|
| **safe** | temp files, crash dumps, Windows Update + Delivery Optimization caches, error reports, CBS logs, Edge/Chrome caches, npm/pip caches, Recycle Bin |
| **deep** | *safe* + hibernation file, shadow copies, `Windows.old`, installer package cache |
| **max** | *deep* + **removes the apps/SDKs in [`windows/kazama-catalog.psd1`](windows/kazama-catalog.psd1)**: Visual Studio, Android SDK, Haskell, Miniconda, MSYS2, R + Rtools, Julia, Unity, Rust, MySQL, PostgreSQL, MongoDB, Cosmos DB Emulator, Edge, Firefox |

- 🟢 **Google Chrome is always kept** (installed first if Edge is to be removed). Protect more with `keep` / `BOOSTER_KEEP`, e.g. `chrome,visualstudio`.
- ⏱️ **Time limit** (`boost_max_minutes`, default 20): steps that would start after it are skipped and listed. The catalog is ordered **biggest gain first**, so only the small, slow items get cut.
- 🚀 **Faster deletes:** folders are removed in parallel with `rd`, and Defender real-time scanning + Search indexing are **paused while it runs** (restored at the end).
- 🐌 **Opt-in extras:** DISM component cleanup and event-log clearing are slow with a small gain → `slow_cleanup` / `KZ_SLOW_CLEANUP=true` (`KZ_DISM_RESETBASE=true` adds `/ResetBase`).
- 🧭 Each catalog entry only runs when it is really installed; version folders (`R-4.3.x`, `Visual Studio\2022`) are matched with wildcards, so one catalog fits every Windows version. Windows 2022 / 2025 is detected from the build number.
- `safe` only clears caches — expect a small gain. The big wins come from `max`. `deep` / `max` are for **disposable** desktops.
- Railway/native: a desktop shortcut **Kazama Storage Booster** and an optional schedule; log in `C:\Kazama\booster.log`, settings in `C:\Kazama\kazama.conf`.

<a id="tuning"></a>
## ⚡ Performance tuning (`KAZAMA_TUNE`)

On emulated Windows (Railway) most CPU is wasted on background work. `windows/kazama-tune.ps1` switches it off:

| Level | What it does |
|---|---|
| `off` | nothing |
| `light` *(Railway default)* | High-performance power plan, Server Manager off at logon, telemetry/indexing/SysMain/error-reporting services off, no maintenance tasks, minimal visual effects, no NTFS last-access updates |
| `max` | `light` + Defender real-time and Windows Update **off** (less secure — disposable desktops only) |

---

<a id="configuration"></a>
## 🌱 Configuration

### Railway variables (and Docker / Pterodactyl environment)

| Variable | Default | Description |
|---|---|---|
| `RDP_PASSWORD` ✅ | — | 8+ chars, 3 of lower/UPPER/digits/symbols, **no spaces or `< > & " '`**, must not contain the username |
| `RDP_USERNAME` | `kazama` | Administrator account created at install |
| `WINDOWS_VERSION` | `windows-latest` | `windows-latest` (Server 2025), `windows-2025`, `windows-2022` |
| `TAILSCALE_AUTHKEY` | — | Reusable + ephemeral key → private RDP over Tailscale |
| `TAILSCALE_HOSTNAME` | `kazama-windows` | Machine name in your tailnet |
| `BOOSTER_MODE` | `safe` | `off` · `safe` · `deep` · `max` |
| `BOOSTER_SCHEDULE` | `weekly` | `off` · `daily` · `weekly` (03:00, inside Windows) |
| `BOOSTER_KEEP` | `chrome` | Catalog ids `max` must not remove |
| `KAZAMA_TUNE` | `light` | `off` · `light` · `max` |
| `KAZAMA_WALLPAPER` | `true` | Apply the Kazama wallpaper on each user's first logon |
| `RAM_SIZE` / `CPU_CORES` / `DISK_SIZE` | `4G` / `2` / `40G` | VM resources (must fit your plan / Volume) |
| `APP_LANG` | `en` | Log language: `en` or `id` |
| `RAILWAY_DEPLOYMENT_DRAINING_SECONDS` | — | Set to `60` for a clean Windows shutdown on redeploy |

> ℹ️ `RDP_PASSWORD`, `RDP_USERNAME`, `WINDOWS_VERSION` and the booster/tune/wallpaper settings apply **only at the first install**. Change the password later inside Windows; to change the Windows version, wipe the Volume.

### GitHub Actions secrets

| Secret | Required | Description |
|---|---|---|
| `RDP_PASSWORD` | ✅ | Same rules as above |
| `TAILSCALE_AUTHKEY` | ✅ | Reusable + ephemeral Tailscale auth key |

Other upstream settings (`LANGUAGE`, `KEYBOARD`, `REGION`, …) pass straight through — see [dockur/windows](https://github.com/dockur/windows).

---

<a id="security"></a>
## 🔒 Security

- Public RDP is probed constantly — use a **long, unique password** and prefer **Tailscale**. NLA stays enabled unless you turn it off.
- The web viewer (port 8006) has **no password**: never give it a public domain. Over Tailscale it is private.
- Keep keys and passwords in Railway Variables / GitHub **Secrets**, never in the repository.
- `KAZAMA_TUNE=max`, booster `deep`/`max` and the Defender pause are for **disposable** desktops.

---

<a id="troubleshooting"></a>
## 🩺 Troubleshooting

| Problem | What to do |
|---|---|
| **Windows App cannot connect / "login failed"** (Actions) | 1) Open the job summary → **RDP self-test**: the first line marked `FAIL` is the cause. 2) Tailscale must run on **your** device, same tailnet. 3) Sign in as `COMPUTERNAME\kazama` or `.\kazama`. 4) Try `username: runneradmin` — the runner's built-in account — with your `RDP_PASSWORD` (the workflow just resets its password). 5) Last resort: run with `nla` **off**. |
| User creation fails in the log | The error lists **every** method that was tried (`New-LocalUser`, `net user`, ADSI) with the exact Windows message — usually a password-policy rule. Use a stronger password. |
| Booster takes too long | Lower `boost_max_minutes`, use `boost: safe`/`deep`, or keep big entries with `keep`. The **Time** column in the job summary shows which step was slow. |
| Red lines in the Railway logs | Normal: no KVM / no `NET_ADMIN` — see [FAQ](#faq). Only worry if the container restarts. |
| Container exits at once (Railway) | The log says why — missing/weak `RDP_PASSWORD` or unsupported `WINDOWS_VERSION`. |
| Windows reinstalls every deploy (Railway) | No Volume at `/storage`. |
| `RDP_PASSWORD is missing` (Actions) | Add it under **Settings → Secrets and variables → Actions**. |
| Password change has no effect | It applies at the first install only — change it inside Windows. |

---

<a id="faq"></a>
## ❓ FAQ

**Why are there red lines in the Railway logs but the container keeps running?** They are warnings from the upstream image: *"KVM acceleration is not available"* (Railway has no `/dev/kvm`) and *"failed to create bridge … NET_ADMIN"* (unprivileged containers). Windows continues with software emulation and user-mode networking; RDP port 3389 is still forwarded.

**Can I add a GPU on Railway?** No. Railway runs unprivileged containers (its support says there is no `/dev/kvm`, privileged containers or nested virtualization). A GPU needs a host that exposes one — option **C** (native Windows) or your own Linux host.

**Can the virtual machine be removed?** Not on Railway: Windows needs its own kernel. Only option **C** has *no* VM.

**Why does the booster run after the connection is ready?** So you can connect immediately; the booster works in the background of the session and is capped by `boost_max_minutes`.

**How do I make Railway less slow?** `KAZAMA_TUNE=light|max`, fewer apps, `BOOSTER_MODE=max` for space. It stays slow without KVM.

---

<a id="structure"></a>
## 🗂️ Project structure

```text
.
├── Kazama.md                        # about Kazama Tech (profile)
├── Dockerfile                       # Railway / Docker / Pterodactyl image (dockurr/windows + Kazama + Tailscale)
├── compose.yml                      # Docker on a Linux host with KVM
├── railway.json · railway-template.json
├── rootfs/usr/local/
│   ├── bin/kazama-entrypoint        # validation, version mapping, Tailscale, OEM config
│   └── lib/kazama/common.sh         # i18n (en/id) + logging
├── windows/                         # runs INSIDE Windows
│   ├── install.bat                  # Railway: executed by dockur at the end of the install
│   ├── install-windows.ps1          # install on your own Windows machine (no VM)
│   ├── kazama-setup.ps1             # wallpaper task, booster shortcut + schedule, tuning
│   ├── kazama-booster.ps1           # Storage Booster (safe / deep / max)
│   ├── kazama-catalog.psd1          # apps & SDKs that `max` removes (editable, ordered)
│   ├── kazama-tune.ps1              # performance tuning for emulated Windows
│   └── kazama-wallpaper.ps1         # per-user wallpaper
├── scripts/                         # GitHub Actions runner scripts
│   ├── Kazama.psm1                  # shared helpers (i18n, warnings, local user, groups)
│   ├── setup-rdp.ps1 · tunnel-tailscale.ps1 · show-connection.ps1
│   ├── diagnose-rdp.ps1             # RDP connection self-test
│   └── keepalive.ps1 · cleanup.ps1 · install-packages.ps1
├── pterodactyl/                     # egg + complete guide (EN / ID)
├── assets/                          # wallpaper + screenshot
└── .github/workflows/
    ├── rdp.yml                      # Actions workflow (Tailscale)
    ├── ci.yml                       # ShellCheck + PowerShell syntax + egg check + Docker build
    └── publish.yml                  # publish the image to GHCR
```

---

# 🌐 More from Kazama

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

# 💳 Support & Payments (QRIS)

<div align="center">
  <p>Support the open-source projects and services of Kazama Tech with the QRIS All Payment code below:</p>
  <br/>
  <img src="https://www.kazamasite.biz.id/images/qris.jpg" alt="Kazama Tech QRIS Payment" width="300px" style="border-radius: 12px; box-shadow: 0px 4px 12px rgba(0,0,0,0.3);"/>
  <br/><br/>
  <p><i>Scan with GoPay, OVO, Dana, ShopeePay, LinkAja or the mobile banking app of your choice.</i></p>
</div>


<a id="license"></a>
## 📄 License

MIT — see [LICENSE](LICENSE). The container image builds on [dockur/windows](https://github.com/dockur/windows) (MIT).

---

<div align="center">

### 👁️ Visitor Count

[![Profile Views](https://komarev.com/ghpvc/?username=kazamaofficial-git&icon=0&color=0077B5&style=for-the-badge)](https://github.com/kazamaofficial-git)

<br/>

<sub><i>Proudly crafted with passion & code — <b>Kazama Tech</b> ⚡ · <a href="https://github.com/kazamaofficial-git/kazama-windows">Repository</a> · <a href="https://youtu.be/CgaTOSZYbLY">Video tutorial</a></i></sub>

</div>
