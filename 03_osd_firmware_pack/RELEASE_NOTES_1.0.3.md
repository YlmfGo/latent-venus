# Release Notes — Latent Venus OSD `v1.0.3` (`CN` & `EN`)

**发布日期 / Release Date**: 2026-12-27  
**状态 / Status**: `OFFLINE_UNIT_UNICORN` ✅ · `HESPERUS_EMU_PASS` (`M 8000 → M 16000`, `sdfix_flags=0x103`) ✅ · `PENDING_CAPTURE`（待真机实拍验收）  
**适用机身 / Target**: Panasonic **LUMIX DC-S9 (FW 0210)** + **State 8** 持久化底座

---

## 中文

### 下载与校验值

| 语言包 | 压缩包 | 大小 | `S9CORE.BIN`（软/硬余量） | `S9MOD.PKG` | Zip SHA-256 |
| --- | --- | ---: | --- | --- | --- |
| **中文界面（`1.0.3_CN`）** | [S9_0210_1.0.3_CN.zip](S9_0210_1.0.3_CN.zip) | `52,739 B` | `57,404 B`（`964 B` / `8,132 B`） | `84,664 B` | `dea31cf120c568e75f4d538ef6506d4d350fabdf3ec338c3b1c8fec30858c0c9` |
| **English UI（`1.0.3_EN`）** | [S9_0210_1.0.3_EN.zip](S9_0210_1.0.3_EN.zip) | `52,971 B` | `57,444 B`（`924 B` / `8,092 B`） | `84,664 B` | `df5d3923f3e48e8fe8e3c732a84fac29fb36ebef9713cb297fe38b0004c1cd3b` |
| **日志解码器** | [decode_s9log.py](decode_s9log.py) | `4,840 B` | — | — | `python -X utf8 decode_s9log.py S9LOG.BIN` |

- `S9CORE.BIN` CN SHA-256：`0d580be7c6116be665412c2c3163559e4d5a14d02bd584b8445e2c9088de081d`
- `S9CORE.BIN` EN SHA-256：`0c0aed4331a95c5081e6de1487b667e158d4422b02cf5458fdfbd3bde05600ac`
- `S9MOD.PKG`（中英共用）SHA-256：`18a25e63ea55616cb1cd2e0b05cab9df451c8bb42e76ee2b68597795883d7bd4`
- 其余 4 文件（`S9AUTO.BIN`、`S9MOD.CFG`、`S9GYRO.DAT`、`S9GYRO.CFG`）与 `v1.0.1` / `v1.0.2` 逐字节一致。

### `v1.0.1 → v1.0.3` 核心更新

1. **拍照电子快门 `1/16000s`（`0x011C SS16K`，17 点位根因修复）**
   - 位置：第 2 栏 **`画质解锁` / `QUALITY`** 第 6 行 **`照片快门 1/16000`**（`1/1` 页直达，独立开关、可与 `RAW14` 同开或互关）。
   - `v1.0.2` 仅改写 BetterS9 `fw_0210.h` 的 4 处 getter 桩，真机仍被钳在 `1/8000s`；反汇编 FW `0210` P06 定位到真正写入全局上限 **`0x10FA773B4`** 的函数是 **`UpdateTVLimit@0x11C8D1C20`**（视频分支原本已允许 `0x0E00`，拍照主/子分支仍硬编码 `0x0D00`）。
   - `v1.0.3` 扩展为 **17 个已核验 P06 代码点位**（EEPROM 禁区 0 命中、与其余 22 个配置 0 重叠）：
     - 原 BetterS9 4 处 getter 桩：`0x11C6373B0`、`0x11C635FA0`、`0x11C635FB0`、`0x11C635FF8`
     - **`UpdateTVLimit@0x11C8D1C20` 拍照上限写入（关键修复，2 处）**：`0x11C8D1C78`、`0x11C8D1CC0`
     - `GetMaxTV_clamp@0x11C638070`（4 处）：`0x11C6380B4/B8`、`0x11C638124/128`
     - AE 求解器上限（2 处）：`0x11C641184`、`0x11C6416C8`
     - TV 范围/钳制助手 `0x11C6523A0/480/530`（5 处）：`0x11C6523E0`、`0x11C652440`、`0x11C6524C4`、`0x11C652534/538`
   - **真机启用提示**：开启后请**拨动一次模式拨盘（如 `M → S → M`）或重启相机**以触发 `UpdateTVLimit` 刷新 `0x10FA773B4`。

