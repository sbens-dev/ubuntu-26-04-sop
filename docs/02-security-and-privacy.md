# 🛡️ P2 — Security Hardening & Telemetry Removal (`~3 Min`)

> 🎯 **Lesson Goal:** Patch all system packages, lock down incoming network traffic with `UFW`, and purge background telemetry daemons before connecting developer tools.

---

## 🔄 Step 1: Full System & Kernel Security Update

* **🎯 What:** Refresh `APT` package indexes and upgrade all base OS packages and kernel security patches.
* **💡 Why:** An ISO image is frozen on its release date; applying immediate security updates closes zero-day vulnerabilities before you expose the machine to external repositories.
* **🛠️ How:**

```bash
sudo apt update && sudo apt full-upgrade -y
```

* **✅ Verify:** Command completes with `0 upgraded, 0 newly installed` if rerun.

---

## 🧱 Step 2: Enable Default-Deny Firewall (`UFW`)

* **🎯 What:** Configure **Uncomplicated Firewall (`UFW`)** to block all unsolicited incoming connections while allowing outbound traffic.
* **💡 Why:** Laptops frequently connect to untrusted Wi-Fi networks; a default-deny inbound policy shields local development servers and background ports from network scans.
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

* **🎯 What:** Remove `ubuntu-report`, `popularity-contest`, `apport`, and `whoopsie`, then clean up orphaned dependencies.
* **💡 Why:** Eliminates background hardware/usage telemetry transmissions and stops annoying crash-report popups while reclaiming RAM and CPU cycles.
* **🛠️ How:**

```bash
sudo apt purge -y ubuntu-report popularity-contest apport whoopsie
sudo apt autoremove --purge -y
```

* **✅ Verify:** Run `systemctl is-active whoopsie apport 2>/dev/null || echo "CLEAN"` — must output **`CLEAN`**.

---

**Previous Lesson:** [⚙️ P1 — Base OS Installation](01-ubuntu-base-install.md) | **Next Lesson:** [🔐 P3 — Identity & Backup](03-git-ssh-and-chezmoi.md)
