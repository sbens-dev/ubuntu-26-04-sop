# P5 — User-Space Runtimes & AI-Ready Tooling (`mise` & `uv`)

## Architectural Overview

Modern Linux workstations require strict isolation between **system packages** (managed by `APT` for Ubuntu OS stability) and **developer runtimes/CLI tools** (Node.js, Go, Python, and AI agent utilities). Installing language runtimes via `sudo` or scattered version managers (`nvm`, `pyenv`, `gvm`) pollutes `/usr/local`, causes `PATH` conflicts, and complicates backup.

In this phase, we establish a **Zero-Pollution**, function-separated runtime architecture inside user space (`~/.local/`):

1. **[`mise`](https://mise.jdx.dev/)** — Unified manager for multi-language runtimes (`Node.js`, `Go`) and cross-platform CLI utilities (`starship`, `lazygit`, `ast-grep`).
2. **`uv`** — Dedicated manager for the `Python` ecosystem (`Python` interpreters, `uv venv`, `uv tool`, and `uvx` for MCP servers).

---

## Part 1: `mise` — Runtime & Tool Manager

### Why `mise`? (Engineering Rationale)

* **Single Binary, Zero System Pollution:** Installs directly into `~/.local/bin/mise` without `sudo` or modifying `/usr/local`.
* **Declarative & Reproducible:** Tracks all global tools and versions in a single file (`~/.config/mise/config.toml`) managed by `chezmoi`.
* **Automatic Version Switching:** Reads standard project files (`.nvmrc`, `.node-version`, `.python-version`, `go.mod`) automatically upon entering a project directory.
* **Built-in Supply-Chain Security (2026 Standards):** Supports release age cooldowns, cryptographic signature verification (`Cosign`, `SLSA`, `Minisign`), and strict repository trust (`paranoid` mode).
* **Native AI Agent Integration:** Exposes non-interactive `shims` for subshells and bundles built-in documentation skills so AI coding agents (`Claude Code`, `OpenCode`) understand `mise.toml` natively.

---

### Step 1: Install the `mise` Binary (`~/.local/bin/mise`)

Download the official standalone binary into `~/.local/bin/mise`. Passing `MISE_INSTALL_PATH` ensures the installer does not append unformatted lines to `~/.bashrc`.

```bash
curl -fsSL https://mise.run | MISE_INSTALL_PATH="\$HOME/.local/bin/mise" sh
```

**Verification:**

```bash
~/.local/bin/mise --version
```

Expected output: `2026.x.x linux-x64`.

---

### Step 2: Configure Hardened Global Settings (`~/.config/mise/config.toml`)

Create `~/.config/mise/config.toml` with production security, performance, and AI agent settings based on the official [`mise` Security](https://mise.jdx.dev/security.html) and [Coding Agents](https://mise.jdx.dev/agents.html) documentation.

```bash
mkdir -p ~/.config/mise
cat << 'EOF' > ~/.config/mise/config.toml
[settings]
# 1. Self-update & performance
self_update.auto = true
jobs = 4
cache_prune_age = "30d"

# 2. Supply-chain & repository trust security
paranoid = true
minimum_release_age = "72h"
aqua.cosign = true
aqua.slsa = true
aqua.minisign = true

# 3. Project compatibility & AI agent skill synchronization
idiomatic_version_file_enable_tools = ["node", "python", "go"]
skills.auto_sync = true
skills.prune = true
EOF
```

#### Reference: What Each Setting Does and Why It Matters

| Setting | Value | Purpose & Engineering Benefit |
| :--- | :--- | :--- |
| `self_update.auto` | `true` | Keeps the `mise` binary automatically updated in the background without manual `curl` re-runs. |
| `jobs` | `4` | Enables parallel downloads and builds across 4 worker threads for faster tool installation. |
| `cache_prune_age` | `"30d"` | Automatically purges cached downloads older than 30 days to prevent disk bloat (**Zero-Pollution**). |
| `paranoid` | `true` | **Critical Security Control:** Prevents untrusted cloned repositories from executing hidden tasks, hooks, or `.env` directives until you explicitly approve them with `mise trust` (verified by content hash). |
| `minimum_release_age` | `"72h"` | **Supply-Chain Cooldown:** Blocks installation of newly published tool versions for 72 hours, protecting against compromised upstream releases before community detection. |
| `aqua.cosign` / `slsa` / `minisign` | `true` | Enforces cryptographic signature and provenance verification when downloading prebuilt binaries from the Aqua/GitHub registries. |
| `idiomatic_version_file_enable_tools` | `["node", "python", "go"]` | Allows `mise` to respect standard version files (`.nvmrc`, `.python-version`, `go.mod`) in existing repositories without forcing a `mise.toml` migration. |
| `skills.auto_sync` & `skills.prune` | `true` | Automatically keeps built-in AI agent skills updated and removes stale symlinks whenever tools are upgraded or removed. |

---

### Step 3: Configure Shell Activation, AI Agent `shims`, and Built-in Skills

AI coding agents (`Claude Code`, `OpenCode`) and background processes often execute commands inside **non-interactive subshells** that do not source `~/.bashrc`. To ensure tools installed via `mise` are always discoverable:

1. **Add `~/.local/share/mise/shims` to `~/.profile`** for non-interactive shells and AI agents.
2. **Add `eval "$(~/.local/bin/mise activate bash)"` to `~/.bashrc`** for dynamic version switching in interactive terminals.
3. **Run `mise skills sync --global`** to link `mise`'s built-in documentation skill into `~/.agents/skills/mise`.

```bash
# 1. Expose shims in ~/.profile for AI coding agents & non-interactive shells
if ! grep -q '.local/share/mise/shims' ~/.profile; then
  printf '
# mise shims for AI coding agents & non-interactive shells
if [ -d "\$HOME/.local/share/mise/shims" ]; then
    PATH="\$HOME/.local/share/mise/shims:\$PATH"
fi
' >> ~/.profile
fi

# 2. Activate mise dynamically in interactive ~/.bashrc
if ! grep -q 'mise activate bash' ~/.bashrc; then
  printf '
# mise runtime & tool manager
eval "\$("\$HOME/.local/bin/mise" activate bash)"
' >> ~/.bashrc
fi

# 3. Reload current session, sync built-in AI skill, and verify health
export PATH="\$HOME/.local/share/mise/shims:\$PATH"
eval "\$("\$HOME/.local/bin/mise" activate bash)"
mise skills sync --global
mise doctor
```

**Verification:** `mise doctor` must report `activated: yes`, `shims_on_path: yes`, and end with `No problems found`.

---

### Step 4: Back Up Configuration via `chezmoi`

Commit `~/.config/mise/config.toml`, `~/.bashrc`, and `~/.profile` to your `dotfiles` repository so your runtime configuration is reproducible on any fresh machine.

```bash
chezmoi add ~/.config/mise/config.toml ~/.bashrc ~/.profile
chezmoi status
```

---

### Operational Runbook: Using `mise` Daily

| Task | Command | Notes |
| :--- | :--- | :--- |
| Install a tool globally | `mise use -g <tool>@latest` | Adds the tool to `~/.config/mise/config.toml`. |
| Pin a tool for one project | `mise use <tool>@<version>` | Creates a local `mise.toml` in the project root. |
| Trust a cloned repository | `mise trust` | Required when `paranoid = true` is enabled. |
| Upgrade all managed tools | `mise upgrade` | Respects the `72h` minimum release age policy. |
| Audit environment health | `mise doctor` | Checks `PATH`, `shims`, active shell, and settings. |

---

**Previous Lesson:** [P4 — Bilingual Typography](04-fonts-and-ux.md)
