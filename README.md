# DisableVBS

关闭 / 还原 Windows 的 **VBS（基于虚拟化的安全）**、**HVCI（内存完整性）** 与相关 Hyper-V 启动配置，并提供图形界面、执行日志、注册表备份和操作历史。

A Windows GUI tool to disable or restore **Virtualization-Based Security (VBS)**, **Memory Integrity (HVCI)** and related Hyper-V boot settings.

[![Release](https://img.shields.io/github/v/release/HOSHINO61/DisableVBS?label=release)](https://github.com/HOSHINO61/DisableVBS/releases)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-lightgrey)](https://github.com/HOSHINO61/DisableVBS)

> ⚠️ `1.0.3` 正式版仍会修改注册表、启动配置、Windows 可选功能和 EFI 引导项。操作前请先创建系统还原点。

> 📦 **仓库说明**：GitHub 为主仓库；[Gitee 仓库](https://gitee.com/HOSHINO6/DisableVBS) 是其国内镜像，`master` 与 GitHub `main` 同步，并同步正式版 Release 附件。Issue 反馈与自动更新检查以 GitHub 为准；旧版命令行脚本保留在 Gitee 的 [`legacy` 分支](https://gitee.com/HOSHINO6/DisableVBS/tree/legacy)。

[中文说明](#中文) · [English](#english) · [Wiki 文档](https://github.com/HOSHINO61/DisableVBS/wiki)

---

## 中文

### 下载

- **1.0.3 正式版**：[GitHub 下载](https://github.com/HOSHINO61/DisableVBS/releases/download/1.0.3/DisableVBS_1.0.3.exe) · [Gitee 国内镜像](https://gitee.com/HOSHINO6/DisableVBS/releases/tag/1.0.3)
- 历史正式版 `1.0.2`：[GitHub 下载](https://github.com/HOSHINO61/DisableVBS/releases/download/1.0.2/DisableVBS_1.0.2.exe) · [Gitee 镜像](https://gitee.com/HOSHINO6/DisableVBS/releases/tag/1.0.2)
- 历史预发布版 `1.0.2 Beta`：[DisableVBS_1.0.2-Beta.exe](https://github.com/HOSHINO61/DisableVBS/releases/download/1.0.2-Beta/DisableVBS_1.0.2-Beta.exe)（仅 GitHub）
- 所有版本：[GitHub Releases](https://github.com/HOSHINO61/DisableVBS/releases) · [Gitee Releases](https://gitee.com/HOSHINO6/DisableVBS/releases)

`1.0.3` 的 SHA256：

```text
F9D20A692586ECAA8167F536DD178AE3E3CE57656BAC948886211005AEE25002
```

`1.0.2` 的 SHA256：

```text
002A5274562B899B109B6A9F0799EEED5EEC5D8D0CE9B14BA731880B202CB678
```

`1.0.2-Beta` 的 SHA256：

```text
A499190BD2BD01EE7C8FCC587599126DC407B6736A0C31497F789E739BAEC1F6
```

程序未做代码签名，首次运行时 Windows 可能显示 SmartScreen 提示。

### 这是什么

一个单文件 Windows 桌面工具，用来关闭或还原 VBS / HVCI / Hyper-V 相关启动配置，适用于：

- 需要运行 VMware、夜神模拟器等软件，但 VBS 或 Hyper-V 占用虚拟化资源；
- 系统安全策略在重启后自动重新打开已关闭的 VBS；
- 希望看清每一步执行了什么、返回码是多少、失败日志在哪里；
- 需要单独切换 HVCI，而不是一次性修改全部虚拟化安全设置。

### 为什么不能只点一个开关

在 Windows 10/11 上关闭 VBS 不只是修改一个开关。完整流程可能涉及：

- Windows 可选功能（DISM）；
- 启动配置（BCD）；
- DeviceGuard / HVCI 注册表策略；
- SecConfig 引导项；
- Hyper-V 相关启动类型。

漏掉其中某一项，可能出现“当前显示已关闭，但重启后又被系统策略打开”的情况。本工具把这些步骤固定下来，并显示每一步的返回码和日志。

### 功能菜单

| 菜单 | 作用 |
|---|---|
| 1 | 关闭 VBS 和 HVCI，执行可选功能、注册表、启动配置和 SecConfig 相关流程 |
| 2 | 还原 VBS 和 HVCI 设置 |
| 3 | 打开 `dxdiag` 系统信息工具，只读操作 |
| 4 | HVCI 设置：可单独关闭 HVCI、单独开启 HVCI，或打开 Windows 安全中心 |
| 5 | 仅建议家庭版使用：从系统组件包安装 Hyper-V；非家庭版会显示高风险二次确认 |
| 0 | 退出 |

主界面还会显示四项状态：

- VBS；
- HVCI / 内存完整性；
- Hypervisor 启动类型；
- Hyper-V 功能状态。

点击任意状态行，可以查看该项的通俗解释和关闭后的影响。

### 1.0.3 更新内容

**虚拟机识别**

- 结合 BIOS、主板、系统厂商和显卡信息识别常见虚拟机，不再只依赖 Hypervisor CPUID 位。
- 检测到 VMware、VirtualBox、Hyper-V、QEMU/KVM 等环境时，启动后提示部分底层操作可能无法生效。
- 虚拟机环境会在状态区显示环境标签；实体机不显示该标签。

**语言设置**

- 语言菜单新增 **自动 / Auto**，跟随 Windows 显示语言选择简体中文、繁体中文或 English。
- 手动选择语言时保存设置；选择 Auto 会清除已保存的语言值，避免“自动模式”被固定选择覆盖。
- 右上角语言入口固定显示 **语言/Lang**，不再随当前语言改变宽度和文案。

**界面调整**

- 状态区由四张卡片改为系统信息式列表，名称、状态值和右侧提示箭头对齐。
- 调整刷新按钮位置、状态行悬停反馈和页面切换动画。
- 更新 Hyper-V 与 HVCI 图标；HVCI 开启时显示绿色对勾角标。
- 状态行仍可点击查看含义、影响和恢复建议。

本版不改变 1.0.2 的核心关闭、还原、备份和日志流程。

### 1.0.2 更新内容

**安全与还原**

- 执行关闭、还原或 HVCI 切换前，自动导出 DeviceGuard 注册表项，备份文件名为 `DvbBackup_时间戳.reg`。
- 关闭流程增加系统还原点提示、系统保护状态判断和系统保护设置入口。
- 菜单 5 自动识别家庭版与非家庭版；在 Pro / 工作站等非家庭版上执行前会进行高风险二次确认。
- 缺少管理员权限或 UAC 权限被剥离时，显示明确提示并退出。

**诊断与反馈**

- 反馈信息可一键复制版本、系统版本、VBS/HVCI/Hypervisor/Hyper-V 状态、失败原因和最近日志。
- 关于页支持查看、复制和另存运行日志；新日志统一使用 UTF-8 写入，并兼容读取旧 GBK 日志。
- 状态区支持手动刷新，检测过程中防止重复点击。
- 检查更新失败时区分超时、连接失败、GitHub 服务异常等情况，并允许点击重试。
- 本地保存最近 10 条操作历史，可在关于页查看。

**界面与更新**

- 菜单 4 支持单独关闭或开启 HVCI，不必同时修改完整 VBS 配置。
- 状态卡片支持点击查看说明。
- 自动记住窗口位置；如果保存的位置已离开当前屏幕，会回退到默认居中位置。
- 关于页新增 **Beta 更新通道**：关闭时只检查正式版，开启后才会检查 GitHub 预发布版本。
- 修复自定义卡片点击事件被窗口拖动逻辑吞掉的问题。
- 修复较长确认提示可能把「取消 / 继续」按钮挤出窗口的问题。
- 许可证更新为 **MITNC-1.0**：源码公开可审计，但不是 OSI 定义的标准开源许可证。

### 界面截图

| 主界面 | 执行中 |
|---|---|
| ![主界面](docs/screenshots/menu.png) | ![执行中](docs/screenshots/running.png) |

| 完成 | 重启 |
|---|---|
| ![完成](docs/screenshots/done.png) | ![重启](docs/screenshots/rebooting.png) |

> 上述截图来自较早版本，核心操作流程保持一致；1.0.3 的状态列表、虚拟机提示和 Auto 语言选项以实际界面为准。

### 已验证环境

早期版本曾在以下环境完成关闭、还原和二次重启观察：

| 系统 | 菜单 1（关闭） | 菜单 2（还原） |
|---|---|---|
| Windows 11 26H2 家庭版 26300.9550 | ✅ 含二次重启不复燃 | ✅ |

`1.0.3` 已完成编译和主要界面流程检查。由于系统级操作与 Windows 版本、OEM 策略和当前补丁状态有关，其他版本的实际结果仍欢迎通过 Issue 反馈。

### 使用步骤

1. **先创建系统还原点**：`Win + S` 搜索“创建还原点”，选择系统盘并创建还原点。
2. 从 Releases 下载 `DisableVBS_1.0.3.exe`。
3. 右键以管理员身份运行，或接受启动时的 UAC 提权提示。
4. 根据界面菜单选择操作；执行前阅读确认窗口中的风险提示。
5. 完成后按提示重启。
6. 如果重启时出现黑底白字的英文 SecConfig 界面，连续按 `F3` 走完剩余流程，不要强制断电。
7. 进入桌面后建议再普通重启一次，确认系统能正常进入。
8. 可运行 `msinfo32`，查看“基于虚拟化的安全性”状态。

### 日志、备份和设置保存在哪里

- **运行日志**：程序所在目录下的 `DisableVBS_日志.txt`；在关于页另存时默认使用 `DisableVBS_log.txt`。
- **注册表备份**：执行修改前会在程序目录生成 `DvbBackup_yyyyMMdd-HHmmss.reg`，需要时可双击导入。
- **用户设置**：保存在当前用户注册表 `HKCU\Software\DisableVBS`，包括窗口位置、Beta 通道和最近操作历史。
- **界面语言**：默认“自动 / Auto”，跟随系统显示语言自动选择（简体 / 繁体 / English）；右上角可固定选择语言并保存，选回“自动 / Auto”会清除已保存设置并按系统语言重新识别。
- 操作历史最多保留最近 10 条，不包含完整日志正文。

### 从源码构建

不需要安装完整 .NET SDK 或 Visual Studio，使用 Windows 自带的 `csc.exe` 即可：

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1 -Out DisableVBS_1.0.3.exe
```

运行依赖：

- Windows 10 1809+ / Windows 11；
- .NET Framework 4.8（较新的 Windows 自带）；
- 管理员权限。

如果不传 `-Out`，构建脚本会使用自己的默认文件名；若目标 exe 正在运行，脚本会自动输出为带 `_2`、`_3` 后缀的新文件。

### 安全说明

本工具可能会：

- 修改 `HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard` 及其子项；
- 通过 `bcdedit` 修改启动配置并添加 SecConfig 引导项；
- 通过 DISM 启用或禁用 Windows 可选功能；
- 访问或更新 EFI 系统分区中的 SecConfig 文件。

所有源码均在本仓库公开，可自行审计、编译。即使工具会尝试导出注册表备份，也不能替代系统还原点或完整备份。本项目使用带特定主体限制的源代码可用许可证，并不等同于 OSI 定义的标准开源许可证。

### 如何还原

- 以管理员身份运行，选择菜单 `2` 还原 VBS 和 HVCI，然后重启。
- 如果修改前创建了系统还原点，也可以直接通过系统还原恢复。
- 若生成了 `DvbBackup_时间戳.reg`，可双击导入对应注册表备份后再重启；它不能替代 BCD、DISM 和引导文件层面的还原。

### 常见问题

**杀软报毒？**

程序未加壳且源码公开。若被拦截，可以审查源码后使用 `build.ps1` 自行编译。

**关闭后 PIN 或 Windows Hello 异常？**

部分系统会在安全策略变化后要求重新配置登录方式。操作前请确认仍有可用密码登录方式，并按需关闭 Windows Hello。

**日志里有几项“未成功”？**

如果是 Hyper-V、IsolatedUserMode 等家庭版不存在的组件或注册表项，可能属于预期现象。请结合日志中的具体项目判断，并通过 Issue 反馈完整日志。

**重启后进入自动修复或 WinRE？**

可在恢复环境的命令提示符中尝试：

```bat
bcdedit /set hypervisorlaunchtype auto
```

然后重启；也可以使用之前创建的系统还原点恢复。非家庭版不要随意执行菜单 5。

**关闭 VBS 后是否会降低安全性？**

会减少一层基于虚拟化的内核隔离保护。HVCI 用于阻止部分恶意或未签名驱动进入内核。不需要运行冲突软件时，可使用菜单 2 或菜单 4 重新开启。

**Beta 通道为什么收不到预发布版？**

Beta 通道默认关闭。进入“关于”页面打开 **Beta 更新通道** 后才会检查 `prerelease` 版本；稳定通道会跳过预发布 Release。

### 版本沿革

项目早期是一个命令行 `.bat` 脚本，后来曾通过网络分发加密 exe。旧流程验证了多种 Windows 版本上的操作序列，但存在两个问题：

1. 加密壳使外部无法审计具体执行内容；
2. 控制台界面难以清晰展示状态、返回码、日志和恢复入口。

`v1.0.0-Beta` 开始改为源码公开、可自行审计的 C# / WPF 图形界面。`1.0.2` 补充了备份、诊断、日志、历史、HVCI 独立开关和 Beta 更新通道；`1.0.3` 在此基础上改进虚拟机识别、自动语言和状态区界面。

旧命令行版本已停止维护，仅作为历史版本保留在 Gitee 仓库的 [legacy 分支](https://gitee.com/HOSHINO6/DisableVBS/tree/legacy)（以及 `2610`、`2610V2` 标签）。原版 bat 到 C# 的步骤对照见 [docs/bat-to-csharp-对照表.md](docs/bat-to-csharp-对照表.md)。

### 特别鸣谢

- [kanren3](https://kanren3.github.io/posts/vbs-disable-failure-reason) —— 《浅谈 | Windows VBS 无法禁用的原因》中对 `winload.efi` 的逆向分析；
- [夜神模拟器](https://www.yeshen.com) —— 本工具最初要解决的场景；
- [哔哩哔哩 @独醉科技](https://space.bilibili.com/1486110082)；
- 所有提交 Issue、反馈日志和帮忙测试的朋友。

### 访问作者网站

[https://mybailu.cn/](https://mybailu.cn/)

### 免责声明

本工具会修改系统启动配置、可选功能与安全设置。尽管发布前进行了检查，作者仍不对由此造成的系统异常、数据丢失或无法启动负责。**请务必先创建系统还原点，并在理解操作影响后使用。**

反馈问题时请附上 `winver` 中的系统版本、界面状态和运行日志，或直接使用程序内的诊断信息复制功能。

### 许可

本项目采用 **MITNC-1.0（MIT + NO CLAUDE）**。除 [LICENSE](LICENSE) 明确排除的 Anthropic, PBC 及其关联方、代理人、爬虫、训练/评测系统和相关产品外，其他个人与组织按 MIT 风格条款获得使用、复制、修改、合并、发布、分发、再许可和销售授权。

由于该许可证限制特定组织，它属于 **source-available（源代码可用）** 许可，不是 OSI 定义下的标准开源许可证；各代码托管平台可能将其识别为 Other、自定义或未知许可证。完整条款见 [LICENSE](LICENSE)。

---

## English

DisableVBS is a WPF GUI for turning Windows VBS and Memory Integrity (HVCI) off or back on. It also exposes Hyper-V installation, read-only diagnostics, HVCI-only switching, registry backup, logs and local operation history.

> 📦 **Repository note**: GitHub is the primary repository. The [Gitee repository](https://gitee.com/HOSHINO6/DisableVBS) is a China mirror of `main` and mirrors the stable release assets. Issue tracking and update checks live on GitHub. The legacy command-line script is kept on the `legacy` branch there.

### Download

- **1.0.3 stable**: [GitHub download](https://github.com/HOSHINO61/DisableVBS/releases/download/1.0.3/DisableVBS_1.0.3.exe) · [Gitee mirror](https://gitee.com/HOSHINO6/DisableVBS/releases/tag/1.0.3)
- Previous stable `1.0.2`: [GitHub download](https://github.com/HOSHINO61/DisableVBS/releases/download/1.0.2/DisableVBS_1.0.2.exe) · [Gitee mirror](https://gitee.com/HOSHINO6/DisableVBS/releases/tag/1.0.2)
- Previous 1.0.2 Beta prerelease: [DisableVBS_1.0.2-Beta.exe](https://github.com/HOSHINO61/DisableVBS/releases/download/1.0.2-Beta/DisableVBS_1.0.2-Beta.exe) (GitHub only)
- [GitHub Releases](https://github.com/HOSHINO61/DisableVBS/releases) · [Gitee Releases](https://gitee.com/HOSHINO6/DisableVBS/releases)

SHA256 for `1.0.3`:

```text
F9D20A692586ECAA8167F536DD178AE3E3CE57656BAC948886211005AEE25002
```

SHA256 for `1.0.2`:

```text
002A5274562B899B109B6A9F0799EEED5EEC5D8D0CE9B14BA731880B202CB678
```

The executable is not code-signed, so Windows may show a SmartScreen prompt on first run.

### Highlights in 1.0.3

- Detect common virtual machines from BIOS, system manufacturer and GPU information, without relying only on the hypervisor CPUID bit.
- Warn at startup when running in a VM; an environment badge is shown only in VMs and hidden on physical machines.
- Add an **Auto** language option that follows Windows display language. Manual choices are saved, while Auto clears the saved language value.
- Keep the header language button fixed as **语言/Lang**.
- Replace the status cards with an aligned system-information-style list.
- Refine refresh-button placement, hover feedback and page transitions.
- Update Hyper-V and HVCI icons; HVCI shows a green check badge when enabled.
- Keep the 1.0.2 disable, restore, backup and logging workflow unchanged.

### Highlights in 1.0.2

- Export the DeviceGuard registry key before disable/restore/HVCI operations.
- Restore-point guidance and a shortcut to Windows system protection settings.
- Detect Home and non-Home editions; require an additional high-risk confirmation before the Hyper-V package action on Pro/Workstation editions.
- Copy diagnostics including version, OS, VBS/HVCI/Hypervisor/Hyper-V state, failure reason and recent log.
- View, copy and save logs from the About page; new logs are written as UTF-8.
- Manually refresh status and retry failed update checks with clearer network errors.
- Keep the last 10 operations locally.
- Turn HVCI off or on without changing the full VBS configuration.
- Click status tiles for plain-language explanations.
- Remember window position and add an opt-in Beta update channel.
- Fix custom cards whose click could be swallowed by window drag handling.
- Fix confirmation dialogs where long text could push the action buttons out of view.
- Change the license to MITNC-1.0, a source-available custom license rather than an OSI open-source license.

### Requirements

- Windows 10 1809+ or Windows 11.
- .NET Framework 4.8, which is included with recent Windows versions.
- Administrator rights.
- A system restore point before changing boot or security settings.

### Build

No full .NET SDK or Visual Studio is required:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1 -Out DisableVBS_1.0.3.exe
```

If the output executable is running, the build script writes to a `_2` or `_3` suffixed file instead.

### Safety

The tool modifies DeviceGuard policy, BCD boot configuration, Windows optional features and EFI/SecConfig boot files. A registry export is only an additional safeguard and does not replace a restore point or full backup.

To restore, run the tool as administrator and choose menu item `2`, use a system restore point, or import the generated `DvbBackup_<timestamp>.reg` where appropriate. A reboot is required. If the SecConfig screen appears during reboot, follow the on-screen instructions (typically pressing `F3`) and do not force power off.

### License

Licensed under **MITNC-1.0 (MIT + NO CLAUDE)**. This is a source-available custom license rather than an OSI open-source license; code-hosting platforms may classify it as Other, custom, or unknown. See [LICENSE](LICENSE) for the excluded-party terms.
