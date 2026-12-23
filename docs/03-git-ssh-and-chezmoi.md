# 🔐 P3 — Developer Identity, SSH Signing & `chezmoi` (`~5 Min`)

> 🎯 **Lesson Goal:** Install core CLI utilities, configure cryptographic **SSH commit signing**, and bootstrap automated dotfile backups with **`chezmoi`** so every future config change is version-controlled on GitHub.

---

## 🧰 Step 1: Install Core CLI Foundation & Authenticate GitHub

* **🎯 What:** Install `git`, `gh` (GitHub CLI), `curl`, `jq`, and `ripgrep`, then authenticate with your GitHub account.
* **💡 Why:** These five lightweight utilities power modern CLI workflows, JSON parsing, fast code search, and zero-browser SSH key registration.
* **🛠️ How:**

```bash
sudo apt install -y git gh curl jq ripgrep
gh auth login
```

* **✅ Verify:** Run `gh auth status` — must show **`Logged in to github.com`**.

---

## 🔑 Step 2: Generate `Ed25519` SSH Key & Register for Auth + Signing

* **🎯 What:** Generate a modern `Ed25519` SSH key pair protected by a passphrase and upload the public key to GitHub for both **authentication** and **commit signing**.
* **💡 Why:** `Ed25519` is faster and cryptographically stronger than legacy `RSA`, and using the same key for commit signing gives every commit a green **`Verified`** badge without managing complex `GPG` keyrings.
* **🛠️ How:**

```bash
ssh-keygen -t ed25519 -C "YOUR_ID+YOUR_USERNAME@users.noreply.github.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
gh ssh-key add ~/.ssh/id_ed25519.pub --title "$(hostname)-auth" --type authentication
gh ssh-key add ~/.ssh/id_ed25519.pub --title "$(hostname)-sign" --type signing
```

* **✅ Verify:** Run `ssh -T git@github.com` — must greet you with **`Hi YOUR_USERNAME! You've successfully authenticated`**.

---

## ✍️ Step 3: Configure Global Git Identity & SSH Signing

* **🎯 What:** Set your global Git name, GitHub no-reply email, `main` default branch, and SSH commit signing rules.
* **💡 Why:** Using GitHub's `noreply` address protects your personal email from public commit scraping while keeping your contribution graph linked.
* **🛠️ How:**

```bash
git config --global user.name "Your Full Name"
git config --global user.email "YOUR_ID+YOUR_USERNAME@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global push.autoSetupRemote true
git config --global pull.rebase true
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

* **✅ Verify:** Run `git config --global --list` to confirm all 8 settings are active.

---

## 🔄 Step 4: Install [`chezmoi`](https://github.com/twpayne/chezmoi/releases/latest) (`~/.local/bin`) & Enable Auto-Sync

* **🎯 What:** Install the single-binary dotfile manager **`chezmoi`** into `~/.local/bin`, initialize your private `dotfiles` repository, and enable `autoCommit` + `autoPush`.
* **💡 Why:** Keeping binaries in `~/.local/bin` respects **Zero-Pollution** rules, and enabling `autoCommit` + `autoPush` guarantees every `chezmoi add` immediately backs up your configuration to GitHub.
* **🛠️ How:**

```bash
mkdir -p ~/.local/bin
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin
chezmoi init --apply YOUR_GITHUB_USERNAME
```

Enable automatic commit and push inside `~/.config/chezmoi/chezmoi.toml`:

```toml
[git]
    autoCommit = true
    autoPush = true
```

* **✅ Verify:** Run `chezmoi add ~/.gitconfig` and verify that it commits and pushes automatically to your private `dotfiles` repository.

---

**Previous Lesson:** [🛡️ P2 — Security Hardening](02-security-and-privacy.md) | **Next Lesson:** [🎨 P4 — Typography & UX](04-fonts-and-ux.md)
