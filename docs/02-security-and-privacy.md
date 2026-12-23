# 🛡️ P2 — Security Hardening, Telemetry Purge & Essential OS Packages (`~5 Min`)

> 🎯 **Lesson Goal:** Patch the kernel and base packages, enable a default-deny `UFW` firewall, purge telemetry daemons, install essential system-level CLI/media utilities, and understand Ubuntu 26.04 `AppArmor` rules for `AppImage` and `Electron` apps.

---

## 🔄 Step 1: Full System & Kernel Security Update

* **🎯 What:** Refresh `APT` package indexes and apply all base OS and kernel security upgrades.
* **💡 Why:** An installation ISO is frozen on its build date; patching immediately closes known vulnerabilities before connecting external developer tools.
* **🛠️ How:**

```bash
sudo apt update && sudo apt full-upgrade -y
```

* **✅ Verify:** Rerun `sudo apt update` — must report **`All packages are up to date`**.

---

## 🧱 Step 2: Enable Default-Deny Firewall (`UFW`)

* **🎯 What:** Activate **Uncomplicated Firewall (`UFW`)** to block all unsolicited inbound connections while allowing outbound traffic.
* **💡 Why:** Protects local development servers and system ports whenever your laptop connects to public or shared Wi-Fi networks.
* **🛠️ How:**

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw --force enable
sudo ufw status verbose
```

* **✅ Verify:** Output must show **`Status: active`** and **`Default: deny (incoming), allow (outgoing)`**.

---

## 🧹 Step 3: Purge Telemetry & Crash-Reporting Daemons

* **🎯 What:** Remove `ubuntu-report`, `popularity-contest`, `apport`, and `whoopsie`, then purge orphaned packages.
* **💡 Why:** Stops background hardware/usage reporting and eliminates intrusive crash-report popups while freeing RAM.
* **🛠️ How:**

```bash
sudo apt purge -y ubuntu-report popularity-contest apport whoopsie
sudo apt autoremove --purge -y
```

* **✅ Verify:** Run `systemctl is-active whoopsie apport 2>/dev/null || echo "CLEAN"` — must print **`CLEAN`**.

---

## 🧰 Step 4: Install Essential System-Level Workstation Packages

* **🎯 What:** Install the curated set of system-level CLI tools, compiler toolchain, media codecs, and desktop utilities verified on this workstation.
* **💡 Why:**
  * `build-essential` (`gcc`, `make`), `curl`, `jq`, `ripgrep` (`rg`), and `btop` provide foundational compiling, fast search, and live resource monitoring.
  * `ubuntu-restricted-addons` installs essential audio/video codecs (`GStreamer`) without pulling in heavy transitional metapackage bloat.
  * `libfuse2t64`, `bubblewrap` (`bwrap`), `socat`, `gdebi`, and `gnome-tweaks` prepare the OS for `.deb` packages, `AppImage` binaries, and sandboxed AI CLI tools.
* **🛠️ How:**

```bash
# 1. Core CLI, compiler toolchain, system monitor & media codecs
sudo apt install -y \
  build-essential curl jq ripgrep btop \
  ubuntu-restricted-addons gnome-tweaks gdebi \
  libfuse2t64 bubblewrap socat
```

* **Optional — Official Google Chrome (`deb822` Repository):**
  * Download the official `.deb` from [Google Chrome Official Download](https://www.google.com/chrome/) and install via `sudo apt install ./google-chrome-stable_current_amd64.deb` (which automatically configures `/etc/apt/sources.list.d/google-chrome.sources` and its signing key).

* **✅ Verify:**

```bash
gcc --version && rg --version && btop --version
```

---

## 🔒 Step 5: Ubuntu 26.04 `AppArmor` & `AppImage` / `Electron` Sandbox Notes

* **🎯 What:** Understand how Ubuntu 26.04 restricts unprivileged user namespaces (`kernel.apparmor_restrict_unprivileged_userns=1`) and how to apply a targeted local override **only if needed**.
* **💡 Why:** Modern Ubuntu enforces strict `AppArmor` profiles on `bwrap` and Chromium/Electron sandboxes (`--no-sandbox` errors on third-party `AppImage` tools). Keeping the system default untouched until a specific tool requires it preserves maximum security.
* **🛠️ How *(Only if an AppImage or sandboxed tool reports a `bwrap` / `userns` permission error)*:**

```bash
# Optional targeted override for unprivileged bubblewrap (create only when required):
echo "allow capability," | sudo tee /etc/apparmor.d/local/unpriv_bwrap
sudo systemctl reload apparmor
```

* **✅ Verify:** Run `sudo aa-status | head -n 5` to confirm `apparmor module is loaded` cleanly without profile syntax errors.

---

**Previous Lesson:** [⚙️ P1 — BIOS & Dual-Boot Install](01-ubuntu-base-install.md) | **Next Lesson:** [🔐 P3 — Git, SSH Signing & chezmoi](03-git-ssh-and-chezmoi.md)
