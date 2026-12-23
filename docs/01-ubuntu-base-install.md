# P1 — Base OS Installation (`~10 Min`)

> **Goal:** Configure UEFI firmware settings and install a clean **Ubuntu 26.04.1 LTS** environment with SSD TRIM and power management verified.

---

## 1. BIOS / UEFI Pre-Install Checklist
* **Boot Mode:** `UEFI` only (disable Legacy / CSM).
* **Storage Controller:** `AHCI` (disable Intel RST / RAID).
* **Secure Boot:** `Disabled` (recommended if using third-party drivers or custom kernel modules).
* **USB Boot:** `Enabled` -> Boot from Ventoy USB and select `ubuntu-26.04.1-desktop-amd64.iso` (`Boot in normal mode`).

---

## 2. Installer Selections
1. **Installation Type:** Choose **Interactive installation** -> **Default selection** (clean base without bloatware).
2. **Third-Party Software:** Check **Install third-party software for graphics and Wi-Fi hardware**.
3. **Disk Partitioning:**
   * **Single-OS Clean Install:** Erase disk and install Ubuntu (`ext4` on GPT).
   * **Dual-Boot (Alongside Windows):** Manual partitioning -> reuse existing `EFI System Partition` (`FAT32`, mount `/boot/efi`, **do not format**) + create root `/` (`ext4`).

---

## 3. Post-Boot Hardware & SSD Verification

```bash
lsblk -f
systemctl is-active fstrim.timer power-profiles-daemon
free -h
```

* **Expected Output:** `active` for both `fstrim.timer` (SSD health) and `power-profiles-daemon`.

---

**Previous:** [P0 — Boot Media & ISO Prep](00-ventoy-iso-prep.md) | **Next:** [P2 — Security & Privacy Shield](02-security-and-privacy.md)
