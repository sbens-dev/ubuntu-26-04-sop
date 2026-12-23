# P5 — User-Space Runtimes & AI-Ready Tooling (`mise` & `uv`)

## Lesson Overview & Architectural Concept

### The Problem with Traditional Runtime Installations
On a clean Ubuntu 26.04.1 LTS workstation, installing languages via `sudo apt install` or `sudo npm install -g` causes three issues:
1. **System Pollution:** Global installs modify `/usr/local` and risk version conflicts with Ubuntu core utilities.
2. **Fragmented Managers:** Separate managers (`nvm`, `pyenv`, `gvm`) slow shell startup and scatter dotfiles across `$HOME`.
3. **AI Agent Blind Spots:** AI agents (`Claude Code`, `OpenCode`) run **non-interactive subshells** that miss interactive hooks.

### The Solution: Function-Separated User-Space Architecture
Following 2026 systems engineering standards ([Thoughtworks Technology Radar — Adopt](https://thoughtworks.com/en-us/radar/tools/mise)), we isolate runtimes inside `~/.local/`:
* **[`mise`](https://mise.jdx.dev/) (Part 1):** Manages multi-language runtimes (`Node.js`, `Go`) and CLI tools (`starship`, `lazygit`, `ast-grep`).
* **`uv` (Part 2):** Dedicated manager for `Python` interpreters, virtual environments, `uv tool`, and `uvx` (MCP servers).

---

## Part 1: `mise` — Unified Runtime & Tool Manager

### XDG Directory Layout (Zero-Pollution)
| Path | Role | Managed By |
| :--- | :--- | :--- |
| `~/.local/bin/mise` | Standalone Rust binary (no `sudo`) | Official installer + `self_update.auto` |
| `~/.config/mise/config.toml` | Declarative global settings & versions | Tracked in `chezmoi` (`dotfiles`) |
| `~/.local/share/mise/installs/` | Isolated runtime & CLI binaries | `mise install` / `mise upgrade` |
| `~/.local/share/mise/shims/` | Proxy executables for AI subshells | `mise reshim` (automatic) |
| `~/.agents/skills/mise` | Offline documentation skill for AI agents | `mise skills sync --global` |
| `~/.cache/mise/` | Download cache (auto-pruned after 30d) | `cache_prune_age = "30d"` |

---

### Step 1: Install Standalone `mise` Binary
* **What:** Download `mise` into `~/.local/bin/mise`.
* **Why:** Setting `MISE_INSTALL_PATH` avoids `sudo` and prevents auto-modifying `~/.bashrc` ([Installation Docs](https://mise.jdx.dev/installing-mise.html)).
* **How:**
```bash
curl -fsSL https://mise.run | MISE_INSTALL_PATH="$HOME/.local/bin/mise" sh
```
* **Verify:**
```bash
~/.local/bin/mise --version
```

---

### Step 2: Configure 2026 Security Hardening & AI Agent Settings
* **What:** Create `~/.config/mise/config.toml` with supply-chain cooldowns, signature checks, strict trust, and AI skill sync ([Settings Docs](https://mise.jdx.dev/configuration/settings.html)).
* **Why:** Protects against compromised upstream releases and malicious cloned repositories.
* **How:**
```bash
mkdir -p ~/.config/mise
cat << 'EOF' > ~/.config/mise/config.toml
[settings]
self_update.auto = true
jobs = 4
cache_prune_age = "30d"
paranoid = true
minimum_release_age = "72h"
aqua.cosign = true
aqua.slsa = true
aqua.minisign = true
idiomatic_version_file_enable_tools = ["node", "python", "go"]
skills.auto_sync = true
skills.prune = true
EOF
```

#### Setting Rationale & Official Evidence
* `minimum_release_age = "72h"`: Blocks newly published versions for 72 hours against supply-chain attacks ([Discussion #8711](https://github.com/jdx/mise/discussions/8711)).
* `paranoid = true`: Requires explicit `mise trust` (by content hash) before running repo configs or hooks ([Paranoid Docs](https://mise.jdx.dev/paranoid.html)). Never set `trusted_config_paths` globally ([Security Docs](https://mise.jdx.dev/security.html)).
* `aqua.cosign / slsa / minisign`: Enforces cryptographic provenance checks on prebuilt binaries ([Security Docs](https://mise.jdx.dev/security.html)).
* `MISE_SAFE=1` & Git Worktrees: Under `paranoid = true`, trust is bound to content hashes and is never inherited across Git worktrees; automated bots can use `MISE_SAFE=1` to inspect versions without executing hooks ([Security Docs](https://mise.jdx.dev/security.html)).
* `MISE_SAFE=1` & Git Worktrees: Under `paranoid = true`, trust is bound to content hashes and is never inherited across Git worktrees; automated bots can use `MISE_SAFE=1` to inspect versions without executing hooks ([Security Docs](https://mise.jdx.dev/security.html)).
* `skills.auto_sync / prune`: Keeps offline AI agent skills synced in `~/.agents/skills/mise` ([Agents Docs](https://mise.jdx.dev/agents.html)).

---

### Step 3: Shell Activation, AI Agent `shims`, and Built-in Skills
* **What:** Add `shims` to `~/.profile` for non-interactive AI subshells, activate in `~/.bashrc`, and run `mise skills sync --global` ([Agents Docs](https://mise.jdx.dev/agents.html)).
* **How:**
```bash
if ! grep -q '.local/share/mise/shims' ~/.profile; then
  printf '\n# mise shims for AI coding agents\nif [ -d "$HOME/.local/share/mise/shims" ]; then\n    PATH="$HOME/.local/share/mise/shims:$PATH"\nfi\n' >> ~/.profile
fi
if ! grep -q 'mise activate bash' ~/.bashrc; then
  printf '\n# mise runtime & tool manager\neval "$("$HOME/.local/bin/mise" activate bash)"\n' >> ~/.bashrc
fi
export PATH="$HOME/.local/share/mise/shims:$PATH"
eval "$("$HOME/.local/bin/mise" activate bash)"
mise skills sync --global && mise doctor
```
* **Verify:** `mise doctor` reports `activated: yes`, `shims_on_path: yes`, and `No problems found`.

---

### Step 4: Back Up via `chezmoi` & Daily Runbook
```bash
chezmoi add ~/.config/mise/config.toml ~/.bashrc ~/.profile && chezmoi status
```

| Operation | Command | Behavior |
| :--- | :--- | :--- |
| Install global tool | `mise use -g <tool>@latest` | Installs to `~/.local/share/mise/` and updates `config.toml`. |
| Trust cloned repo | `mise trust` | Approves local `mise.toml` under `paranoid = true`. |
| Upgrade all tools | `mise upgrade` | Upgrades tools respecting the `72h` cooldown policy. |
| Audit health | `mise doctor` | Verifies `PATH`, `shims`, active shell, and settings. |

---

**Previous Lesson:** [P4 — Bilingual Typography](04-fonts-and-ux.md)
