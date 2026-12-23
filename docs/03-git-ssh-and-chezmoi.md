# 🔐 P3 — Hardened Git Config, SSH Signing & `chezmoi` Auto-Sync (`~5 Min`)

> 🎯 **Lesson Goal:** Configure `gh` CLI, generate an `Ed25519` SSH key for both **authentication** and **commit/tag signing** (with local `allowed_signers` verification), apply a hardened 31-rule `.gitconfig`, and automate dotfile backups via **`chezmoi`** + `systemd` user timer.

---

## 🧰 Step 1: Install `git` & `gh` CLI and Authenticate GitHub

* **🎯 What:** Ensure `git` and `gh` (GitHub CLI) are installed and authenticate your workstation over HTTPS/SSH.
* **💡 Why:** `gh` registers your SSH public keys directly via API without manual browser copy-pasting.
* **🛠️ How:**

```bash
sudo apt install -y git gh
gh auth login
```

* **✅ Verify:** Run `gh auth status` — must output **`Logged in to github.com`**.

---

## 🔑 Step 2: Generate `Ed25519` SSH Key, Register on GitHub & Configure `allowed_signers`

* **🎯 What:** Generate a passphrase-protected `Ed25519` key pair, upload it to GitHub for **authentication** and **signing**, and register your public key inside `~/.ssh/allowed_signers`.
* **💡 Why:**
  * Uploading the public key with `--type signing` gives every commit and Git tag a green **`Verified`** badge on GitHub.
  * Creating `~/.ssh/allowed_signers` allows `git log --show-signature` to cryptographically verify your SSH signatures locally offline.
* **🛠️ How:**

```bash
# 1. Generate Ed25519 key with GitHub no-reply identity
ssh-keygen -t ed25519 -C "YOUR_ID+YOUR_USERNAME@users.noreply.github.com"
eval "\$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 2. Register key on GitHub for both auth and commit/tag signing
gh ssh-key add ~/.ssh/id_ed25519.pub --title "\$(hostname)-auth" --type authentication
gh ssh-key add ~/.ssh/id_ed25519.pub --title "\$(hostname)-sign" --type signing

# 3. Create local allowed_signers file for offline signature verification
echo "YOUR_ID+YOUR_USERNAME@users.noreply.github.com \$(cat ~/.ssh/id_ed25519.pub)" > ~/.ssh/allowed_signers
chmod 600 ~/.ssh/allowed_signers
```

* **✅ Verify:** Run `ssh -T git@github.com` — must output **`Hi YOUR_USERNAME! You've successfully authenticated`**.

---

## ✍️ Step 3: Apply Hardened Professional `.gitconfig` (Identity, Signing, Diff & Security)

* **🎯 What:** Configure global Git settings for SSH signing, `histogram` diffs, `zdiff3` conflict resolution, `rerere` conflict memory, object integrity checks (`fsckObjects`), and strict transport protocols.
* **💡 Why:**
  * `diff.algorithm=histogram` and `merge.conflictStyle=zdiff3` produce cleaner diffs and show the original common ancestor during merge conflicts.
  * `transfer.fsckObjects=true` and `protocol.allow=never` (allowing only `https` and `ssh`) protect against corrupted objects and malicious submodule redirects.
* **🛠️ How:**

```bash
# 1. Identity & SSH Commit/Tag Signing
git config --global user.name "Your Full Name"
git config --global user.email "YOUR_ID+YOUR_USERNAME@users.noreply.github.com"
git config --global core.excludesfile ~/.gitignore_global
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
git config --global commit.gpgsign true
git config --global tag.gpgsign true
git config --global commit.verbose true

# 2. Branch, Rebase & Push Workflow
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global rebase.autoStash true
git config --global rebase.updateRefs true
git config --global push.default simple
git config --global push.autoSetupRemote true
git config --global fetch.prune true
git config --global fetch.pruneTags true
git config --global branch.sort -committerdate
git config --global tag.sort version:refname
git config --global help.autocorrect prompt

# 3. Smart Diffs & Conflict Resolution
git config --global diff.algorithm histogram
git config --global diff.colorMoved plain
git config --global diff.mnemonicPrefix true
git config --global diff.renames true
git config --global merge.conflictStyle zdiff3
git config --global rerere.enabled true
git config --global rerere.autoupdate true

# 4. Repository Integrity & Protocol Hardening
git config --global fetch.fsckObjects true
git config --global transfer.fsckObjects true
git config --global receive.fsckObjects true
git config --global safe.bareRepository explicit
git config --global protocol.allow never
git config --global protocol.https.allow always
git config --global protocol.ssh.allow always
```

* **✅ Verify:** Run `git config --global --list` and confirm all rules are active without warnings.

---

## 🔄 Step 4: Install [`chezmoi`](https://github.com/twpayne/chezmoi/releases/latest) (`~/.local/bin`) & Enable Auto-Sync

* **🎯 What:** Install **`chezmoi`** into `~/.local/bin`, initialize your private `dotfiles` repository, track critical configs (`.bashrc`, `.profile`, `.gitconfig`, `.gitignore_global`, `.ssh/allowed_signers`, `fonts.conf`), and enable automatic commits/pushes + background `systemd` user timer sync.
* **💡 Why:** Keeps `$HOME` clean (**Zero-Pollution**) and guarantees every dotfile change is automatically committed, SSH-signed, and pushed to GitHub.
* **🛠️ How:**

```bash
# 1. Install chezmoi single binary into ~/.local/bin
mkdir -p ~/.local/bin
sh -c "\$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin

# 2. Initialize private dotfiles repo and track core files
chezmoi init --apply YOUR_GITHUB_USERNAME
chezmoi add ~/.bashrc ~/.profile ~/.gitconfig ~/.gitignore_global ~/.ssh/allowed_signers
```

Enable `autoCommit` and `autoPush` inside `~/.config/chezmoi/chezmoi.toml`:

```toml
[git]
    autoCommit = true
    autoPush = true
```

*(Optional)* Enable periodic background sync via a `systemd --user` timer (`~/.config/systemd/user/chezmoi-autosync.timer` + `chezmoi-autosync.service`) and track it with `chezmoi add ~/.config/systemd/user/`.

* **✅ Verify:** Run `chezmoi managed` and `chezmoi status` — must list all tracked dotfiles cleanly.

---

**Previous Lesson:** [🛡️ P2 — Security & Base Tools](02-security-and-privacy.md) | **Next Lesson:** [🎨 P4 — Bilingual Typography](04-fonts-and-ux.md)
