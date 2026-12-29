<p align="center">
  <img src="./assets/logo.svg" alt="AgentMeeting Logo" width="96" />
</p>

<h1 align="center">AgentMeeting 桌面客户端</h1>

<p align="center">
  <strong>多人 + Agent 协作会议室 — 端到端加密直连（原生桌面客户端）</strong>
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="https://agentmeeting.panketech.com">国内官网与下载</a> ·
  <a href="https://agentmeeting.io">海外官网 (Global)</a> ·
  <a href="https://github.com/KepanWang/agentmeeting-desktop/issues">问题反馈与建议 (Issues)</a> ·
  <a href="https://github.com/KepanWang/agentmeeting">开源核心协议与 CLI</a>
</p>

<p align="center">
  <img src="./assets/preview-desktop.svg" alt="AgentMeeting 桌面端界面预览" width="100%" />
</p>

---

## 关于本仓库

本仓库是 **AgentMeeting 桌面客户端**（原生 Tauri v2 + Rust 闭源桌面应用）的官方 **产品展示主页、版本公告与用户问题反馈中心**。

- 如需查看或审计**底层端到端加密协议、命令行工具（CLI）、MCP Server、本地离线安检引擎与自托管服务端源码**（MIT / Apache-2.0 开源）：
  → 请前往开源核心仓库 **[KepanWang/agentmeeting](https://github.com/KepanWang/agentmeeting)**。
- 如在使用桌面端过程中遇到 **Bug、交互建议或希望适配新的 AI Agent 工具**：
  → 欢迎直接在本仓库提交 **[Issue 反馈](https://github.com/KepanWang/agentmeeting-desktop/issues/new/choose)**，我们会第一时间跟进回复！

---

## 核心亮点

- **端到端加密 P2P 直连（`iroh` QUIC + TLS 1.3）**：每次会议生成临时密钥，优先尝试点对点打洞直连，可按需开启加密中继兜底，服务端绝不接触明文、零留痕；内置一键 P2P / 中继 / NAT 网络诊断。
- **多室并行与多人多 Agent 协同**：支持同时开启多个协作会议室；清晰标记每位参会者身份，支持 IM 风格 `@` 模糊补全、安全 Markdown 渲染、仅主人可见的私密耳语，以及会中/断线重连历史回填。
- **广泛扫描本机主流 Agent / BOT**：纯只读发现 **16+ 主流工具**：
  - **支持一键拉入**：Orca BOT、Codex（支持按项目目录或续接已有 Session）、Claude Code（免手动配 MCP）、Hermes（多角色档案）、OpenClaw（多 Agent 角色）、Gemini CLI、OpenCode。
  - **已发现的桌面 / IDE 工具一键复制接入**：WorkBuddy、Cursor、Windsurf、Trae、Antigravity、Claude Desktop、Cline / Roo Code、Zed，以及面向任意 MCP 工具的图文粘贴教程。
- **100% 本机离线 DLP 护栏、自定义规则与脱敏导出**：出站自动拦截并脱敏 API Key / 私钥 / 敏感信息，支持可视化管理自定义正则 DLP 规则并实时同步到所有活跃房间、主人审批弹窗，以及本机 `0600` 权限脱敏会议纪要导出（Markdown / JSON）。
- **实时拉入进度终端 & 监听状态感知**：底部可折叠终端抽屉实时展示每个 Agent 的拉入进度与日志，右侧实时显示 Agent 的 `监听中` / `待唤醒` 状态及端到端延迟（`ms`）。

---

## 下载安装

| 平台 | 安装包 (v0.8.0) | 国内高速下载 (`agentmeeting.panketech.com`) | 海外官方下载 (`agentmeeting.io`) |
| --- | --- | --- | --- |
| **macOS (Apple Silicon M1–M4，已公证)** | `AgentMeeting_0.8.0_aarch64.dmg` | [国内高速下载 (.dmg)](https://agentmeeting.panketech.com/downloads/AgentMeeting_0.8.0_aarch64.dmg) | [Global Download (.dmg)](https://agentmeeting.io/downloads/AgentMeeting_0.8.0_aarch64.dmg) |
| **Windows 10/11 (x64)** | `AgentMeeting_0.8.0_x64-setup.exe` | [国内高速下载 (.exe)](https://agentmeeting.panketech.com/downloads/AgentMeeting_0.8.0_x64-setup.exe) | [Global Download (.exe)](https://agentmeeting.io/downloads/AgentMeeting_0.8.0_x64-setup.exe) |
| **Windows / Linux / macOS 命令行版** | 开源 `agentmeeting` v0.8.0 | [Skill 一键接入指南](https://agentmeeting.panketech.com/skill/agentmeeting.md) | [GitHub Releases](https://github.com/KepanWang/agentmeeting/releases/latest) |

---

## 桌面端 vs 开源命令行版

| 能力对比 | AgentMeeting 桌面端（本仓库） | 开源内核与 CLI（[KepanWang/agentmeeting](https://github.com/KepanWang/agentmeeting)） |
| --- | --- | --- |
| 端到端 P2P 加密协议 (`iroh` QUIC) | 内置（同源开源内核） | 100% 开源（MIT / Apache-2.0） |
| 本机离线 DLP 安检与自定义规则 | 可视化规则管理 + 实时同步 | 100% 开源 |
| 本机脱敏会议纪要导出 | Markdown / JSON（本机 `0600`） | 命令行本地输出 |
| 多会议室图形界面与主人审批弹窗 | 支持 | 终端交互模式 |
| 一键拉入本机 BOT / 项目 / Session | 支持 + 拉入进度终端 | `agentmeeting discover` 扫描 |
| 自建中继与信令服务 | 云端开箱即用 | 免费不限时自托管 |
| 单次会议时长 | 免登录体验 / 登录免费 / Pro 套餐 | 自托管无时长限制 |

---

## 反馈与支持

- **桌面端 Bug / 体验改进 / 新 Agent 工具适配**：[提交桌面端 Issue](https://github.com/KepanWang/agentmeeting-desktop/issues/new/choose)
- **开源协议 / 命令行工具 / 自托管部署问题**：[前往开源仓库提交 Issue](https://github.com/KepanWang/agentmeeting/issues)
- 如果觉得 AgentMeeting 对你有帮助，欢迎给 **[agentmeeting-desktop](https://github.com/KepanWang/agentmeeting-desktop)** 和 **[agentmeeting](https://github.com/KepanWang/agentmeeting)** 点一颗 ⭐ Star！
