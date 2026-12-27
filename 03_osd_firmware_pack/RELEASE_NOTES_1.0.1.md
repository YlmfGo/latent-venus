# Release Notes — Latent Venus OSD `v1.0.1` (`CN` & `EN`)

**发布日期 / Release Date**: 2026-12-27  
**基线来源 / Promoted From**: `B_stable_1_0_TEST10`（基于 `v1.0-beta` 经 `TEST7–TEST10` 真机排查修复迭代）  
**适用机身 / Target**: Panasonic **LUMIX DC-S9 (FW 0210)** + **State 8** 持久化底座

---

## 中文

### 下载与校验值

| 语言包 | 压缩包 | 大小 | `S9CORE.BIN` | Zip SHA-256 |
| --- | --- | ---: | ---: | --- |
| **中文界面（`1.0.1_CN`）** | [S9_0210_1.0.1_CN.zip](S9_0210_1.0.1_CN.zip) | `52,441 B` | `57,124 B`（软余量 `1,244 B`） | `1fe95db6af3b2790fc90c8aa51124df11c293b9b720d4541c41616d28dec85b2` |
| **English UI（`1.0.1_EN`）** | [S9_0210_1.0.1_EN.zip](S9_0210_1.0.1_EN.zip) | `52,657 B` | `57,156 B`（软余量 `1,212 B`） | `134cc79f4eadab6f25e83efbed5c098329afd5abe8596924421cfb87dc328cba` |
| **日志解码器** | [decode_s9log.py](decode_s9log.py) | `4,840 B` | — | 用法：`python -X utf8 decode_s9log.py S9LOG.BIN` |

- 两包均含完整 **6 个文件**：`S9AUTO.BIN`、`S9CORE.BIN`、`S9MOD.PKG`、`S9MOD.CFG`、`S9GYRO.DAT`、`S9GYRO.CFG`（除 `S9CORE.BIN` 外其余 5 个文件与 `TEST10` 完全逐字节一致）。
- 菜单标题统一更新为 **`S9 1.0.1`**；英文版构建期强制断言 `STR_POOL_BYTES` **零非 ASCII 字节**。

### `v1.0-beta → v1.0.1` 重要修复与新增

1. **修复省电唤醒偶发失效与野指针崩溃（`TEST7` + `TEST9`）**
   - **关键修复**：修正 `__hw_osd_display_gate` 中自 `TEST1`/`BETA` 继承的 **`str w10, [x8, #0x3EC]` → `[x28, #0x3EC]`** 野指针写 bug（`x8` 为调用方保存寄存器，经 `CARD_WRITE`/`DLY_TSK` 后可能为 `0` 或随机地址，导致按下唤醒键即异常或踩内存）。
   - 修复 `__hm_req_open` 反转分支（失败时不再误关未打开的图层），增加 `M3_HOOK_RETRY_CNT`（16 次瞬态容错后再锁 `HOOK_ON=3`），并统一 `2xBACK` / `2xQ` 的看门狗状态（`WAKE_ARMED=2, REQ_TICK=0`）。
2. **修复关机重启偶发无法继承模式（`TEST7`）**
   - 同步读卡重试扩至 `8×12 ms = 96 ms`，并新增冷启后台读卡重试（`M3_SD_RETRY_CNT`，`32×96 ms`）。
   - 热 RAM 回退改为排队重放，不留下“模式名已亮但载体为空”的撕裂状态；支持 Live View 下只读热 RAM 载体快同步，并在 `BUSY` 时保留重试标志直至恢复；`__carrier_set_qual_hook` 在开机重放完成前保护 `M3_CARRIER_TARGET`。
