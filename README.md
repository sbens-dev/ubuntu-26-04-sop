# 🐧 Ubuntu 26.04.1 LTS — Developer Workstation SOP

> ✨ A priority-ordered, zero-pollution Standard Operating Procedure to install, harden, back up, and configure a clean Ubuntu workstation in **under 30 minutes** — crafted as a hands-on engineering lesson explaining **What** each step does, **Why** it matters, and **How** to verify it.

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04.1_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Pollution-2EA44F?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-What_%2F_Why_%2F_How-8957E5?style=for-the-badge)
![Setup Time](https://img.shields.io/badge/Setup_Time-%3C_30_Min-0969DA?style=for-the-badge)

> [!IMPORTANT]
> **🧭 Why Priority Order Matters:** Never install language runtimes or customize dotfiles before locking down the firewall (`UFW`) and enabling automated Git-backed configuration sync (`chezmoi`). Every lesson below is ordered by strict engineering dependency.

---

## 🗺️ Master Priority Roadmap (`P0` to `P5`)

| Priority | Lesson / Phase | 🎯 What We Do | 💡 Why It Comes Here | ⏱️ Time | 📖 Detailed Lesson |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **P0** | 💿 **Media Prep** | Create a reusable Ventoy USB drive & verify Ubuntu ISO (`SHA256`) & patch Windows OEM `ei.cfg` | Prevents corrupted installs and eliminates repeated USB re-flashing | `5m` | [00-ventoy-iso-prep.md](docs/00-ventoy-iso-prep.md) |
| **P1** | ⚙️ **Base OS** | Configure UEFI/AHCI BIOS & dual-boot `diskpart`, `os-prober`, RTC sync & clean `ext4` install | Establishes fast GPT boot, SSD wear protection, and a bloat-free base | `10m` | [01-ubuntu-base-install.md](docs/01-ubuntu-base-install.md) |
| **P2** | 🛡️ **Security** | Update system, enable `UFW` firewall & purge telemetry, install base tools & `AppArmor` notes | Closes exposed network ports and stops background tracking before going online | `3m` | [02-security-and-privacy.md](docs/02-security-and-privacy.md) |
| **P3** | 🔐 **Identity & Backup** | Authenticate `gh`, configure 31-rule `.gitconfig`, `allowed_signers` & `systemd` sync | Ensures every future config file is cryptographically signed and backed up | `5m` | [03-git-ssh-and-chezmoi.md](docs/03-git-ssh-and-chezmoi.md) |
| **P4** | 🎨 **Typography & UX** | Install Windows & Nerd Fonts (`Mono`) pruned to `131 MB` + bilingual `Fontconfig` XML | Delivers crisp bilingual (Latin/Arabic) rendering and terminal icon alignment | `5m` | [04-fonts-and-ux.md](docs/04-fonts-and-ux.md) |
| **P5** | 🚀 **Runtimes** *(Next)* | Install isolated user-space toolchains (`mise` & `uv`) in `~/.local/bin` | Avoids `sudo pip`/`npm` conflicts and isolates project language versions | `2m` | [05-runtimes-mise-uv.md](docs/05-runtimes-mise-uv.md) |

---

## 🧠 Core Engineering Principles (`What / Why / How`)

### 1. 🧹 Zero-Pollution Home Directory
* **🎯 What:** Keep `$HOME` (`~/`) completely free of ad-hoc scripts, loose binaries, and scattered Git repositories.
* **💡 Why:** Prevents accidental `rm -rf` loss, simplifies OS reinstalls, and keeps backups deterministic.
* **🛠️ How:** Store user fonts in `~/.local/share/fonts`, CLI binaries in `~/.local/bin`, and code repositories inside `~/projects`.

### 2. 🔍 Read-Only Inspection First
* **🎯 What:** Inspect current system state (`lsblk`, `ufw status`, `git status`, `fc-match`) before mutating any file or setting.
* **💡 Why:** Eliminates blind assumptions and catches hardware, partition, or configuration conflicts early.
* **🛠️ How:** Every lesson starts with non-destructive inspection commands and ends with verification checks.

### 3. 🔄 Automated Dotfile Backup (`chezmoi` + SSH Signing)
* **🎯 What:** Track every shell, Git, SSH config, and Fontconfig file in a private GitHub repository (`dotfiles`).
* **💡 Why:** Enables 1-command disaster recovery on a fresh OS install while keeping private keys out of Git.
* **🛠️ How:** Use `chezmoi add` with `autoCommit` and `autoPush` enabled over `Ed25519` SSH signing.

---

## 📂 Repository Layout

```text
ubuntu-26-04-sop/
├── README.md                          # 🗺️ Master priority-ordered SOP dashboard
└── docs/
    ├── 00-ventoy-iso-prep.md          # 💿 P0: Ventoy USB & official ISO SHA256 check
    ├── 01-ubuntu-base-install.md      # ⚙️ P1: UEFI/BIOS setup & clean OS installation
    ├── 02-security-and-privacy.md     # 🛡️ P2: UFW firewall & telemetry purge
    ├── 03-git-ssh-and-chezmoi.md      # 🔐 P3: gh CLI, SSH signing & chezmoi auto-sync
    ├── 04-fonts-and-ux.md             # 🎨 P4: Windows/Nerd Fonts Mono & Fontconfig XML
    └── 05-runtimes-mise-uv.md         # 🚀 P5: User-space runtimes (upcoming)
```
