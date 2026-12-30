# Changelog / 更新日志

## 0.5.0 — 2026-12-30

- 《生化危机 7》（Resident Evil 7 biohazard / RE7）：
  - 正式开放原生 Mac 版《生化危机 7》（US / Apple App Store 原生版本）支持：可导入、整理、转换与安全启用/关闭兼容的文件资源类 Mod。
  - 原生 Rust RE7 转换引擎支持纹理（TEX）、RCOL、USER、MDF2 与 Non-RT `.mesh.32` 等核心资源，以及 Zoe 换装解析与嵌套包展开，并支持工具箱 Mac ↔ Steam PC 存档双向转换。
  - 社区版可免费使用 RE7（每款游戏同时启用 1 个顶层 Mod 包）；全游戏版已授权用户自动解锁 RE7 全部功能，无需重复购买。
- 《生化危机 4 重制版》（RE4）：
  - 新增更多兼容 RE4 Mod 支持，详情见官网 Mod 兼容列表（https://jacobmodmanager.app/zh/compatibility/）。
- 通用与界面体验：
  - 新增官方游戏签名完整性校验，更精准识别原生 Mac 正版游戏构建并展示清晰的验证错误提示。
  - 工具箱中 3DM 与 Nexus 浏览卡片恢复 `Beta` 状态标识；优化 `nxm://` 链接响应与更新提示（改为内联提示，避免模态弹窗阻塞界面）。
  - 优化存档与备份列表命名展示（备份路径与详情更清晰），并修复 RE7 在设置与侧边栏之间的状态刷新与清理范围问题。

不保证所有 Mod、组件组合、章节或存档完全兼容。RE2、RE3 与 RE7 目前仅支持 Non-RT（非 RT）类型 Mod。不支持 REFramework、DLL、EXE 等代码注入类内容。游戏与 Mod 需由用户自行合法取得。更新后若旧 Mod 显示异常，可尝试重新导入原始 Mod 包以按新规则转换。

### 常用链接 / Useful Links

- 官网与下载：https://jacobmodmanager.app/zh/
- 帮助中心与图文教程：https://jacobmodmanager.app/zh/help/
- RE4 安装教程：https://jacobmodmanager.app/zh/guides/re4-mods/
- Mod 兼容列表：https://jacobmodmanager.app/zh/compatibility/
- 玩法工具包：https://jacobmodmanager.app/zh/mods/gameplay-suites/
- 许可证与设备管理：https://jacobmodmanager.app/zh/license/
- 支持与反馈：https://jacobmodmanager.app/zh/app-store-support/ · `support@jacobmodmanager.app`
- 视频教程：Bilibili https://www.bilibili.com/video/BV17jbw63ExL?t=1.2 · YouTube https://youtu.be/lGyNAL1mXB8

---

- **Resident Evil 7 biohazard (RE7):**
  - Opened production support for the native Mac release of Resident Evil 7 biohazard (US / Mac App Store release): import, organize, convert, and safely enable/disable compatible file-resource Mods.
  - Native Rust RE7 conversion engine supports TEX, RCOL, USER, MDF2, Non-RT `.mesh.32` resources, Zoe costume swap resolution, nested package expansion, and bidirectional Mac ↔ Steam PC save conversion in Toolbox.
  - Community Edition supports RE7 free with one enabled top-level Mod package per game; existing All Games license holders automatically receive full RE7 access at no extra cost.
