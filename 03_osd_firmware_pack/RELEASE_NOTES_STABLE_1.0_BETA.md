# Release Notes — 稳定版公测 1.0 (`STABLE_1.0_BETA_CN` / `STABLE_1.0_BETA_EN`)

[中文](#中文) · [English](#english)

![Latent Venus 稳定版公测 1.0 宣传图](previews/promo_stable10_beta_zh_16x9.png)

---

## 中文

**版本标识**：**稳定版公测 1.0**（`STABLE_1.0_BETA_CN` 中文 UI / `STABLE_1.0_BETA_EN` 纯英文 ASCII UI）  
**适用机型**：Panasonic LUMIX DC-S9（FW 0210，已刷入 State 8 持久化底座）  
**安全性质**：纯 RAM 运行期 SD 卡包（**零 Flash / eMMC / EEPROM 写入**，`0x10F810000..0x10F9163FF` 零触碰）；删除卡根 6 个文件并拆电池 30 秒即可彻底恢复原厂。  
**公测说明**：本版整合了 `RC37 → RC38 → RC39 → TEST1–TEST5 → RC51–RC52 → TEST6` 的全部修复与四档独立 HFR 模式；已完成全套离线/Unicorn 与 Hesperus v0.8.1 验证，**仍属公测版，欢迎反馈各档真机实拍成片与省电唤醒表现**。

### 核心更新（`RC37 → 稳定版公测 1.0`）

| 阶段 | 重要更新 |
| --- | --- |
| **`RC38`** | **关机免拔电池**：三个钩子（按键分发、载体读取、RecQuality 设置）实现同版/跨版 `S9A2` 原地自愈，`WAKE_ARMED=2`/`DRAIN` 增加超时看门狗，`M3_HW_RESTORE_ERR` 改为单次退避。**C1/C2/C3 稳锁**：废弃易被 `memcpy` 误触发的 `0x10F81FBAC` 轮询，改钩原厂唯一入口 `SetRecQuality@0x11C8B65B0` + 同载体两段式 Bounce。**`S4`/`S5` 真裁切**：补齐全部 16 个 `LUT_DRV_BASE` 槽（`0x0C`）与遗漏 `ISP_CROP` 列。**Plane `0x15` 硬件半透明**：三种背景风格（深色半透 `0xB8` / 纯黑实底 `0xFF` / 通透悬浮 `0x68`）真正透出实时取景。 |
| **`RC39`** | **边界与暖重启加固**：严格收紧 `__hook_is_ours` 至 `[0x110000000, 0x120000000)` 与 `body_len <= 0x10000`；对称化 `__hm_wait` 钩子愈合；`__entry -> __already` 防暖重启池基址/任务 ID 复用误判。**跨制式闭环**：P05 只读表驱动手动帧率保活、MP4 忽略、`NTSC/PAL/24Hz` 与 `MP4 → MOV` 自动重配、以及 `__m3_switch` 载体失败原子回滚。**OSD 渲染提速 `3.81×`**：`__osd_fill` 升级 128-bit `stp`（`5.28×` 加速），4 条边带替代全屏预填充，像素输出零差异。 |
| **`TEST1–TEST4`** | **3K/2.3K 全切 UHD 底座**：`S6`/`S7`/`S9`/`S10`/`S22` 统一运行在 UHD 24–60p 载体族并补齐低帧 HEVC 描述符；`S22` LV 输入契约修正为 16:9 → 6:5 重映射。**菜单去重**：隐藏重复的 `S12`（`0x010C`）菜单行（保留兼容槽），仅留原厂 `S6`（`0x0106`）。**手动降帧强制重建**：原生 `RecQuality` 钩子打 bit7 标记，触发 worker 重跑 `__carrier_apply`。**省电唤醒**：latch `INIT_DONE` 前的 `BACK`/`Q` 按键并在睡眠循环归一 `WAKE_ARMED=2`。 |
| **`TEST5`** | **根治低帧录制 16:9 拉伸/压缩 Bug**：对照真机 `P1058165.MOV`（59.94p 正常 3:2）与 `P1058166.MOV`（29.97p 实测纵横比 `ay/ax = 1.1812` vs `6000×3368` 理论 `1.1877`），定位到 `calc_crop_wh@0x11CBE9F20` 在 mode ID `0x12..0x24` 且 `w2 != 1` 时跳过 `ISP_CROP[blk0]` 直接返回硬编码 16:9。仅在 6 个 UHD 配置中追加 **`0x11CBEA9C0` `b.ne -> nop`**（`FLAG_CODE`），全帧率与 APS-C 缩放精确恢复，退出模式自动还原原厂 `6000×3368`。 |
| **`RC51–RC52 → 公测 1.0`** | **新增 4 档独立 HFR 100/120p 实拍档位**（不与 24–60p 合并、无需手动还原即可直接互切）：`0x0118 HFR_OG`（`2880×1920 3:2`，248 ops，载体 `251`）、`0x0119 HFR_CS`（`2880×1152 5:2`，234 ops，载体 `375/251`）、`0x011A HFR_US`（`2880×960 3:1`，234 ops，载体 `375/251`）、`0x011B HFR_65`（`2304×1920 6:5`，248 ops，载体 `251`），完整保留 IPC 834 码控交换（`0x10AD/0x10AE`）与三等分分片（已解决高帧伪影）。**载体隔离与 24Hz 防护**：`__carrier_set_qual_hook` 阻止 24–60p 写入高帧 `TARGET`；`__m3_switch` 在 24Hz 制式下拒绝进入四档 HFR（返回 `ST_M3_PRECHECK`，零写入）。**保留稳定线刷新逻辑**（RC52 S22 跳过中转优化暂不混入）。 |
| **`稳定版公测 1.0`** | **视频菜单按分辨率严格降序重排**（等宽按高度降序、同分辨率常规 24–60p 在 HFR 120p 之前，共 16 可见视频项 + 5 独立解锁 = **21 个菜单可选配置**，PKG 共 22 档含隐藏 `0x010C`）。同步构建**中文版**与**纯 ASCII 英文版**双语发布包。 |

### 分辨率排序菜单（3 页，共 16 个可见视频项 + 还原项）

- **第 `1/3` 页**：`S2` `5952×2512` 6K 2.37:1 → `S21` `4608×3840` 4.6K 6:5 → `S14` `3840×2160` 4K OG 4:2:2 → `S4` `3840×1600` 4K 2.4:1 → `S5` `3840×1440` 4K 8:3 → `S7` `2976×1984` 3K OG 2976
- **第 `2/3` 页**：`S6` `2880×1920` 3K OG 2880 24–60p → **`HFR_OG` `2880×1920` 120p** → `S9` `2880×1152` 3K 5:2 24–60p → **`HFR_CS` `2880×1152` 120p** → `S10` `2880×960` 3K 3:1 24–60p → **`HFR_US` `2880×960` 120p**
- **第 `3/3` 页**：`S22` `2304×1920` 2.3K 6:5 24–60p → **`HFR_65` `2304×1920` 120p** → `S8` `1920×1280` 2K OG 120p → `S23` `1536×1280` 1.5K 6:5 120p → `恢复完全原厂`

### 文件与 SHA-256 校验（6 文件共用载荷，仅 `S9CORE.BIN` 区分语言）

| 文件 | 大小 | SHA-256 | 说明 |
| --- | ---: | --- | --- |
| **`S9_0210_STABLE_1.0_BETA_CN.zip`** | `51,024 B` | `91f5ffd0013abd2a6efd888b35d7de7058f0bdfcd40f717f49edbee5071b0b59` | 中文 UI（6 文件） |
| `S9CORE.BIN` (CN) | `54,760 B` | `60f1de7fde94df661c19c6f121cd2dcbc6d542464923038357c52f316c1d5e6d` | 余 soft `1,560 B` / hard `10,776 B` |
| **`S9_0210_STABLE_1.0_BETA_EN.zip`** | `51,258 B` | `0b3e67b369ba8bd2a39bfe13cf09282fee68c246e2040c7d0b32fc30c6c62db6` | 纯 ASCII 英文 UI（6 文件） |
| `S9CORE.BIN` (EN) | `54,788 B` | `8e0d562fd78bd3d4079504b317e659e9beda333bfcdc6dd12854e07452c8b798` | 余 soft `1,532 B` / hard `10,748 B` |
| `S9MOD.PKG`（共用） | `84,352 B` | `a31cd29b970ab112903474039dbb63f6dea7f0f0f492cf17693cca343bd35b90` | 22 档（17 视频含隐藏 `0x010C` + 5 解锁，余 `104,064 B`） |
| `S9AUTO.BIN`（共用） | `1,148 B` | `068fcbf9a0cb7a88432dd85a84e4b335dfb81cfaad7e17f681306fb9487c1536` | Stage-1 引导 |
| `S9MOD.CFG`（共用） | `28 B` | `9324b33216dd675de81bf7fef6aa4f8363ae1bb068f60dcb8be8791aba75bce5` | 默认扩展配置 |
| `S9GYRO.DAT`（共用） | `33,280 B` | `88c685ce8fb43d7a4313fbf2094ee15f6c5aa2b532b662599ddf9eb479e07028` | PR #5 v1.7 逐字节一致 |
| `S9GYRO.CFG`（共用） | `10 B` | `4ce3983593df2e66ab3fd282dfb4988415abe12969bf9ea46645c4a468b4753a` | 默认 `MODE=OFF\r\n` |

### 验证状态与公测说明

- **静态 + ARM64 Unicorn（中/英双包均 `9/9 PASS`）**：ZIP CRC 与确定性重编通过；22 档 `__pkg_structure_guard` 通过；16 项分辨率排序与 `0x010C` 隐藏验证通过；`66/66` 载体查表；`__carrier_set_qual_hook` 高帧隔离；`24Hz` 拒绝零写入；**`272/272` 有向跨档切换 + 同档关闭 + `restore_all`**（每步校验 1,047 字，陀螺仪区零污染、`SCRATCH_MODE` 归零）；陀螺仪 `10/10` 共存；EN 字符串池零非 ASCII 泄漏。
- **Hesperus v0.8.1 整机仿真（`PASS`，含 2 处模拟器快照 shim）**：中文版 12 状态 / 27 张抓帧（5 项直接切换 + 6 步无手动还原连续切换 `S6→HFR_OG→HFR_CS→HFR_US→HFR_65→S22` 全过），运行态 DRAM 核验 `0x11CBEA9C0`（常规态 `0xD503201F` / HFR 态 `0x54FFCFE1`）与 IPC 834 `0x10AD/0x10AE` 全部匹配；英文版聚焦 Hesperus 校验同步执行。
- **真机待全面复测（公测征集）**：请整套拷入 SD 卡根目录（**勿混装旧版文件**），重点实拍验证常规 24–60p 低帧几何、四档 HFR 的 NTSC 119.88p / PAL 100p、24Hz 拒绝保护、跨档直接切换及省电唤醒；异常时请删卡根 6 文件并拔电池 30 秒回退，或整套换回 `B_RC37`。

---

## English

**Release**: **STABLE 1.0 Public Beta** (`STABLE_1.0_BETA_EN` pure-ASCII English UI / `STABLE_1.0_BETA_CN` Chinese UI)  
**Target**: Panasonic LUMIX DC-S9 (FW 0210) with State 8 persistent base.  
**Safety**: 100% RAM-only SD-card package (**zero Flash / eMMC / EEPROM writes**; `0x10F810000..0x10F9163FF` untouched). Remove the 6 files and pull the battery for 30 s to return completely to stock.

### Full Changelog (`RC37 → STABLE 1.0 Public Beta`)

- **`RC38`**: Battery-pull-free soft-power-off wake recovery (3-hook same/cross-version `S9A2` self-heal, `WAKE_ARMED=2`/`DRAIN` watchdog, one-shot `M3_HW_RESTORE_ERR` backoff); C1/C2/C3 immunity (hooks sole `SetRecQuality@0x11C8B65B0` entry instead of polling `0x10F81FBAC`, plus same-carrier bounce); full 16-slot `LUT_DRV_BASE` (`0x0C`) and missing `ISP_CROP` columns for true-crop `S4`/`S5`; true hardware Plane `0x15` per-pixel Alpha rendering (`DARK` `0xB8` / `BLACK` `0xFF` / `GLASS` `0x68`).
- **`RC39`**: Strict `[0x110000000, 0x120000000)` & `body_len <= 0x10000` hook bounds, symmetric `__hm_wait` self-heal, warm-reboot stale-CB guard; P05 table-driven manual fps retention, MP4 ignore, automatic `NTSC/PAL/24Hz` & `MP4 → MOV` reconfigure, atomic rollback on `__m3_switch` carrier failure; **3.81× faster OSD draw** (128-bit `stp` `__osd_fill` `5.28×`, 4-strip border pre-fill, pixel-identical).
- **`TEST1–TEST4`**: Rebuilt 3K/2.3K (`S6/S7/S9/S10/S22`) on the UHD 24–60p carrier family with full low-fps HEVC descriptors and corrected `S22` 16:9→6:5 LV remap; hid duplicate `S12` (`0x010C`) menu row (kept dormant for compatibility, single visible `S6`); added one-shot bit-7 force-refresh marker in `SetRecQuality` hook; latched pre-`INIT_DONE` wake presses for power-save resume.
- **`TEST5`**: Fixed the real-camera low-fps 16:9 stretch/squeeze bug (`P1058165.MOV` vs `P1058166.MOV` measured `ay/ax = 1.1812` vs `1.1877` for `6000×3368` vs `5952×3968`). Disassembly & Unicorn proved `calc_crop_wh@0x11CBE9F20` bypassed `ISP_CROP[blk0]` for mode IDs `0x12..0x24` when `w2 != 1`. Added a single-instruction `FLAG_CODE` fix **`0x11CBEA9C0: b.ne → nop`** across all 6 UHD profiles; cleanly restores stock `6000×3368` on exit.
- **`RC51–RC52 → Public Beta 1.0`**: Added **4 independent HFR 100/120p modes** (`0x0118 HFR_OG`, `0x0119 HFR_CS`, `0x011A HFR_US`, `0x011B HFR_65`) with verbatim RC51/RC52 ops (`248/234/234/248`), IPC 834 swap (`0x10AD/0x10AE`), and donor carriers (`251/251/251`, `375/251/251`), inserted **after** `relocate_scratch_mode()` (no double shift). Added `__carrier_set_qual_hook` HFR isolation (blocks 24–60p overwrites), `24Hz` refusal (`ST_M3_PRECHECK`, 0 writes), **resolution-sorted 3-page menu** (`16` visible video paired regular-before-HFR + `5` unlocks = **`21` selectable items**), and kept stable-line refresh logic (RC52 S22 bounce skip deferred).

### Verification Summary

- **Static + ARM64 Unicorn (`9/9 PASS`, both EN & CN)**: deterministic build, 22-profile `__pkg_structure_guard`, 16-item resolution-sorted menu (`0x010C` hidden), `66/66` carrier lookup, HFR `SetRecQuality` isolation, `24Hz` guard, **272/272 directed switches + toggle-off + `restore_all`** (1,047 words/step, gyro intact, scratch zeroed), `10/10` gyro coexistence, zero non-ASCII bytes in EN pool.
- **Hesperus v0.8.1**: CN **12 states / 27 LCD captures PASS** (5 direct + 6-step restore-free chain `S6→HFR_OG→HFR_CS→HFR_US→HFR_65→S22`) + DRAM audit PASS (`0x11CBEA9C0` NOP on regular / stock on HFR, IPC 834 active). EN focused Hesperus verification run in parallel.
- **Real-camera Public Beta testing**: Extract all **6 files** from one archive to SD root (never mix with old versions). Validate low-fps 24–60p aspect ratios, 4 HFR modes (NTSC 119.88p / PAL 100p), `24Hz` refusal, restore-free switching, and power-save wake.

### Contributors & Acknowledgements
- **`@yshui1`** (`PR #5`, `gyro_ibis_logger` v1.7, MIT) · **`@blink1xxxx1`** (`lumix-s9-mod` PR #4, true 14-bit RAW photo `S18`) · **`@JimiZhou`** (`PR #2`, `sd_playback_fix`, merged by `@scope-mobile`) · **`hesperus-emulator`** (`v0.8.1`, `GPL-3.0-or-later`) · **`@wlxz-v`** (maintainer).
