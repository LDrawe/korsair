# Contributing to Korsair

Thank you for your interest in improving **Korsair**! Contributions of all kinds are welcome — new app icons, Plasma 6 symbolic fixes, contrast improvements, and bug reports.

## Design Guidelines

- **Format:** 100% clean SVG (`viewBox="0 0 64 64"` for `scalable/`, `viewBox="0 0 22 22"` for `actions/status/devices/symbolic/`, and `viewBox="0 0 16 16"` for `places/emblems/symbolic/`).
- **Visual Style:** Flat-modern inspired by **Antu Classic** and **La Capitaine** — smooth subtle gradients, soft south-east drop shadows, crisp silhouettes, and no thin 1px outer borders.
- **Symbolic Icons:** Always include `<style id="current-color-scheme" type="text/css">.ColorScheme-Text { color:#232629; }</style>` and use `currentColor` so Plasma 6 adapts them automatically between light and dark themes.
- **No Fixed-Size Folders:** Place colored icons in `<context>/scalable/` and monochrome icons in `<context>/symbolic/`. Do not add numeric size folders (`16x16`, `22x22`, etc.).
- **Clean SVGs:** Avoid embedded raster images or unnecessary editor metadata.

## Testing Locally on KDE Plasma 6

1. Run `./install` from the repository root to link `~/.local/share/icons/Korsair` and refresh caches.
2. Reload the Plasma shell to inspect changes live:
   ```bash
   systemctl --user restart plasma-plasmashell.service
   ```
3. Verify there are no broken symlinks or malformed SVGs before opening a pull request.

## Pull Requests

- Keep each PR focused on a specific set of icons or fixes.
- Include a before/after screenshot when redesigning existing icons or System Tray/Settings elements.
- All contributions are licensed under **GPL-3.0** (matching the repository [LICENSE](LICENSE)).
