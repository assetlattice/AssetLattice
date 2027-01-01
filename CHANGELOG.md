# Changelog

All notable releases of **AssetLattice** are documented here. For full multi-language release notes, visit [assetlattice.app/changelog](https://assetlattice.app/changelog/).

## v1.1.58 (2027-01-02)

### Fixed
- **Auto-Updater**: Fixed packaged builds reporting a missing update feed URL after `electron-builder` strips `build` metadata from `package.json`, with fallback to `app-update.yml` and the official update origin.
- **Canvas Deletion**: Unified deleting boards and board groups into the built-in **Recently Deleted** soft trash (supporting custom canvas storage paths) with automatic sidebar refresh upon restore.

### Improved
- **Keyboard Shortcuts**: Added `Backspace` / `Delete` (and `⌘+Backspace` on macOS) confirmation deletion for focused items and groups in the Tag and Canvas sidebars.
- **Context Menu Hints**: Right-aligned delete shortcut badges (`⌫` on macOS, `Del` on Windows/Linux) are now shown consistently across folder, file, tag, and canvas delete menus.
- **macOS Distribution**: Migrated automated Homebrew Tap publishing to `assetlattice/homebrew-tap`.

## v1.1.57 (2027-01-01)

### Added
- **7-Language UI**: Full localization for English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, and Русский with a native-script language selector.
- **RMVB / RM Video Support**: Expanded video format playback with hardened fullscreen fallback.
- **Image Slideshow Transitions**: Dual-layer smooth crossfade transitions with anti-flicker handling across aspect ratios.

### Improved & Fixed
- **Media Single-Active Arbitration**: Eliminated dual audio playback on rapid switches and background NAS playback leakage.
- **Canvas Clipboard Fingerprint**: Fixed external clipboard rewrites breaking canvas paste and hardened stage drag-and-drop.
- **Stability & UI Governance**: Unified system tooltips, resolved 30 conditional/inline React Hook edge cases, and improved video seek freeze-frame handling.

## v1.1.56 (2027-01-01)

### Improved
- **3D Model Performance**: Canvas-accelerated high-density keyframe dopesheet and `rAF`-batched rotation events.
- **FFmpeg Distribution**: Migrated FFmpeg manifest source to Cloudflare R2 with dual-source failover.

## v1.1.55 (2026-12-31)

### Added
- **GateSeal Licensing & Deep-Link Activation**: Built-in perpetual license activation and `assetlattice://activate` one-click deep-link support.
- **In-App Auto-Updater**: Automated R2 update feed for macOS (Apple Silicon & Intel) and Windows.
- **Search & Canvas Enhancements**: Logarithmic file-size range slider, `type:` query autocomplete, canvas multi-select bounding-box drag, and locate-active-board shortcut.
