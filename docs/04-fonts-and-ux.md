# 🎨 P4 — Bilingual Typography & Strict `NerdFontMono` Setup (`~5 Min`)

> 🎯 **Lesson Goal:** Configure metric-compatible Windows fonts, bilingual **IBM Plex**, and strict `*NerdFontMono*` fonts in user space (`131 MB` footprint), enforced via `Fontconfig` XML.

---

## 📦 Step 1: Install Metric-Compatible Fonts via `APT`

* **🎯 What:** Install `ttf-mscorefonts-installer`, `fonts-crosextra-carlito` (`Calibri` match), and `fonts-crosextra-caladea` (`Cambria` match).
* **💡 Why:** Prevents document reflow and broken spacing when opening files authored on Windows.
* **🛠️ How:**

```bash
sudo apt install -y ttf-mscorefonts-installer fonts-crosextra-carlito fonts-crosextra-caladea
```

---

## 🔤 Step 2: Organize User-Space Fonts & Prune Non-Mono Variants

* **🎯 What:** Place licensed Windows UI fonts (`Segoe UI`, `Tahoma`), [IBM Plex](https://github.com/IBM/plex/releases/latest) (`Sans` & `Sans Arabic`), and [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts/releases/latest) (`JetBrainsMono`, `CascadiaCode`) inside `~/.local/share/fonts/`, keeping only `*NerdFontMono*` files.
* **💡 Why:** Installing full Nerd Font archives bloats the folder to `~354 MB` and causes double-width (`Propo`) glyphs to overlap terminal text. Filtering to `*NerdFontMono*` cuts disk usage to **`~131 MB`** and keeps every icon cell-aligned.
* **🛠️ How:**

```bash
mkdir -p ~/.local/share/fonts/{windows,ibm-plex,nerd-fonts}
# After extracting Nerd Fonts into ~/.local/share/fonts/nerd-fonts/, prune non-Mono files:
find ~/.local/share/fonts/nerd-fonts/ -type f ! -name "*NerdFontMono*" -delete
fc-cache -fv
```

* **✅ Verify:** Run `du -sh ~/.local/share/fonts` (`~131M`) and `find ~/.local/share/fonts/nerd-fonts/ -type f ! -name "*NerdFontMono*"` (must return empty).

---

## ⚙️ Step 3: Enforce Bilingual Fallbacks (`Fontconfig` XML)

* **🎯 What:** Write `~/.config/fontconfig/fonts.conf` to chain `Segoe UI` -> `IBM Plex Sans Arabic` for UI text and `JetBrainsMono Nerd Font Mono` -> `IBM Plex Sans Arabic` for code blocks and terminals, then track with `chezmoi`.
* **💡 Why:** Stops browsers and terminals from falling back to jagged bitmap fonts for Arabic inside `<pre><code>` blocks.
* **🛠️ How:**

```bash
mkdir -p ~/.config/fontconfig
cat << 'EOF' > ~/.config/fontconfig/fonts.conf
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
  <alias>
    <family>sans-serif</family>
    <prefer>
      <family>Segoe UI</family>
      <family>IBM Plex Sans</family>
      <family>IBM Plex Sans Arabic</family>
    </prefer>
  </alias>
  <alias>
    <family>monospace</family>
    <prefer>
      <family>JetBrainsMono Nerd Font Mono</family>
      <family>CaskaydiaCove Nerd Font Mono</family>
      <family>IBM Plex Sans Arabic</family>
    </prefer>
  </alias>
</fontconfig>
EOF
fc-cache -f
chezmoi add ~/.config/fontconfig/fonts.conf
```

* **✅ Verify:**

```bash
fc-match "monospace" && fc-match "monospace:lang=ar" && fc-match "sans-serif"
```

---

**Previous Lesson:** [🔐 P3 — Hardened Git & chezmoi](03-git-ssh-and-chezmoi.md) | **Next Lesson:** [🚀 P5 — User-Space Runtimes](05-runtimes-mise-uv.md)
