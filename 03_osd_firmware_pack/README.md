# 03_osd_firmware_pack — S9 通用 5 栏多语言 OSD 固件包 / Universal 5-Tab Multi-Language OSD Pack

[中文](#中文) · [English](#english) · [v1.0.6 发布说明 (CN/EN)](RELEASE_NOTES_1.0.6.md)

![Latent Venus 宣传图](previews/promo_stable10_beta_zh_16x9.png)

## 中文

> **最新双语言包：`v1.0.6` — `S9_0210_1.0.6_CN.zip`（中文）/ `S9_0210_1.0.6_EN.zip`（纯英文 ASCII）**  
> **本版修复 `0x0118` / `0x011B` 在 NTSC 下无法起录的问题**（回退至 `0x00FB` 安全载体，恢复 `0x11E3F5910` `448×2142/ws60` 时序行；已通过 `P1058192.MOV` `0x0118` 与 `P1058191.MOV` `0x011B` 实拍验证输出 **`119.88p`** 全码率）。  
> **预期行为说明**：NTSC 下 **`0x0118` / `0x011B`** 的原厂 HUD 显示 **`FHD 100p`（`0x00FB`）** 为预期安全载体行为，实际录制封装仍为 `119.88p`，请勿手动改回 `FHD 120p`（`0x0177`）。  
> ⚠️ **7 个文件（含外置字库 `S9FONT.BIN`）**：`S9CORE.BIN` 软余量 **`20+ KiB`**，唤醒延迟 **`~84ms`**；完整继承 **23 档 `S9MOD.PKG`（22 个菜单可见项）**、5 栏菜单、4 档独立 HFR 100/120p、UHS-I SDR104 默认开启、17 点位拍照 `1/16000s`（`0x011C`）、PR #5 陀螺仪共存（默认 `OFF`）及 **`S9LOG.BIN`** 环形日志。  
> 解压**任一**语言包内全部 **7 个文件**到 SD 卡根目录即可。切勿混拷不同语言包或与旧版 / 独立 `prores_alli` / `sd_playback_fix` / `gyro_ibis_logger/S9AUTO.BIN` 混用。

### 版本选择表

| 语言 / 版本 | 压缩包 | 大小 | `S9CORE.BIN` | 状态 |
| --- | --- | ---: | ---: | --- |
| **中文界面 · 最新（`v1.0.6`）** | [S9_0210_1.0.6_CN.zip](S9_0210_1.0.6_CN.zip) | `53,144 B` (7 文件) | `38,288 B`（软余量 **`20,080 B`**） | 修复 `0x0118/0x011B` NTSC 起录；50/50 + 实拍 `P1058191/8192` PASS |
| **English UI · Latest (`v1.0.6`)** | [S9_0210_1.0.6_EN.zip](S9_0210_1.0.6_EN.zip) | `53,334 B` (7 文件) | `38,328 B`（软余量 **`20,040 B`**） | 纯 ASCII；修复 `0x0118/0x011B` NTSC 起录；50/50 PASS |
| **上一版归档（`v1.0.5`，7 文件）** | [CN](S9_0210_1.0.5_CN.zip) / [EN](S9_0210_1.0.5_EN.zip) | `53.1 KB` | `38.3 KB` | 存在 `0x0118/0x011B` NTSC `0x0177` 无法起录问题，请升级 `v1.0.6` |
| **日志解码工具（已更新）** | [decode_s9log.py](decode_s9log.py) | `5,487 B` | — | 解码 `A:\S9LOG.BIN`（支持 `0x06/0x2B/0x2C`） |
| **上一版归档（`v1.0.3`，6 文件）** | [CN](S9_0210_1.0.3_CN.zip) / [EN](S9_0210_1.0.3_EN.zip) | `52.7 KB` | `57.4 KB` | 内嵌字库；不含 `S9F1` 与 `v1.0.5` 唤醒提速 |
| **历史归档（`v1.0.1`，6 文件）** | [CN](S9_0210_1.0.1_CN.zip) / [EN](S9_0210_1.0.1_EN.zip) | `52 KB` | `57.1 KB` | 不含 SDR104 与 `1/16000s` 拍照快门 |
| **公测版归档（`v1.0-beta`）** | [CN](S9_0210_STABLE_1.0_BETA_CN.zip) / [EN](S9_0210_STABLE_1.0_BETA_EN.zip) | `51 KB` | `54.8 KB` | 不含 `v1.0.1–v1.0.5` 修复与新增功能 |
| **历史回退（`B_RC37` / `B_RC37_EN`，18 档）** | [CN](S9_0210_B_RC37.zip) / [EN](S9_0210_B_RC37_EN.zip) | `47 KB` | `53.2 KB` | 不含 RC38–RC39、低帧修复与四档独立 HFR |
| **历史回退（`B_RC31` / `B_RC31_EN`，15 档）** | [CN](S9_0210_B_RC31.zip) / [EN](S9_0210_B_RC31_EN.zip) | `36 KB` | `49.5 KB` | 历史包（不含 6:5 满高模式与陀螺仪 Tab） |
| **历史基线（2026-12-16 中文版）** | [S9MOD_OSD_最新固件包.zip](S9MOD_OSD_最新固件包.zip) | `135,748 B` | `43,588 B` | 早期原档保留 |

### 分辨率排序菜单（16 个可见视频项 + 还原项，3 页）

- **第 `1/3` 页**：`S2` `5952×2512` 6K 2.37:1 → `S21` `4608×3840` 4.6K 6:5 → `S14` `3840×2160` 4K OG 4:2:2 → `S4` `3840×1600` 4K 2.4:1 → `S5` `3840×1440` 4K 8:3 → `S7` `2976×1984` 3K OG 2976
- **第 `2/3` 页**：`S6` `2880×1920` 3K OG 2880 24–60p → **`HFR_OG` `2880×1920` 120p** → `S9` `2880×1152` 3K 5:2 24–60p → **`HFR_CS` `2880×1152` 120p** → `S10` `2880×960` 3K 3:1 24–60p → **`HFR_US` `2880×960` 120p**
- **第 `3/3` 页**：`S22` `2304×1920` 2.3K 6:5 24–60p → **`HFR_65` `2304×1920` 120p** → `S8` `1920×1280` 2K OG 120p → `S23` `1536×1280` 1.5K 6:5 120p → `恢复完全原厂`

### 部署步骤（**7 文件**）

1. 确认相机为 **FW 0210** 且已刷入 **State 8** 底座。
2. 解压 `S9_0210_1.0.6_CN.zip`（中文）或 `S9_0210_1.0.6_EN.zip`（英文），将全部 **7 个文件**复制到 SD 卡根目录：
   - `S9AUTO.BIN`、`S9CORE.BIN`、`S9MOD.PKG`、`S9MOD.CFG`、`S9GYRO.DAT`、`S9GYRO.CFG`（默认 `MODE=OFF\r\n`）、**`S9FONT.BIN`**（外置字库，缺省降级为纯 ASCII）。
3. 关机后**拆电池静置 30 秒**，装回电池正常开机。
4. 默认同时按 **`BACK + Q`** 唤醒（`扩展设置 → 唤醒按键` 可选 `BACK+Q` / `单按Q` / `2xBACK` / `2xQ`）。
5. **5 栏结构**：`视频模式`（16 项分辨率排序 + `恢复完全原厂`）· `画质解锁`（`S0B` / `S1` / `S18` / `ARRI LogC3 K1` / `ARRI LogC3 SOFT` / `照片快门 1/16000`）· `陀螺仪`（默认关闭，开启并选档后重启生效）· `扩展设置`（含 `SD LOG 开关`）· `系统管理`（已加载配置数 `22`）。
6. **回滚**：删除 SD 卡根目录上述 7 个文件 → 拔电池 30 秒 → 正常开机；或整套换回 `v1.0.3` / `v1.0.1`。

### 使用须知：关机后菜单无法唤醒的恢复方法

- **可能原因**：理论上可能是相机原厂某项设置抢占了扩展菜单的唤醒入口，目前暂未定位具体是哪一项设置引发冲突。
- **最稳定的恢复步骤**：
  1. 在相机菜单中**恢复默认出厂设置**；
  2. 关机后**断开数据线、拔出内存卡、扣下电池**（建议静置约 30 秒彻底断电）；
  3. 装回电池，**无卡开机启动一次**；
  4. 关机后重新插回内存卡，将模式拨盘切到**视频 M 档**再开机，即可正常唤醒。
- **欢迎反馈**：如果你能复现并确认具体是哪一项原厂设置或模式导致关机后无法唤醒，欢迎提交 Issue 告知。

### 完整更新日志与校验值

- **`v1.0.6` 发布说明**：[RELEASE_NOTES_1.0.6.md](RELEASE_NOTES_1.0.6.md)（修复 `0x0118/0x011B` NTSC 起录 + 预期 `FHD 100p` 载体说明 + 实拍校验）
- **SHA-256 清单**：[S9_0210_1.0.6_CN.json](S9_0210_1.0.6_CN.json)（CN） · [S9_0210_1.0.6_EN.json](S9_0210_1.0.6_EN.json)（EN）
- **历史发布说明**：[RELEASE_NOTES_1.0.5.md](RELEASE_NOTES_1.0.5.md) · [RELEASE_NOTES_1.0.3.md](RELEASE_NOTES_1.0.3.md) · [RELEASE_NOTES_1.0.1.md](RELEASE_NOTES_1.0.1.md) · [RELEASE_NOTES_STABLE_1.0_BETA.md](RELEASE_NOTES_STABLE_1.0_BETA.md) · [RELEASE_NOTES_B_RC37.md](RELEASE_NOTES_B_RC37.md)

![v1.0.5 Tab 0 BACK+Q 渲染](previews/v105_tab0_backq.png)
![v1.0.5 Tab 1 画质解锁](previews/v105_tab1_backq.png)

---

## English

> **Latest Dual-Language Release: `v1.0.6` (`S9_0210_1.0.6_EN.zip` pure-ASCII English & `S9_0210_1.0.6_CN.zip` Chinese) — 7 files incl. external `S9FONT.BIN`** — fixes **`0x0118` / `0x011B` NTSC recording failure** by reverting their NTSC carrier to **`0x00FB`** (hits hijacked `0x11E3F5910` `448×2142/ws60`). **Expected behavior**: in NTSC, HUD showing **`FHD 100p` (`0x00FB`)** on `0x0118` / `0x011B` is the required safe-carrier behavior; actual captured clips (`P1058192.MOV` / `P1058191.MOV`) record full-bitrate **`119.88p`**. Do not switch them back to `FHD 120p` (`0x0177`).

- **Latest English UI**: [S9_0210_1.0.6_EN.zip](S9_0210_1.0.6_EN.zip) (`53,334 B`, SHA-256 `28440e9f7c5f20e3899c7db02333869a574422563a82cfea8a41af73d0354751`)
- **Latest Chinese UI**: [S9_0210_1.0.6_CN.zip](S9_0210_1.0.6_CN.zip) (`53,144 B`, SHA-256 `e8d76d582876654195210681957b5dc578fcbacbaed68fcf11c01851d1fd6f77`)
- **Log Decoder**: [decode_s9log.py](decode_s9log.py) (`python -X utf8 decode_s9log.py S9LOG.BIN`)
- **Release notes & checksums**: [RELEASE_NOTES_1.0.6.md](RELEASE_NOTES_1.0.6.md) · [v1.0.5 archive](RELEASE_NOTES_1.0.5.md) · [v1.0.3 archive](RELEASE_NOTES_1.0.3.md) · [v1.0.1 archive](RELEASE_NOTES_1.0.1.md)
- **Previous fallbacks**: [v1.0.5 EN](S9_0210_1.0.5_EN.zip) / [CN](S9_0210_1.0.5_CN.zip) · [v1.0.3 EN](S9_0210_1.0.3_EN.zip) / [CN](S9_0210_1.0.3_CN.zip) · [v1.0.1 EN](S9_0210_1.0.1_EN.zip) / [CN](S9_0210_1.0.1_CN.zip) · [v1.0-beta EN](S9_0210_STABLE_1.0_BETA_EN.zip) / [CN](S9_0210_STABLE_1.0_BETA_CN.zip)

### Deployment (7 Files)
1. Ensure the camera runs **FW 0210** with the **State 8** base installed.
2. Extract **one** archive (`S9_0210_1.0.6_EN.zip` or `S9_0210_1.0.6_CN.zip`) and copy all **7 files** (`S9AUTO.BIN`, `S9CORE.BIN`, `S9MOD.PKG`, `S9MOD.CFG`, `S9GYRO.DAT`, `S9GYRO.CFG`, **`S9FONT.BIN`**) to the SD card root.
3. Never mix language packs or combine with older versions or standalone `S9AUTO.BIN` packs.
4. Power off, **remove the battery for 30 seconds**, reinstall, and boot normally.
5. Default wake: **`BACK + Q`** (`SETUP → WAKE KEY` supports `BACK+Q` / `Q` / `2xBACK` / `2xQ`).
6. **Rollback**: delete the 7 files from the SD card root, pull the battery for 30 seconds, and boot normally.

### Usage Notice: Recovering If the Menu Fails to Wake After Power Cycle

- **Likely cause**: A stock camera setting may be taking priority over / intercepting the OSD menu wake trigger; the exact conflicting setting is not yet identified.
- **Most reliable recovery steps**:
  1. **Reset the camera to factory default settings** in the stock menu.
  2. Power off, **disconnect the USB cable**, **remove the SD card**, and **remove the battery** (~30 seconds for full discharge).
  3. Reinsert the battery and **boot once without the SD card**.
  4. Power off, reinsert the SD card, switch the mode dial to **Video M mode**, and power on to wake normally.
- **Feedback welcome**: If you find which exact stock setting or mode triggers the wake failure, please open an Issue to report it.
