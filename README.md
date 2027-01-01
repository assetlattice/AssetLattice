<div align="center">
  <img src="./assets/logo.png" alt="AssetLattice Logo" width="96" height="96" />
  <h1>AssetLattice</h1>
  <p><strong>Local-First Creative &amp; Game Asset Manager for macOS, Windows, and Linux</strong></p>
  <p>
    <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
  </p>
  <p>
    <a href="https://assetlattice.app/download/">Download</a> ·
    <a href="https://assetlattice.app/docs/">Documentation</a> ·
    <a href="https://assetlattice.app/changelog/">Changelog</a> ·
    <a href="https://assetlattice.app/pricing/">Pricing</a> ·
    <a href="https://assetlattice.app/feedback/">Feedback</a>
  </p>
</div>

---

**AssetLattice** is a local-first, cross-platform desktop asset manager (macOS, Windows, and Linux) built for game developers, 3D artists, designers, and creative teams. Browse, preview, search, and organize images, audio, video, 3D models (`GLB`, `GLTF`, `FBX`, `OBJ`, `PLY`, `STL`, `BLEND`), design files (`PSD`, `PSB`, `AI`, `Affinity`), Unity assets, spreadsheets, PDFs, and Markdown/code docs — directly from your local drives or NAS folders, with zero cloud lock-in.

> This is the official public showcase, release notes, and issue-tracking repository for **AssetLattice**. Source code is maintained privately; bug reports, format requests, and workflow suggestions are welcome in [Issues](../../issues).

<p align="center">
  <img src="./assets/hero-3d-preview.webp" alt="AssetLattice 3D Model Preview" width="100%" />
</p>

## Key Capabilities

### 1. Managed & Read-Only Imported Folders (Safe for Unity & NAS)
- **Managed Folders**: Unified local library for shared textures, SFX, references, and downloads.
- **Imported Folders (Read-Only Index)**: Index existing project directories (such as Unity `Assets/`) without moving, renaming, or modifying original files or `.meta` sidecars.
- **NAS Protection**: Automatically distinguishes local disks from NAS/SMB network shares with built-in delete protection.

### 2. Native Multi-Format Preview & Instant Search
- **70+ Formats Supported**:
  - **Images & Design**: `PNG`, `JPG`, `WEBP`, `AVIF`, `GIF`, `SVG`, `TGA`, `PSD`, `PSB`, `AI`, `AFDESIGN`, `AFPHOTO`, `EXR`, `HDR`, `HEIC`
  - **3D Models**: `GLB`, `GLTF`, `FBX`, `OBJ`, `PLY`, `STL`, `BLEND` (via local Blender)
  - **Audio & Video**: `WAV`, `FLAC`, `MP3`, `OGG`, `OPUS`, `AAC`, `MP4`, `MOV`, `WEBM`, `MKV`, `AVI` (with waveform visualization & on-demand transcoding)
  - **Docs, Tables & Code**: `PDF`, `MD`, `CSV`, `XLSX`, `JSON`, `YAML`, `TS`, `CS`, `PY`, and more
- **Quick Look & Layouts**: Switch grid/list/detail layouts, hit `Space` for instant Quick Look, or expand into full-window focus mode.
- **Structured & Color Search**: Combine full-text search with `type:`, `tag:`, `color:`, and `text:` queries, or click any dominant color swatch to find visually matching references.

<p align="center">
  <img src="./assets/gallery-images.webp" alt="AssetLattice Image Gallery and Color Palette Search" width="100%" />
</p>

### 3. Infinite Canvas, Markups & Timelines
- Arrange reference images, 3D models, audio waveforms, and Markdown notes on one infinite canvas.
- Connect ideas with semantic arrows, nested groups, brush annotations, and version timelines.

<p align="center">
  <img src="./assets/infinite-canvas.webp" alt="AssetLattice Infinite Canvas" width="100%" />
</p>

### 4. Built-in Local MCP Server & Headless CLI (`al`)
- **Off by default** with 4-tier permission isolation (`127.0.0.1` local bridge only).
- Connect **Claude Desktop**, **Cursor**, or **Gemini CLI** directly to your local library to search assets, inspect Unity/project references, batch-tag files, and create canvas boards.

```bash
al search knight --type model
```

<p align="center">
  <img src="./assets/mcp-settings.webp" alt="AssetLattice Built-in MCP Server Settings" width="100%" />
</p>

### 5. Audio Waveform Browsing & Floating Player
- Browse large SFX and BGM libraries with instant waveform cards, hover scrubbing, and a persistent floating player.

<p align="center">
  <img src="./assets/audio-waveform.webp" alt="AssetLattice Audio Waveform Browser" width="100%" />
</p>

## Platforms & Languages

- **Operating Systems**: macOS (Apple Silicon & Intel), Windows (x64), Linux (AppImage & `.deb`, x64 & ARM64)
- **Supported UI Languages (7)**: English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Русский

## Download & Licensing

- **30-Day Full Free Trial**: Download directly from [assetlattice.app/download](https://assetlattice.app/download/) — no account, no credit card, no feature limits.
- **One-Time Perpetual License**: No subscriptions, no cloud storage fees. One license activates up to **2 devices** across macOS, Windows, and Linux with unlimited self-service device transfers. See [Pricing](https://assetlattice.app/pricing/) for details.

## Feedback & Support

- **Bug Reports & Feature Requests**: Open an issue in this repository using the provided templates.
- **Documentation**: [assetlattice.app/docs](https://assetlattice.app/docs/)
- **Direct Email**: `support@assetlattice.app`