3. **修复 NTSC 高帧率档位显示/载体错配（`TEST10`）**
   - `0x0118 HFR 3KOG 2880 120P` 与 `0x011B HFR 2.3K 6:5 120P` 的 NTSC 载体由 **`0x00FB`（FHD 100p）修正为 `0x0177`（FHD 119.88p）**，与 `HFR_CS` / `HFR_US` 统一为 `NTSC=0x0177 / PAL=0x00FB / 24Hz=0x00FB`（24Hz 已有拦截）。
   - 同步更新 `__carrier_set_qual_hook`：四档独立 HFR（`0x0118..0x011B`）均统一放行 `0x00FB` / `0x0177`，仍严格拦截全部 24–60p 原厂 RecQuality。
   - **PAL 复核结论**：全部 17 个视频档及 `CARRIER_BOUNCE_PAL`（`0x00BA` = UHD 25p）均与 PAL 50Hz 对齐，运行时 `NTSC ↔ PAL` 切换会同步更新 `M3_CARRIER_TARGET`、`C+0x5928` 与 D-cache，不存在同类错配。
4. **新增可开关紧凑二进制 SD 日志（`TEST8` + `TEST9`）**
   - 在「扩展设置」/ `SETUP` 新增 **`SD LOG 开关` / `SD LOG`**（默认 **`关闭` / `OFF`**，状态持久化在 `S9MOD.CFG` `ext` bit 7 = `0x80`）。
   - 开启后仅在非录制、非菜单打开、非忙态的空闲窗口（约 `1.6s` 防抖）写入定长 **`2,064 B`** 的 `A:\S9LOG.BIN`（16 B `S9LG` 头 + 256×8 B 环形记录）。
   - 覆盖 `BOOT`、`PERSIST_STATUS`、`SD_BG_OK`、`REPLAY_*`、`HOOK_ALIVE`、`HOOK_RETRY/FOREIGN`、`WAKE_REQ`、`WAKE_GATE_SAMPLE`、`WAKE_OPEN_OK/FAIL`、`WAKE_CLOSE`、`WAKE_PIN_DROP`、`WAKE_DRAIN_WD`、`WAKE_REQ_WD`、`SWITCH/SWITCH_OK`、`REC_EDGE`、`REC_FLAG_CHG` 等完整链路；可用同目录 `decode_s9log.py` 直接解码。

### 继承自 `v1.0-beta`（`RC37 → v1.0-beta`）的核心能力

- **22 档 `S9MOD.PKG` / 21 个可见菜单项**（16 视频档按分辨率降序排列 + 5 项独立画质解锁，隐藏重复 `S12`），含 **4 档独立 HFR 100/120p**（`HFR_OG/CS/US/65`，IPC 834 码控交换消除伪影）。
- **`TEST5` 低帧几何修复**：6 个 UHD 视频档追加 `0x11CBEA9C0: b.ne → nop`，根治低帧率录制 16:9 拉伸/压缩变形，退出自动还原原厂 `6000×3368`。
- **`RC38–RC39`**：关机免拔电池三钩子自愈、C1/C2/C3 稳锁、`S4`/`S5` 真裁切、Plane `0x15` 半透明主题、`3.81×` 渲染提速。
- **陀螺仪共存**：内置 `gyro_ibis_logger` v1.7（默认 `MODE=OFF`）。

### 验证与已知边界

- `CN` 与 `EN` 均为确定性构建（普通模式与 `python -O` 输出 ZIP SHA-256 完全一致）。
- Unicorn 回归：`verify_test6.py` **9/9**（含 272 组有向切换、66/66 载体矩阵、四档 HFR 隔离与 24Hz 拦截）、`verify_test7_fixes.py` **9/9**、`verify_test8_log.py` **8/8**、`verify_test9_wake.py` **6/6**（含 `x8=0xDEAD0000` 未映射毒化测试与 `w0==0` 返回校验）；`EN` 额外通过 `verify_test6.py` **9/9** 与 `verify_test9_wake.py` **6/6** 及纯 ASCII 断言。
- **已知边界**：
  - 红色快捷录制键偶发失效暂未获得稳定复现，保持挂起（开启 `SD LOG` 后可自动捕获 `REC_EDGE` 与 `REC_FLAG_CHG`）。
  - `S8` / `S23` 在 `24Hz` 下无原生高帧载体仍回落 `0x00FB`；已在 `0x0118..0x011B` 激活状态下切入 `24Hz` 时 `__carrier_tick` 未复用 24Hz 拦截。

