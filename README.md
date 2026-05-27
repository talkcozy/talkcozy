<h1 align="center">TalkCozy</h1>

<p align="center">
  macOS / Windows / Linux 桌面 AI 助手，微信风格聊天界面，封装 Claude Code CLI
</p>

<p align="center">
  <a href="#下载安装">下载</a> · <a href="#功能特性">功能</a> · <a href="#使用说明">使用</a> · <a href="#更新日志">更新日志</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey" alt="Platform">
  <img src="https://img.shields.io/badge/Tauri-2.x-blue" alt="Tauri">
  <img src="https://img.shields.io/badge/Claude%20Code-CLI-9B59B6" alt="Claude Code">
  <a href="https://github.com/talkcozy/talkcozy/releases"><img src="https://img.shields.io/github/v/release/talkcozy/talkcozy?include_prereleases" alt="Release"></a>
</p>

---

## 功能特性

- **会话管理** — 多项目并行，支持置顶、归档、工作流状态标记
- **实时流式对话** — 代码高亮（Shiki）、Mermaid 图表、Unified Diff 渲染
- **多 Provider** — Anthropic / OpenAI / Google AI，API Key 安全存储于系统密钥链
- **环境配置 Profile** — 命名配置组（API Key、Base URL、模型），会话级快速切换
- **文件树浏览** — 实时变更检测，文件内容预览（图片、Markdown、代码）
- **Agent 任务面板** — 工具调用追踪，消息关联历史浏览
- **Skills 系统** — SKILL.md 格式，全局 + 项目级两层加载
- **分组管理** — 对话分组，拖拽排序，右键菜单快速转移
- **临时对话** — 无需绑定项目目录，即开即聊
- **Web 预览** — 自动检测 Dev Server 端口，内嵌 iframe 预览
- **原生通知** — 窗口失焦时推送系统通知
- **深色/浅色主题** — 跟随系统或手动切换，微信风格配色

## 下载安装

从 [Releases](https://github.com/talkcozy/talkcozy/releases) 页面下载对应平台的安装包。

### macOS (Apple Silicon)

1. 下载 `TalkCozy_0.1.0_aarch64.dmg`
2. 双击打开，将 TalkCozy 拖入 Applications 文件夹
3. 首次打开可能需要在「系统设置 → 隐私与安全性」中允许运行

### Windows

1. 下载 `TalkCozy_0.1.0_x64-setup.exe`
2. 双击运行安装程序，按向导完成安装

### Linux

1. 下载 `TalkCozy_0.1.0_amd64.AppImage`
2. `chmod +x TalkCozy-*.AppImage && ./TalkCozy-*.AppImage`

### 前置要求

- **Claude Code CLI** — 必须已安装并在 PATH 中
  ```bash
  npm install -g @anthropic-ai/claude-code
  ```
- **API Key** — Anthropic / OpenAI / Google AI 任一即可

## 使用说明

### 首次启动

1. 打开 TalkCozy，首次会检测 Claude CLI 是否已安装
2. 进入「设置」添加你的 API Key（存储在系统密钥链，安全加密）
3. 点击 `+` 创建新项目或临时对话，开始使用

### 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Cmd/Ctrl + N` | 新建项目 |
| `Cmd/Ctrl + ,` | 打开设置 |
| `Cmd/Ctrl + F` | 搜索对话 |
| `Cmd/Ctrl + B` | 切换右侧面板 |
| `Esc` | 关闭搜索/设置 |

### 斜杠命令

在输入框中输入 `/` 触发命令菜单：

- `/clear` — 清空当前对话
- `/model` — 切换模型
- `/help` — 查看帮助

### @文件提及

输入 `@` 可搜索并引用项目中的文件，AI 会自动读取文件内容作为上下文。

### 分组管理

- 右键左侧栏空白处 → 新建分组
- 拖拽对话头像到分组标签即可归类
- 右键对话 → 转移至分组

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)

## 反馈与支持

- GitHub Issues: [提交问题](https://github.com/talkcozy/talkcozy/issues)

## 许可证

[MIT License](LICENSE)
