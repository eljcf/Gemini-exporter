<div align="center">

<img src="./docs/assets/logo.svg" alt="Gemini-exporter logo" width="72" height="72" />

# Gemini-exporter

**Full Google Gemini web chat backtrace · Markdown / JSON export · Context restoration**

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Available-2563EB?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/gemini-exporter/djeafpklmikmngppfngljfbnnndcbeai)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-4B5563)](#how-it-works)
[![Export Formats](https://img.shields.io/badge/Export-Markdown%20%7C%20JSON-3B82F6)](#key-capabilities)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981)](./LICENSE)

[简体中文](./README.md) | **English**

[Quick Start](#quick-start) · [Capabilities](#key-capabilities) · [How It Works](#how-it-works) · [Privacy & Scope](#privacy--scope)

</div>

---

## Quick Start

### Install from Chrome Web Store (Recommended)

Install [**Gemini-exporter** from the Chrome Web Store](https://chromewebstore.google.com/detail/gemini-exporter/djeafpklmikmngppfngljfbnnndcbeai) (or search `Gemini-exporter` in the store). Works on Chrome and Chromium-based desktop browsers (Edge, Arc, Brave).

### Usage

1. **Open a chat**: Visit [Google Gemini](https://gemini.google.com/) and open any conversation (refresh once if the tab was already open before installing).
2. **Start export**: Click the **Gemini-exporter** toolbar icon, choose `Markdown (.md)` or `JSON (.json)`, and click **`导出完整对话`** (Export full chat).
3. **Wait & download**: A bottom-right floating panel tracks auto-scroll progress (keep the tab open while it loads older turns); once complete, your browser downloads `Gemini_Chat_<timestamp>.md` or `.json` automatically.
4. **Restore context (optional)**: Click **`📋 复制启动 Prompt`** (Copy startup Prompt — briefly turns green `✅ 已复制成功！` once copied), paste it into a new Gemini chat, and upload your exported file to resume context.

<details>
<summary>Expand for Developer Mode install (load unpacked from source)</summary>

1. Clone the repository or download and unzip the source archive:

```bash
git clone https://github.com/eljcf/Gemini-exporter.git
```

2. Open `chrome://extensions/` and enable **Developer mode** in the top-right corner.
3. Click **Load unpacked** in the top-left corner and select the **`src/`** directory (`manifest.json` lives inside `src/`).
4. Pin the **Gemini-exporter** icon in your toolbar and open `gemini.google.com`.

</details>

---

## Key Capabilities

- **Auto-scroll full backtrace**: Automatically detects the main scrollable container and scrolls to top repeatedly to trigger lazy loading (up to 100 pages; stops cleanly after 2 consecutive unchanged heights).
- **Chronological role parsing & deduplication**: Orders `User` and `Gemini` turns via `Node.compareDocumentPosition` and deduplicates nested DOM nodes with a `role + first 30 chars + length` fingerprint.
- **UI noise cleaning**: Strips blank lines, standalone UI labels (`You said`, `您说`, `Edit`, `编辑`), `Show thinking` / `正在思考` placeholders, and inline `Show drafts` / `Regenerate` / `显示草稿` / `重新生成` strings.
- **Markdown & JSON export**: Exports clean timestamped `.md` archives (ready for Obsidian, Notion, and other note tools) or structured `.json` files directly in browser memory.
- **One-click context restoration**: Provides a built-in XML-structured startup prompt button in the floating panel so a new Gemini session can index your exported transcript and pick up where you left off.

---

## How It Works

<p align="center">
  <img src="./docs/assets/architecture_en.svg" alt="Gemini-exporter pipeline: Trigger Export -> Auto-Scroll Backtrace -> Parse, Clean & Dedupe -> Export & Restore" width="100%" />
</p>

<p align="center">
  <sub>Vanilla Chrome Manifest V3 extension · Zero third-party dependencies or build step · Runs 100% locally in browser memory</sub>
</p>

<details>
<summary>Expand for export format examples &amp; source layout</summary>

#### Markdown Output (`Gemini_Chat_<timestamp>.md`)

```markdown
# Gemini 对话存档

> 导出时间：2026/2/1 12:00:00

---

### 🙋 **User**

Your prompt text

---

### 🤖 **Gemini**

Gemini response text

---
```

#### JSON Schema (`Gemini_Chat_<timestamp>.json`)

```json
{
  "title": "Google Gemini",
  "export_time": "2026-02-01T04:00:00.000Z",
  "chat_history": [
    { "role": "User", "content": "Your prompt text" },
    { "role": "Gemini", "content": "Gemini response text" }
  ]
}
```

#### Source Layout (`src/`)

- [`src/manifest.json`](./src/manifest.json): Manifest V3 definition requesting `activeTab`, `https://gemini.google.com/*`, and a `document_idle` content script.
- [`src/popup.html`](./src/popup.html) & [`src/popup.js`](./src/popup.js): Format picker (Markdown / JSON) and export trigger popup.
- [`src/content.js`](./src/content.js): Floating progress panel, `scrollUp()` backtrace, `getChatData()` parsing & deduplication, local `Blob` download, and startup prompt copy button.

</details>

---

## Privacy & Scope

- **100% local execution**: All DOM parsing, text cleaning, and `Blob` file generation happen solely in browser memory — zero external servers, zero network requests, and zero telemetry; see [`PRIVACY.md`](./PRIVACY.md).
- **Minimal permissions**: `manifest.json` declares only `activeTab` and `https://gemini.google.com/*`, and export logic runs only when you explicitly trigger it.
- **Scope & known boundaries**: Desktop Chromium web (`gemini.google.com`) only; extracts plain text via `innerText` (images and file attachments are not exported); capped at 100 scroll-up cycles and relies on Gemini web DOM selectors; extension UI labels and built-in startup prompt are currently in Simplified Chinese (conversations in any language export normally).

---

## Contributing · Acknowledgements · License

- **Contributing**: If Gemini updates its web DOM selectors, please open an [Issue](https://github.com/eljcf/Gemini-exporter/issues) or submit a [Pull Request](https://github.com/eljcf/Gemini-exporter/pulls).
- **Acknowledgements**: Built with standard [Chrome Extensions Manifest V3](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3) and native Web APIs; thanks to everyone who reports edge cases and tests long-chat exports.
- **License**: [MIT License](./LICENSE) · Privacy Policy in [`PRIVACY.md`](./PRIVACY.md).
