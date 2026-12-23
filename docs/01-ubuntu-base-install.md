# ⚙️ P1 — Base OS Installation & Hardware Tuning (`~10 Min`)

> 🎯 **Lesson Goal:** Configure modern `UEFI`/`AHCI` firmware settings and install a bloat-free **Ubuntu 26.04.1 LTS** system with automatic SSD `TRIM` and power management verified.

---

## 🖥️ Step 1: Configure BIOS / UEFI Firmware

* **🎯 What:** Switch storage and boot settings in your laptop/PC firmware to pure `UEFI` and `AHCI` before booting the Ventoy USB drive.
* **💡 Why:** Legacy `CSM`/`MBR` boot slows down startup and breaks modern `GPT` partitioning, while `Intel RST`/`RAID` mode hides NVMe/SATA drives from the Linux kernel.
* **🛠️ How:**
  1. **Boot Mode:** Set to **`UEFI` only** (disable `Legacy` / `CSM`).
  2. **Storage Controller:** Set to **`AHCI`** (disable `Intel RST` / `RAID`).
  3. **Secure Boot:** Set to **`Disabled`** (recommended if you plan to use third-party hardware drivers or custom kernel modules).
  4. **USB Boot:** Enable USB boot, select your **Ventoy** drive, and choose **`ubuntu-26.04.1-desktop-amd64.iso` (`Boot in normal mode`)**.

---

## 💿 Step 2: Run the Ubuntu 26.04.1 LTS Installer

* **🎯 What:** Perform a clean `ext4` installation using the **Default selection** (`Interactive installation`).
* **💡 Why:** Selecting **Default** instead of **Extended** avoids pre-installing heavy office/media bloatware, while `ext4` provides battle-tested reliability and native `fstrim` support on SSDs.
* **🛠️ How:**
  1. **Installation Type:** Choose **`Interactive installation`** -> **`Default selection`**.
  2. **Third-Party Software:** Check **`Install third-party software for graphics and Wi-Fi hardware`**.
  3. **Disk Partitioning:**
     * **Single-OS Clean Install:** Select **`Erase disk and install Ubuntu`** (`ext4` on `GPT`).
     * **Dual-Boot (Alongside Windows):** Select **`Manual partitioning`** -> reuse the existing **`EFI System Partition`** (`FAT32`, mount at `/boot/efi`, **do not format**) + create your root `/` partition (`ext4`).

---

## 🔍 Step 3: Post-Boot Hardware, SSD `TRIM` & Memory Check

* **🎯 What:** Run non-destructive hardware checks immediately after your first login.
* **💡 Why:** Confirms that `fstrim.timer` is active (preventing SSD write slowdown over time), `power-profiles-daemon` is managing CPU thermals, and all installed RAM is recognized.
* **🛠️ How:**

```bash
lsblk -f
systemctl is-active fstrim.timer power-profiles-daemon
free -h
```

* **✅ Verify:** Both services must output **`active`**, and `free -h` must report your full physical RAM.

---

**Previous Lesson:** [💿 P0 — Media Prep](00-ventoy-iso-prep.md) | **Next Lesson:** [🛡️ P2 — Security Hardening](02-security-and-privacy.md)
