# 03_osd_firmware_pack — S9 通用 5 栏多语言 OSD 固件包 / Universal 5-Tab Multi-Language OSD Pack

[中文](#中文) · [English](#english) · [v1.0.3 发布说明 (CN/EN)](RELEASE_NOTES_1.0.3.md)

![Latent Venus 宣传图](previews/promo_stable10_beta_zh_16x9.png)

## 中文

> **最新双语言包：`v1.0.3` — `S9_0210_1.0.3_CN.zip`（中文）/ `S9_0210_1.0.3_EN.zip`（纯英文 ASCII）**  
> 同一套 **23 档 `S9MOD.PKG`**（**22 个菜单可见项**：16 个按分辨率降序排列的视频档 + 6 个独立画质解锁档，隐藏兼容槽 `S12`）、5 栏菜单（含独立「陀螺仪」Tab，PR #5 v1.7 默认 `MODE=OFF`）、**4 档独立 HFR 100/120p**、低帧几何/唤醒野指针/开机继承/NTSC 高帧 `0x0177` 修复、**UHS-I SDR104 默认开启**、**17 点位拍照电子快门 `1/16000s`（`0x011C`）**，以及默认关闭的可开关 **`S9LOG.BIN`** 二进制环形日志。  
> 解压**任一**语言包内全部 **6 个文件**到 SD 卡根目录即可。切勿混拷不同语言包或与旧版 / 独立 `prores_alli` / `sd_playback_fix` / `gyro_ibis_logger/S9AUTO.BIN` 混用。

### 版本选择表

| 语言 / 版本 | 压缩包 | 大小 | `S9CORE.BIN` | 状态 |
| --- | --- | ---: | ---: | --- |
| **中文界面 · 最新（`v1.0.3`）** | [S9_0210_1.0.3_CN.zip](S9_0210_1.0.3_CN.zip) | `52,739 B` | `57,404 B`（软余量 `964 B`） | 36/36 + Hesperus `M 16000` PASS（待真机实拍） |
| **English UI · Latest (`v1.0.3`)** | [S9_0210_1.0.3_EN.zip](S9_0210_1.0.3_EN.zip) | `52,971 B` | `57,444 B`（软余量 `924 B`） | 纯 ASCII；36/36 PASS（待真机实拍） |
| **日志解码工具** | [decode_s9log.py](decode_s9log.py) | `4,840 B` | — | 解码 `A:\S9LOG.BIN`（兼容 TEST8–v1.0.3） |
| **上一版归档（`v1.0.1`）** | [CN](S9_0210_1.0.1_CN.zip) / [EN](S9_0210_1.0.1_EN.zip) | `52 KB` | `57.1 KB` | 不含 UHS-I SDR104 与 `1/16000s` 拍照快门 |
| **公测版归档（`v1.0-beta`）** | [CN](S9_0210_STABLE_1.0_BETA_CN.zip) / [EN](S9_0210_STABLE_1.0_BETA_EN.zip) | `51 KB` | `54.8 KB` | 不含 `v1.0.1–v1.0.3` 修复与新增功能 |
| **历史回退（`B_RC37` / `B_RC37_EN`，18 档）** | [CN](S9_0210_B_RC37.zip) / [EN](S9_0210_B_RC37_EN.zip) | `47 KB` | `53.2 KB` | 不含 RC38–RC39、低帧修复与四档独立 HFR |
| **历史回退（`B_RC31` / `B_RC31_EN`，15 档）** | [CN](S9_0210_B_RC31.zip) / [EN](S9_0210_B_RC31_EN.zip) | `36 KB` | `49.5 KB` | 历史包（不含 6:5 满高模式与陀螺仪 Tab） |
| **历史基线（2026-12-16 中文版）** | [S9MOD_OSD_最新固件包.zip](S9MOD_OSD_最新固件包.zip) | `135,748 B` | `43,588 B` | 早期原档保留 |

### 分辨率排序菜单（16 个可见视频项 + 还原项，3 页）

- **第 `1/3` 页**：`S2` `5952×2512` 6K 2.37:1 → `S21` `4608×3840` 4.6K 6:5 → `S14` `3840×2160` 4K OG 4:2:2 → `S4` `3840×1600` 4K 2.4:1 → `S5` `3840×1440` 4K 8:3 → `S7` `2976×1984` 3K OG 2976
- **第 `2/3` 页**：`S6` `2880×1920` 3K OG 2880 24–60p → **`HFR_OG` `2880×1920` 120p** → `S9` `2880×1152` 3K 5:2 24–60p → **`HFR_CS` `2880×1152` 120p** → `S10` `2880×960` 3K 3:1 24–60p → **`HFR_US` `2880×960` 120p**
- **第 `3/3` 页**：`S22` `2304×1920` 2.3K 6:5 24–60p → **`HFR_65` `2304×1920` 120p** → `S8` `1920×1280` 2K OG 120p → `S23` `1536×1280` 1.5K 6:5 120p → `恢复完全原厂`

### 部署步骤（6 文件）

1. 确认相机为 **FW 0210** 且已刷入 **State 8** 底座。
2. 解压 `S9_0210_1.0.3_CN.zip`（中文）或 `S9_0210_1.0.3_EN.zip`（英文），将全部 **6 个文件**复制到 SD 卡根目录：
   - `S9AUTO.BIN`、`S9CORE.BIN`、`S9MOD.PKG`、`S9MOD.CFG`、`S9GYRO.DAT`、`S9GYRO.CFG`（默认 `MODE=OFF\r\n`）。
3. 关机后**拆电池静置 30 秒**，装回电池正常开机。
4. 默认同时按 **`BACK + Q`** 唤醒（`扩展设置 → 唤醒按键` 可选 `BACK+Q` / `单按Q` / `2xBACK` / `2xQ`）。
5. **5 栏结构**：`视频模式`（16 项分辨率排序 + `恢复完全原厂`）· `画质解锁`（`S0B` / `S1` / `S18` / `ARRI LogC3 K1` / `ARRI LogC3 SOFT` / `照片快门 1/16000`）· `陀螺仪`（默认关闭，开启并选档后重启生效）· `扩展设置`（含 `SD LOG 开关`）· `系统管理`（已加载配置数 `22`）。
6. **回滚**：删除 SD 卡根目录上述 6 个文件 → 拔电池 30 秒 → 正常开机；或整套换回 `v1.0.1` / `B_RC37`。

### 完整更新日志与校验值

- **`v1.0.3` 发布说明**：[RELEASE_NOTES_1.0.3.md](RELEASE_NOTES_1.0.3.md)（`v1.0.1 → v1.0.3` 根因修复、验证与贡献致谢）
- **SHA-256 清单**：[S9_0210_1.0.3_CN.json](S9_0210_1.0.3_CN.json)（CN） · [S9_0210_1.0.3_EN.json](S9_0210_1.0.3_EN.json)（EN）
- **历史发布说明**：[RELEASE_NOTES_1.0.1.md](RELEASE_NOTES_1.0.1.md) · [RELEASE_NOTES_STABLE_1.0_BETA.md](RELEASE_NOTES_STABLE_1.0_BETA.md) · [RELEASE_NOTES_B_RC37.md](RELEASE_NOTES_B_RC37.md)

![v1.0.3 OSD 开启照片快门 1/16000](previews/v103_osd_staged.png)
![Hesperus 原厂对照 M 8000](previews/v103_m_stock_8000.png)
![Hesperus v1.0.3 M 16000](previews/v103_m_cfg_16000.png)

---

## English

> **Latest Dual-Language Release: `v1.0.3` (`S9_0210_1.0.3_EN.zip` pure-ASCII English & `S9_0210_1.0.3_CN.zip` Chinese)** — 23 PKG profiles (**22 visible menu items**: 16 resolution-sorted video modes incl. **4 independent HFR 100/120p modes** + 6 quality unlocks incl. **17-site photo `1/16000s`**; duplicate `S12` hidden), **5 tabs** (dedicated `GYRO` tab with PR #5 v1.7, default `MODE=OFF`), **UHS-I SDR104 enabled by default**, `v1.0.1` wake/boot/NTSC HFR fixes, and toggleable `S9LOG.BIN` binary ring logger.

- **Latest English UI**: [S9_0210_1.0.3_EN.zip](S9_0210_1.0.3_EN.zip) (`52,971 B`, SHA-256 `df5d3923f3e48e8fe8e3c732a84fac29fb36ebef9713cb297fe38b0004c1cd3b`)
- **Latest Chinese UI**: [S9_0210_1.0.3_CN.zip](S9_0210_1.0.3_CN.zip) (`52,739 B`, SHA-256 `dea31cf120c568e75f4d538ef6506d4d350fabdf3ec338c3b1c8fec30858c0c9`)
- **Log Decoder**: [decode_s9log.py](decode_s9log.py) (`python -X utf8 decode_s9log.py S9LOG.BIN`)
- **Release notes & checksums**: [RELEASE_NOTES_1.0.3.md](RELEASE_NOTES_1.0.3.md) · [v1.0.1 archive](RELEASE_NOTES_1.0.1.md) · [v1.0-beta archive](RELEASE_NOTES_STABLE_1.0_BETA.md)
- **Previous fallbacks**: [v1.0.1 EN](S9_0210_1.0.1_EN.zip) / [CN](S9_0210_1.0.1_CN.zip) · [v1.0-beta EN](S9_0210_STABLE_1.0_BETA_EN.zip) / [CN](S9_0210_STABLE_1.0_BETA_CN.zip) · [B_RC37_EN](S9_0210_B_RC37_EN.zip) / [B_RC37](S9_0210_B_RC37.zip)

### Deployment (6 Files)
1. Ensure the camera runs **FW 0210** with the **State 8** base installed.
2. Extract **one** archive (`S9_0210_1.0.3_EN.zip` or `S9_0210_1.0.3_CN.zip`) and copy all **6 files** (`S9AUTO.BIN`, `S9CORE.BIN`, `S9MOD.PKG`, `S9MOD.CFG`, `S9GYRO.DAT`, `S9GYRO.CFG`) to the SD card root.
3. Never mix language packs or combine with older versions or standalone `S9AUTO.BIN` packs.
4. Power off, **remove the battery for 30 seconds**, reinstall, and boot normally.
5. Default wake: **`BACK + Q`** (`SETUP → WAKE KEY` supports `BACK+Q` / `Q` / `2xBACK` / `2xQ`).
6. **Rollback**: delete the 6 files from the SD card root, pull the battery for 30 seconds, and boot normally.