2. **UHS-I SDR104 默认启用（`v1.0.2` 引入并继承）**
   - 集成在 `S9CORE.BIN` 既有 SDFIX 流程中，保留原 UHS-II 逻辑与高速卡回放秒进补丁（PR #2）；新增独立双签名预检（`dfs 0x421598` / `0x4276D0`），缺页或指纹不匹配仅跳过 SDR104，零副作用。
   - `M3_SDFIX_FLAGS`（`+0x4D0`）新增 `0x100`（写入并回读验证通过）/ `0x200`（回读异常）；Hesperus v0.8.1 实测返回 `sdfix_done=1, sdfix_flags=0x103`。

3. **系统计数与中英字库清零**
   - 系统页 `已加载配置数` / `PROFILES` 更新为 **`22`**（16 可见视频 + 6 解锁；含隐藏兼容槽 `S12` 共 **23 条载荷**）。
   - 标题更新为 **`S9 1.0.3`**；**中文有效 UI 缺字清零（0 missing）**，**英文 UI 纯 ASCII（0 non-ASCII）**。

4. **继承自 `v1.0-beta → v1.0.1` 的全部修复与能力**
   - 4 档独立 HFR 100/120p（`HFR_OG/CS/US/65`，IPC 834 码控交换去伪影，NTSC 统一 `0x0177` / PAL 统一 `0x00FB`）。
   - `TEST5` 低帧几何修复（`0x11CBEA9C0: b.ne → nop`，根治低帧 16:9 拉伸/压缩）。
   - 省电唤醒野指针写修复（`__hw_osd_display_gate`: `[x8, #0x3EC] → [x28, #0x3EC]`）+ 瞬态钩子 16 次容错 + 看门狗对齐。
   - 关机重启模式继承修复（同步/后台 SD 重试 + 热 RAM 排队重放与 Live View 快同步）。
   - 可开关紧凑二进制 SD 环形日志（`SD LOG 开关`，默认关，定长 `2,064 B` `A:\S9LOG.BIN`，配合 `decode_s9log.py`）。
   - 内置 `gyro_ibis_logger` v1.7（PR #5，默认 `MODE=OFF`）及 `sd_playback_fix`（PR #2）。

### 验证结果

- **确定性构建**：CN 与 EN 普通模式及 `python -O` ZIP SHA-256 完全一致。
- **离线 + Unicorn（CN & EN 均 36/36 PASS）**：`verify_test6.py` **9/9**、`verify_test7_fixes.py` **9/9**、`verify_test8_log.py` **8/8**、`verify_test9_wake.py` **6/6**、`test_sd.py`（SDR104）**4/4**，0 EEPROM 写入。
- **Hesperus v0.8.1 E2E（CN）**：
  - 原厂对照（`SS16K=0`）：`tv=[0xd00,0xd00,0xd00]`，LCD 显示 **`M 8000 0.0`**。
  - 运行期 OSD 开启：`17/17` 精确写入，`M3_INDEP_MASK=0x20`，`Extra P06 diffs = 0`。
  - 冷启继承（`S9MOD.CFG indep_mask=0x20`）：自动打入 `17/17`，`sdfix_done=1, flags=0x103`，`tv=[0xe00,0xe00,0xe00]`，LCD 显示 **`M 16000 0.0`**。

![v1.0.3 OSD 开启照片快门 1/16000](previews/v103_osd_staged.png)
![Hesperus 原厂对照 M 8000](previews/v103_m_stock_8000.png)
![Hesperus v1.0.3 M 16000](previews/v103_m_cfg_16000.png)

### 真机待验清单（`PENDING_CAPTURE`）

1. 强光大光圈下 `M / S` 档实拍 `1/16000s`，核对 EXIF `ExposureTime=1/16000` 及相比 `1/8000s` 暗 1 EV；
2. 与 `真 14BIT RAW`（`0x0112`）同开/互关验证，关闭并切模式/重启后确认恢复 `1/8000`；
3. 支持 SDR104 的 UHS-I 卡冷启读写速率与回放稳定性复测。

### 贡献者与上游参考

