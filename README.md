# SPT 离线版启动器 / SPT Offline Launcher

一个用于 SPT（Single Player Tarkov）的中英文双语一键启动器。
A bilingual (Chinese / English) one-click launcher for SPT (Single Player Tarkov).

![version](https://img.shields.io/badge/version-1.3.0-blue)
![platform](https://img.shields.io/badge/platform-Windows%20x64-lightgrey)
![license](https://img.shields.io/badge/license-MIT-green)

---

## 中文说明

### 功能

- **一键进游戏**：点击「开始游戏」→ 自动启动服务器（SPT.Server.exe）→ 等待就绪 → 直接启动
  `EscapeFromTarkov.exe` 进入游戏，不再弹出 SPT.Launcher。
- **档案管理**：自动读取服务器存档列表，下拉切换；内置「新建档案」对话框，可直接建号。
- **自动识别**：自动查找 `SPT_Runtime` 目录，读取游戏版本、服务端版本与实际端口。
- **中英文切换**：左下角「中文 / English」一键切换整个界面，选择会被记住。
- **智能退出**：关闭启动器时自动结束由它拉起的服务器（可在设置中关闭）。
- **深色 BSG 风格界面**，支持高 DPI。

### 使用方法

1. 解压后双击 `SPTLauncher.exe`。
2. 首次运行会自动查找 SPT 目录；若未找到，请在「设置」中手动指定
   `SPT_Runtime\SPT.Server.exe`。
3. 没有存档时点击「新建档案」，输入用户名（至少 3 个字符）并选择版本。
4. 选择档案后点击「开始游戏」，游戏会直接启动。
5. 游戏中请保持启动器运行（会自动最小化），它负责保持服务器在线。

### 系统要求

| 版本 | 要求 |
|---|---|
| `SPTLauncher.exe`（自包含，约 50 MB） | Windows 10/11 x64，无需安装任何运行时 |
| `SPTLauncher-slim.exe`（精简版，约 220 KB） | Windows 10/11 x64 + [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) |

> SPT 服务端本身依赖 .NET 10，因此游戏环境通常已具备运行时。

### 工作原理

启动器通过 SPT 服务器的本地接口完成档案操作，然后以标准参数直接启动游戏：

```
GET  https://127.0.0.1:6969/launcher/v2/profiles
GET  https://127.0.0.1:6969/launcher/v2/types
PUT  https://127.0.0.1:6969/launcher/v2/register  {"username":"...","edition":"..."}
PUT  https://127.0.0.1:6969/launcher/v2/login     {"username":"..."}

EscapeFromTarkov.exe -force-gfx-jobs native -token=<profileId>
  -config={'BackendUrl':'https://127.0.0.1:6969','Version':'live','MatchingVersion':'live'}
```

### 配置文件

设置保存在 `%APPDATA%\SPT启动器\settings.ini`，删除该文件即可恢复默认。

### 常见问题

- **杀毒软件误报**：本程序为 .NET 自编译程序，个别杀软可能提示风险，请加入信任。
- **找不到服务器**：在「设置」中点击「自动检测路径」，或手动浏览选择 `SPT.Server.exe`。
- **端口不是 6969**：启动器会自动读取 `SPT_Data\configs\http.json` 中的实际端口。

---

## English

### Features

- **One-click launch**: starts the SPT server, waits until it is ready, then launches
  `EscapeFromTarkov.exe` directly — no more SPT.Launcher window.
- **Profile management**: automatically loads the profile list from the server, switch with
  the dropdown, or create a new profile in the built-in dialog.
- **Auto-detection**: finds the `SPT_Runtime` folder and reads game version, server version
  and the actual port.
- **Chinese / English UI**: toggle with the buttons at the bottom-left; your choice is saved.
- **Clean shutdown**: the server started by the launcher is stopped when you close it
  (configurable).
- **Dark BSG-style UI** with high-DPI support.

### Usage

1. Extract and run `SPTLauncher.exe`.
2. On first run the launcher searches for SPT automatically. If it fails, pick
   `SPT_Runtime\SPT.Server.exe` manually under **Settings**.
3. With no profiles yet, click **New profile**, enter a username (3+ characters) and pick
   an edition.
4. Select a profile and press **Start Game** — the game launches directly.
5. Keep the launcher running while playing (it minimizes itself); it keeps the server alive.

### Requirements

| Build | Requirement |
|---|---|
| `SPTLauncher.exe` (self-contained, ~50 MB) | Windows 10/11 x64, no runtime needed |
| `SPTLauncher-slim.exe` (~220 KB) | Windows 10/11 x64 + [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) |

> The SPT server itself requires .NET 10, so the runtime is usually already installed.

### How it works

The launcher uses the SPT server's local API for profile operations and then starts the game
with the standard arguments shown above.

### Configuration

Settings live in `%APPDATA%\SPT启动器\settings.ini`. Delete the file to reset.

### Troubleshooting

- **Antivirus warning**: this is a self-built .NET app; add it to your AV exclusions if needed.
- **Server not found**: use **Auto detect** in Settings, or browse to `SPT.Server.exe`.
- **Custom port**: the launcher reads the real port from `SPT_Data\configs\http.json`.

---

## Build from source / 从源码构建

```bash
cd Source
# Self-contained single file
dotnet publish -c Release -r win-x64 --self-contained true \
  -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true \
  -o ../build/self-contained

# Framework-dependent single file
dotnet publish -c Release -r win-x64 --self-contained false \
  -p:PublishSingleFile=true -o ../build/slim
```

Requirements: .NET SDK 10.0+ / 需要 .NET SDK 10.0 或更高版本。

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer / 免责声明

This project is a third-party tool for SPT. SPT and Escape from Tarkov are the property of
their respective owners. Use at your own risk.
本项目为 SPT 第三方工具，与 Battlestate Games 及 SPT 官方无关。使用风险自负。
