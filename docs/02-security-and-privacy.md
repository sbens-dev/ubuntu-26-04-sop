# P2 — Security Hardening & Privacy Shield (`~3 Min`)

> **Goal:** Upgrade base packages, lock down incoming network traffic with **UFW**, and purge Ubuntu telemetry daemons before authenticating any accounts.

---

## 1. Full System & Snap Update

```bash
sudo apt update && sudo apt full-upgrade -y
sudo snap refresh
```

---

## 2. Enable Host Firewall (`UFW`)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw --force enable
sudo ufw status verbose
```

* **Expected Output:** `Status: active` with `Default: deny (incoming), allow (outgoing)`.

---

## 3. Purge Telemetry & Crash Reporting

```bash
sudo apt purge -y ubuntu-report popularity-contest apport whoopsie
sudo apt autoremove --purge -y
```

* **Verification:** Confirm `ubuntu-report` and `apport` return `not-found` or `inactive`:

```bash
systemctl status apport.service whoopsie.service 2>&1 | grep -E "Loaded:|Active:"
```

---

**Previous:** [P1 — Base OS Installation](01-ubuntu-base-install.md) | **Next:** [P3 — Developer Identity & chezmoi](03-git-ssh-and-chezmoi.md)
