# Ubuntu 26.04.1 LTS — Developer Workstation SOP

> A priority-ordered, zero-pollution Standard Operating Procedure to install, harden, back up, and configure a clean Ubuntu workstation in **under 30 minutes** — structured as a deterministic engineering reference explaining **What** each step does, **Why** it matters, and **How** to verify it.

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04.1_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Zero--Pollution-2EA44F?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-What_%2F_Why_%2F_How-8957E5?style=for-the-badge)
![Setup Time](https://img.shields.io/badge/Setup_Time-%3C_30_Min-0969DA?style=for-the-badge)

> [!IMPORTANT]
> **Why Priority Order Matters:** Never install language runtimes or customize dotfiles before locking down the firewall (`UFW`) and enabling automated Git-backed configuration sync (`chezmoi`). Every phase below is ordered by strict engineering dependency.

---

## Master Priority Roadmap (`P0` to `P6`)

| Priority | Phase | Scope | Architectural Rationale | Est. Time | Reference |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **P0** | **Media Prep** | Create a reusable Ventoy USB drive, verify Ubuntu ISO (`SHA256`), and patch Windows OEM `ei.cfg` | Prevents corrupted installs and eliminates repeated USB re-flashing | `5m` | [00-ventoy-iso-prep.md](docs/00-ventoy-iso-prep.md) |
| **P1** | **Base OS** | Configure UEFI/AHCI BIOS, dual-boot `diskpart`, `os-prober`, RTC sync, and clean `ext4` install | Establishes fast GPT boot, SSD wear protection, and a bloat-free base | `10m` | [01-ubuntu-base-install.md](docs/01-ubuntu-base-install.md) |
| **P2** | **Security** | Update packages, enable `UFW` firewall, purge telemetry, install base utilities, and audit `AppArmor` | Closes exposed network ports and stops background tracking before going online | `3m` | [02-security-and-privacy.md](docs/02-security-and-privacy.md) |
| **P3** | **Identity & Backup** | Authenticate `gh`, configure 31-rule `.gitconfig`, `allowed_signers`, and `systemd` sync | Ensures every configuration file is cryptographically signed and backed up | `5m` | [03-git-ssh-and-chezmoi.md](docs/03-git-ssh-and-chezmoi.md) |
| **P4** | **Typography & UX** | Install Windows & Nerd Fonts (`Mono`) pruned to `131 MB` + bilingual `Fontconfig` XML | Delivers crisp bilingual (Latin/Arabic) rendering and terminal glyph alignment | `5m` | [04-fonts-and-ux.md](docs/04-fonts-and-ux.md) |
| **P5** | **Orchestrator (`mise`)** | Install `mise` in `~/.local/bin`, wire shell activation, and enforce XDG directory isolation | Centralizes cross-language runtimes without `sudo` or `$HOME` pollution | `2m` | [05-mise-orchestrator.md](docs/05-mise-orchestrator.md) |
| **P6** | **Python Ecosystem (`uv`)** | Install `uv`, Python `3.13`, `ruff`, `ty`, and `prek` with supply-chain hardening | Isolates Python tools/projects and enforces deterministic AI quality gates | `3m` | [06-python-ecosystem-uv.md](docs/06-python-ecosystem-uv.md) |
| **P7** | **Python Blueprint** | Scaffold `src/` layout with `uv_build`, `Pydantic`, `structlog`, `pyproject.toml`, and `pytest` | Enforces strict typing, secret safety, and deterministic quality gates | `5m` | [07-python-project-blueprint.md](docs/07-python-project-blueprint.md) |

---

## Core Engineering Principles

### 1. Zero-Pollution Home Directory
* **What:** Keep `$HOME` (`~/`) free of ad-hoc scripts, loose binaries, and scattered Git repositories.
* **Why:** Prevents accidental `rm -rf` loss, simplifies OS reinstalls, and keeps backups deterministic.
* **How:** Store user fonts in `~/.local/share/fonts`, CLI binaries in `~/.local/bin`, and code repositories inside `~/projects`.

### 2. Read-Only Inspection First
* **What:** Inspect current system state (`lsblk`, `ufw status`, `git status`, `fc-match`) before mutating any file or setting.
* **Why:** Eliminates blind assumptions and catches hardware, partition, or configuration conflicts early.
* **How:** Every phase begins with non-destructive inspection commands and concludes with explicit verification checks.

### 3. Automated Dotfile Backup (`chezmoi` + SSH Signing)
* **What:** Track shell, Git, SSH config, Fontconfig, and runtime configuration files in a private GitHub repository (`dotfiles`).
* **Why:** Enables single-command disaster recovery on a fresh OS install while keeping private keys out of Git.
* **How:** Use `chezmoi add` with `autoCommit` and `autoPush` enabled over `Ed25519` SSH commit signing.

---

## Repository Layout

```text
ubuntu-26-04-sop/
├── README.md                          # Master priority-ordered SOP index
└── docs/
    ├── 00-ventoy-iso-prep.md          # P0: Ventoy USB & official ISO SHA256 verification
    ├── 01-ubuntu-base-install.md      # P1: UEFI/BIOS setup & clean dual-boot installation
    ├── 02-security-and-privacy.md     # P2: UFW firewall, telemetry purge & base utilities
    ├── 03-git-ssh-and-chezmoi.md      # P3: gh CLI, SSH signing & chezmoi auto-sync
    ├── 04-fonts-and-ux.md             # P4: Windows/Nerd Fonts Mono & bilingual Fontconfig XML
    ├── 05-mise-orchestrator.md        # P5: Cross-language toolchain orchestrator (mise)
    ├── 06-python-ecosystem-uv.md      # P6: Python runtime & Rust quality gates (uv/ruff/ty/prek)
    └── 07-python-project-blueprint.md # P7: Production Python src/ layout, Pydantic, structlog & pytest
```
