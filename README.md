# SpireAutopsy Companion

> Local AI coach, auto-play & post-run autopsy backend for **Slay the Spire 2**.
> 本地 AI 教练、自动打牌与赛后复盘（Autopsy）后端 —— 适用于《杀戮尖塔 2》。

Steam Workshop item / 创意工坊条目: **3853862673** — <https://steamcommunity.com/sharedfiles/filedetails/?id=3853862673>
Download / 下载: **[Releases → latest](https://github.com/futurezd/SpireAutopsy/releases/latest)** (`SpireAutopsy-Companion-<version>.zip`)

---

## 中文

自 v0.5.0 起，SpireAutopsy 的 Steam 创意工坊条目是**纯 C# 轻壳**（符合 Mega Crit 官方 Mod 安全规范）；
AI 推理、首次初始化、模型下载和赛后推演都在这个独立的「伴侣端」里运行。

### 两步上手

1. 订阅创意工坊条目 `3853862673`，并从 [Releases](https://github.com/futurezd/SpireAutopsy/releases/latest) 下载 `SpireAutopsy-Companion-0.5.0.zip`，解压到任意文件夹。
2. 启动伴侣端：
   - **Windows**：双击 `Start-SpireAutopsy.bat`
   - **macOS**：双击 `Start-SpireAutopsy.command`（首次如提示“无法验证开发者”，右键 → 打开；或终端运行 `chmod +x Start-SpireAutopsy.command && ./Start-SpireAutopsy.command`）

   首次启动会自动准备 Python 环境（约 1–5 分钟），之后窗口保持打开即可。
3. 进入游戏，按 **F9 →「环境与模型」**，显示「伴侣端已连接」后选你玩的角色下载模型。
   也可以用浏览器打开 <http://127.0.0.1:47811/> 查看状态、下载模型、打开复盘报告。

### 说明

- 停止：关闭窗口或按 Ctrl+C。重开游戏不需要重启伴侣端。
- 端口：默认游戏连接 `127.0.0.1:47810`、浏览器页面 `47811`；可在同目录新建 `companion.cfg`（`port=47810` / `web_port=47811`）或用 `--port` / `--web-port` 参数修改，游戏内 F9 里填同样的地址。
- 数据目录：Windows `%LOCALAPPDATA%\SpireAutopsy`；macOS `~/Library/Application Support/SpireAutopsy`。已下载的模型、初始化结果和复盘记录都会继续使用；删掉它即可彻底清理。
- **只监听本机 127.0.0.1，不对外开放，不上传任何东西。**

---

## English

Since v0.5.0 the Steam Workshop item is a pure C# mod (per Mega Crit's mod safety rules); the AI, first-run setup,
weight downloads and post-run simulations run in this separate **companion**.

### Quick start (2 steps)

1. Subscribe to Workshop item `3853862673`, download `SpireAutopsy-Companion-0.5.0.zip` from [Releases](https://github.com/futurezd/SpireAutopsy/releases/latest) and unzip it anywhere.
2. Start the companion:
   - **Windows**: double-click `Start-SpireAutopsy.bat`
   - **macOS**: double-click `Start-SpireAutopsy.command` (if macOS cannot verify the developer: right-click → Open, or run it in Terminal)

   The first start prepares Python by itself (1–5 min); keep the window open.
3. In game press **F9 → Setup & models**. When it shows "Companion connected", click your characters to download their models.
   <http://127.0.0.1:47811/> shows the same status, downloads and your review reports in a browser.

### Notes

- Stop: close the window or press Ctrl+C. It keeps running while you restart the game.
- Ports: `127.0.0.1:47810` for the game and `47811` for the browser page; change them in `companion.cfg` next to the launcher (`port=...` / `web_port=...`) or with `--port` / `--web-port`, and enter the same address in F9.
- Data folder: Windows `%LOCALAPPDATA%\SpireAutopsy`, macOS `~/Library/Application Support/SpireAutopsy`. Models, setup and run records are kept; delete it to clean up.
- **It listens on this computer only (127.0.0.1) and uploads nothing.**

---

License: MIT — see [LICENSE](LICENSE). Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