---

## English

### Downloads & Checksums

| Edition | Archive | Size | `S9CORE.BIN` | Zip SHA-256 |
| --- | --- | ---: | ---: | --- |
| **English UI (`1.0.1_EN`)** | [S9_0210_1.0.1_EN.zip](S9_0210_1.0.1_EN.zip) | `52,657 B` | `57,156 B` (`1,212 B` soft free) | `134cc79f4eadab6f25e83efbed5c098329afd5abe8596924421cfb87dc328cba` |
| **Chinese UI (`1.0.1_CN`)** | [S9_0210_1.0.1_CN.zip](S9_0210_1.0.1_CN.zip) | `52,441 B` | `57,124 B` (`1,244 B` soft free) | `1fe95db6af3b2790fc90c8aa51124df11c293b9b720d4541c41616d28dec85b2` |
| **Log Decoder** | [decode_s9log.py](decode_s9log.py) | `4,840 B` | — | `python -X utf8 decode_s9log.py S9LOG.BIN` |

- Both packs ship all **6 files** (`S9AUTO.BIN`, `S9CORE.BIN`, `S9MOD.PKG`, `S9MOD.CFG`, `S9GYRO.DAT`, `S9GYRO.CFG`). All 5 non-core members are byte-identical to `TEST10`.
- Menu title updated to **`S9 1.0.1`**; the EN build enforces zero non-ASCII bytes in `STR_POOL_BYTES`.

### Key Fixes (`v1.0-beta → v1.0.1`)

1. **Power-save wake reliability & wild-pointer fix (`TEST7` + `TEST9`)**: Fixed the latent `str w10, [x8, #0x3EC]` → `[x28, #0x3EC]` bug in `__hw_osd_display_gate` (caller-saved `x8` could fault or corrupt memory before any wake log ran), fixed inverted `__hm_req_open` failure handling, added 16-retry transient hook tolerance, and aligned `2xBACK`/`2xQ` watchdog state.
2. **Cold/warm-boot mode inheritance (`TEST7`)**: Extended sync SD retry to `8×12 ms`, added background SD retry (`32×96 ms`), queued warm-RAM fallback replay instead of tearing `active_mode_id` vs carrier, added Live-View-safe warm carrier sync, and protected `M3_CARRIER_TARGET` during boot replay.
3. **NTSC HFR carrier alignment (`TEST10`)**: Updated `0x0118 HFR_OG` and `0x011B HFR_65` NTSC carriers from `0x00FB` (FHD 100p) to **`0x0177` (FHD 119.88p)** so all 4 HFR modes consistently map to `0x0177 / 0x00FB / 0x00FB`; updated `__carrier_set_qual_hook` to allow both `0x00FB` and `0x0177` across `0x0118..0x011B` while blocking all 24–60p carriers. Full PAL audit confirmed all 17 modes and `CARRIER_BOUNCE_PAL (0x00BA)` align with PAL 50Hz.
4. **Toggleable compact binary SD logger (`TEST8` + `TEST9`)**: Added `SETUP → SD LOG` (`OFF` by default, persisted in `S9MOD.CFG` bit 7 = `0x80`). Writes a fixed `2,064 B` ring buffer (`A:\S9LOG.BIN`) only when idle (~1.6s debounce, never during recording or menu open) covering boot, replay, hook liveness, wake gates/watchdogs, switch success/failure, and REC key/flag edges.

### Verification

- Deterministic builds verified (`normal == python -O`) for both `CN` and `EN`.
- Unicorn ARM64 suites: `CN` passed `verify_test6` (9/9), `verify_test7_fixes` (9/9), `verify_test8_log` (8/8), `verify_test9_wake` (6/6, incl. unmapped `x8=0xDEAD0000` poison test); `EN` passed `verify_test6` (9/9), `verify_test9_wake` (6/6), and pure-ASCII check.
