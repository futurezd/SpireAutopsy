# SpireAutopsy

《杀戮尖塔 2》（Slay the Spire 2）本地 AI 教练、代打与赛后复盘 Mod。  
Local AI coach, auto-play & post-run autopsy mod for **Slay the Spire 2**.

- **最新下载 / Latest Release**：https://github.com/futurezd/SpireAutopsy/releases/latest
- **Steam 创意工坊 / Steam Workshop**：https://steamcommunity.com/sharedfiles/filedetails/?id=3853862673

---

## 安装方式（二选一，请勿同时启用）

### 方式一：GitHub 一键整合版（推荐 · 不用分开启动）

下载 [`SpireAutopsy-AllInOne-0.5.0.zip`](https://github.com/futurezd/SpireAutopsy/releases/latest)，Mod 自带本地 AI 服务，**开游戏自动启动，关游戏自动退出**（不常驻后台、不开机自启）：

1. 把压缩包里的 `SpireAutopsy` 文件夹整个解压到游戏的 `mods/` 目录：
   - **Windows**：`<Steam>\steamapps\common\Slay the Spire 2\mods\SpireAutopsy\`
   - **macOS**：Steam 右键游戏 → 管理 → 浏览本地文件 → 右键 `SlayTheSpire2.app` → 显示包内容 → `Contents/MacOS/mods/SpireAutopsy/`
   - 解压后目录内应直接看到 `SpireAutopsy.dll`、`SpireAutopsy.json`、`server/`、`host-kit/`、`vocab/`。
   - ⚠️ **注意**：如果你此前在 Steam 创意工坊订阅过 SpireAutopsy，请先取消订阅（或在游戏 Mod 列表中禁用），两者 Mod ID 相同，不能同时启用。
2. 直接启动游戏。首次运行会自动准备 Python 与 AI 组件（约 1–5 分钟，仅需一次；无 Python 时自动下载便携版 Python 3.11）。
3. 游戏内按 **F9 → 环境与模型**，待显示「本地 AI 服务运行中」后，按角色下载模型权重即可。

### 方式二：Steam 创意工坊 + 独立伴侣端

[Steam 创意工坊条目 `3853862673`](https://steamcommunity.com/sharedfiles/filedetails/?id=3853862673) 为符合 Mega Crit 官方审核规范的纯 C# 轻壳，需要搭配独立伴侣端运行本地 AI 服务：

1. 在 Steam 创意工坊订阅 `SpireAutopsy`（`3853862673`）。
2. 在 [Releases](https://github.com/futurezd/SpireAutopsy/releases/latest) 下载 `SpireAutopsy-Companion-0.5.0.zip` 解压到任意文件夹。
3. 启动伴侣端并保持窗口打开：
   - **Windows**：双击 `Start-SpireAutopsy.bat`
   - **macOS**：双击 `Start-SpireAutopsy.command`（如系统提示无法验证开发者，右键 → 打开）
4. 启动游戏，按 **F9 → 环境与模型** 下载角色模型（也可浏览器打开 `http://127.0.0.1:47811/` 查看状态与复盘报告）。

---

## Installation (Choose ONE — Do NOT Enable Both)

### Option 1: GitHub All-in-One (Recommended — Single Launch)

Download `SpireAutopsy-AllInOne-0.5.0.zip` from [Latest Release](https://github.com/futurezd/SpireAutopsy/releases/latest). The mod bundles its local AI server, starts it automatically with the game, and stops it cleanly when the game closes (no background daemon, no OS startup item):

1. Unzip the `SpireAutopsy` folder into the game's `mods/` directory:
   - **Windows**: `<Steam>\steamapps\common\Slay the Spire 2\mods\SpireAutopsy\`
   - **macOS**: Steam → right-click the game → Manage → Browse local files → right-click `SlayTheSpire2.app` → Show Package Contents → `Contents/MacOS/mods/SpireAutopsy/`
   - ⚠️ Unsubscribe or disable the Steam Workshop version first (same mod ID).
2. Launch Slay the Spire 2. First start prepares Python and AI dependencies automatically (1–5 min, once).
3. Press **F9 → Setup & models** in game and download weights for the characters you play.

### Option 2: Steam Workshop + Companion

The [Steam Workshop mod (`3853862673`)](https://steamcommunity.com/sharedfiles/filedetails/?id=3853862673) is a pure C# shell complying with Mega Crit's mod rules. Pair it with `SpireAutopsy-Companion-0.5.0.zip`:

1. Subscribe to `SpireAutopsy` (`3853862673`) on Steam Workshop.
2. Download and unzip `SpireAutopsy-Companion-0.5.0.zip` anywhere.
3. Run `Start-SpireAutopsy.bat` (Windows) or `Start-SpireAutopsy.command` (macOS).
4. Launch the game and press **F9 → Setup & models** (or open `http://127.0.0.1:47811/`).

---

## 隐私、数据与许可 / Privacy, Data & License

- **100% 本地运行 / Local-only**：仅监听本机 `127.0.0.1`（游戏连接端口 `47810`，状态页 `47811`），不对外开放、不上传任何数据。
- **共用数据目录 / Shared Data Folder**：一键整合版与伴侣端共用同一数据目录（Windows：`%LOCALAPPDATA%\SpireAutopsy`；macOS：`~/Library/Application Support/SpireAutopsy`），已下载的模型权重与复盘记录自动沿用；卸载时删除该目录即可彻底清理。
- 详见 [LICENSE](./LICENSE) 与 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。
