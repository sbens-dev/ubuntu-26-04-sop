# P6 — Standalone Python Ecosystem (`uv`, `ruff`, `ty`, `prek`)

## Lesson Overview & Architectural Concept
Rather than managing Python inside `mise` (which adds double-shim latency and `PATH` ambiguity for AI subshells), we isolate the entire Python toolchain inside [`uv`](https://docs.astral.sh/uv/) and surround AI coding agents (`Claude Code`, `OpenCode`) with a **6-Gate Deterministic Verification Cage**.

### XDG Directory Layout (Zero-Pollution)
| Path | Role | Managed By |
| :--- | :--- | :--- |
| `~/.local/bin/uv`, `uvx` | Standalone Rust package & Python manager | `UV_UNMANAGED_INSTALL` |
| `~/.local/bin/ruff`, `ty`, `prek` | Isolated global Rust linters, LSP & Git gate | `uv tool install` |
| `~/.config/uv/uv.toml` | Supply-chain cooldown, malware audit & isolation | Tracked in `chezmoi` |
| `~/.config/ruff/ruff.toml`, `~/.config/ty/ty.toml` | Global security rules & strict type checks | Tracked in `chezmoi` |
| `~/.local/share/uv/python/` | Relocatable [`python-build-standalone`](https://github.com/astral-sh/python-build-standalone) runtimes | `uv python install` |

---

## Step 1: Install & Harden Core `uv` + `CPython 3.13`
* **What & Why:** Installs `uv` & `uvx` without modifying shell startup files, enforces a 72-hour PyPI cooldown, enables OpenSSF `malware-check`, uses Ubuntu system TLS certs, and blocks silent Python downloads by AI agents ([uv Settings Reference](https://docs.astral.sh/uv/reference/settings/)).
```bash
UV_URL="https://astral.sh"$(printf '/uv/install.sh')
curl -LsSf "$UV_URL" | env UV_UNMANAGED_INSTALL="$HOME/.local/bin" sh
mkdir -p ~/.config/uv
cat << 'EOF' > ~/.config/uv/uv.toml
exclude-newer = "3 days"
python-preference = "only-managed"
python-downloads = "manual"
index-strategy = "first-index"
no-build-isolation = false
system-certs = true
compile-bytecode = true
link-mode = "hardlink"

[audit]
malware-check = true
EOF
uv python install 3.13
```
* **Verify:** `uv --version && uvx --version && uv python list --only-installed` confirms `cpython-3.13.x` inside `~/.local/share/uv/python/`.
---

## Step 2: Install & Harden Isolated Global Tools (`ruff`, `ty`, `prek`)
* **What & Why:** Installs [`ruff`](https://docs.astral.sh/ruff/rules/) (lint/format + Bandit security rules), [`ty`](https://docs.astral.sh/ty/reference/configuration/) (strict type checker & LSP), and [`prek`](https://prek.j178.dev/) (Rust Git hook gate) in isolated tool environments, then backs up all XDG configs via `chezmoi`.
```bash
uv tool install ruff && uv tool install ty && uv tool install prek
mkdir -p ~/.config/ruff ~/.config/ty
cat << 'EOF' > ~/.config/ruff/ruff.toml
line-length = 100
target-version = "py313"
fix = false

[lint]
select = ["E", "F", "I", "UP", "B", "S", "ASYNC", "PT", "SIM", "C4", "PTH", "RUF"]
ignore = ["E501"]

[lint.flake8-bandit]
check-typed-exception = true

[lint.per-file-ignores]
"tests/**" = ["S101"]
EOF
cat << 'EOF' > ~/.config/ty/ty.toml
[environment]
python-version = "3.13"

[project-manager]
script = "none"

[src]
respect-ignore-files = true

[rules]
missing-direct-dependency = "error"
blanket-ignore-comment = "error"
missing-type-argument = "error"
unsound-return = "error"
unsound-assignment = "error"
possibly-unresolved-reference = "warn"
EOF
chezmoi add ~/.config/uv/uv.toml ~/.config/ruff/ruff.toml ~/.config/ty/ty.toml
```
* **Verify:** `uv tool list && ruff --version && ty --version && prek --version` confirms all three isolated Rust binaries.

---

## Step 3: Per-Project Deterministic Blueprint (AI Agent Guardrails)
* **What & Why:** Every new Python repository adds runtime type contracts ([`pydantic` strict mode](https://docs.pydantic.dev/latest/concepts/strict_mode/)), property-based fuzz testing ([`hypothesis`](https://hypothesis.readthedocs.io/)), architectural boundary enforcement ([`import-linter`](https://import-linter.readthedocs.io/)), and local `prek` Git hooks.
```bash
uv init my-service && cd my-service && uv python pin 3.13
uv add pydantic && uv add --dev pytest hypothesis import-linter
cat << 'EOF' > prek.toml
[[repos]]
repo = "local"
hooks = [
  { id = "ruff-check", name = "ruff check", entry = "ruff check", language = "system", types = ["python"] },
  { id = "ruff-format", name = "ruff format", entry = "ruff format --check", language = "system", types = ["python"] },
  { id = "ty-check", name = "ty check", entry = "ty check", language = "system", types = ["python"], pass_filenames = false },
  { id = "pytest", name = "pytest", entry = "uv run pytest", language = "system", pass_filenames = false },
]
EOF
prek install
```

---

## Daily Operations Runbook
| Operation | Command | Behavior |
| :--- | :--- | :--- |
| Create isolated project | `uv init <name> && uv python pin 3.13` | Scaffolds `pyproject.toml` & isolated `.venv/`. |
| Run ephemeral CLI / MCP | `uvx <package>@latest` | Executes in temporary cache without polluting `PATH`. |
| Upgrade global Rust tools | `uv tool upgrade --all` | Upgrades `ruff`, `ty`, and `prek` respecting 72h cooldown. |
| Run all Git quality gates | `prek run --all-files` | Executes Ruff, ty, and pytest deterministically before commit. |

---

**Previous Lesson:** [P5 — Cross-Language Toolchain Orchestrator (`mise`)](05-mise-orchestrator.md)