- **`@yshui1`**（[PR #5](https://github.com/wlxz-v/latent-venus/pull/5)，`gyro_ibis_logger` v1.7，MIT，内置默认 `MODE=OFF`）
- **`@blink1xxxx1`**（[lumix-s9-mod PR #4](https://github.com/wlxz-v/lumix-s9-mod/pull/4)，真 14-bit RAW 静态读出 `S18 / 0x0112`）
- **`@JimiZhou`**（[PR #2](https://github.com/wlxz-v/latent-venus/pull/2)，由 **`@scope-mobile`** 合并，`sd_playback_fix` 高速卡回放秒进 + UHS-II）
- **BetterS9 `fw_0210.h`**：参考原 4 处拍照快门 `1/16000s` getter 桩点位（`v1.0.3` 扩展补齐 `UpdateTVLimit@0x11C8D1C20` 等共 17 点位）
- **`hesperus-emulator`**（`v0.8.1`，`GPL-3.0-or-later`）：4 核硬件级仿真验证
- **`@wlxz-v`**：项目维护者（底座、OSD v1.0.3 中英双包、17 点位 `SS16K` 根因修复、SDR104 集成与全链回归）

---

## English

### Downloads & Checksums

| Edition | Archive | Size | `S9CORE.BIN` (soft / hard free) | `S9MOD.PKG` | Zip SHA-256 |
| --- | --- | ---: | --- | --- | --- |
| **English UI (`1.0.3_EN`)** | [S9_0210_1.0.3_EN.zip](S9_0210_1.0.3_EN.zip) | `52,971 B` | `57,444 B` (`924 B` / `8,092 B`) | `84,664 B` | `df5d3923f3e48e8fe8e3c732a84fac29fb36ebef9713cb297fe38b0004c1cd3b` |
| **Chinese UI (`1.0.3_CN`)** | [S9_0210_1.0.3_CN.zip](S9_0210_1.0.3_CN.zip) | `52,739 B` | `57,404 B` (`964 B` / `8,132 B`) | `84,664 B` | `dea31cf120c568e75f4d538ef6506d4d350fabdf3ec338c3b1c8fec30858c0c9` |
| **Log Decoder** | [decode_s9log.py](decode_s9log.py) | `4,840 B` | — | — | `python -X utf8 decode_s9log.py S9LOG.BIN` |

### What's New (`v1.0.1 → v1.0.3`)

1. **Photo Electronic Shutter `1/16000s` (`0x011C SS16K`, 17-site root-cause fix)**: `v1.0.2` patched only the 4 BetterS9 getter stubs, leaving real hardware capped at `1/8000s`. Disassembly + Hesperus A/B showed `UpdateTVLimit@0x11C8D1C20` still hardcoded `0x0D00` on its photo branches (`0x11C8D1C78`, `0x11C8D1CC0`) when writing global `0x10FA773B4`. `v1.0.3` expands `SS16K` to **17 verified P06 code sites** (4 stubs + 2 `UpdateTVLimit` + 4 `GetMaxTV_clamp` + 2 AE solver + 5 TV range/clamp helpers), zero EEPROM/overlap hits. Toggle once, then **switch mode dial (e.g. `M → S → M`) or reboot** to refresh `0x10FA773B4`.
2. **UHS-I SDR104 enabled by default (`v1.0.2+`)**: Integrated into `S9CORE.BIN`'s SDFIX path with dual signature preflight (`dfs 0x421598` / `0x4276D0`); skips safely on page/signature mismatch. Verified in Hesperus (`sdfix_done=1, sdfix_flags=0x103`).
3. **Catalog & font cleanup**: System tab `PROFILES` updated `21 → 22` (16 visible video + 6 unlocks; 23 PKG payloads incl. hidden `S12`), menu title `S9 1.0.3`, CN 0 missing glyphs, EN pure ASCII.
4. **All `v1.0.1` fixes included**: 4 independent HFR 100/120p modes (NTSC `0x0177` / PAL `0x00FB`), `TEST5` low-fps 16:9 crop fix, `x8→x28` wake wild-pointer fix, boot inheritance fix, toggleable `S9LOG.BIN` ring logger, and PR #5 gyro coexistence (default `OFF`).

### Verification

- Deterministic builds (`python == python -O`) for CN and EN.
- Offline + Unicorn: **36/36 PASS** on both CN and EN (`verify_test6` 9/9, `verify_test7_fixes` 9/9, `verify_test8_log` 8/8, `verify_test9_wake` 6/6, `test_sd.py` 4/4, 0 EEPROM writes).
- Hesperus v0.8.1 E2E (CN): stock `M 8000 0.0` (`tv=[0xd00,0xd00,0xd00]`) vs `v1.0.3` **`M 16000 0.0`** (`17/17`, `tv=[0xe00,0xe00,0xe00]`, `sdfix_done=1, flags=0x103`). Real-camera capture verification remains `PENDING_CAPTURE`.
