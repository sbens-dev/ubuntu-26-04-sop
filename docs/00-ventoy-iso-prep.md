# P0 — Boot Media & Official ISO Preparation (`~5 Min`)

> **Goal:** Create a reusable multi-boot USB drive with **Ventoy** and verify the official **Ubuntu 26.04.1 LTS** image before installation.

---

## 1. Download Official Files
1. **Ubuntu 26.04.1 LTS Desktop (`x86_64`):** Download `ubuntu-26.04.1-desktop-amd64.iso` and `SHA256SUMS` from the [Official Ubuntu 26.04 Release Server](https://releases.ubuntu.com/26.04/).
2. **Ventoy USB Tool:** Download the latest release (`ventoy-*-linux.tar.gz` or Windows `.zip`) from the [Official Ventoy GitHub Releases](https://github.com/ventoy/Ventoy/releases/latest).

---

## 2. Verify ISO Integrity (`SHA256`)

```bash
cd ~/Downloads
sha256sum -c SHA256SUMS 2>&1 | grep OK
```

* **Expected Output:** `ubuntu-26.04.1-desktop-amd64.iso: OK`

---

## 3. Flash Ventoy onto USB Drive

> [!CAUTION]
> Double-check the target USB device name (`lsblk`) before running `Ventoy2Disk.sh`—all data on the target drive will be erased.

```bash
lsblk -d -o NAME,SIZE,MODEL,TRAN
tar -xzf ventoy-*-linux.tar.gz
cd ventoy-*/
sudo ./Ventoy2Disk.sh -i -g /dev/sdX
```

* Replace `/dev/sdX` with your USB device (e.g., `/dev/sdb`). The `-g` flag enforces **GPT** partitioning for modern **UEFI** systems.
* Copy `ubuntu-26.04.1-desktop-amd64.iso` directly onto the main Ventoy USB partition.

---

**Next Phase:** [P1 — Base OS Installation](01-ubuntu-base-install.md)
