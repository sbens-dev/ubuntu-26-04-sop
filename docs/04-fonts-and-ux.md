# 🎨 P4 — Windows & Bilingual Developer Typography (`~5 Min`)

> 🎯 **Lesson Goal:** Install metric-compatible Windows fonts alongside crisp bilingual **IBM Plex** and strict **Nerd Fonts (`Mono`)** in user space, then enforce proper Arabic/Latin rendering via `Fontconfig` XML.

---

## 📦 Step 1: Install Core & Metric-Compatible Fonts via `APT`

* **🎯 What:** Install `ttf-mscorefonts-installer` (Arial, Times New Roman, Georgia, Verdana) along with `fonts-crosextra-carlito` (Calibri metric match) and `fonts-crosextra-caladea` (Cambria metric match).
* **💡 Why:** Prevents layout shifts and broken pagination when opening Office documents or web pages designed around standard Windows typography.
* **🛠️ How:**

```bash
sudo apt install -y ttf-mscorefonts-installer fonts-crosextra-carlito fonts-crosextra-caladea
```

---

## 🔤 Step 2: Install Windows UI, IBM Plex & Nerd Fonts (`Mono`) in User Space

* **🎯 What:** Place licensed Windows UI fonts (`Segoe UI`, `Tahoma`), [IBM Plex Releases](https://github.com/IBM/plex/releases/latest) (`IBM Plex Sans` & `IBM Plex Sans Arabic`), and strict `Mono` variants (`JetBrainsMono`, `CascadiaCode`) from [Nerd Fonts GitHub Releases](https://github.com/ryanoasis/nerd-fonts/releases/latest) inside `~/.local/share/fonts/`.
* **💡 Why:** Installing fonts into `~/.local/share/fonts/` keeps `/usr/share/fonts` untouched (**Zero-Pollution**), while selecting only `*NerdFontMono*` avoids double-width icon overlap in terminals and code editors.
* **🛠️ How:**

```bash
mkdir -p ~/.local/share/fonts/{windows,ibm-plex,nerd-fonts}
# Copy your extracted .ttf/.otf font files into the subdirectories above, then rebuild cache:
fc-cache -fv
```

---

## ⚙️ Step 3: Enforce Bilingual & Monospace Fallbacks (`Fontconfig` XML)

* **🎯 What:** Create `~/.config/fontconfig/fonts.conf` to map `Segoe UI` -> `IBM Plex Sans Arabic` for UI text and `JetBrainsMono Nerd Font Mono` -> `IBM Plex Sans Arabic` for code/terminals, then back it up with `chezmoi`.
* **💡 Why:** Ensures Arabic glyphs never fall back to jagged bitmap fonts inside terminals, IDEs, or browsers, while keeping terminal icons (`Powerline`, `lsd`, `Starship`) pixel-aligned.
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
fc-match "monospace"
fc-match "monospace:lang=ar"
fc-match "sans-serif"
```

* **Expected Output:** `JetBrainsMonoNerdFontMono-Regular.ttf`, `IBMPlexSansArabic-Regular.ttf`, and `segoeui.ttf`.

---

**Previous Lesson:** [🔐 P3 — Identity & Backup](03-git-ssh-and-chezmoi.md) | **Next Lesson:** [🚀 P5 — User-Space Runtimes](05-runtimes-mise-uv.md)
