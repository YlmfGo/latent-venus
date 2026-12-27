# Release Notes — Latent Venus OSD `v1.0.5` (`CN` & `EN`)

**发布日期 / Release Date**: 2026-12-27  
**状态 / Status**: `OFFLINE_UNIT_UNICORN`（CN/EN 各 **50/50 PASS**）✅ · `HESPERUS_EMU_PASS`（`BACK+Q` + `单按 Q` 双模式冷启，唤醒 **`72` 拍 / ~900ms → `11` 拍 / ~84ms**）✅ · `PENDING_CAPTURE`（待真机验收）  
**适用机身 / Target**: Panasonic **LUMIX DC-S9 (FW 0210)** + **State 8** 持久化底座

---

## 中文

### 下载与校验值（⚠️ **共 7 个文件**，新增 `S9FONT.BIN`）

| 语言包 / 工具 | 压缩包 | 大小 | `S9CORE.BIN`（软/硬余量） | Zip SHA-256 |
| --- | --- | ---: | --- | --- |
| **中文界面（`1.0.5_CN`）** | [S9_0210_1.0.5_CN.zip](S9_0210_1.0.5_CN.zip) | `53,133 B` | `38,264 B`（**`20,104 B`** / `27,272 B`） | `75d1b7f0f721743db4cb969ba8682246cd6ac95fe871e2764bfe58650e668466` |
| **English UI（`1.0.5_EN`）** | [S9_0210_1.0.5_EN.zip](S9_0210_1.0.5_EN.zip) | `53,322 B` | `38,304 B`（**`20,064 B`** / `27,232 B`） | `ff54dc2569252e91e322f986f50eb52b9177f9a19c37f562f3507f66e90ec35a` |
| **日志解码器（已更新）** | [decode_s9log.py](decode_s9log.py) | `5,487 B` | — | 支持 `0x06/0x2B/0x2C` 新事件 |

- `S9CORE.BIN` CN：`6cf765eae927f70df78d547ba29d31ee97859e93fc84cd0d28e8a898ca2c81d1`
- `S9CORE.BIN` EN：`e4274e9f329b35291aed4df805c0f3199b6eda8a1f5e7697e3fd25ed51767d3c`
- `S9FONT.BIN`（双包共用，`20,088 B`，193 字形）：`ee72c799b5e25b86f0e9169e95160292ecfec36c862549fbc5b1159d3bc28f5e`
- `S9MOD.PKG`（双包共用，`84,664 B`，23 档）：`18a25e63ea55616cb1cd2e0b05cab9df451c8bb42e76ee2b68597795883d7bd4`
- 其余 4 文件（`S9AUTO.BIN`、`S9MOD.CFG`、`S9GYRO.DAT`、`S9GYRO.CFG`）与 `v1.0.3` 逐字节一致；**`S9AUTO.BIN` / State 8 底座零改动，100% 向后兼容**。

### `v1.0.3 → v1.0.5` 核心更新

#### 1. 外置字库架构 `S9F1`（`v1.0.4` 引入）— `S9CORE.BIN` 释放 **19.1 KiB**
- 将中文点阵字库拆出为 SD 卡共用文件 **`A:\S9FONT.BIN`**（`16 B` `S9F1` 头 + `193 × 104 B` 点阵 = `20,088 B`，FNV-1a 校验），复用既有 `S9OSDP01` 尾空间提供 **`256 KiB`（上限 `2,520` 字形，扩容 `13×`）**缓冲。
- `S9CORE.BIN` 由 `57,404 B` 骤降至 **`38,264 B`（软余量从 `964 B` 暴涨至 `20,104 B`）**，为后续大型功能预留充足空间。
- 六重校验（读长/魔数/尺寸/数量/长度/FNV-1a）；缺少或损坏 `S9FONT.BIN` 时**静默降级为纯 ASCII 菜单，不崩溃、不影响拍摄**。

#### 2. 唤醒链路加固与 10× 提速（`v1.0.5`，8 项优化）
1. **修复 `OSD_REFRESH` 期间 `plane 6 → 2 → 6` 状态机误复位循环**：Hesperus 实测唤醒延迟从 **`72` 拍 / ~900ms 降至 `11` 拍 / ~84ms**，`OSD_REFRESH` 由最多 9 次降至 **1 次**。
2. **修复 `__plane_check_complete` 宽限期计数器错用**：新增 `M3_PLANE_SENT_AT`（`+0x550`），严格确保发出 `OSD_REFRESH` 后满 6 拍才触发 `P06_PLANE_END`。
3. **修复单按 `Q` 模式（`__kh_wake1`）空闲拍误写按键包 5 槽**：空闲拍零写入直接透传 `__kh_call_orig`。
4. **补齐录影态显式门禁**：`__hw_display_hw_gate` 入口显式检查 `FW_REC_FLAG_VA != 0` 立即拒开，杜绝录影期间误抢 Layer 0。
5. **三段自适应退避（`__hw_pin_tick`）**：`1..8` 拍 `6ms` → `9..60` 拍 `12ms` → `61..320` 拍 `20ms`（总预算 `320` 拍 = `5.87s`；`REQ` 看门狗 `1000` 拍 = `8.0s`）。
6. **`A:\S9FONT.BIN` 后台自愈重试（`__font_retry_tick`）**：首拍 SD 未就绪（`status=2`）时每 `~96ms` 空闲后台重试，最多 24 次（`~2.3s`）。
7. **帧缓冲预清提速 `2×`（`__hw_fb_clr`）**：改为 64 B/轮（4× `stp x9, x9`）。
8. **`S9LOG.BIN` 可观测性补全**：新增 `0x06 FONT_RETRY`、`0x2B WAKE_GATE_CHG`、`0x2C WAKE_PLANE_ACT`（兼容 `S9LG v1` 2,064 B，同步更新 [decode_s9log.py](decode_s9log.py)）。

