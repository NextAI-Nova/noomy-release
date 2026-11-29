<div align="center">

<img src="assets/logo.png" alt="Noomy" width="96" />

# Noomy

### 不止于对话。本地优先的 AI 桌面工作台，真正替你把活干完。

**看得见且可随时接管的内置浏览器 Agent、原生多引擎文件与 Diff 工作台、多 Agent 团队编排、模型自由与本地数据主权。**

<br />

**[下载最新版 (`v0.1.9`) →](https://github.com/NextAI-Nova/noomy-release/releases/latest)** &nbsp;·&nbsp;
**[历史版本列表](https://github.com/NextAI-Nova/noomy-release/releases)** &nbsp;·&nbsp;
**[安装指南（Mac / Win）](#首次安装与启动说明)** &nbsp;·&nbsp;
**[English](README.md)**

<br />

`本地优先` · `内置浏览器 Agent` · `模型自由` · `插件生态` · `macOS & Windows`

</div>

---

## 不是又一个聊天套壳工具

市面上大多数 AI 工具把复杂工作困在窄小的对话框里，或者把你的工作流锁死在单一模型和云端环境里。

**Noomy 为 AI Agent 打造了一整套独立、持久、可扩展的桌面工作空间**——将自主执行引擎与真实可控内置浏览器、多引擎代码/Diff/文档预览面板、交互式页面呈现、并行 Subagent 团队以及本地 Rust 持久化底座融为一体。

<table>
<tr>
<td width="50%" valign="top">

### 看得见的内置浏览器 Agent

Agent 可在内置浏览器中真实完成访问、点击、填表、滚动与排错，界面实时呈现 **鼠标操作气泡与流光接管边框**。

- 遇到登录、验证码或人工确认时 **一键接管 / 暂停**
- 默认 HTTPS 优先加载、元素批注追问（**Ask Noomy**）与实时 Console / Network 诊断
- 支持隔离浏览器配置（Profile）与本地浏览器会话导入

</td>
<td width="50%" valign="top">

### 原生多引擎工作台

告别在纯文本里翻找结果，直接在对话旁审阅、编辑和验证真实交付物。

- 虚拟化文件浏览器 + **Monaco 代码与 Diff 视图**
- **TipTap Markdown**、CSV 表格、Mermaid / SVG 图表与多媒体预览
- 对话内嵌 **实时 HTML 预览** 与交互式 **A2UI 界面**（表单、图表、卡片）
- 支持 **带行号引用文件片段** 直接回到对话追问

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Agent · Plan · Goal 与 Subagent 团队

按任务复杂度切换工作模式，突破单对话上下文限制。

- **Agent** 直接动手执行，**Plan** 先出方案再实施，**Goal** 锁定目标持续推进
- 复杂调研、编码与审查可拆分为 **并行 Subagent** 分工完成
- 支持 **定时任务**、跨会话 **本地记忆（Memory）** 与崩溃/重启恢复

</td>
<td width="50%" valign="top">

### 彻底的模型自由

永远不把工作流绑死在单一厂商身上。

- 接入 **OpenAI、Anthropic、Gemini、DeepSeek、Ollama、LM Studio** 及任意兼容协议与自建网关
- 同一任务内随时切换模型并调节 **思考强度（Effort）**
- 失败自动重试、请求级上下文统计与 **系统钥匙串（OS Keychain）** 凭证隔离

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 插件与 MCP 架构

不止给 Agent 加工具，还能扩展整个桌面交互本身。

- 支持 Tools、Skills、斜杠命令、**MCP Server**、工作台视图、**悬浮 Widget**、主题、语音及后台常驻服务
- 基于 `.piplug` 标准模块化分发，边界清晰且受权限控制

</td>
<td width="50%" valign="top">

### 本地优先的原生底座

极速启动、数百会话依然流畅，重要工程数据始终掌握在自己手里。

- 基于原生 **Rust Host Core** + 本地 **SQLite** 持久化
- 项目、会话记录、配置与日志全部默认保存在本机
- 敏感操作统一经过 **允许 / 询问 / 拒绝** 权限层管控

</td>
</tr>
</table>

---

## 下载 `v0.1.9`

> **当前版本：** [`v0.1.9`](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.1.9)（`0.1.x` Early Preview） · 支持 **macOS 15+** 与 **Windows 10+ (x64)**

| 平台 | 架构 | 安装包格式 | 直接下载 |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (`M1`–`M4` / `arm64`) | `.dmg` | [Noomy-0.1.9-arm64.dmg](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-0.1.9-arm64.dmg) |
| **macOS** | Intel (`x64`) | `.dmg` | [Noomy-0.1.9-x64.dmg](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-0.1.9-x64.dmg) |
| **Windows** | `x64` | 安装向导 `.exe` | [Noomy-Setup-0.1.9.exe](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-Setup-0.1.9.exe) |

> **只需要下载哪个文件？**
> 普通用户只需下载上方对应的 `.dmg`（macOS）或 `Noomy-Setup-<版本号>.exe`（Windows）。
> Releases 页面里的 `*-mac.zip`、`latest-mac.yml`、`*.blockmap` 与 `latest.yml` 为应用内自动更新器专用索引与增量文件，无需手动下载。

---

## 首次安装与启动说明

Noomy 目前处于 **Early Preview（`0.1.x`）** 阶段，现阶段安装包**尚未购买 Apple Developer ID 公证证书与 Windows 代码签名证书**（macOS 安装包使用本地 ad-hoc 完整性签名）。

因此首次打开时系统会弹出安全拦截提示，这属于未公证软件的正常现象。请务必仅从本仓库 [Releases 页面](https://github.com/NextAI-Nova/noomy-release/releases) 下载，并可核对发布页提供的 SHA-256 校验值。

### macOS（`macOS 15 Sequoia` 及以上版本）

1. 双击打开下载的 `.dmg` 镜像，将 **Noomy** 拖入 **「应用程序（Applications）」** 文件夹。
2. 从「应用程序」双击打开一次 **Noomy**，根据系统弹窗对应处理：

<details open>
<summary><strong>情况 A：提示“Apple 无法验证 Noomy 是否包含恶意软件”</strong></summary>

1. 点击弹窗上的 **「完成」**。
2. 打开 **系统设置 → 隐私与安全性**。
3. 向下滚动到「安全性」区域，找到 Noomy 提示并点击 **「仍要打开」**。
4. 使用指纹或开机密码确认后即可正常使用（仅需操作一次）。

</details>

<details open>
<summary><strong>情况 B：macOS 15+ 直接提示“Noomy 已损坏，无法打开”</strong></summary>

macOS 15 (Sequoia) 对浏览器下载的未公证应用默认附带 `com.apple.quarantine` 隔离属性，常常会直接误报为**“已损坏，无法打开”**，且「隐私与安全性」中可能不显示“仍要打开”。

**安装包本身完全正常并未损坏。** 打开终端执行下面这一行命令，仅解除 `Noomy.app` 自身的下载隔离标记：

```bash
xattr -cr /Applications/Noomy.app
```

执行完后重新从「应用程序」打开 **Noomy** 即可正常启动。

> 请**不要**全局关闭系统 Gatekeeper（例如不要运行 `spctl --master-disable`），上述命令仅对 Noomy 生效，不会降低 Mac 对其他软件的安全防护。

</details>

### Windows（`Windows 10 / 11 x64`）

1. 双击运行 `Noomy-Setup-<版本号>.exe`。
2. 如遇 **Windows SmartScreen** 提示“Windows 已保护你的电脑”，点击 **「更多信息」→「仍要运行」** 即可完成安装。

---

## `v0.1.9` 更新亮点

- **Luminous 全新视觉体系**：全面升级桌面主题与流体品牌视觉，重构带厂商图标与思考强度选择的模型选择器，新增退出长按确认 HUD 与可切换启动动画。
- **内置浏览器与 Agent 接管升级**：强化附件与重定向恢复，公网域名默认采用 HTTPS 优先加载，升级 Agent 实时操作光标气泡与边框流光接管体验。
- **原生多引擎文件工作台**：引入虚拟化资源管理器、Monaco 代码与 Diff 视图、TipTap Markdown、CSV 表格、Mermaid/SVG、多媒体预览及带行号引用回聊功能。
- **独立身份与钥匙串隔离**：完成 Noomy 品牌标识与双模式服务端点迁移，开发版与正式版 macOS Keychain 存储彻底隔离。

完整更新日志见 [`v0.1.9` 发布详情](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.1.9)。

---

## 关于本仓库

本公开仓库**仅用于托管 Noomy 官方编译安装包与自动更新源**，不包含应用源代码。所有安装包均在发布前完成校验，SHA-256 校验值可在每个版本的 Assets 列表中查看。

<div align="center">

**[立即下载 Noomy `v0.1.9` →](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.1.9)** &nbsp;·&nbsp; **[English](README.md)**

</div>
