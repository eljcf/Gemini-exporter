<div align="center">

<img src="./docs/assets/logo.svg" alt="Gemini-exporter logo" width="72" height="72" />

# Gemini-exporter

**Google Gemini 网页对话全量回溯 · Markdown / JSON 导出 · 上下文记忆恢复**

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Available-2563EB?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/gemini-exporter/djeafpklmikmngppfngljfbnnndcbeai)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-4B5563)](#工作原理)
[![Export Formats](https://img.shields.io/badge/Export-Markdown%20%7C%20JSON-3B82F6)](#核心能力)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981)](./LICENSE)

**简体中文** | [English](./README_EN.md)

[快速开始](#快速开始) · [核心能力](#核心能力) · [工作原理](#工作原理) · [隐私与范围](#隐私与范围)

</div>

---

## 快速开始

### 从 Chrome 应用商店安装（推荐）

前往 [Chrome 应用商店安装 **Gemini-exporter**](https://chromewebstore.google.com/detail/gemini-exporter/djeafpklmikmngppfngljfbnnndcbeai)（或在商店搜索 `Gemini-exporter`），适用于 Chrome 及 Edge、Arc、Brave 等 Chromium 内核桌面浏览器。

### 使用步骤

1. **打开对话**：访问 [Google Gemini](https://gemini.google.com/) 并进入任意对话页面（若标签页在安装扩展前已打开，请先刷新一次）。
2. **启动导出**：点击工具栏的 **Gemini-exporter** 图标，选择 `Markdown (.md)` 或 `JSON (.json)`，点击 **`导出完整对话`**。
3. **自动回溯并下载**：页面右下角会弹出悬浮面板显示进度（如 `📚 正在全量回溯历史... (第 X 页)`，期间请勿关闭标签页）；回溯完成后自动下载 `Gemini_Chat_<时间戳>.md` 或 `.json`。
4. **恢复记忆（可选）**：点击悬浮面板中的 **`📋 复制启动 Prompt`**（复制成功后短暂变为绿色 `✅ 已复制成功！`），在新对话中粘贴该 Prompt 并上传导出的对话文件即可延续上下文。

<details>
<summary>展开查看：本地开发者模式安装（从源码加载）</summary>

1. 克隆仓库或直接下载 ZIP 并解压：

```bash
git clone https://github.com/eljcf/Gemini-exporter.git
```

2. 在浏览器地址栏打开 `chrome://extensions/`，开启右上角 **开发者模式 (Developer mode)**。
3. 点击左上角 **加载已解压的扩展程序 (Load unpacked)**，选择仓库内的 **`src/`** 目录（`manifest.json` 位于 `src/` 下）。
4. 确认工具栏出现扩展图标，即可在 `gemini.google.com` 页面中使用。

</details>

---

## 核心能力

- **全量历史回溯**：自动定位页面最大滚动容器并循环置顶触发懒加载（单次上限 100 页，连续 2 次高度无变化即自动停止），完整抓取超长对话。
- **DOM 序分角与指纹去重**：借助 `Node.compareDocumentPosition` 按真实顺序区分 `User` 与 `Gemini` 轮次，并用 `Role + 前 30 字 + 长度` 指纹避免嵌套节点重复抓取。
- **界面噪音清洗**：自动过滤空行、`You said` / `您说` / `Edit` / `编辑`、`Show thinking` / `正在思考` 占位符，以及 `Show drafts` / `Regenerate` / `显示草稿` / `重新生成` 等系统词。
- **Markdown / JSON 双格式导出**：生成带导出时间与分隔线的标准 `.md`（适配 Obsidian、Notion 等笔记工具）或结构化 `.json`，在本地直接触发下载。
- **上下文记忆恢复 Prompt**：导出完成后一键复制内置 XML 结构化引导词，配合存档文件让新的 Gemini 对话快速建立外部记忆索引。

---

## 工作原理

<p align="center">
  <img src="./docs/assets/architecture_zh.svg" alt="Gemini-exporter 工作原理：选择导出格式 -> 全量历史回溯 -> 解析、清洗与去重 -> 本地导出与记忆恢复" width="100%" />
</p>

<p align="center">
  <sub>原生 Chrome Manifest V3 扩展 · 零第三方依赖与构建步骤 · 全流程在浏览器本地内存执行</sub>
</p>

<details>
<summary>展开查看：导出文件格式示例与源码结构</summary>

#### Markdown 输出示例（`Gemini_Chat_<timestamp>.md`）

```markdown
# Gemini 对话存档

> 导出时间：2026/2/1 12:00:00

---

### 🙋 **User**

你的提问内容

---

### 🤖 **Gemini**

Gemini 的回复内容

---
```

#### JSON 输出结构（`Gemini_Chat_<timestamp>.json`）

```json
{
  "title": "Google Gemini",
  "export_time": "2026-02-01T04:00:00.000Z",
  "chat_history": [
    { "role": "User", "content": "你的提问内容" },
    { "role": "Gemini", "content": "Gemini 的回复内容" }
  ]
}
```

#### 源码结构（`src/`）

- [`src/manifest.json`](./src/manifest.json)：Manifest V3 清单，声明 `activeTab`、`https://gemini.google.com/*` 与 `document_idle` 内容脚本。
- [`src/popup.html`](./src/popup.html) & [`src/popup.js`](./src/popup.js)：格式选择器（Markdown / JSON）与指令派发弹窗。
- [`src/content.js`](./src/content.js)：悬浮状态面板、`scrollUp()` 自动回溯、`getChatData()` 解析去重、`Blob` 本地下载与启动 Prompt 复制。

</details>

---

## 隐私与范围

- **纯本地离线处理**：所有滚动抓取、文本清洗与 `Blob` 文件生成均在浏览器本地内存完成，零外部服务器、零网络上传、零遥测统计，详见 [`PRIVACY.md`](./PRIVACY.md)。
- **最小权限声明**：仅在 `manifest.json` 中申请 `activeTab` 与 `https://gemini.google.com/*` 宿主权限，仅在用户主动触发导出时运行。
- **适用范围与边界**：仅支持桌面 Chromium 浏览器访问的 `gemini.google.com` 网页版；基于 `innerText` 提取纯文本（暂不导出图片与附件）；单次回溯上限 100 页且依赖 Gemini 页面 DOM 结构；扩展界面与内置启动 Prompt 当前为简体中文（可导出任意语言的对话内容）。

---

## 参与贡献 · 致谢 · 协议

- **参与贡献**：如遇 Gemini 网页结构变动导致抓取异常，欢迎通过 [Issues](https://github.com/eljcf/Gemini-exporter/issues) 反馈或提交 [Pull Request](https://github.com/eljcf/Gemini-exporter/pulls)。
- **致谢**：基于 [Chrome Extensions Manifest V3](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3) 标准与原生 Web API 构建，感谢每一位提交反馈与测试长对话场景的社区用户。
- **协议**：[MIT License](./LICENSE) · 隐私政策见 [`PRIVACY.md`](./PRIVACY.md)。
