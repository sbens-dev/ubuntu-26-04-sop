# 💿 P0 — Boot Media, ISO Verification & Windows OEM Fix (`~5 Min`)

> 🎯 **Lesson Goal:** Build a reusable `GPT` + `exFAT` multi-boot **Ventoy** USB drive, cryptographically verify **Ubuntu 26.04.1 LTS** (`SHA-256`), and patch **Windows ISOs** with `ei.cfg` so embedded BIOS OEM keys never block edition selection.

---

## 📥 Step 1: Download Official Installation Images & Tools

* **🎯 What:** Download the official Ubuntu 26.04.1 LTS Desktop ISO, its `SHA256SUMS` checksum file, the latest **Ventoy** release, and (for dual-boot setups) the official Windows ISO.
* **💡 Why:** Pulling images strictly from Canonical, Ventoy, and Microsoft official endpoints eliminates tampered binaries and corrupted downloads.
* **🛠️ How:**
  1. **Ubuntu 26.04.1 LTS Desktop (`amd64`):** Download `ubuntu-26.04.1-desktop-amd64.iso` and `SHA256SUMS` from the [Official Ubuntu 26.04 Release Server](https://releases.ubuntu.com/26.04/).
  2. **Ventoy Multi-Boot USB Tool:** Download `ventoy-*-linux.tar.gz` (or Windows `.zip`) from [Official Ventoy GitHub Releases](https://github.com/ventoy/Ventoy/releases/latest).
  3. **Windows 11 / 10 ISO *(Optional Dual-Boot)*:** Download the official multi-edition ISO from [Microsoft Software Download](https://www.microsoft.com/software-download/windows11).

---

## 🔐 Step 2: Verify Ubuntu ISO Integrity (`SHA-256`)

* **🎯 What:** Compute the local `SHA-256` hash of `ubuntu-26.04.1-desktop-amd64.iso` and validate it against Canonical's `SHA256SUMS`.
* **💡 Why:** A single flipped byte in a `~6.0 GB` ISO causes cryptic `squashfs` read errors halfway through installation.
* **🛠️ How:**

```bash
cd ~/Downloads
sha256sum -c SHA256SUMS 2>&1 | grep OK
```

* **✅ Verify:** Must print **`ubuntu-26.04.1-desktop-amd64.iso: OK`**. Never proceed if verification fails.

---

## 💾 Step 3: Initialize Ventoy USB Drive (`GPT` + `exFAT`)

* **🎯 What:** Format the target USB flash drive with **Ventoy** using `GPT` partitioning (`-g`), ensuring the data partition uses `exFAT`.
* **💡 Why:**
  * `GPT` (`-g`) is mandatory for pure `UEFI` booting without legacy `CSM` fallback.
  * `exFAT` (Ventoy's default data filesystem) removes the `4 GB` single-file limit of `FAT32`, allowing both `~6 GB` Ubuntu and `~6.5 GB` Windows ISOs to sit side-by-side on one drive.
* **🛠️ How:**

> [!CAUTION]
> Always run `lsblk` first to confirm your USB device path (`/dev/sdX`). Writing Ventoy to your internal SSD will permanently wipe your data.

```bash
# 1. Read-only check to confirm USB drive device node
lsblk -d -o NAME,SIZE,MODEL,TRAN

# 2. Extract Ventoy and flash USB with GPT (-g)
tar -xzf ventoy-*-linux.tar.gz
cd ventoy-*/
sudo ./Ventoy2Disk.sh -i -g /dev/sdX
```

* **✅ Verify:** Run `lsblk -f /dev/sdX` — partition `1` (`Ventoy`) must be formatted as **`exfat`**, and partition `2` (`VTOYEFI`) as **`vfat`**.

---

## 🛠️ Step 4: Fix Windows OEM Embedded Key Bypass (`sources/ei.cfg`) *(Dual-Boot)*

* **🎯 What:** Inject a `sources/ei.cfg` configuration file into your Windows ISO (or rebuild the bootable ISO with `oscdimg.exe`) to force the installer to display the full Windows Edition selection menu.
* **💡 Why:** Laptops shipped with a factory Windows license (such as the **Lenovo IdeaPad Z710**) store an **OEM product key inside UEFI ACPI (`MSDM`) firmware**. By default, Windows Setup reads that embedded key and silently locks you into `Windows Home` without ever showing `Pro` or `Education`.
* **🛠️ How:**
  1. Create a plain-text file named **`ei.cfg`** with the exact content below:

```ini
[Channel]
Retail

[VL]
0
```

  2. **Method A — Rebuild Clean Bootable Windows ISO (Windows ADK `oscdimg.exe`):**
     * Extract the original Windows ISO to `C:\\WinISO\`, place `ei.cfg` inside `C:\\WinISO\sources\ei.cfg`, and run from an Administrator command prompt:

```powershell
oscdimg.exe -m -o -u2 -udfver102 -bootdata:2#p0,e,bC:\\WinISOoot\etfsboot.com#pEF,e,bC:\\WinISO\efi\microsoftoot\efisys.bin C:\\WinISO C:\\Win11_Retail_Unlocked.iso
```

  3. **Method B — Ventoy Auto-Injection Plugin (`ventoy.json`):**
     * Alternatively, store `ei.cfg` on the Ventoy USB drive (e.g., `/ventoy/ei.cfg`) and configure Ventoy's **Injection Plugin** (`ventoy.json`) to inject `/sources/ei.cfg` into the Windows ISO at boot time without modifying the ISO file.

* **✅ Verify:** Copy both verified ISOs (`ubuntu-26.04.1-desktop-amd64.iso` and `Win11_Retail_Unlocked.iso`) onto the `Ventoy` partition and confirm their sizes match the source files before safely ejecting.

---

**Next Lesson:** [⚙️ P1 — Base OS & Dual-Boot Setup](01-ubuntu-base-install.md)