- **Resident Evil 4 Remake (RE4):**
  - Expanded compatibility for additional RE4 Mods; see the website Mod compatibility catalog for details (https://jacobmodmanager.app/en/compatibility/).
- **General & UI Improvements:**
  - Added official game binary signature verification for RE2, RE3, RE7, and RE8 native Mac builds with clearer error reporting.
  - Restored the `Beta` badge on 3DM and Nexus cards in Toolbox and routed `nxm://` handling and update notices inline instead of blocking modal sheets.
  - Improved backup naming presentation and fixed RE7 status refresh and retained-archive cleanup scoping across Settings and Sidebar.

Not all Mods, combinations, chapters, or saves are compatible. RE2, RE3, and RE7 currently support Non-RT Mods only. REFramework, DLL, EXE, and other code-injection content are unsupported. Games and Mods must be legally obtained separately. If an older import behaves unexpectedly after updating, re-import the original Mod archive to apply the latest conversion rules.

- Website & Download: https://jacobmodmanager.app/en/
- Help Center & Illustrated Guides: https://jacobmodmanager.app/en/help/
- RE4 Installation Guide: https://jacobmodmanager.app/en/guides/re4-mods/
- Mod Compatibility Catalog: https://jacobmodmanager.app/en/compatibility/
- Gameplay Toolkits: https://jacobmodmanager.app/en/mods/gameplay-suites/
- License & Device Management: https://jacobmodmanager.app/en/license/
- Support & Feedback: https://jacobmodmanager.app/en/app-store-support/ · `support@jacobmodmanager.app`
- Video Guides: YouTube https://youtu.be/lGyNAL1mXB8 · Bilibili https://www.bilibili.com/video/BV17jbw63ExL?t=1.2

## 0.4.1 — 2026-12-23

- 《生化危机 4 重制版》（RE4）：
  - 新增替换里昂主线故事的艾达中文语音包兼容支持（`RE4R Leon To Ada All Chinese Voices`）。
  - 修复大型改版 Mod《无暇赴死》（`No Time 4 Death`）与艾达服装 Mod 的兼容与加载问题，优化改版、角色替换与服装覆盖类 Mod 的默认优先级。
  - 合集子组件现已纳入冲突检测与优先级处理；细分艾达服装槽位分类并自动刷新旧资料库标签。
- 《生化危机 村庄》（RE8）：
  - 官网正式版与开发版统一采用原生 Rust RE8 转换引擎与相同兼容性规则（移除内置 Python 运行时），确保多端转换行为一致。
  - 扩展更多兼容 Mod 支持（涵盖角色替换、三女儿与夫人系列、第三人称相关、外观与敌人调整等）；完整新增明细见官网兼容列表。
  - 兼容性规则更新后仅精准重新准备受影响的过期 Mod，并在底部展示共享进度。
  - 新增伊森（Ethan Winters）分类；支持将 SMB 网络资料库导入中转至本地临时磁盘以提升稳定性。
- 《生化危机 3 重制版》（RE3）与通用体验：
  - 改用本地方式校验 RE3 游戏所有权，取消钥匙串手动授权提示；切游戏校验移出主线程，减少卡顿。
  - RE8 与 RE3 统一“尽力跳过不兼容单文件”回退策略，导入时尽可能保留兼容资源。
  - 批量导入支持跨批次累计总进度，并在进度面板中逐卡片显示等待中的 Mod。
  - 优化关闭 Mod 速度，RE2 / RE3 / RE8 支持父子 Mod 级联关闭；队列忙碌时仍可打开 Mod 详情，修复预设预览图显示。
  - 优化侧边栏切页流畅度、暗色模式下 Mod 卡片边框与悬停效果，以及设置页选择或重选游戏位置后的资料库即时自动刷新。

不保证所有 Mod、组件组合、章节或存档完全兼容。RE2 与 RE3 暂时仅支持 Non-RT（非 RT）类型 Mod。不支持 REFramework、DLL、EXE 等代码注入类内容。游戏与 Mod 需由用户自行合法取得。更新后若旧 Mod 显示异常，可尝试重新导入原始 Mod 包以按新规则转换。

### 常用链接 / Useful Links

- 官网与下载：https://jacobmodmanager.app/zh/
- 帮助中心与图文教程：https://jacobmodmanager.app/zh/help/
- RE4 安装教程：https://jacobmodmanager.app/zh/guides/re4-mods/
- Mod 兼容列表：https://jacobmodmanager.app/zh/compatibility/
- 玩法工具包：https://jacobmodmanager.app/zh/mods/gameplay-suites/
- 许可证与设备管理：https://jacobmodmanager.app/zh/license/
- 支持与反馈：https://jacobmodmanager.app/zh/app-store-support/ · `support@jacobmodmanager.app`
- 视频教程：Bilibili https://www.bilibili.com/video/BV17jbw63ExL?t=1.2 · YouTube https://youtu.be/lGyNAL1mXB8

---

- **Resident Evil 4 Remake (RE4):**
  - Added compatibility for the Ada Chinese voice pack replacing Leon's main story voice (`RE4R Leon To Ada All Chinese Voices`).
  - Fixed compatibility and loading issues between the overhaul Mod `No Time 4 Death` and Ada costume Mods, with structured default priority tiers for overhauls, character swaps, and costume overrides.
  - Included collection child components in conflict detection and priority handling, refined Ada costume slot labels, and automatically refreshed legacy library tags.
- **Resident Evil Village (RE8):**
  - Unified the native Rust RE8 conversion engine and signed rule pipeline across Release and Dev builds (removing the embedded Python runtime) for consistent conversion behavior.
  - Expanded compatibility for more Mods (character swaps, Daughters and Dimitrescu outfits, third-person tweaks, appearance and enemy adjustments). Full newly supported entries are listed on the website compatibility catalog.
  - Rule updates now re-prepare only affected stale Mods with shared progress display.
  - Added the Ethan Winters category and staged SMB network library imports through local temporary storage for improved reliability.
- **Resident Evil 3 Remake (RE3) & General Improvements:**
  - Replaced the RE3 Keychain ownership prompt with local verification and moved game-switch checks off the main thread for smoother switching.
  - Unified per-file best-effort skip fallback across RE8 and RE3 to retain compatible resources.
  - Shared batch import progress now accumulates queued batches and displays individual waiting Mod cards.
  - Faster Mod disabling, parent-child add-on cascade on disable (RE2/RE3/RE8), Mod details kept openable while busy, and fixed RE8/RE3 preset previews.
  - Smoother sidebar navigation, refined dark-mode Mod card borders and hover highlights, and immediate library verification auto-refresh after selecting or re-selecting a game location in Settings.

Not all Mods, combinations, chapters, or saves are compatible. RE2 and RE3 currently support Non-RT Mods only. REFramework, DLL, EXE, and other code-injection content are unsupported. Games and Mods must be legally obtained separately. If an older import behaves unexpectedly after updating, re-import the original Mod archive to apply the latest conversion rules.

- Website & Download: https://jacobmodmanager.app/en/
- Help Center & Illustrated Guides: https://jacobmodmanager.app/en/help/
- RE4 Installation Guide: https://jacobmodmanager.app/en/guides/re4-mods/
- Mod Compatibility Catalog: https://jacobmodmanager.app/en/compatibility/
- Gameplay Toolkits: https://jacobmodmanager.app/en/mods/gameplay-suites/
- License & Device Management: https://jacobmodmanager.app/en/license/
- Support & Feedback: https://jacobmodmanager.app/en/app-store-support/ · `support@jacobmodmanager.app`
- Video Guides: YouTube https://youtu.be/lGyNAL1mXB8 · Bilibili https://www.bilibili.com/video/BV17jbw63ExL?t=1.2

## 0.4.0 — 2026-12-09

- 新增《生化危机 村庄》（RE8）支持：共享 Mod 资料库、多 Mod 组合、应用与回滚兼容的文件资源类 Mod；新增 RE8 单游戏购买，已有全游戏版用户自动获得村庄权益，无需重复购买。
- 工具箱新增 3DM Mod 浏览能力，便于查找并导入兼容的文件资源类 Mod（仍须用户自行合法取得）。
- 改善全部支持游戏的兼容性、转换、资源处理与应用，并改进旧缓存的更新处理。
- 扩展部分 RE4 / RE3 / RE2 的导入与转换兼容（详情可在官网兼容列表查看具体新增的 Mod 明细）。示例：
  - RE4：`No Time 4 Death`、`Berserker 4 Death`、`Naraka Cheongsam`…
  - RE3：`Jill All Stars`、`Jill Super Cop`…
  - RE2：`AK-12`、`Classic Zombie Sound (1998)`…
- 已解锁相应游戏的玩家可提交自己在游戏中实测的 Mod 兼容结果，供其他人在官网兼容列表参考。
- 更多 Mod 将持续兼容并加入支持；完整新增明细请见官网兼容列表：https://jacobmodmanager.app/zh/compatibility/

不保证所有 Mod、组件组合、章节或存档完全兼容。RE2 与 RE3 暂时仅支持 Non-RT（非 RT）类型 Mod。不支持 REFramework、DLL、EXE 等代码注入类内容。游戏与 Mod 需由用户自行合法取得。

- Add Resident Evil Village (RE8) support for the shared Mod library, multi-Mod composition, and applying/rolling back compatible file-resource Mods. A new RE8 purchase unlocks multi-Mod management; existing All Games owners receive Village access without another purchase.
- Toolbox adds a 3DM Mod browser to help find and import compatible file-resource Mods (game/Mod files must still be obtained legally by the user).
- Improve compatibility, conversion, resource processing, and deployment across supported games, and improve how older caches are updated.
- Expand import/conversion compatibility for selected RE4 / RE3 / RE2 Mods (see the website compatibility list for the full set of newly supported Mods). Examples:
  - RE4: `No Time 4 Death`, `Berserker 4 Death`, `Naraka Cheongsam`…
  - RE3: `Jill All Stars`, `Jill Super Cop`…
  - RE2: `AK-12`, `Classic Zombie Sound (1998)`…
- Players who have unlocked the corresponding game can submit in-game compatibility results to the website compatibility list.
- More Mods will continue to be made compatible and added over time. See the full list: https://jacobmodmanager.app/en/compatibility/

Not all Mods, combinations, chapters, or saves are compatible. RE2 and RE3 currently support Non-RT Mods only. REFramework, DLL, EXE, and other code-injection content are unsupported. Games and Mods must be legally obtained separately.

## 0.3.0 — 2026-11-06

- 官网版新增《生化危机 3》模块，社区版仍为每款游戏同时启用一个顶层 Mod 包。
- 使用原始 RE3 FOV 测试包验证导入、准备、FOV110 完整输出、启用、正常退出后的状态保持，以及关闭后的原件恢复；本轮未进行游戏内验证。
- 改进 Apple Silicon 上游戏完整性哈希校验性能，保留原有 SHA-256 校验与安全边界。
- 全游戏版一次性价格更新为 US$21.99／中国大陆 ¥150，既有全游戏用户自动获得新模块，无需补购。RE3 单游戏版为 US$5.99／¥41。

本版沿用现有签名规则基线；不代表新的热更新窗口已验收，也不承诺所有 Mod、组件或游戏场景兼容。RE2 仍仅支持 PC 非 RT 版 Mod。App Store 渠道状态独立。

- Add the Resident Evil 3 module to the website edition. Community Edition continues to allow one active top-level Mod package per game.
- Verify original RE3 FOV archive import, preparation, complete FOV110 output, enabling, state persistence after normal restart, and original-file recovery after removal. Gameplay was not verified in this acceptance.
- Improve game-integrity hashing performance on Apple Silicon while retaining SHA-256 checks and existing security boundaries.
- Update All Games Edition to US$21.99 / mainland China ¥150, with the new module included for existing All Games owners at no extra charge. RE3 is US$5.99 / ¥41.

This release retains the existing signed rule baseline. It does not establish a newly accepted hot-update window or compatibility for every Mod, component, or game scenario. RE2 still supports PC non-RT Mods only. App Store release status is independent.

## 0.2.3 — 2026-10-18

- 新增 Mod 预设：保存常用 Mod 组合，按顺序应用多个预设，查看依赖与冲突，支持拖动排序和展开／折叠管理。
- 新增独立多资料库管理，支持跨资料库批量移动、复制 Mod，以及离线资料库恢复和任务排队。
- 更新 Mod 导入与应用体验，集中展示任务队列、处理进度和结果，支持取消操作，并提供更清晰的失败提示；RE4 与 RE2 保持一致的操作体验。
- 新增资料库存储管理页面，可查看空间占用、清理缓存并保留原始文件；改进资料库迁移与恢复。
- 新增日语界面与官网日语页面，支持在设置中切换语言。
- 新增日版游戏识别，支持 BIOHAZARD RE:4 与 BIOHAZARD RE:2；改进 RE2 部分资源与组件的导入兼容性。
- 改进兼容报告与问题反馈，增强文件操作的安全性。

RE2 转换仍仅支持 PC 非 RT 版 Mod；部分资源和组合仍有兼容限制。

官网服务：新老官网许可证支持两台 Mac，提供邮箱验证的设备管理与远程解绑入口。

---

- Add Mod presets: save favorite Mod combinations, apply multiple presets in order, review dependencies and conflicts, and organize presets with drag ordering and expand/collapse controls.
- Add independent multi-library management, with batch moves and copies between libraries, offline-library recovery, and queued tasks.
- Update Mod importing and application with a unified view of queued tasks, progress and results, cancellation controls, and clearer failure messages. RE4 and RE2 share a consistent workflow.
- Add a library storage-management page to view space usage, clean caches and retain original files; improve library migration and recovery.
- Add a Japanese interface and Japanese website, with language selection in Settings.
- Add recognition for the Japanese BIOHAZARD RE:4 and BIOHAZARD RE:2 games, and improve import compatibility for some RE2 resources and components.
- Improve compatibility reports, support feedback, and file-operation safety.

RE2 conversion still supports PC non-RT Mods only; some resources and combinations remain unsupported.

Website services: new and existing website licenses support two Macs, with email-verified device management and remote-removal entry points.

## 0.2.2 — 2026-10-06

### 中文

- 改进【里昂改版】狂战士（Berserker）的原始包转换、软件应用及旧缓存更新，已验证第 10 章请求场景。
- 扩展部分 RE4 转换与组合规则，包括 Definitive Playable Ada、Shermie、Ada 旗袍／礼服及 Ashley 女仆／Princess；未验证组合仍以兼容检查为准。
- 合入【艾达改版】女武神（Valkyrie）的阶段性代码，仍在开发中。
- 优化导入进度、错误提示和写入失败恢复；修复资料库移动后的重启引用及失效缓存恢复。

更新后旧 Mod 若仍不兼容或效果异常，可重新导入原始包并重新应用。不保证所有章节、存档或组合完全兼容；RE2 仍仅支持 PC 非 RT 版 Mod。此前狂战士的大部分章节反馈来自独立研究候选，不是 0.2.1 软件原始包转换流程的完整验证。

### English

- Improved original-package conversion, software application and legacy-cache updates for the Leon-campaign Berserker overhaul, with the requested chapter10 scenario verified.
- Extended some RE4 conversion and combination rules, including Definitive Playable Ada, Shermie, Ada cheongsam/evening dresses, and Ashley maid/Princess; unverified combinations remain subject to compatibility checks.
- Included ongoing code for the Ada-campaign Valkyrie overhaul, which remains in development.
- Improved import progress, error messages and write-failure recovery; fixed library references after moving and restarting, and improved missing-cache recovery.

If an older import remains incompatible or behaves unexpectedly, re-import the original archive and apply it again. Not every chapter, save or combination is fully compatible; RE2 still supports PC non-RT Mods only. Earlier multi-chapter Berserker feedback came from a separate research candidate, not complete validation of the 0.2.1 original-package software workflow.

## 0.2.1 — 2026-10-03

## 中文

- 改进 RE4 纹理、服装和音频转换，修复 Definitive Playable Ada 已验证的图鉴服装、自定义头发及模型界面声音，以及 black suit 去耳环、Shermie 剧情／佣兵模式相关兼容问题。
- 修复 Ada Wong Voice Mod – The Definitive Edition（Ada Voice）及 Leon to Ada Voice Replacement 的已验证语音转换问题。
- 纳入 【里昂改版】狂战士（Berserker） 的阶段性兼容改进：大部分章节经用户测试暂未发现明显问题，尚未确认所有章节完全无异常。
- 纳入 【艾达改版】女武神（Valkyrie） 的阶段性转换改进；适配仍在开发中，尚未完成全章节验证。
- 改进排队应用 Mod 变更的可靠性，统一新版软件和官网图标。
- App Store 0.2.1 同期修复了游戏目录授权和反复出现权限提示的问题；已有购买权益保持不变。官网版和 App Store 版使用各自独立的购买与授权渠道。

更新后若旧 Mod 仍显示不兼容或效果异常，可尝试重新导入原始 Mod 包，让软件按新规则重新转换。上述兼容改进覆盖已验证的原包和场景，不代表所有 Mod、语言、存档或全部章节都已验证。

RE2 Mod 转换仍仅支持 PC 非 RT 版 Mod，RT 版暂不支持。

## English

- Improved RE4 texture, costume, and audio conversion, including verified fixes for Definitive Playable Ada gallery outfits, authored hair, and model-viewer audio; black suit earring removal; and Shermie story/Mercenaries compatibility.
- Fixed verified voice conversion issues in Ada Wong Voice Mod – The Definitive Edition (Ada Voice) and Leon to Ada Voice Replacement.
- Included ongoing compatibility improvements for the Leon-campaign Berserker overhaul. The user has tested most chapters without obvious issues; every chapter has not been confirmed to be issue-free.
- Included ongoing conversion improvements for the Ada-campaign Valkyrie overhaul. Its adaptation remains in development and has not been verified across every chapter.
- Improved reliability when applying queued Mod changes and unified the updated app and website icons.
- The corresponding App Store 0.2.1 update also fixes game-folder authorization and repeated permission prompts. Existing purchases remain valid. Website and App Store editions retain separate purchase and authorization channels.

If a previously imported Mod still appears incompatible or behaves unexpectedly after updating, try re-importing the original Mod archive to use the latest conversion rules. These improvements cover verified original packages and scenarios, not every Mod, language, save, or chapter.

RE2 Mod conversion continues to support PC non-RT Mods only. RT-version Mods are not supported yet.

## 0.2.0 — 2026-09-21

Major update:

- RE2 Mod conversion currently supports Mods made for the PC non-RT version
  only. RT-version Mods are not supported yet.
- Added the Resident Evil 2 game module for macOS, including safe import,
  analysis, conversion, library management, patch deployment, removal and
  rollback.
- Added RE2 collection and optional-component handling while keeping the
  Community Edition limit at one active top-level Mod package per game.
- Expanded fail-closed conversion coverage for RE Engine models, materials,
  textures, prefabs, scenes, motion and physics resources.
- Improved storage safety, interrupted-operation recovery, library migration,
  diagnostics and compatibility reporting.
- Simplified game and license settings, with consistent action buttons and
  automatic game-status refresh after selecting an installation.
- Renamed the distributed application to Jacob Mod Manager and retained the
  existing license/update migration path.

RE2 conversion coverage is broad, but runtime behavior still varies by Mod.
Some newly convertible packages have not completed game-play verification; see
Known Issues and report exact Mod/version details if a result is incorrect.

---

重点更新：

- RE2 Mod 转换目前仅支持 PC 非 RT 版 Mod；RT 版 Mod 暂不支持；
- 新增 macOS《生化危机 2》游戏模块，支持安全导入、分析、转换、资料库管理、
  补丁部署、移除与回滚；
- 新增 RE2 集合与可选组件管理；社区版仍保持每款游戏同时启用一个顶层 Mod 包；
- 扩展 RE Engine 模型、材质、贴图、预制体、场景、动作与物理资源的失败关闭转换；
- 改进存储安全、中断恢复、资料库迁移、诊断和兼容问题反馈；
- 简化游戏与许可证设置，统一操作按钮，并在选择游戏安装位置后自动刷新状态；
- 发布应用名称更新为 Jacob Mod Manager，并保留现有许可证与更新迁移路径。

RE2 已具备广泛转换覆盖，但具体 Mod 的游戏内表现仍可能不同；部分新近可转换包
尚未完成实机验证。请查看已知问题，遇到异常时提供准确的 Mod 名称和版本。

## 0.1.0 (build 10) — 2026-09-06

First supported public release of Mac Mod Manager.

Initial scope:

- Native English and Simplified Chinese macOS interface.
- Resident Evil 4 module with import, analysis, supported resource conversion, conflict reporting, patch build, verification and removal.
- Community Edition one-package-per-game workflow and license-based paid feature unlocking in the same application.
- In-app software bug and Mod compatibility report preparation.
- Developer ID signed, Apple notarized and stapled DMG.

Compatibility varies by Mod and game update. Check the live compatibility catalog and known issues before relying on a result; an unlisted Mod is not automatically incompatible.

---

Mac Mod Manager 首个受支持的公开版本。

首发范围：

- 原生英文和简体中文 macOS 界面；
- 《生化危机 4》模块：导入、分析、已支持资源转换、冲突提示、补丁构建、验证和移除；
- 同一应用内的社区版单包流程和许可证解锁收费功能；
- 软件问题与 Mod 兼容问题报告准备。
- 通过 Developer ID 签名、Apple 公证并装订公证票据的 DMG。

Mod 兼容性会随具体 Mod 和游戏更新而变化。使用前请查看实时兼容清单与已知问题；未列入清单并不等于不兼容。
