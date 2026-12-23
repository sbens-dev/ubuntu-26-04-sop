# P3 — Developer Identity, SSH Signing & `chezmoi` (`~5 Min`)

> **Goal:** Install essential CLI tools, configure SSH-signed Git commits, and enable automated configuration backup via **`chezmoi`** before customizing any dotfiles.

---

## 1. Install Essential CLI Tools

```bash
sudo apt install -y git gh curl jq ripgrep
```

---

## 2. Authenticate GitHub CLI & Generate Ed25519 SSH Key

```bash
gh auth login
ssh-keygen -t ed25519 -C "your-id+username@users.noreply.github.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
gh ssh-key add ~/.ssh/id_ed25519.pub --title "$(hostname)-auth" --type authentication
gh ssh-key add ~/.ssh/id_ed25519.pub --title "$(hostname)-sign" --type signing
```

---

## 3. Configure Global Git Identity & SSH Commit Signing

```bash
git config --global user.name "Your Name"
git config --global user.email "your-id+username@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global push.autoSetupRemote true
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

* **Verify GitHub SSH Connection:** `ssh -T git@github.com` (Expected: `Hi <username>! You've successfully authenticated...`).

---

## 4. Install [`chezmoi`](https://github.com/twpayne/chezmoi/releases/latest) (`~/.local/bin`) & Enable Auto-Sync

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin
chezmoi init --apply <your-github-username>
```

* Enable automatic commit & push inside `~/.config/chezmoi/chezmoi.toml`:

```toml
[git]
    autoCommit = true
    autoPush = true
```

---

**Previous:** [P2 — Security & Privacy Shield](02-security-and-privacy.md) | **Next:** [P4 — Typography & Terminal UX](04-fonts-and-ux.md)
