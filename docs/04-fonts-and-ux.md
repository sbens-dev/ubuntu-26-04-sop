# P4 — Developer & Bilingual Typography (`~5 Min`)

> **Goal:** Install crisp Windows UI/Office fonts and strict monospace Nerd Fonts in `~/.local/share/fonts` without stretching terminal spacing, then back up `fonts.conf` via `chezmoi`.

---

## 1. Install Base Microsoft & Office-Compatible Fonts (`APT`)

```bash
sudo apt install -y ttf-mscorefonts-installer fonts-crosextra-carlito fonts-crosextra-caladea
```

---

## 2. Install User-Space Fonts (`~/.local/share/fonts`)

1. **Windows `Segoe UI` (15 `.ttf` files):** Copy signed `segoeui*.ttf` files into `~/.local/share/fonts/SegoeUI/`.
2. **IBM Plex Sans & Arabic:** Extract official [IBM Plex Releases](https://github.com/IBM/plex/releases/latest) (`IBM Plex Sans` & `IBM Plex Sans Arabic`) into `~/.local/share/fonts/IBMPlexSans/` and `~/.local/share/fonts/IBMPlexSansArabic/`.
3. **Strict Monospace Nerd Fonts (`Mono` only):** Extract `JetBrainsMono` and `CascadiaCode` from [Nerd Fonts GitHub Releases](https://github.com/ryanoasis/nerd-fonts/releases/latest), keeping only `*NerdFontMono*` files to keep directory size lean (`~132MB` total) and prevent wide glyph stretching:

```bash
mkdir -p ~/.local/share/fonts/{SegoeUI,IBMPlexSans,IBMPlexSansArabic,JetBrainsMonoNF,CascadiaCodeNF}
find ~/.local/share/fonts/JetBrainsMonoNF ~/.local/share/fonts/CascadiaCodeNF -type f ! -name '*NerdFontMono*' -delete
fc-cache -f
```

---

## 3. Configure `~/.config/fontconfig/fonts.conf` & Back Up via `chezmoi`

* Map `sans-serif` -> `Segoe UI` + `IBM Plex Sans Arabic`, `serif` -> `Times New Roman`, and `monospace` -> `JetBrainsMono Nerd Font Mono` + `CaskaydiaCove Nerd Font Mono`.
* Keep GNOME Terminal / `Ptyxis` on its default system monospace font (`use-system-font = true`).
* Verify font resolution and commit to `chezmoi`:

```bash
fc-match "monospace"
fc-match "monospace:lang=ar"
fc-match "sans-serif"
chezmoi add ~/.config/fontconfig/fonts.conf
```

---

**Previous:** [P3 — Developer Identity & chezmoi](03-git-ssh-and-chezmoi.md) | **Back to:** [Master SOP Dashboard](../README.md)
