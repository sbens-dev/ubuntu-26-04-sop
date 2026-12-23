# ⚙️ P1 — BIOS Tuning, Dual-Boot Partitioning & Base OS Install (`~10 Min`)

> 🎯 **Lesson Goal:** Configure `UEFI`/`AHCI` firmware, build a deterministic `GPT` dual-boot layout (`Windows` + `Ubuntu 26.04.1 LTS`), and resolve `GRUB` `os-prober` detection and dual-boot hardware clock drift.

---

## 🖥️ Step 1: Configure BIOS / UEFI Firmware

* **🎯 What:** Align firmware storage and boot modes before booting your **Ventoy** USB drive.
* **💡 Why:** Legacy `CSM`/`MBR` slows down boot times and prevents `GPT` partitioning, while `Intel RST`/`RAID` hides NVMe/SATA drives from the Linux kernel.
* **🛠️ How:**
  1. **Boot Mode:** Set to **`UEFI` only** (disable `Legacy Support` / `CSM`).
  2. **Storage Controller Mode:** Set to **`AHCI`** (disable `Intel RST` / `RAID`).
  3. **Secure Boot:** Set to **`Disabled`** if you need third-party kernel modules or custom drivers.
  4. **Boot Device Menu:** Press your firmware boot key (e.g., `F12` or `Novo` button on **Lenovo IdeaPad Z710**), select **Ventoy**, and boot **`ubuntu-26.04.1-desktop-amd64.iso`** in **`Normal mode`**.

---

## 🧱 Step 2: Clean `GPT` Disk Layout & Windows Prep *(Dual-Boot)*

* **🎯 What:** Partition a fresh SSD cleanly with `diskpart` (`1024 MB` `EFI`, `16 MB` `MSR`, `NTFS` for Windows, and unallocated space for Ubuntu) and disable Windows **Fast Startup**.
* **💡 Why:**
  * Windows defaults to a tiny `100 MB` EFI partition that fills up quickly when storing multiple kernels; sizing `EFI` to **`1024 MB`** prevents future `/boot/efi` out-of-space errors.
  * Disabling **Fast Startup** prevents Windows from hibernating its `NTFS` volume, which otherwise locks the partition read-only under Ubuntu.
* **🛠️ How:**
  1. **Manual `diskpart` Layout (from Windows Setup `Shift + F10` on a clean SSD):**

```powershell
diskpart
list disk
select disk 0
clean
convert gpt
create partition efi size=1024
format quick fs=fat32 label="EFI"
create partition msr size=16
create partition primary size=256000
format quick fs=ntfs label="Windows"
exit
```

  *(Leave the remaining disk space **Unallocated** for Ubuntu 26.04.1 LTS).*

  2. **Disable Windows Fast Startup (inside Windows Admin Terminal after Windows setup):**

```powershell
powercfg /h off
```

---

## 💿 Step 3: Install Clean Ubuntu 26.04.1 LTS (`ext4`)

* **🎯 What:** Run the Ubuntu installer using **`Default selection`** (`Interactive installation`) and mount `/` (`ext4`) alongside the existing `EFI` partition.
* **💡 Why:** **Default selection** avoids heavy pre-installed office/media bloatware, while `ext4` offers rock-solid stability and native `fstrim` support.
* **🛠️ How:**
  1. **Installation Type:** Select **`Interactive installation`** -> **`Default selection`**.
  2. **Proprietary Drivers:** Check **`Install third-party software for graphics and Wi-Fi hardware`**.
  3. **Partitioning:**
     * **Single-OS Clean Install:** Select **`Erase disk and install Ubuntu`** (`ext4` on `GPT`).
     * **Dual-Boot:** Select **`Manual partitioning`**:
       * Select the existing **`1024 MB` `FAT32` (`EFI`)** partition -> Edit -> Mount point **`/boot/efi`** (**uncheck `Format`**).
       * Select the **Unallocated** space -> Create `ext4` partition -> Mount point **`/`**.

---

## 🕰️ Step 4: Fix Dual-Boot `GRUB` (`os-prober`) & Hardware Clock Drift

* **🎯 What:** Enable `os-prober` in `/etc/default/grub` so Windows appears in the `GRUB` boot menu, and configure Ubuntu to keep the hardware `RTC` clock in local time (`set-local-rtc 1`).
* **💡 Why:**
  * Modern Ubuntu disables `os-prober` by default for security, hiding Windows from the boot menu.
  * Ubuntu defaults to storing `UTC` in the motherboard `RTC` clock while Windows expects local time, causing the clock to jump by several hours every time you switch operating systems.
* **🛠️ How:**

```bash
# 1. Enable os-prober and regenerate GRUB boot menu
sudo sed -i 's/^#GRUB_DISABLE_OS_PROBER=false/GRUB_DISABLE_OS_PROBER=false/' /etc/default/grub
grep -q "^GRUB_DISABLE_OS_PROBER=false" /etc/default/grub || echo "GRUB_DISABLE_OS_PROBER=false" | sudo tee -a /etc/default/grub
sudo update-grub

# 2. Align hardware RTC clock with Windows local time (dual-boot only)
sudo timedatectl set-local-rtc 1 --adjust-system-clock
```

* **✅ Verify:** `sudo update-grub` must output **`Found Windows Boot Manager on /dev/...`**, and `timedatectl` must show **`RTC in local TZ: yes`**.

---

## 🔍 Step 5: Post-Boot Hardware, SSD `TRIM` & Memory Audit

* **🎯 What:** Verify partition mounts, automatic SSD `TRIM` (`fstrim.timer`), thermal/power profiles (`power-profiles-daemon`), and full physical RAM recognition (`16 GB` on Lenovo IdeaPad Z710).
* **💡 Why:** Confirms SSD wear leveling is active and all hardware modules loaded without errors.
* **🛠️ How:**

```bash
lsblk -f
systemctl is-active fstrim.timer power-profiles-daemon
free -h
```

* **✅ Verify:** Both services must output **`active`**, and `free -h` must report your full physical RAM.

---

**Previous Lesson:** [💿 P0 — Media & OEM Fix](00-ventoy-iso-prep.md) | **Next Lesson:** [🛡️ P2 — Security & Base Tools](02-security-and-privacy.md)
