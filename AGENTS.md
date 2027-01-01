# Agent Code Navigation

这是 Steve Zhou（[@zxfccmm4](https://github.com/zxfccmm4)）的公开非 Fork 仓库索引，方便 AI Agent 快速定位可参考、可复用的代码与文档。

- 共收录 **38** 个公开仓库，按 Star 数排序
- 使用前请先确认对应仓库的 `License` 列；标记为「未声明」的仓库默认保留作者版权
- 复用代码时请保留原始 `LICENSE` / `NOTICE`，并自行核对第三方依赖、资源素材与服务条款

## Legend

- `App`：完整产品架构、模块拆分与界面交互流程
- `Library`：可复用的 API、组件库与模块边界
- `Tooling`：CLI、安装脚本、自动化流程与外部集成
- `System`：底层解析、协议桥接、设备交互与系统 API 调用

## Repositories

| Repo | Type | License | Lang | What to study | Description |
| --- | --- | --- | --- | --- | --- |
| [Obsidian-OpenCode-Knowledge](https://github.com/zxfccmm4/Obsidian-OpenCode-Knowledge) | `Tooling` | `MIT` | `Shell` | AGENTS 文档约定、AI 知识库目录组织与一键安装脚本结构 | 🧠 AI 知识库一键部署模板 \| Obsidian + OpenCode 驱动的本地知识管理方案 |
| [magpie-remote](https://github.com/zxfccmm4/magpie-remote) | `App` | `未声明` | `Swift` | SwiftUI 控制中心架构、Provider / 路由 / 配额页面拆分与 API 客户端封装 | 为 yetone/magpie 打造的原生 iOS / iPadOS 控制中心：管理 Provider、路由、用量、会话与插件。SwiftUI · Liquid Glas… |
| [tamio](https://github.com/zxfccmm4/tamio) | `App` | `MIT` | `Swift` | 跨端 SSH 客户端架构、Ghostty 终端封装、SFTP 与 iCloud 同步集成 | Native iOS/iPadOS & macOS SSH client with Ghostty terminal, live telemetry charts, SF… |
| [CardAtlas](https://github.com/zxfccmm4/CardAtlas) | `App` | `GPL-3.0` | `Swift` | 本地大规模卡面目录索引、搜索过滤与 Wallet 卡面预览渲染 | Native SwiftUI iOS catalog for 13,194 Apple Wallet card designs with built-in Wallet … |
| [QuickCover](https://github.com/zxfccmm4/QuickCover) | `App` | `未声明` | `Swift` | 端侧 Vision 图像识别、敏感区域打码与离线图片处理流程 | QuickCover (秒遮) — On-device iOS 26+ privacy redaction app with Liquid Glass UI, Apple… |
| [GrokBuild](https://github.com/zxfccmm4/GrokBuild) | `Tooling` | `未声明` | `Shell` | 交互式安装脚本与自定义 base_url / api_key 配置模板 | Grok Build 配置模板与交互式安装脚本（base_url / api_key 由用户自定义） |
| [StevePinyin](https://github.com/zxfccmm4/StevePinyin) | `App` | `未声明` | `Swift` | 中文多音字拼音索引、T9 匹配与联系人 vCard 批量处理 | iOS 联系人拼音与头像工具箱：多音字注音、T9 拨号索引、重复联系人检测、头像批量导入，支持 vCard 与中国黄页导入（SwiftUI） |
| [SteveCFDNS](https://github.com/zxfccmm4/SteveCFDNS) | `App` | `未声明` | `—` | Cloudflare API 封装、DNS / SSL / 规则管理界面与小组件数据流 | 原生 iOS / iPadOS Cloudflare 管理客户端（IPA 分发仓库：DNS、SSL/TLS、规则、流量分析、小组件、Apple 智能助手） |
| [AntigravityManager](https://github.com/zxfccmm4/AntigravityManager) | `App` | `未声明` | `Rust` | Rust + Tauri v2 桌面架构、Keychain 多账号切换与 CLI 参数设计 | Cross-platform Rust + Tauri v2 multi-account quota cockpit, slotted Keychain 4-host h… |
| [Alma-AI-PopClip-plugin](https://github.com/zxfccmm4/Alma-AI-PopClip-plugin) | `Tooling` | `未声明` | `Shell` | macOS PopClip 扩展机制与选中文本到 AI 动作的自动化 | — |
| [StevePinyinAvatar](https://github.com/zxfccmm4/StevePinyinAvatar) | `Tooling` | `未声明` | `JavaScript` | 自动化流程、脚本参数设计与环境检查 | — |
| [TailMesh](https://github.com/zxfccmm4/TailMesh) | `App` | `MIT` | `Swift` | Headscale API 客户端、路由拓扑可视化与 Keychain 凭据管理 | Native iOS 26 / iPadOS 26 / macOS 26 Headscale control plane console with live route … |
| [GoogleVPSRoot](https://github.com/zxfccmm4/GoogleVPSRoot) | `Tooling` | `未声明` | `Shell` | 自动化流程、脚本参数设计与环境检查 | — |
| [omo-setup](https://github.com/zxfccmm4/omo-setup) | `Tooling` | `MIT` | `JavaScript` | 跨平台一键安装与环境配置脚本 | One-shot cross-platform installer + configurator for OmO (OmO Native) |
| [stevefans-bar](https://github.com/zxfccmm4/stevefans-bar) | `Tooling` | `MIT` | `—` | 自动化流程、脚本参数设计与环境检查 | Pixel-art Metrix.Bar dashboard for X follower counts: 5x7 dot-matrix readout, multi-a… |
| [OpenCodeWeChat](https://github.com/zxfccmm4/OpenCodeWeChat) | `Tooling` | `未声明` | `TypeScript` | 微信 ClawBot 消息桥接与本机 OpenCode 远程调用流程 | 用微信 ClawBot 管理本机 OpenCode：手机指挥，无缝调用模型与 OMO 插件 |
| [WeChat-MultiOpen](https://github.com/zxfccmm4/WeChat-MultiOpen) | `Tooling` | `MIT` | `Shell` | 自动化流程、脚本参数设计与环境检查 | WeChat-MultiOpen |
| [agentdeck](https://github.com/zxfccmm4/agentdeck) | `App` | `未声明` | `Java` | 安卓端实时桌面监控展示与远程审批交互 | AgentDeck — 把安卓手机/平板当作 AI Coding Agent 实时桌面监控与远程审批屏 |
| [ai-cli-setup](https://github.com/zxfccmm4/ai-cli-setup) | `Tooling` | `NOASSERTION` | `Shell` | 多 AI CLI 的统一安装、凭据一次收集与原生配置生成脚本 | 🧩 一条命令装好并统一配置 7 个 AI CLI Agent：Pi / OmO / OMP / Claude Code / Codex / Grok Build / Op… |
| [AssistantKit](https://github.com/zxfccmm4/AssistantKit) | `Library` | `NOASSERTION` | `Swift` | 零耦合 Swift 6 AI 助手引擎、SSE 流式解析、MCP 客户端与可嵌入 SwiftUI 工作区 | Standalone Swift 6 AI Assistant engine & drop-in SwiftUI workspace for macOS 14+ and … |
| [ClashZBoard](https://github.com/zxfccmm4/ClashZBoard) | `App` | `MIT` | `Swift` | Swift 6 代理控制面板、Clash / Mihomo / dae 控制 API 接入与深链配置 | Native iOS & iPadOS 26+ control dashboard for Clash / Mihomo and dae with Liquid Glas… |
| [claude-code-linux-installer](https://github.com/zxfccmm4/claude-code-linux-installer) | `Tooling` | `未声明` | `Shell` | 自动化流程、脚本参数设计与环境检查 | Claude Code Linux one-click installer with custom Base URL and API token support |
| [Claudian-Studio](https://github.com/zxfccmm4/Claudian-Studio) | `Tooling` | `未声明` | `JavaScript` | 自动化流程、脚本参数设计与环境检查 | — |
| [deploy-codex](https://github.com/zxfccmm4/deploy-codex) | `Tooling` | `MIT` | `Shell` | 自动化流程、脚本参数设计与环境检查 | Codex CLI one-shot deploy script for Debian 12 / Ubuntu |
| [ghostty-catppuccin-setup](https://github.com/zxfccmm4/ghostty-catppuccin-setup) | `Tooling` | `MIT` | `Shell` | Ghostty + Starship + tmux / zsh 终端环境配置组织 | macOS 终端美化方案 · Ghostty + Starship + zsh + Catppuccin Mocha (tmux/atuin/yazi/btop/lazy… |
| [Haw](https://github.com/zxfccmm4/Haw) | `System` | `GPL-3.0` | `Swift` | AVFoundation 渐进下载播放、CENC 解密、弹幕渲染与本地缓存 | Native iOS short-drama client with Liquid Glass UI, progressive CENC playback, danmak… |
| [ICT](https://github.com/zxfccmm4/ICT) | `Tooling` | `未声明` | `HTML` | 自动化流程、脚本参数设计与环境检查 | — |
| [MicDock](https://github.com/zxfccmm4/MicDock) | `System` | `MIT` | `Swift` | macOS AppKit 菜单栏应用、CoreAudio 输入设备切换与实时电平表 | Native macOS 26 / 27 menu bar microphone switcher with pure AppKit, Liquid Glass UI, … |
| [NearKey](https://github.com/zxfccmm4/NearKey) | `System` | `MIT` | `Rust` | Rust + objc2 AppKit 菜单栏工具与 CoreBluetooth 信号强度距离判断 | Native macOS 26 (Tahoe) BLE proximity lock & optional auto-unlock menu bar utility bu… |
| [opencode-aios](https://github.com/zxfccmm4/opencode-aios) | `Tooling` | `MIT` | `Shell` | 面向 Coding Agent 的 AGENTS.md 工程规则与验收约定 | An AI engineering operating system for coding agents — verified outcomes over code |
| [pi-setup](https://github.com/zxfccmm4/pi-setup) | `Tooling` | `MIT` | `JavaScript` | Pi CLI 的跨平台安装与自定义脚本 | 一键安装并配置 Pi (https://pi.dev) 的跨平台脚本 —— install + customize Pi from one command |
| [pic](https://github.com/zxfccmm4/pic) | `Tooling` | `未声明` | `—` | 自动化流程、脚本参数设计与环境检查 | — |
| [Port-Hopping-Manager](https://github.com/zxfccmm4/Port-Hopping-Manager) | `Tooling` | `未声明` | `Shell` | 自动化流程、脚本参数设计与环境检查 | — |
| [proxmark3-studio](https://github.com/zxfccmm4/proxmark3-studio) | `System` | `未声明` | `Rust` | 纯 Rust USB 串口协议（PM3a/PM3b）、RFID 解调与跨平台原生界面桥接 | CoilDesk — Cross-platform pure-Rust native desktop GUI for Proxmark3 Easy (macOS / Li… |
| [StevePinyinAvatars](https://github.com/zxfccmm4/StevePinyinAvatars) | `Tooling` | `未声明` | `—` | 自动化流程、脚本参数设计与环境检查 | — |
| [StudentReport](https://github.com/zxfccmm4/StudentReport) | `Tooling` | `未声明` | `JavaScript` | 自动化流程、脚本参数设计与环境检查 | — |
| [zmail](https://github.com/zxfccmm4/zmail) | `Tooling` | `MIT` | `TypeScript` | 自动化流程、脚本参数设计与环境检查 | — |
| [zmail01](https://github.com/zxfccmm4/zmail01) | `Tooling` | `MIT` | `TypeScript` | 自动化流程、脚本参数设计与环境检查 | — |