### 完整继承自 `v1.0.1–v1.0.3` 的全部能力

- **17 点位拍照电子快门 `1/16000s`（`0x011C SS16K`）**：含 `UpdateTVLimit@0x11C8D1C20` 拍照上限写入修复（Hesperus 实测 `M 8000 → M 16000`；开启后拨动模式拨盘或重启生效）。
- **UHS-I SDR104 默认启用**：双签名预检（`dfs 0x421598` / `0x4276D0`），Hesperus 实测 `sdfix_done=1, sdfix_flags=0x103`。
- **23 档 `S9MOD.PKG` / 22 个可见菜单项**（16 视频档按分辨率降序含 4 档独立 HFR 100/120p + 6 项独立解锁）、`TEST5` 低帧 16:9 裁切修复、NTSC/PAL 载体对齐、唤醒 `x8→x28` 野指针修复、开机继承修复、`S9LOG.BIN` 可开关日志与 PR #5 陀螺仪共存（默认 `OFF`）。

### 验证结果

- **确定性构建**：CN 与 EN 普通模式及 `python -O` ZIP SHA-256 完全一致。
- **离线 + ARM64 Unicorn（CN & EN 各 `50/50 PASS`，0 EEPROM 写入）**：
  `test_v105_wake.py` **7/7** · `test_ext_font.py` **7/7** · `test_sd.py` **4/4** · `verify_test6.py` **9/9** · `verify_test7_fixes.py` **9/9** · `verify_test8_log.py` **8/8** · `verify_test9_wake.py` **6/6**。
- **Hesperus v0.8.1 双模式冷启 E2E（CN）**：
  - `BACK+Q` + `S9FONT.BIN` + `SD_LOG ON`：`sdfix=1/0x103`、`M3_FONT_STATUS=1/193`、**仅 1 次 `OSD_REFRESH` + 1 次 `P06_PLANE_END`（`wait_ticks=11`，`84ms`）→ `WAKE_OPEN_OK`**。
  - `单按 Q` + `S9FONT.BIN` + `SD_LOG ON`：同样 `wait_ticks=11` → `WAKE_OPEN_OK`。

![v1.0.5 Tab 0 BACK+Q 渲染](previews/v105_tab0_backq.png)
![v1.0.5 Tab 1 画质解锁](previews/v105_tab1_backq.png)

### 部署步骤（⚠️ 7 个文件）

1. 解压 `S9_0210_1.0.5_CN.zip`（中文）或 `S9_0210_1.0.5_EN.zip`（英文），将全部 **7 个文件**（`S9AUTO.BIN`、`S9CORE.BIN`、`S9MOD.PKG`、`S9MOD.CFG`、`S9GYRO.DAT`、`S9GYRO.CFG`、**`S9FONT.BIN`**）覆盖至 SD 卡根目录；
2. 拔电池静置 30 秒冷启；
3. 真机待验（`PENDING_CAPTURE`）：`BACK+Q` / `单按 Q` 唤醒体感、录影期间按热键不误开、`1/16000s` 实拍 EXIF 与 UHS-I SDR104 实卡读写。

### 贡献者与上游参考

