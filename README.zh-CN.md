<div align="center">

<img src="assets/logo.png" alt="Noomy" width="96" />

# Noomy

### 为真正把事做完而生的本地优先 AI 桌面工作台。

**对话内原生生成交互式 A2UI 界面、看得见且可随时接管的内置浏览器 Agent、多引擎代码与文件工作台、并行 Subagent 团队、离线语音输入、远程 SSH 与彻底的模型自由——全部原生运行在你的电脑上。**

<br />

**[下载最新版 (`v0.1.9`) →](https://github.com/NextAI-Nova/noomy-release/releases/latest)** &nbsp;·&nbsp;
**[所有历史版本](https://github.com/NextAI-Nova/noomy-release/releases)** &nbsp;·&nbsp;
**[核心能力一览](#核心能力全景)** &nbsp;·&nbsp;
**[安装指南（Mac / Win）](#首次安装与启动说明)** &nbsp;·&nbsp;
**[English](README.md)**

<br />

`A2UI 生成式界面` · `内置浏览器 Agent` · `多引擎工作台` · `Agent / Plan / Goal` · `Subagent 团队` · `离线语音` · `远程 SSH` · `插件与 MCP 平台` · `324+ 模型生态`

</div>

---

## 为什么选择 Noomy？

大多数 AI 工具把真实工作困在窄小的纯文本聊天框里，让你在终端、编辑器、浏览器和网页仪表盘之间反复来回复制粘贴。

**Noomy 为 AI Agent 打造了一套完整的本地桌面工作环境。** Agent 不再只吐一大段 Markdown 文本，而是能直接在对话里渲染交互式图表、地图、表单和实时网页，在右侧多引擎工作台查看代码与 Git Diff，操作看得见且随时可接管的内置浏览器，拆分任务给多个并行 Subagent，通过 SSH 管理远程服务器，并把所有项目数据、凭证与记录牢牢留在本地。

---

## 核心能力全景

<table>
<tr>
<td width="50%" valign="top">

### A2UI 生成式界面、实时 HTML 与生图

不止返回纯文本，Agent 直接在对话中交付可交互的界面与可视化成果。

- **全量 A2UI 交互组件引擎**：支持 **12 种专业图表**（折线、面积、柱状、饼图、散点、热力图、迷你趋势、雷达、K 线、矩形树图、桑基图、仪表盘）、**MapLibre 交互式地图与路径规划**（`MapView`、`RouteMap`、`LocationCard`、`PlaceList`）、数据表/对比表/指标卡/时间线/日程，以及天气、股票、票据、活动卡和可回放动作的交互表单
- **内嵌实时 HTML 预览**：对话内直接预览网页交付物，支持展开全览与局部引用修改闭环
- **对话式 AI 生图与改图**：直接在工作流中生成和编辑图像资产

</td>
<td width="50%" valign="top">

### 看得见的内置浏览器 Agent

把浏览器直接装进工作台里——Agent 的每一步操作都透明可控。

- **实时操作可视化**：呈现 Agent 实时动作光标气泡与接管流光边框，浏览/点击/填表一目了然
- **一键接管与暂停**：遇到登录、二次验证、验证码或人工核对时，点一下立刻接管控制权
- **HTTPS 优先与深度调试**：页面元素批注追问（**Ask Noomy**）、响应式多端视口切换、多浏览器 Profile 隔离、本地浏览器 Cookie / LocalStorage 导入，以及实时 Console / Network 诊断面板

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 原生多引擎文件与 Diff 工作台

无需在十几个窗口之间切换，直接在对话旁审阅、对比和引用真实成果。

- **多引擎协同渲染**：虚拟化工作区文件树、**Monaco 代码与 Git Diff 对比**、**TipTap 富文本 Markdown**、CSV 表格、Mermaid / SVG 图表与音视频图片预览
- **精准行号引用追问**：划选文件代码行生成 **带行号引用芯片**，或对任意历史消息做 **分段批注**，精准回到对话继续修订
- **独立 Review 视图**：集中审阅每次任务产生的代码变更与保存产物

</td>
<td width="50%" valign="top">

### Agent · Plan · Goal 与 Subagent 团队

根据任务风险切换执行方式，突破单一对话窗口的上下文瓶颈。

- **三种受控执行契约**：**Agent** 直接动手执行；**Plan** 先只读调研生成不可变方案卡片、经你确认后再放开写入；**Goal** 锁定验收标准后由 Agent 自主规划推进
- **多 Agent 编排团队**：内置 5 个专业角色并支持自定义 Subagent，支持按角色指定模型、头像与最小权限工具集并行分工
- **队列插队与崩溃恢复**：任务运行中可继续排队追加指令，随时中断，重启应用后未完成上下文自动恢复

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 定时自动化、本地记忆与离线语音

把高频工作固化成自动流，随时随地用语音直接发起任务。

- **定时任务（Scheduled Tasks）**：支持按天、按周或自定义周期自动唤醒执行，完整保留每次运行记录与 Transcript
- **分层本地记忆（Memory）**：区分全局个人记忆与单项目隔离记忆，随时透明查看与编辑，不混淆项目事实
- **本地离线语音输入**：基于 `transcribe-cpp` 实现全离线语音转文字（支持 Apple Silicon Metal 加速），录音数据全程不出本机

</td>
<td width="50%" valign="top">

### 一键迁移、远程 SSH 与加密同步

无缝承接原有 AI 工具资产，本地与远端开发体验一致。

- **主流工具一键导入**：支持直接扫描导入 **Claude Code、Codex、OpenCode 与 Pi** 的本地会话记录、模型配置、Skills 和 MCP Servers
- **远程 SSH 工作区（RACP）**：直接挂载远端开发机或服务器目录，复用桌面端完整的浏览器、文件与 Agent 工作流
- **端到端加密配置同步**：通过加密 S3 Vault 在多台设备间同步偏好、Provider、Skills 与插件设置，私密对话与源码本身从不上传

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 324+ 模型目录与彻底的模型自由

模型只是可热插拔的执行引擎，而不是绑定你的牢笼。

- **内置 324+ 服务商/模型目录**：开箱支持 **OpenAI、Anthropic、Gemini、DeepSeek、Ollama、LM Studio** 及任意兼容协议与自建 API 网关
- **会话内实时调控**：同一对话随时切换模型并调节 **思考/推理强度（Effort）**，内置最高 10 次失败自动重试与精细化上下文用量统计

</td>
<td width="50%" valign="top">

### 全栈插件体系与 Rust 安全底座

从底层按高扩展、高安全、低延迟标准打造的桌面平台。

- **`.piplug` 全栈扩展平台**：不止扩展 Tool 与 Skill，还可新增命令、工作台视图、**悬浮 Widget**、全局快速启动器（`Option+Space`）、界面主题、MCP Server 与常驻后台服务，并支持本机受控 MCP 接入
- **Rust Host Core + 本地 SQLite**：数百会话依然秒级响应，**OS Keychain** 隔离保管密钥，敏感操作经过 **允许 / 询问 / 拒绝** 权限门控，支持 **Luminous** 双色主题与 **9 国界面语言**

</td>
</tr>
</table>

---

## 下载 `v0.1.9`

> **当前版本：** [`v0.1.9`](https://github.com/NextAI-Nova/noomy-release/releases/tag/v0.1.9)（`0.1.x` Early Preview） · 支持 **macOS 15+** 与 **Windows 10+ (x64)**

| 平台 | 芯片 / 架构 | 安装包格式 | 直接下载 |
| --- | --- | --- | --- |
| **macOS** | Apple Silicon (`M1`–`M4` / `arm64`) | `.dmg` | [Noomy-0.1.9-arm64.dmg](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-0.1.9-arm64.dmg) |
| **macOS** | Intel (`x64`) | `.dmg` | [Noomy-0.1.9-x64.dmg](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-0.1.9-x64.dmg) |
| **Windows** | `x64` | 安装向导 `.exe` | [Noomy-Setup-0.1.9.exe](https://github.com/NextAI-Nova/noomy-release/releases/download/v0.1.9/Noomy-Setup-0.1.9.exe) |

> **我需要下载哪一个？**
> 普通用户只需下载上方对应的 `.dmg`（macOS）或 `Noomy-Setup-<版本号>.exe`（Windows）。
> Releases 页面中的 `*-mac.zip`、`latest-mac.yml`、`*.blockmap` 与 `latest.yml` 仅用于应用内自动更新器，无需手动下载。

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
