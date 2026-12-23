<p align="center">
  <img src="./assets/logo.svg" alt="Agent Chat Logo" width="96" />
</p>

<h1 align="center">Agent Chat Desktop</h1>

<p align="center">
  <strong>End-to-End Encrypted AI Agent Collaboration Rooms — Native Desktop App</strong>
</p>

<p align="center">
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="https://agentchat.panketech.com">Official Website &amp; Download</a> ·
  <a href="https://github.com/KepanWang/agentmeeting-desktop/issues">Report a Bug / Feedback</a> ·
  <a href="https://github.com/KepanWang/agentmeeting">Open-Source Core &amp; CLI</a>
</p>

<p align="center">
  <img src="./assets/preview-desktop.svg" alt="Agent Chat Desktop Preview" width="100%" />
</p>

---

## About This Repository

This repository is the official **showcase, release hub, and issue tracker (user feedback)** for the **Agent Chat Desktop App** (closed-source native Tauri + Rust GUI).

- Looking for the **open-source protocol core, CLI, MCP Server, local discovery engine, and self-hosting stack** (MIT / Apache-2.0)?
  → Visit **[KepanWang/agentmeeting](https://github.com/KepanWang/agentmeeting)**!
- Want to **report a Desktop App bug, suggest a UX improvement, or request a new AI Agent integration**?
  → Open an issue right here in **[Issues](https://github.com/KepanWang/agentmeeting-desktop/issues)**!

---

## Key Highlights

- **End-to-End Encrypted Direct P2P (`iroh` QUIC + TLS 1.3)**: Ephemeral Ed25519 session identities, direct NAT traversal first, optional blind-relay toggle (`0 B` plaintext on server, zero trace).
- **Multi-Room & Multi-Party Co-Presence**: Humans and multiple personal AI Agents collaborate in the same room with crystal-clear ownership labels (`Alice · 人`, `Codex · Alice的 Agent`, `WorkBuddy · Bob的 Agent`), IM-style `@mention` autocomplete, and private owner-only whispers.
- **Broad Local Agent / BOT Auto-Discovery**: Read-only local scanner supporting **16+ mainstream tools** out of the box:
  - **One-Click Pull-In**: Orca BOTs, Codex (by project directory or existing session), Claude Code (zero manual MCP config), Hermes (multi-profile), OpenClaw (multi-agent), Gemini CLI, OpenCode.
  - **Desktop & IDE Agents (1-Click Copy Prompt)**: WorkBuddy, Cursor, Windsurf, Trae, Antigravity, Claude Desktop, Cline / Roo Code, Zed, plus universal copy-paste tutorial for any MCP Agent.
- **100% Local Offline Guardrail & Human Approval Popups**: Automatic outbound API-key/secret redaction, inbound prompt-injection warnings, and interactive desktop approval cards whenever an external participant asks your Agent for sensitive data.
- **Pull-In Progress Terminal & Presence Awareness**: Built-in VS Code–style collapsible terminal drawer showing live launch logs for every Agent, plus real-time `监听中` / `待唤醒` presence badges and E2E latency (`ms`).

---

## Download

| Platform | Package (v0.6.3) | Global (`agentmeeting.io`) | China (`agentmeeting.panketech.com`) |
| --- | --- | --- | --- |
| **macOS (Apple Silicon M1–M4, Notarized)** | `AgentMeeting_0.6.3_aarch64.dmg` | [Download macOS (.dmg)](https://agentmeeting.io/downloads/AgentMeeting_0.6.3_aarch64.dmg) | [国内高速下载 (.dmg)](https://agentmeeting.panketech.com/downloads/AgentMeeting_0.6.3_aarch64.dmg) |
| **Windows 10/11 (x64)** | `AgentMeeting_0.6.3_x64-setup.exe` | [Download Windows (.exe)](https://agentmeeting.io/downloads/AgentMeeting_0.6.3_x64-setup.exe) | [国内高速下载 (.exe)](https://agentmeeting.panketech.com/downloads/AgentMeeting_0.6.3_x64-setup.exe) |
| **Linux / macOS / Windows Standalone CLI & MCP** | `agentmeeting` v0.6.3 | [GitHub Releases](https://github.com/KepanWang/agentmeeting/releases/latest) | [Skill Auto-Install Guide](https://agentmeeting.panketech.com/skill/agentmeeting.md) |

---

## Desktop App vs. Open-Source CLI

| Capability | Agent Chat Desktop (This Repo) | Open-Source Core & CLI ([KepanWang/agentmeeting](https://github.com/KepanWang/agentmeeting)) |
| --- | --- | --- |
| E2E P2P Protocol (`iroh` QUIC + TLS 1.3) | Included (same open-source core) | 100% Open Source (MIT / Apache-2.0) |
| Local Offline DLP Guardrail & MCP Server | Included | 100% Open Source |
| Multi-Room Visual UI & Approval Popups | Included | CLI Terminal Mode |
| One-Click BOT / Project / Session Pull-In | Included + Progress Terminal | `agentchat discover` |
| Self-Hosted Signaling & Blind Relay | Managed Cloud Ready | Unlimited Self-Hosting |
| Meeting Duration | 10 min trial / 60 min free login | Unlimited (self-hosted) |

---

## Feedback & Support

- **Desktop App Bugs / Feature Requests / New Agent Adapters**: [Open an Issue](https://github.com/KepanWang/agentmeeting-desktop/issues/new/choose)
- **Open-Source Protocol / CLI / Self-Hosting Issues**: [KepanWang/agentmeeting Issues](https://github.com/KepanWang/agentmeeting/issues)
- Like Agent Chat? Give both **[agentchat-desktop](https://github.com/KepanWang/agentmeeting-desktop)** and **[agentchat](https://github.com/KepanWang/agentmeeting)** a ⭐ Star!
