# 💿 P0 — Boot Media & Official ISO Preparation (`~5 Min`)

> 🎯 **Lesson Goal:** Create a reusable multi-boot USB drive with **Ventoy** and cryptographically verify the official **Ubuntu 26.04.1 LTS** image before touching your disk.

---

## 📥 Step 1: Download Official Installation Files

* **🎯 What:** Download `ubuntu-26.04.1-desktop-amd64.iso` along with its `SHA256SUMS` file, plus the latest **Ventoy** release archive.
* **💡 Why:** Downloading strictly from Canonical's official release server and Ventoy's official GitHub releases eliminates tampered or corrupted OS images.
* **🛠️ How:**
  1. **Ubuntu 26.04.1 LTS Desktop (`x86_64`):** Download `ubuntu-26.04.1-desktop-amd64.iso` and `SHA256SUMS` from the [Official Ubuntu 26.04 Release Server](https://releases.ubuntu.com/26.04/).
  2. **Ventoy USB Tool:** Download `ventoy-*-linux.tar.gz` (or Windows `.zip`) from [Official Ventoy GitHub Releases](https://github.com/ventoy/Ventoy/releases/latest).

---

## 🔐 Step 2: Verify ISO Integrity (`SHA-256` Checksum)

* **🎯 What:** Compute the local `SHA-256` cryptographic hash of the downloaded `.iso` file and compare it against Canonical's published `SHA256SUMS`.
* **💡 Why:** Large `6 GB` ISO downloads can suffer silent bit-rot or incomplete transfers, which cause mysterious installer crashes halfway through disk formatting.
* **🛠️ How:**

```bash
cd ~/Downloads
sha256sum -c SHA256SUMS 2>&1 | grep OK
```

* **✅ Verify:** Terminal must print `ubuntu-26.04.1-desktop-amd64.iso: OK`. Never boot an ISO that fails this check.

---

## 💾 Step 3: Flash Ventoy onto USB Drive (`GPT` + `UEFI`)

* **🎯 What:** Initialize the USB flash drive with **Ventoy** using `GPT` partitioning, then copy the verified `.iso` file directly onto the USB drive.
* **💡 Why:** Unlike traditional single-ISO writers (`dd` or Rufus), Ventoy lets you drag-and-drop multiple OS ISOs onto one USB drive without ever re-formatting it again, while `-g` enforces modern `GPT` partitioning required by `UEFI` firmware.
* **🛠️ How:**

> [!CAUTION]
> Always run `lsblk` first to confirm the exact USB device name (`/dev/sdX`). Selecting your internal SSD will permanently erase your system.

```bash
# 1. Read-only check to identify your USB drive device name
lsblk -d -o NAME,SIZE,MODEL,TRAN

# 2. Extract Ventoy and initialize USB with GPT (-g)
tar -xzf ventoy-*-linux.tar.gz
cd ventoy-*/
sudo ./Ventoy2Disk.sh -i -g /dev/sdX
```

* **✅ Verify:** Copy `ubuntu-26.04.1-desktop-amd64.iso` onto the mounted `Ventoy` USB partition and confirm the file size matches `~6.0 GB` before ejecting safely.

---

**Next Lesson:** [⚙️ P1 — Base OS Installation](01-ubuntu-base-install.md)
