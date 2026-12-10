# Jacob Mod Manager Community

[English](#english) · [简体中文](#简体中文)

## English

Jacob Mod Manager (formerly Mac Mod Manager) is a native macOS tool for importing, analyzing, converting,
organizing, installing, and safely removing compatible game Mods. The released
game modules are **Resident Evil 4**, **Resident Evil 2**, **Resident Evil 3**, and **Resident Evil Village** for macOS.

This repository is the public home for Community Edition downloads, release
notes, known issues, the support roadmap, and issue reports. It does **not**
contain CAPCOM game files, official artwork, third-party Mods, license-server
code, or the proprietary application source.

### Current release

- **0.4.0** adds Resident Evil Village (RE8), a 3DM Mod browser in Toolbox, and expanded RE4 / RE3 / RE2 compatibility. See [CHANGELOG.md](CHANGELOG.md) for details and examples; the full newly supported Mod list is on the [compatibility catalog](https://jacobmodmanager.app/en/compatibility/).
- RE2 and RE3 currently support PC non-RT Mods only; RT-version Mods are not supported yet.
- If an older import remains incompatible after updating, try re-importing the original Mod archive to apply the latest conversion rules.
- Download it from [jacobmodmanager.app](https://jacobmodmanager.app/en/) or the matching GitHub Release.
- The distributed application now uses the Jacob Mod Manager name; existing licenses continue to use the supported migration path.
- The DMG is Developer ID signed, Apple notarized, and stapled.
- Verify the DMG against the SHA-256 published in both release channels.

Community Edition supports every game module that has been officially released,
but allows one imported top-level Mod package per game at a time. Optional
components inside that package remain part of the same Mod. Paid licenses unlock
batch import and full multi-Mod management for the licensed game scope.

### Get help

- **New user guide & tutorials**: visit the [official Help Center](https://jacobmodmanager.app/en/help/) for step-by-step illustrated guides, GIF walkthroughs, and video tutorials (first-time game linking, importing/enabling Mods, Mod Presets, compatibility sharing, and save conversion).
- General software bug: use the **Software bug** issue form.
- A Mod cannot be imported, converted, or installed: use the **Mod compatibility**
  issue form.
- License, payment, refund, privacy, or a report containing personal data:
  email [support@jacobmodmanager.app](mailto:support@jacobmodmanager.app) instead of
  opening a public issue.
- Security vulnerability: follow [SECURITY.md](SECURITY.md).

Never upload game files, complete Mods, license keys, payment records, diagnostic
archives, or screenshots containing personal paths to a public issue.

### Repository status

Community Edition is free to use, but this repository is not currently an
open-source release of the application. No source-code license is granted merely
because the repository is public. See [NOTICE.md](NOTICE.md).

## 简体中文

Jacob Mod Manager（原名 Mac Mod Manager）是一款原生 macOS Mod 管理工具，用于导入、分析、转换、整理、
安装和安全移除兼容的游戏 Mod。目前已发布 macOS 版
**《生化危机 4》**、**《生化危机 2》**、**《生化危机 3》**与**《生化危机 村庄》**游戏模块。

本仓库是社区版下载、更新日志、已知问题、支持路线图和问题反馈的公开入口。
仓库不会包含 CAPCOM 游戏文件、官方素材、第三方 Mod、许可证服务代码或软件
商业源码。

### 当前版本

- **0.4.0** 新增《生化危机 村庄》（RE8）、工具箱 3DM Mod 浏览，并扩展 RE4 / RE3 / RE2 兼容。完整内容见 [CHANGELOG.md](CHANGELOG.md)；新增 Mod 明细见[官网兼容列表](https://jacobmodmanager.app/zh/compatibility/)。
- RE2 与 RE3 目前仅支持 PC 非 RT 版 Mod，RT 版暂不支持。
- 更新后若旧 Mod 仍显示不兼容，可尝试重新导入原始 Mod 包，按新规则转换。
- 请从 [jacobmodmanager.app](https://jacobmodmanager.app/zh/) 或对应的 GitHub Release 下载。
- 发布应用现使用 Jacob Mod Manager 名称；已有许可证继续使用受支持的迁移路径。
- DMG 已通过 Developer ID 签名、Apple 公证并装订公证票据。
- 请使用 GitHub Release 与官网下载页同时公布的 SHA-256 校验 DMG。

社区版支持所有已经正式发布的游戏模块，但每款游戏同一时间只允许使用一个已
导入的顶层 Mod 包；该包中的可选组件仍视为同一个 Mod。收费许可证会按购买的
游戏范围解锁批量导入和完整多 Mod 管理。

### 获取帮助

- **新手图文与视频教程**：首次使用建议先查阅[官网帮助中心](https://jacobmodmanager.app/zh/help/)（涵盖首次关联游戏、导入与启用 Mod、创建预设、分享兼容实测、存档转换等分步图文、GIF 动图与 B站视频指引）。
- 普通软件错误：使用 **软件错误 / Software bug** 表单。
- Mod 无法导入、转换或安装：使用 **Mod 兼容问题 / Mod compatibility** 表单。
- 许可证、付款、退款、隐私，或包含个人信息的报告：请发送邮件到
  [support@jacobmodmanager.app](mailto:support@jacobmodmanager.app)，不要提交公开 Issue。
- 安全漏洞：请遵循 [SECURITY.md](SECURITY.md)。

请勿在公开 Issue 上传游戏文件、完整 Mod、许可证密钥、付款记录、诊断压缩包，
或包含个人路径的截图。

### 仓库性质

社区版可以免费使用，但本仓库目前不代表应用程序已经开源。仓库公开不会自动
授予任何源代码许可证，详情见 [NOTICE.md](NOTICE.md)。

## Documentation / 文档

- [Official Help Center (EN)](https://jacobmodmanager.app/en/help/) · [官网帮助中心（简体中文）](https://jacobmodmanager.app/zh/help/)
- [Installation guide](docs/INSTALLATION.md) · [安装指南](docs/INSTALLATION.zh-CN.md)
- [Known issues](docs/KNOWN_ISSUES.md) · [已知问题](docs/KNOWN_ISSUES.zh-CN.md)
- [Roadmap / 支持路线图](docs/ROADMAP.md)
- [Changelog / 更新日志](CHANGELOG.md)
- [Contributing / 参与反馈](CONTRIBUTING.md)
