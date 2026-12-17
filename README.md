# FX Steam Launcher 中文汉化补丁 (简体中文 & 繁體中文)

> **English summary:** Chinese localization for [FX Steam Launcher](https://github.com/fxgl/steamac) (runs native ARM64 SteamOS on Apple Silicon Macs). Upstream ships native Simplified Chinese (zh-Hans) since v1.9, following macOS language preferences, but has no Traditional Chinese (zh-Hant). This project adds zh-Hant resources and explicit language selection for both variants, with one-line install/uninstall and automatic backup/restore. zh-Hant resources are aligned with upstream v1.11.1 (693/693 entries). The legacy standalone binary for upstream ≤1.8 also removes the Sentry Cocoa tracking dependency (7.9 MB → 4.1 MB). MIT licensed.

<p align="center">
  <img src="docs/zh-Hant/settings-v1.11.1.png" width="75%" alt="FX Steam Launcher v1.11.1 繁體中文設定介面實機截圖" />
</p>

<p align="center">
  <b>面向 Apple Silicon Mac 的 FX Steam Launcher (SteamOS ARM64 虚拟机启动器) 中文本地化项目。</b><br>
  为上游 v1.9+（已对齐 <b>v1.11.1</b>，<b>693/693</b> 条全量覆盖）提供<b>繁體中文 (zh-Hant)</b> 原生资源包与简繁显式语言切换。
</p>

<p align="center">
  <a href="https://github.com/Usagi53Q/fx-steam-launcher-zh/releases"><img src="https://img.shields.io/github/v/release/Usagi53Q/fx-steam-launcher-zh?label=版本&color=brightgreen" alt="最新版本" /></a>
  <a href="#-一键安装"><img src="https://img.shields.io/badge/安装-一键脚本-brightgreen.svg" alt="一键安装" /></a>
  <a href="#-语言支持与版本状态"><img src="https://img.shields.io/badge/繁體对齐-v1.11.1%20(693%2F693)-blue.svg" alt="繁體对齐状态" /></a>
  <a href="#-一键安装"><img src="https://img.shields.io/badge/平台-macOS%20(Apple%20Silicon)-orange.svg" alt="macOS" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/许可证-MIT-green.svg" alt="许可证" /></a>
  <a href="https://github.com/fxgl/steamac"><img src="https://img.shields.io/badge/上游原版-fxgl%2Fsteamac-lightgrey.svg" alt="上游仓库" /></a>
</p>

---

## 📖 项目简介

[FX Steam Launcher (steamac)](https://github.com/fxgl/steamac) 是一款 macOS 原生虚拟化启动器，允许在 Apple Silicon Mac 上直接运行原生 ARM64 SteamOS。

### 语言支持与版本状态

- **上游 v1.9+（当前最新 v1.11.1）**：上游自 v1.9 起已原生内置**简体中文 (`zh-Hans`)**（跟随 macOS 系统语言），但仍**未提供繁體中文 (`zh-Hant`)**，且无法独立于系统语言手动指定界面语言。本项目提供：
  - **繁體中文 (`zh-Hant`) 原生资源包**：已与上游 **v1.11.1** 全量对齐（`Localizable.strings` **693/693** 条、`InfoPlist.strings` **2/2** 条，覆盖设置全标签页、串流、游戏统计、着色器缓存与首次设置向导），遵循台湾/港澳 macOS 惯用术语（設定、預設、資料夾、磁碟、滑鼠、全螢幕、解析度等）。
  - **简繁显式语言选择**：无论 macOS 系统首选语言是什么，均可通过一键脚本为应用显式指定 `zh-Hans` 或 `zh-Hant`。
  - **绝不误覆盖新版二进制**：脚本检测到 v1.9+ 原生多语言架构时，不会触发历史版的二进制替换流程。
- **历史版本兼容（上游 ≤1.8）**：早期版本界面为纯英文，本仓保留了面向 ≤1.8 的独立预编译二进制补丁（移除了 Sentry Cocoa 追踪依赖，可执行文件体积由 **7.9 MB** 缩减至 **4.1 MB**）。该历史二进制不会用于 v1.9+ 及以上版本。
- **安全可逆与无损还原**：
  - 选择简体中文 (`--zh-hans`) 时，仅写入应用语言偏好，**不修改 App 包内任何文件**，100% 保留官方签名与 Apple 公证。
  - 选择繁體中文 (`--zh-hant`) 时，脚本会先将官方原版二进制、签名与公证票据备份至应用包外部目录，部署 `zh-Hant.lproj` 后保留原版权限（Hypervisor、音频输入等）进行本地重签名；运行 `uninstall.sh` 可 100% 无损恢复官方公证原态。

---

## 🚀 一键安装

打开 Mac 上的 **终端 (Terminal)** 应用程序，复制并粘贴运行以下任意一条命令即可：

### 方式 1：智能交互式安装（推荐）

直接运行以下命令，终端会提示你选择安装**简体中文**或**繁體中文**：

```bash
curl -fsSL https://raw.githubusercontent.com/Usagi53Q/fx-steam-launcher-zh/main/install.sh | bash
```

### 方式 2：单行静默指定版本安装

#### 显式启用简体中文 (Simplified Chinese)：
```bash
curl -fsSL https://raw.githubusercontent.com/Usagi53Q/fx-steam-launcher-zh/main/install.sh | bash -s -- --zh-hans
```

#### 安裝繁體中文資源包 (Traditional Chinese)：
```bash
curl -fsSL https://raw.githubusercontent.com/Usagi53Q/fx-steam-launcher-zh/main/install.sh | bash -s -- --zh-hant
```

> 💡 **使用提示**：安装完成后，打开 `/Applications/FX Steam Launcher.app`，在启动器运行时按下快捷键 **`⌘ ,`（Command + 逗号）** 即可打开设置面板。

### 方式 3：克隆仓库到本地安装

```bash
# 1. 克隆本仓库
git clone https://github.com/Usagi53Q/fx-steam-launcher-zh.git
cd fx-steam-launcher-zh

# 2. 运行一键安装脚本（可选择 简体 / 繁體）
./install.sh

# 或直接参数指定：
./install.sh --zh-hans   # 显式启用简体中文
./install.sh --zh-hant   # 安裝繁體中文
```

---

## 🔄 一键卸载与恢复官方原版

如需随时恢复为跟随系统语言的官方原版状态（并无损还原官方公证签名与票据），只需在终端中执行：

```bash
# 远程命令一键还原：
curl -fsSL https://raw.githubusercontent.com/Usagi53Q/fx-steam-launcher-zh/main/uninstall.sh | bash

# 或者在克隆的仓库目录中执行：
./uninstall.sh
```

---

## 📸 实机界面截图预览（已于上游 v1.11.1 实机验证）

<details open>
<summary><b>点击展开查看 v1.11.1 实机验证截图（繁體設定頁、遊戲統計頁與簡繁切換對照）</b></summary>
<br>

### v1.11.1 繁體中文實機介面與簡繁切換對照

| v1.11.1 一般設定（繁體中文） | v1.11.1 遊戲與統計設定（繁體中文） |
| :---: | :---: |
| <img src="docs/zh-Hant/settings-v1.11.1.png" width="400" /> | <img src="docs/zh-Hant/settings-games-v1.11.1.png" width="400" /> |

| v1.11.1 显式语言切换实机对照（左：简体中文 `zh-Hans` / 右：繁體中文 `zh-Hant`） |
| :---: |
| <img src="docs/zh-Hant/lang-switch-v1.11.1.png" width="800" /> |

<br>

### 历史版本分标签页截图参考

| 通用设置 (zh-Hans) | 显示设置 (zh-Hans) |
| :---: | :---: |
| <img src="docs/zh-Hans/settings-general.png" width="400" /> | <img src="docs/zh-Hans/settings-display.png" width="400" /> |

| 一般設定 (zh-Hant) | 顯示設定 (zh-Hant) |
| :---: | :---: |
| <img src="docs/zh-Hant/settings-general.png" width="400" /> | <img src="docs/zh-Hant/settings-display.png" width="400" /> |

</details>

---

## 🛠️ 项目目录结构

```text
fx-steam-launcher-zh/
├── install.sh                  # 智能一键安装脚本（v1.9+ 原生资源/语言切换；≤1.8 历史版兼容）
├── uninstall.sh                # 一键卸载还原脚本（恢复系统语言并无损还原官方签名与票据）
├── resources/                  # macOS 原生本地化语言资源包（对齐上游 v1.11.1）
│   ├── zh-Hans.lproj/          # 简体中文官方原生语言包参考（693 条）
│   └── zh-Hant.lproj/          # 繁體中文原生本地化語言包（693/693 全量對齊）
├── bin/                        # 历史版本预编译二进制核心（仅用于上游 ≤1.8，移除 Sentry Cocoa 依赖，4.1 MB）
│   ├── zh-Hans/steamac-vm      # 简体中文历史版独立核心
│   └── zh-Hant/steamac-vm      # 繁體中文歷史版獨立核心
├── docs/                       # 实机渲染截图
│   ├── zh-Hans/                # 简体中文截图资源
│   └── zh-Hant/                # 繁體中文截圖資源（含 v1.11.1 實機驗證截圖）
├── src/                        # 历史版本（≤1.8）Swift 本地化源码参考
├── entitlements.plist          # macOS Hypervisor 与硬件驱动安全权限声明
├── LICENSE                     # MIT 开源许可证
└── README.md                   # 项目使用说明文档
```

---

## ❓ 常见问题 (FAQ)

### Q1: 官方 1.9+ 已经内置简体中文，为什么还需要这个项目？
**A:**
1. 官方 v1.9+ 虽然内置了简体中文，但完全跟随 macOS 系统首选语言。若你的 Mac 系统语言是英文、日文等，官方启动器会显示英文；运行 `./install.sh --zh-hans` 可在不修改 App 文件的前提下将启动器显式锁定为简体中文。
2. 官方截至 v1.11.1 **仍未提供繁體中文 (`zh-Hant`)**，系统语言为繁體中文时也会回退为英文。本项目提供了与 v1.11.1 全量对齐（693/693）的繁體中文原生本地化资源包。

### Q2: 汉化安全吗？会影响签名或游戏存档吗？
**A:** 不会影响任何 SteamOS 虚拟磁盘、游戏文件或 Steam 云存档。关于应用签名：
1. **简体中文 (`--zh-hans`)**：仅设置应用 `AppleLanguages` 偏好，完全不改动 App 包内文件，100% 保留官方 Developer ID 签名与 Apple 公证。
2. **繁體中文 (`--zh-hant`)**：需要向 `Contents/Resources/` 注入 `zh-Hant.lproj`，因此脚本会先将官方原版二进制、签名和公证票据备份到 `~/Library/Application Support/fx-steam-launcher-zh/backup`，移除旧公证票据并保留原版全部权限（Hypervisor 等）完成本地重签名。随时运行 `uninstall.sh` 即可删除语言包并 100% 无损恢复官方公证原态。

### Q3: 繁体中文的术语翻译规范是怎样的？
**A:** 本项目的繁体中文版本遵循台湾/港澳 macOS 惯用术语（例如：設定、預設、資料夾、檔案、磁碟、滑鼠、全螢幕、解析度、著色器、快取、虛擬機器、進階、結束等），并严格保留全部格式占位符与专有名词。

---

## 📄 开源许可

本项目遵循 [MIT License](LICENSE) 开源协议。
上游原版 FX Steam Launcher 归属于 [fxgl/steamac](https://github.com/fxgl/steamac) 及其贡献者。
SteamOS 及 Steam 图标商标归属于 Valve Corporation。
