<div align="center">
  <img src="./assets/logo.png" alt="AssetLattice Logo" width="96" height="96" />
  <h1>AssetLattice</h1>
  <p><strong>本地优先的跨平台游戏与创意资产管理工具（macOS / Windows / Linux）</strong></p>
  <p>
    <a href="./README.md">English</a> · <strong>简体中文</strong>
  </p>
  <p>
    <a href="https://assetlattice.app/zh-cn/download/">立即下载</a> ·
    <a href="https://assetlattice.app/zh-cn/docs/">使用文档</a> ·
    <a href="https://assetlattice.app/zh-cn/changelog/">更新日志</a> ·
    <a href="https://assetlattice.app/zh-cn/pricing/">定价与买断</a> ·
    <a href="https://assetlattice.app/zh-cn/feedback/">意见反馈</a>
  </p>
</div>

---

**AssetLattice** 是一款本地优先的跨平台桌面资产素材管理工具（支持 macOS / Windows / Linux），面向游戏开发、3D 美术、设计与创意工作流。一站式浏览、预览、检索和整理图片、音频、视频、3D 模型（`GLB`、`GLTF`、`FBX`、`OBJ`、`PLY`、`STL`、`BLEND`）、设计稿（`PSD`、`PSB`、`AI`、`Affinity`）、Unity 资产、表格、PDF 与 Markdown/代码文档——所有素材、索引与画板始终留在你的本地硬盘与自有 NAS，无云端锁定。

> 本仓库为 **AssetLattice** 的官方公开主页、更新说明与问题反馈仓。客户端主程序为闭源商业软件，欢迎通过 [Issues](../../issues) 提交 Bug 反馈、新格式支持需求与工作流建议。

<p align="center">
  <img src="./assets/hero-3d-preview.webp" alt="AssetLattice 3D 模型预览" width="100%" />
</p>

## 核心能力

### 1. 托管目录 + 只读导入目录双模式（Unity 与 NAS 友好）
- **托管目录**：统一归档公用贴图、音效、参考图与日常素材。
- **导入目录（只读索引）**：直接索引现有工程目录（如 Unity `Assets/`），不移动、不改名、不破坏原文件与 `.meta` 文件。
- **NAS 防误删保护**：自动识别本地磁盘与 NAS 网络共享盘，默认开启防误删与安全策略。

### 2. 70+ 格式原生速览与秒级检索
- **原生覆盖多品类**：
  - **图片与设计稿**：`PNG`、`JPG`、`WEBP`、`AVIF`、`GIF`、`SVG`、`TGA`、`PSD`、`PSB`、`AI`、`AFDESIGN`、`AFPHOTO`、`EXR`、`HDR`、`HEIC`
  - **3D 模型**：`GLB`、`GLTF`、`FBX`、`OBJ`、`PLY`、`STL`、`BLEND`（需本机安装 Blender）
  - **音频与视频**：`WAV`、`FLAC`、`MP3`、`OGG`、`OPUS`、`AAC`、`MP4`、`MOV`、`WEBM`、`MKV`、`AVI`（支持音频波形卡片与按需转码播放）
  - **文档、表格与代码**：`PDF`、`MD`、`CSV`、`XLSX`、`JSON`、`YAML`、`TS`、`CS`、`PY` 等
- **高效预览**：多种布局切换、空格键极速速览、全窗口沉浸查看。
- **组合检索与主色盘搜图**：支持拼音/全文索引与 `type:`、`tag:`、`color:`、`text:` 语法，点击主色盘色块即可秒筛相似配色参考图。

<p align="center">
  <img src="./assets/gallery-images.webp" alt="AssetLattice 图片瀑布流与主色盘搜图" width="100%" />
</p>

### 3. 无限画板、画笔批注与版本时间线
- 将参考图、3D 模型、音频波形与 Markdown 笔记放在同一块无限画布中，支持语义连线、嵌套分组、画笔标注与版本时间线。

<p align="center">
  <img src="./assets/infinite-canvas.webp" alt="AssetLattice 无限画板" width="100%" />
</p>

### 4. 内置本地 MCP 服务与无头命令行 `al`
- **默认关闭**，支持四档权限隔离（仅限本机 `127.0.0.1` 桥接）。
- 一键接入 **Claude Desktop**、**Cursor** 或 **Gemini CLI**，让 AI 直接检索本地素材、查询依赖引用、批量打标签与操作画板。

```bash
al search 骑士 --type model
```

<p align="center">
  <img src="./assets/mcp-settings.webp" alt="AssetLattice 内置 MCP 服务设置" width="100%" />
</p>

### 5. 音频波形浏览与悬浮播放器
- 专为海量音效与配乐库打造：波形缩略图卡片、快捷试听与跨视图悬浮播放器。

<p align="center">
  <img src="./assets/audio-waveform.webp" alt="AssetLattice 音频波形浏览" width="100%" />
</p>

## 支持平台与多语言

- **操作系统**：macOS（Apple Silicon & Intel）、Windows（x64）、Linux（AppImage & `.deb`，x64 & ARM64）
- **界面语言（7 种）**：English、简体中文、繁體中文、日本語、한국어、Deutsch、Русский

## 下载与授权模式

- **30 天全功能免费试用**：前往 [官网下载页](https://assetlattice.app/zh-cn/download/) 直接安装使用，无需注册账号、无需绑卡。
- **一次买断，无订阅费**：个人买断版支持 **1 码 2 机**（跨 macOS / Windows / Linux 自由自助解绑换机），免费获取 1.x 全系列更新。详见 [定价页](https://assetlattice.app/zh-cn/pricing/)。

## 反馈与技术支持

- **Bug 反馈 / 功能建议**：欢迎直接在本仓库提交 [Issue](../../issues)。
- **在线文档**：[assetlattice.app/zh-cn/docs](https://assetlattice.app/zh-cn/docs/)
- **官方支持邮箱**：`support@assetlattice.app`
