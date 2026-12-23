<div align="center">

# Ubuntu 26.04.1 LTS — Developer Workstation SOP

**A priority-ordered, zero-pollution Standard Operating Procedure to install, harden, back up, and configure a clean Ubuntu workstation in under 30 minutes.**

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04.1_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Pollution-2EA44F?style=for-the-badge)
![Setup Time](https://img.shields.io/badge/Setup_Time-%3C_30_Min-0969DA?style=for-the-badge)

</div>

> [!IMPORTANT]
> **Why Priority Order Matters:** Never install runtimes or customize dotfiles before locking down the firewall (`UFW`) and enabling automated Git-backed configuration sync (`chezmoi`). Every phase below is ordered by engineering dependency.

---

## Master Priority Roadmap (`P0` to `P5`)

| Priority | Phase | Objective | Est. Time | Detailed SOP |
| :--- | :--- | :--- | :---: | :--- |
| **P0** | **Media Prep** | Create a reusable Ventoy USB drive & verify official Ubuntu ISO (`SHA256`) | `5min` | [00-ventoy-iso-prep.md](docs/00-ventoy-iso-prep.md) |
| **P1** | **Base OS** | Configure UEFI/AHCI BIOS & install clean Ubuntu 26.04.1 LTS (`ext4` + `fstrim`) | `10min` | [01-ubuntu-base-install.md](docs/01-ubuntu-base-install.md) |
| **P2** | **Security** | Update system, enable `UFW` firewall & purge telemetry daemons | `3min` | [02-security-and-privacy.md](docs/02-security-and-privacy.md) |
| **P3** | **Identity & Backup** | Authenticate `gh`, configure SSH commit signing & `chezmoi` auto-sync | `5min` | [03-git-ssh-and-chezmoi.md](docs/03-git-ssh-and-chezmoi.md) |
| **P4** | **Typography & UX** | Install Windows & Nerd Fonts (`Mono`) in `~/.local/share/fonts` + `Fontconfig` | `5min` | [04-fonts-and-ux.md](docs/04-fonts-and-ux.md) |
| **P5** | **Runtimes** *(Next)* | Install isolated user-space toolchains (`mise` & `uv`) in `~/.local/bin` | `2min` | [05-runtimes-mise-uv.md](docs/05-runtimes-mise-uv.md) |

---

## Core Engineering Rules

* **Zero-Pollution `$HOME` & `/usr`:** User fonts live in `~/.local/share/fonts`, CLI binaries in `~/.local/bin`, and code repositories in `~/projects`.
* **Read-Only Inspection First:** Inspect current system state before mutating any config file.
* **Automatic Config Backup:** Every dotfile change is tracked via `chezmoi` with SSH-signed commits pushed automatically to GitHub.

---

## Quick-Run Playbook (Command-First Execution)

> [!TIP]
> Each block below shows the core commands for rapid execution. Click the **Full SOP** link under any phase for verification checks, GUI steps, and troubleshooting.

### P0 & P1 — Boot Media & Base Installation (`15 min`)
1. Flash Ventoy onto your USB drive and copy the official `ubuntu-26.04.1-desktop-amd64.iso` file.
2. Set BIOS to **UEFI mode** (disable Legacy/CSM) and **AHCI** storage mode, then install Ubuntu on an `ext4` partition.
* **Full SOP:** [docs/00-ventoy-iso-prep.md](docs/00-ventoy-iso-prep.md) | [docs/01-ubuntu-base-install.md](docs/01-ubuntu-base-install.md)

### P2 — Security Hardening & Telemetry Removal (`3min`)
```bash
sudo apt update && sudo apt full-upgrade -y
sudo ufw default deny incoming && sudo ufw default allow outgoing && sudo ufw --force enable
sudo apt purge -y ubuntu-report popularity-contest apport && sudo apt autoremove --purge -y
```
* **Full SOP:** [docs/02-security-and-privacy.md](docs/02-security-and-privacy.md)

### P3 — Developer Identity, SSH Signing & `chezmoi` (`5min`)
```bash
sudo apt install -y git gh curl jq ripgrep
gh auth login
ssh-keygen -t ed25519 -C "your-id+username@users.noreply.github.com"
chezmoi init --apply YOUR_GITHUB_USERNAME
```
* **Full SOP:** [docs/03-git-ssh-and-chezmoi.md](docs/03-git-ssh-and-chezmoi.md)

### P4 — Windows & Bilingual Developer Typography (`5min`)
```bash
sudo apt install -y ttf-mscorefonts-installer fonts-crosextra-carlito fonts-crosextra-caladea
fc-cache -f
fc-match "monospace" && fc-match "monospace:lang=ar" && fc-match "sans-serif"
```
* **Full SOP:** [docs/04-fonts-and-ux.md](docs/04-fonts-and-ux.md)

---

## Repository Layout

```text
ubuntu-26-04-sop/
├── README.md                        # Master priority-ordered SOP dashboard
└── docs/
    ├── 00-ventoy-iso-prep.md        # P0: Ventoy USB & official ISO SHA256 check
    ├── 01-ubuntu-base-install.md    # P1: UEFI/BIOS setup & clean OS installation
    ├── 02-security-and-privacy.md   # P2: UFW firewall & telemetry purge
    ├── 03-git-ssh-and-chezmoi.md    # P3: gh CLI, SSH signing & chezmoi auto-sync
    ├── 04-fonts-and-ux.md           # P4: Segoe UI, Nerd Fonts Mono & Fontconfig XML
    └── 05-runtimes-mise-uv.md       # P5: User-space runtimes (upcoming)
```
