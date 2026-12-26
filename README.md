<div align="center">

<img src=".github/assets/logo.svg" alt="Korsair Logo" width="136" />

# Korsair Icon Theme

**A clean, modern SVG icon theme crafted for KDE Plasma 6, inspired by Antu Classic and La Capitaine.**

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)
[![KDE Plasma 6](https://img.shields.io/badge/Desktop-KDE%20Plasma%206-1D99F3?style=flat-square&logo=kde&logoColor=white)](https://kde.org/plasma-desktop/)

<br />

![Korsair Icon Theme Preview](.github/assets/preview.svg)

</div>

---

## Overview

**Korsair** is the Plasma 6 evolution and structural rewrite of **Ankoralaine**, a personal icon pack originally assembled for KDE Plasma 5 around the visual warmth of **Antu Classic** and **La Capitaine**.

Instead of carrying over duplicated dark/light trees and broken Plasma 5 panel icons, Korsair simplifies everything into a clean **`scalable/` + `symbolic/`** structure with full Plasma 6 color-scheme adaptation and Breeze fallback.

> **Note:** Korsair is designed, curated, and tested exclusively for **KDE Plasma 6**. Because it follows FreeDesktop naming conventions, it may work on other desktop environments, though no official support is provided outside Plasma 6.

---

## Highlights

- **Minimalist `scalable/` + `symbolic/` structure:** No separate dark/light variants or redundant directory trees.
- **Native Plasma 6 color adaptation:** Symbolic icons follow your active Plasma color scheme (`FollowsColorScheme=true`), while preserving subtle semantic color accents where they improve glanceability (charging bolt, low battery, power profiles, notifications, Night Light, and drive LEDs).
- **Consistent System Tray & Panel:** Unified `22x22` symbolic grid, aligned 0 to 100% battery levels with power-profile badges (Power Save, Balanced, Performance), and clean Wi-Fi, Bluetooth, Audio, and KDE Connect tray icons.
- **Redesigned Folders & Mimetypes:** Cohesive **Slate Blue Modern** folders and modern mimetypes that use folded-corner sheets for text, documents, and code while giving images, videos, audio, archives, packages, and ISOs dedicated shapes.
- **Hardware, Distro & Dolphin Installer:** Lightweight `./install` script that automatically detects your CPU vendor (Intel/AMD) and Linux distribution logo (including CachyOS, Arch, Fedora, Debian, Ubuntu, openSUSE, and more), lets you choose between the **macOS Finder-style** or **Korsair Folder** Dolphin icon, symlinks the theme, and refreshes the Plasma 6 icon cache.
- **Safe Fallback:** Inherits from `breeze,hicolor` so rare or third-party app icons never break.

---

## Installation

### Quick Install (Recommended)

```bash
git clone https://github.com/LDrawe/korsair.git
cd korsair
./install
```

Then open **System Settings → Colors & Themes → Icons** and select **Korsair**.

**Tip:** If you are updating an already active installation, restart the Plasma shell so cached icons reload in memory:

```bash
systemctl --user restart plasma-plasmashell.service
```

### Manual Install

Copy or symlink this repository to `~/.local/share/icons/Korsair` (user) or `/usr/share/icons/Korsair` (system-wide), then refresh the icon cache:

```bash
rm -f ~/.cache/icon-cache.kcache
kbuildsycoca6 --noincremental
```

---

## Architecture

```text
Korsair/
├── actions/symbolic/       # Monochrome UI & toolbar actions (auto-adaptive)
├── animations/symbolic/    # Progress & loading animations
├── apps/
│   ├── scalable/           # Full-color application & System Settings icons
│   └── symbolic/           # Monochrome application icons
├── devices/
│   ├── scalable/           # Full-color hardware & storage icons
│   └── symbolic/           # Monochrome panel/Dolphin device icons
├── emblems/                # Status & file emblems (scalable & symbolic)
├── emotes/                 # Emoticons (scalable & symbolic)
├── mimetypes/              # File-type icons (scalable & symbolic)
├── places/                 # Slate Blue Modern folders & distro logos (scalable & symbolic)
├── status/                 # System Tray, battery, network & OSD icons (scalable & symbolic)
├── index.theme             # Clean FreeDesktop & Plasma 6 theme metadata
└── install                 # Minimalist installer & CPU/distro/Dolphin configurator
```

---

## Roadmap

### v1.0 (Current Release)
- [x] Minimalist `scalable/` + `symbolic/` architecture for KDE Plasma 6
- [x] Full `FollowsColorScheme=true` System Tray, Panel & Dolphin sidebar support
- [x] Slate Blue Modern folders & dark unified programming language mimetypes (40+ languages)
- [x] Interactive `./install` script with Intel/AMD CPU detection, distro logo & Dolphin icon style selector

### Planned (v1.1+)
- [ ] **Better Start / Application Menu style:** Design a cleaner, more cohesive look for the Plasma Start menu (`Kickoff`)
- [ ] **Replace temporary AI-assisted icons by hand:** Gradually refine and redraw the small set of AI-assisted placeholder icons myself
- [ ] **Popular app coverage:** Add icons for popular Linux & Flatpak apps that I don't personally use yet (community requests welcome!)
- [ ] **Visual unification:** Align remaining software stores (`Discover`, `Software Center`, `Muon`, `Octopi`) and replace remaining clashing legacy icons
- [ ] **Optional folder color variants:** Selectable folder accents via `./install`

---

## AI Assistance Disclaimer

The vast majority of icons in Korsair come from **La Capitaine**, **Antu Classic**, and **Kora**, many of which I personally edited, adapted, or created from scratch over the years.

Only a small fraction of icons were created with AI assistance (**Gemini**) to help fill gaps, prototype ideas, and act as clean placeholders until I redraw them myself, alongside automation for Plasma 6 symlink and audit scripts. Every single generated icon went through strict manual review, multiple rounds of tweaking, and live testing on Plasma 6. Many of them turned out genuinely solid, and because icons here are pure hand-verifiable **SVG vector code** rather than raster diffusion images, you don't get the usual blurry AI image-generation slop. Still, transparency matters, and any placeholder icon will continue to be refined or replaced by hand as the pack evolves.

---

## Contributing

Contributions are very welcome, whether refining contrast, replacing legacy icons that clash with the theme, adding missing Plasma 6 or third-party app icons, or reporting visual bugs. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

---

## Credits & License

Korsair is free software licensed under the **GNU General Public License v3.0** (see [LICENSE](LICENSE)).

This theme is a derivative work built upon the foundations of these wonderful open-source projects:

- **[La Capitaine](https://github.com/keeferrourke/la-capitaine-icon-theme)** by Keefer Rourke *(GPL-3.0)*
- **[Antu Classic](https://github.com/fabianalexisinostroza/Antu)** by Fabián Alexis *(GPL-3.0)*
- **[Kora](https://github.com/bikass/kora)** by bikass *(GPL-3.0, used selectively for legacy gap-fillers being gradually replaced)*
- **[Breeze Icons](https://invent.kde.org/frameworks/breeze-icons)** by the KDE Visual Design Group *(LGPL-3.0, Plasma 6 naming conventions & fallback)*

---

<p align="center">If you enjoy Korsair, consider leaving a star!</p>
