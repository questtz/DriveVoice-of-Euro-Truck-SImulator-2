# DriveVoice-of-Euro-Truck-SImulator-2
DriveVoice

**Offline bilingual voice control for Euro Truck Simulator 2.**  
**《欧洲卡车模拟2》离线中英双语语音助手。**

**Download / 下载：** [Latest Release / 最新版本](https://github.com/questtz/DriveVoice-of-Euro-Truck-SImulator-2/releases/latest) · **Current / 当前版本：** v0.4.17

---

## English

DriveVoice is a free, portable, offline voice assistant for Euro Truck Simulator 2. Two small Vosk speech-recognition models (Chinese and English) run entirely on your CPU — no account, no internet connection during normal use, and no recordings are saved. Just say **“Hey truck”** or **“小欧”** and drive.

The local lightweight speech model has limited recognition accuracy, so please try to speak clearly and with standard pronunciation.

### Highlights

- **67 bilingual voice commands** for lights, wipers, sun visor, windows, horn, retarder, cruise control, axles, camera, navigation, HUD and more.
- **Interface language:** switch between Chinese and English with the 中文 / EN control next to the title; the app saves the choice and restarts to apply it. The modern interface, guides and FAQ change language — voice commands always understand both.
- **Natural examples:** “Hey truck, turn on low beams” · “Hey truck, wipers two” · “Hey truck, lower visor” · “Hey truck, retarder three” · “Hey truck, toggle interface”.
- **Safe by default:** risky actions ask for confirmation, input is sent only while ETS2 is in the foreground, and UIPI permission problems are detected and reported.
- **Dedicated voice bindings:** installs F8-based chords into `controls.sii` with automatic backup and restore. Existing keyboard, wheel and gamepad mappings — including `cstm_mod_1` and all `joy.*` bindings — are left untouched.
- **Desktop + VR:** works with any microphone Windows exposes. PICO has been tested in practice; other headsets follow the same generic Windows audio path and have not been individually verified.
- **Lightweight:** roughly 0.3–0.5 GB RAM, about 13% of one CPU core while recognizing continuous speech, ~0.8 s model load. No GPU compute is used.
- **Portable + self-updating:** bundled Python runtime, models and dependencies. No Python installation required. Check GitHub Releases for updates from inside the app.

### Requirements

- Windows 10 / 11, 64-bit; AVX2-capable x64 CPU; no dedicated GPU required.
- About 133 MB download, about 287 MB extracted; 500 MB free space recommended.
- 0.3–0.5 GB RAM for the assistant (8 GB total recommended together with ETS2).
- Steam version of Euro Truck Simulator 2 1.62+ (tested on 1.62.4), launched at least once.
- A microphone recognised by Windows; VR headsets must expose their microphone to Windows.
- An administrator account is recommended — `DriveVoice.exe` automatically requests elevation via UAC when double-clicked.

### Quick start

1. Download `DriveVoice_Portable_v0.4.16.zip` from [Releases](https://github.com/questtz/DriveVoice-of-Euro-Truck-SImulator-2/releases/latest) and extract the whole archive to a writable folder. Do not run it from inside the ZIP or copy only the exe.
2. Double-click `DriveVoice.exe` and approve the UAC prompt. Wait for **正在本地监听 ● LIVE** (*Listening locally*).
3. Close ETS2 first. If the top-right badge shows `0 / 55`, click **安装语音键位** (*Install voice bindings*) and wait for `55 / 55`.
4. Start ETS2 and click its window to keep it in the foreground. The footer should read **欧卡2在前台 · 语音按键可发送** (*ETS2 is in the foreground · voice keys can be sent*).
5. Say **“Hey truck”**, wait for the beep, then say **“turn on low beams”** — or say **“Hey truck, turn on low beams”** in one go.

### Good to know

- **Sun visor:** “lower visor / raise visor” holds the key for about **6 seconds**. Wait for the log to show 已执行 (*executed*) before the next command.
- **Wipers:** position 1 is the **rain-sensor / intermittent** position. It may not move in dry weather or very light rain — say **“wipers two”** for immediate continuous wiping.
- **Risk actions** (engine, parking brake, differential lock, gear selection, trailer attach/detach) need **“confirm”** within 5 seconds, or a click on the orange button.
- **Voice binding installation** must be done with ETS2 closed. The installer backs up `controls.sii` first; `cstm_mod_1` and `joy.*` are never modified.
- **Bundled guides are in Chinese:** `快速上手.png`, `使用教程.png`, `快速上手.md`, `使用教程.md` / `TUTORIAL_CN.md`. `COMMAND_REFERENCE.md` lists all 67 bilingual commands.

### Updating

Click **检查更新** (*Check for Updates*) next to the version number in the app header. It reads the latest GitHub Release, shows the release notes, downloads the ZIP, verifies its **SHA-256**, then exits, replaces program files while preserving `config.json` and `backups/`, and restarts. Only this action uses the network; voice recognition stays fully offline.

### Privacy

Speech is processed locally. No cloud service, no account, no telemetry, and no recording is written to disk. Only local configuration, logs and update files are created.

### Notes

- The Vosk models are lightweight keyword recognisers, not an LLM: they understand the listed commands and their synonyms, not free-form conversation.
- Tested on Windows 11 with ETS2 1.62.4 and a PICO headset. Other headsets, game versions and hardware are not individually verified.
- An unofficial fan project — not affiliated with or endorsed by SCS Software. Third-party components retain their own licenses; see `THIRD_PARTY_NOTICES.md` inside the portable package.

---

## 中文

**DriveVoice** 是一款面向《欧洲卡车模拟2》的免费便携式离线语音助手。喊 **“小欧”** 或 **“Hey truck”**，即可用语音控制灯光、雨刮、遮阳板、车窗、喇叭、缓速器、巡航、车桥、视角、导航和 HUD 等 67 条口令。语音识别由本机 CPU 上的 Vosk 中英文小型模型完成，无需账号、无需联网，也不保存录音。

本地语音小模型识别度不是很高，所以要尽量保证发音清晰标准

### 功能亮点

- **67 条中英文口令**：覆盖灯光、雨刮、遮阳板、车窗、喇叭、缓速器、巡航、车桥、视角、导航、HUD 等。
- **界面中英文切换**：主界面标题右侧的“中文 / EN”按钮可切换现代界面的中文或英文，点击后自动保存并重启生效；界面、内置指南与常见问题都会切换，语音口令始终同时支持中英文。
- **两种唤醒词**：中文“小欧 / 晓欧”，英文“Hey truck”；唤醒后 10 秒内可连续说多条口令。
- **安全保护**：危险操作需要二次确认；只有欧卡2在前台时才发送按键；Windows UIPI 权限不足时会明确提示。
- **专用语音键位**：通过 F8 组合键发送动作，自动备份与恢复 `controls.sii`；不改动原有键盘、方向盘和手柄映射，也不触碰 `cstm_mod_1` 与任何 `joy.*` 绑定。
- **桌面与 VR 通用**：支持 Windows 能识别的任意麦克风。PICO 已实机验证；Meta Quest、Valve Index、Virtual Desktop 等其他头显使用同一通用流程，未逐型号实测。
- **轻量低占用**：运行时内存约 0.3–0.5 GB，连续语音识别约占单核 13%，中英双模型加载约 0.8 秒，不调用 GPU 计算。
- **便携且可自动更新**：内置 Python、离线模型与依赖，无需安装 Python；软件内可检查 GitHub Releases 并一键更新。

### 配置要求

- Windows 10 / 11，64 位；支持 AVX2 的 x64 CPU；无需独立显卡。
- 安装包约 133 MB，完整解压约 287 MB；建议预留 500 MB 空间。
- 助手自身约占 0.3–0.5 GB 内存；连同欧卡2，建议整机 8 GB 以上。
- Steam 版《欧洲卡车模拟2》1.62 及以上（已在 1.62.4 实测），且至少启动过一次。
- 一个 Windows 能识别的麦克风；使用 VR 时，头显或串流软件需把麦克风暴露给 Windows。
- 建议使用管理员账户：双击 `DriveVoice.exe` 后，Windows 会自动弹出 UAC 提示，点“是”即可。

### 快速开始

1. 从 [Releases](https://github.com/questtz/DriveVoice-of-Euro-Truck-SImulator-2/releases/latest) 下载 `DriveVoice_Portable_v0.4.16.zip`，完整解压到桌面、文档等可写目录。不要直接在压缩包内运行，也不要只复制 exe。
2. 双击 `DriveVoice.exe`，在 UAC 弹窗点“是”，等待界面显示 **正在本地监听 ● LIVE**。
3. 先完全退出欧卡2。右上角显示 `0 / 55` 时，点击 **安装语音键位**，等它变成 `55 / 55`。
4. 启动欧卡2，点击游戏窗口让它保持前台；底部应显示 **欧卡2在前台 · 语音按键可发送**。
5. 说 **“小欧”**，听到提示音后说 **“打开近光灯”**；也可以一句说完 **“小欧，打开近光灯”**。

### 使用提示

- **遮阳板**：“放下遮阳板 / 收起遮阳板”按住约 **6 秒**；等日志出现“已执行”再说下一条。
- **雨刮一档＝雨量感应/间歇档**：干燥或小雨时可能不转，想立即连续刮请说 **“雨刮二档”**。
- **危险操作**：发动机启停、手刹、差速锁、挡位切换、挂车连接/分离需在 5 秒内说“确认 / confirm”或点击橙色按钮。
- **安装语音键位**前要先退出游戏；安装程序会先备份 `controls.sii`，不会修改 `cstm_mod_1` 和 `joy.*`。
- **便携包内附带**：`快速上手.png`、`使用教程.png`、`快速上手.md`、`使用教程.md` / `TUTORIAL_CN.md`；完整 67 条中英文口令见 `COMMAND_REFERENCE.md`。

### 检查更新

点击主界面标题右侧的 **“检查更新”**。软件会读取 GitHub Releases 的最新版本，显示更新说明，确认后下载 ZIP 并校验 **SHA-256**，然后退出旧版、替换程序文件（保留 `config.json` 与 `backups/`）并自动重启。只有点击该按钮时才会联网，日常语音识别仍完全离线。

### 隐私

语音只在本机处理；没有云端服务、没有账号、没有遥测，也不会把录音写入磁盘。仅生成本地配置、日志和更新文件。

### 其他说明

- Vosk 是轻量关键词识别模型，不是大语言模型；它理解口令表及同义说法，不适合自由对话。
- 已在 Windows 11、欧卡2 1.62.4 和 PICO 设备上实测；其他头显、游戏版本和硬件未逐一验证。
- 本项目为非官方爱好者工具，与 SCS Software 无关联，也未获其认可；第三方组件保留各自许可，详见便携包内 `THIRD_PARTY_NOTICES.md`。
