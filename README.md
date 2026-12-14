<div align="center">

# Oryne · 发布与更新分发仓库

**AI Native Novel IDE** —— 本地优先、Agent 驱动的长篇小说创作桌面应用

为长篇小说作者打造的写作环境：章节编辑、AI 写作工作流、世界模型（人物 / 设定 / 时间线 / 伏笔）与跨章一致性检查，**全部数据保存在你自己的电脑上**。

[![下载最新版](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88-Releases-F97316?style=for-the-badge&logo=github)](https://github.com/JinMXu/Oryne-Releases/releases)

**Windows**（NSIS 安装包）· **macOS**（Apple Silicon DMG / 一键命令）· **Linux**（AppImage / deb）

</div>

---

## 📥 下载与安装

前往本仓库 [Releases 页面](https://github.com/JinMXu/Oryne-Releases/releases) 下载对应系统的安装包，或使用下方一键安装方式（本仓库同时作为应用内自动更新的 `latest.json` minisign 校验分发源）。

### Windows
- 下载 `*_x64-setup.exe` 双击安装即可。
- 若首次运行弹出 Windows SmartScreen 提示，点击 **「更多信息」→「仍要运行」**。

### macOS（Apple Silicon / M 系列）
> 由于开源项目暂未购买 Apple 开发者年度签名证书，**直接从浏览器下载 DMG 打开时**，系统会误报 **"已损坏，无法打开"**（这是 Gatekeeper 对带浏览器下载隔离标记的未签名应用的拦截，并非文件损坏或病毒）。

- **方式一（推荐 · 终端一键安装并直接打开，自动避开浏览器隔离标记）**：
  按 `⌘ + 空格` 搜索并打开「**终端（Terminal）**」，复制粘贴下方整行命令回车，即可自动下载最新版到「应用程序」并启动：
  ```bash
  URL=$(curl -fsSL https://github.com/JinMXu/Oryne-Releases/releases/latest/download/latest.json | plutil -extract platforms.darwin-aarch64.url raw -) && curl -fsSL "$URL" | tar -xz -C /Applications && xattr -cr /Applications/Oryne.app && open /Applications/Oryne.app
  ```
- **方式二（手动下载 DMG 后解除拦截）**：
  1. 在 Releases 下载 `*_aarch64.dmg`，双击后将 `Oryne` 拖入「应用程序（Applications）」；
  2. 打开「**终端（Terminal）**」，执行一次以下命令移除浏览器下载隔离标记，之后即可正常双击打开：
     ```bash
     xattr -cr /Applications/Oryne.app
     ```
  > 提示：新版 macOS 上「右键 → 打开」对未公证应用已失效，执行一次上述命令即可永久生效。

### Linux
- 下载 `.AppImage`（赋予可执行权限后运行）或 `.deb` 包安装。

---

## ✨ 核心特性（v0.4.0）

- 📝 **章节编辑器** —— 富文本编辑、自动保存（断电/强退不丢稿）、卷 / 章节树管理、选中文本 AI 局部改写与章节朗读
- 🤖 **AI 写作工作流** —— 开书方案 → 章节生成 → 审稿 → 修订 → 摘要 → 事实提取，分步进度可视、随时中止；开书方案与逐卷规划带**人工审批门**
- 💬 **多轮编剧助手与 `/` 快捷指令** —— 支持多轮编剧对话（自主查阅人物/设定/前文与长期记忆，写入正文或大纲前带**人工审批门**）；右侧采用精简「对话 / 工具 / 记录」三视图，支持输入 `/` 快捷调用各类工作流
- 🌍 **世界模型** —— 人物档案与当前状态、世界规则、势力、地点树、时间线、伏笔、长期记忆，写作时自动从正文提取并积累
- 🔍 **一致性检查** —— 设定 vs 正文跨章矛盾检测，支持快速检查与深度一致性检查（AI 主动工具查证）；弱模型漏报由确定性硬状态检查兜底
- ↩️ **修订历史与 Git 版本快照** —— AI 修改永远产生新 Revision 绝不覆盖正文；支持项目目录自动/手动 Git 快照与任意时点整本回滚
- 🔑 **多供应商模型路由（BYOK）** —— 内置 20+ 供应商模型目录，支持自定义 OpenAI 兼容端点；可按任务（写作 / 编剧助手 / 审稿 / 提取 / 一致性检查…）路由到不同模型
- ⬆️ **应用内更新与导出** —— Windows 支持静默安装，macOS / Linux 支持半自动更新；支持一键导出 Markdown / EPUB / DOCX，定时本地自动备份
