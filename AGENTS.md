# Agent Code Navigation

This page indexes public, non-fork repositories by Steve Zhou ([@zxfccmm4](https://github.com/zxfccmm4)), making it easier for AI agents and developers to find code worth reading or reusing.

- Covers **38** public repositories, sorted by star count
- Check the `License` column before reusing code; repositories marked `Unspecified` do not grant an explicit open-source license by default
- Always preserve original `LICENSE` / `NOTICE` files and review third-party dependencies, assets, and service terms

## Legend

- `App`: Complete product architecture, module boundaries, and UI flows
- `Library`: Reusable APIs, UI components, and package structure
- `Tooling`: CLIs, installers, automation scripts, and external integrations
- `System`: Low-level parsing, protocol bridges, hardware access, and OS APIs

## Repositories

| Repo | Type | License | Lang | What to study | Description |
| --- | --- | --- | --- | --- | --- |
| [Obsidian-OpenCode-Knowledge](https://github.com/zxfccmm4/Obsidian-OpenCode-Knowledge) | `Tooling` | `MIT` | `Shell` | Agent instruction design, vault directory conventions, and macOS setup script structure | One-command local AI knowledge base template for Obsidian with OpenCode, Claude Code, and Codex. |
| [magpie-remote](https://github.com/zxfccmm4/magpie-remote) | `App` | `Unspecified` | `Swift` | SwiftUI dashboard architecture, provider / routing / quota views, and API client layering | Native iOS / iPadOS control center for the magpie LLM gateway. |
| [tamio](https://github.com/zxfccmm4/tamio) | `App` | `MIT` | `Swift` | Cross-platform terminal architecture, Ghostty wrapper, SFTP, and iCloud sync integration | Native iOS / iPadOS / macOS SSH client with a Ghostty terminal. |
| [CardAtlas](https://github.com/zxfccmm4/CardAtlas) | `App` | `GPL-3.0` | `Swift` | Large local catalog indexing, search filtering, and custom card rendering | iOS catalog of 13,194+ Apple Wallet card designs with Wallet skinning. |
| [QuickCover](https://github.com/zxfccmm4/QuickCover) | `App` | `Unspecified` | `Swift` | On-device Vision pipelines, sensitive-region detection, and local image processing | 100% on-device privacy redaction app for iOS with offline OCR and semantic detection. |
| [GrokBuild](https://github.com/zxfccmm4/GrokBuild) | `Tooling` | `Unspecified` | `Shell` | Interactive shell prompts and custom base_url / API key templating | Interactive installer and configuration templates for Grok Build. |
| [StevePinyin](https://github.com/zxfccmm4/StevePinyin) | `App` | `Unspecified` | `Swift` | Polyphonic character handling, T9 matching, and vCard / contact batch operations | Contacts pinyin, T9 dial index, and batch avatar toolkit for iOS. |
| [SteveCFDNS](https://github.com/zxfccmm4/SteveCFDNS) | `App` | `Unspecified` | `—` | Cloudflare API abstraction, DNS / SSL management views, and widget data flow | Native Cloudflare management client for iOS, iPadOS, and macOS. |
| [AntigravityManager](https://github.com/zxfccmm4/AntigravityManager) | `App` | `Unspecified` | `Rust` | Tauri v2 app layout, Keychain multi-account switching, and CLI interface design | Rust + Tauri multi-account quota cockpit with an agm CLI. |
| [Alma-AI-PopClip-plugin](https://github.com/zxfccmm4/Alma-AI-PopClip-plugin) | `Tooling` | `Unspecified` | `Shell` | PopClip extension entry points and text-to-LLM automation flow | macOS PopClip plugin that turns selected text into one-click AI actions. |
| [StevePinyinAvatar](https://github.com/zxfccmm4/StevePinyinAvatar) | `Tooling` | `Unspecified` | `JavaScript` | JavaScript batch image processing workflow | Avatar helper web tool related to StevePinyin. |
| [TailMesh](https://github.com/zxfccmm4/TailMesh) | `App` | `MIT` | `Swift` | Headscale API integration, route topology UI, ACL editing, and Keychain storage | Native Headscale control plane client for iOS, iPadOS, and macOS. |
| [GoogleVPSRoot](https://github.com/zxfccmm4/GoogleVPSRoot) | `Tooling` | `Unspecified` | `Shell` | Remote server bootstrap and shell automation patterns | Shell script collection for VPS setup and management. |
| [omo-setup](https://github.com/zxfccmm4/omo-setup) | `Tooling` | `MIT` | `JavaScript` | Cross-platform environment detection and non-interactive config generation | Cross-platform one-shot installer and configurator for OmO. |
| [stevefans-bar](https://github.com/zxfccmm4/stevefans-bar) | `Tooling` | `MIT` | `—` | 5x7 dot-matrix rendering and lightweight dashboard data updates | Pixel-art Metrix.Bar dashboard showing X follower counts and trends. |
| [OpenCodeWeChat](https://github.com/zxfccmm4/OpenCodeWeChat) | `Tooling` | `Unspecified` | `TypeScript` | Message-bot callback handling and local CLI agent orchestration | Bridge to control a local OpenCode agent from WeChat via ClawBot. |
| [WeChat-MultiOpen](https://github.com/zxfccmm4/WeChat-MultiOpen) | `Tooling` | `MIT` | `Shell` | Minimal macOS process launch shell scripting | Shell script for launching multiple macOS WeChat instances. |
| [agentdeck](https://github.com/zxfccmm4/agentdeck) | `App` | `Unspecified` | `Java` | Android dashboard layout and remote approval state handling | Android companion deck for live monitoring and remote approval of AI coding agents. |
| [ai-cli-setup](https://github.com/zxfccmm4/ai-cli-setup) | `Tooling` | `NOASSERTION` | `Shell` | Shared credential prompting and per-tool native config generation | One command to install and configure seven AI CLI agents. |
| [AssistantKit](https://github.com/zxfccmm4/AssistantKit) | `Library` | `NOASSERTION` | `Swift` | Multi-provider SSE streaming, MCP client design, tool calling, and reusable SwiftUI views | Standalone Swift 6 AI assistant engine and drop-in SwiftUI workspace. |
| [ClashZBoard](https://github.com/zxfccmm4/ClashZBoard) | `App` | `MIT` | `Swift` | Controller API abstraction, deep-link setup import, and adaptive tab layout | Native iOS / iPadOS control dashboard for Clash, Mihomo, and dae. |
| [claude-code-linux-installer](https://github.com/zxfccmm4/claude-code-linux-installer) | `Tooling` | `Unspecified` | `Shell` | Distribution checks and minimal install script design | One-click Claude Code installer for Linux with custom base URL support. |
| [Claudian-Studio](https://github.com/zxfccmm4/Claudian-Studio) | `Tooling` | `Unspecified` | `JavaScript` | Frontend project structure and UI scripting | JavaScript web studio experiment. |
| [deploy-codex](https://github.com/zxfccmm4/deploy-codex) | `Tooling` | `MIT` | `Shell` | Minimal server provisioning shell script | One-shot Codex CLI deployment script for Debian and Ubuntu. |
| [ghostty-catppuccin-setup](https://github.com/zxfccmm4/ghostty-catppuccin-setup) | `Tooling` | `MIT` | `Shell` | Dotfiles layout and shell / terminal config organization | Terminal setup pairing Ghostty, Starship, and Catppuccin with zsh / tmux. |
| [Haw](https://github.com/zxfccmm4/Haw) | `App` | `GPL-3.0` | `Swift` | AVFoundation range streaming, local CENC decryption, and chunked caching | Native iOS short-drama client with progressive CENC playback, danmaku, downloads, and casting. |
| [ICT](https://github.com/zxfccmm4/ICT) | `Tooling` | `Unspecified` | `HTML` | Static HTML structure and styling | Small HTML web page project. |
| [MicDock](https://github.com/zxfccmm4/MicDock) | `System` | `MIT` | `Swift` | AppKit status-item architecture, CoreAudio input switching, and real-time level metering | Native macOS menu bar microphone switcher with live metering and AppKit Liquid Glass UI. |
| [NearKey](https://github.com/zxfccmm4/NearKey) | `System` | `MIT` | `Rust` | Rust + objc2 AppKit integration and CoreBluetooth RSSI monitoring | Rust macOS menu bar utility that locks or unlocks your Mac based on BLE proximity. |
| [opencode-aios](https://github.com/zxfccmm4/opencode-aios) | `Tooling` | `MIT` | `Shell` | AGENTS.md rule design and verification-first workflow prompts | Engineering rule and workflow set for coding agents. |
| [pi-setup](https://github.com/zxfccmm4/pi-setup) | `Tooling` | `MIT` | `JavaScript` | Cross-platform JavaScript install scripts | Cross-platform installer and customizer for the Pi CLI. |
| [pic](https://github.com/zxfccmm4/pic) | `Tooling` | `Unspecified` | `—` | Asset organization and direct-link hosting conventions | Static image asset repository. |
| [Port-Hopping-Manager](https://github.com/zxfccmm4/Port-Hopping-Manager) | `Tooling` | `Unspecified` | `Shell` | Shell firewall / port rule automation | Shell script for managing port-hopping rules. |
| [proxmark3-studio](https://github.com/zxfccmm4/proxmark3-studio) | `System` | `Unspecified` | `Rust` | Native USB serial protocol implementation (PM3a/PM3b) and Rust-to-WebView UI bridging | CoilDesk: cross-platform pure-Rust desktop GUI for Proxmark3 Easy. |
| [StevePinyinAvatars](https://github.com/zxfccmm4/StevePinyinAvatars) | `Tooling` | `Unspecified` | `—` | Asset catalog organization | Avatar asset collection for StevePinyin. |
| [StudentReport](https://github.com/zxfccmm4/StudentReport) | `Tooling` | `Unspecified` | `JavaScript` | Client-side data formatting and report rendering | JavaScript student report generator. |
| [zmail](https://github.com/zxfccmm4/zmail) | `Tooling` | `MIT` | `TypeScript` | TypeScript project scaffolding | TypeScript mail-related web project. |
| [zmail01](https://github.com/zxfccmm4/zmail01) | `Tooling` | `MIT` | `TypeScript` | TypeScript project scaffolding | TypeScript mail-related web project (iteration 01). |