- **`@yshui1`**（[PR #5](https://github.com/wlxz-v/latent-venus/pull/5)，`gyro_ibis_logger` v1.7，MIT，内置默认 `MODE=OFF`）
- **`@blink1xxxx1`**（[lumix-s9-mod PR #4](https://github.com/wlxz-v/lumix-s9-mod/pull/4)，真 14-bit RAW 静态读出 `S18 / 0x0112`）
- **`@JimiZhou`**（[PR #2](https://github.com/wlxz-v/latent-venus/pull/2)，由 **`@scope-mobile`** 合并，`sd_playback_fix` 高速卡回放秒进 + UHS-II）
- **BetterS9 `fw_0210.h`**：参考原 4 处拍照快门 `1/16000s` getter 桩点位（`v1.0.3+` 扩展补齐 `UpdateTVLimit@0x11C8D1C20` 等共 17 点位）
- **`hesperus-emulator`**（`v0.8.1`，`GPL-3.0-or-later`）：4 核硬件级仿真验证
- **`@wlxz-v`**：项目维护者（底座、`v1.0.4` 外置字库 `S9F1`、`v1.0.5` 唤醒加固与提速、CN/EN 双包、17 点位 `SS16K`、SDR104 集成与全链回归）

---

## English

### Downloads & Checksums (⚠️ **7 files**, incl. `S9FONT.BIN`)

| Edition / Tool | Archive | Size | `S9CORE.BIN` (soft / hard free) | Zip SHA-256 |
| --- | --- | ---: | --- | --- |
| **English UI (`1.0.5_EN`)** | [S9_0210_1.0.5_EN.zip](S9_0210_1.0.5_EN.zip) | `53,322 B` | `38,304 B` (**`20,064 B`** / `27,232 B`) | `ff54dc2569252e91e322f986f50eb52b9177f9a19c37f562f3507f66e90ec35a` |
| **Chinese UI (`1.0.5_CN`)** | [S9_0210_1.0.5_CN.zip](S9_0210_1.0.5_CN.zip) | `53,133 B` | `38,264 B` (**`20,104 B`** / `27,272 B`) | `75d1b7f0f721743db4cb969ba8682246cd6ac95fe871e2764bfe58650e668466` |
| **Log Decoder (updated)** | [decode_s9log.py](decode_s9log.py) | `5,487 B` | — | Supports `0x06/0x2B/0x2C` |

- Shared `S9FONT.BIN` (`20,088 B`, 193 glyphs): `ee72c799b5e25b86f0e9169e95160292ecfec36c862549fbc5b1159d3bc28f5e`
- Shared `S9MOD.PKG` (`84,664 B`, 23 profiles): `18a25e63ea55616cb1cd2e0b05cab9df451c8bb42e76ee2b68597795883d7bd4`

### What's New (`v1.0.3 → v1.0.5`)

1. **External font container `S9F1` (`v1.0.4`)**: Moves CJK glyphs to `A:\S9FONT.BIN` (256 KiB buffer / up to 2,520 glyphs in existing `S9OSDP01` tail), cutting `S9CORE.BIN` by **19.1 KiB** (`20+ KiB` soft free). Six-stage validation with silent pure-ASCII fallback if missing or corrupted. `S9AUTO.BIN` and State 8 flash base are untouched.
2. **Wake pipeline hardening & ~10× speedup (`v1.0.5`, 8 improvements)**:
   - Fixed `plane 6 → 2 → 6` false reset loop during `OSD_REFRESH` (Hesperus wake latency cut from **`72` ticks / ~900ms → `11` ticks / ~84ms**, 1 refresh instead of up to 9);
   - Fixed `P06_PLANE_END` grace timer with dedicated `M3_PLANE_SENT_AT` (`+0x550`);
   - Eliminated idle 5-slot key-packet writes in single-`Q` mode (`__kh_wake1`);
   - Added explicit `FW_REC_FLAG_VA != 0` recording gate in `__hw_display_hw_gate`;
   - 3-tier adaptive backoff (`6ms / 12ms / 20ms`, 320-tick / `5.87s` budget, 8s `REQ` watchdog);
   - Background `A:\S9FONT.BIN` retry (`24 × ~96ms`) if SD wasn't ready at boot;
   - 2× faster 64B `stp` framebuffer pre-clear;
   - Added `0x06 FONT_RETRY`, `0x2B WAKE_GATE_CHG`, and `0x2C WAKE_PLANE_ACT` events to `S9LOG.BIN` / `decode_s9log.py`.
3. **All `v1.0.1–v1.0.3` features included**: 17-site photo `1/16000s` (`0x011C`), UHS-I SDR104 default ON (`sdfix_flags=0x103`), 4 independent HFR 100/120p modes (NTSC `0x0177` / PAL `0x00FB`), low-fps crop fix, `x8→x28` wake fix, boot inheritance fix, `S9LOG.BIN`, and PR #5 gyro coexistence (default `OFF`).

### Verification

- Deterministic builds (`python == python -O`) for CN and EN.
- Offline + Unicorn: **50/50 PASS** on both CN and EN (`test_v105_wake` 7/7, `test_ext_font` 7/7, `test_sd` 4/4, `verify_test6` 9/9, `verify_test7_fixes` 9/9, `verify_test8_log` 8/8, `verify_test9_wake` 6/6; 0 EEPROM writes).
- Hesperus v0.8.1 dual-mode cold boot (`BACK+Q` & single `Q`): `wait_ticks=11` (`84ms`), 1 `OSD_REFRESH` + 1 `P06_PLANE_END` → `WAKE_OPEN_OK`. Real-camera capture verification remains `PENDING_CAPTURE`.
