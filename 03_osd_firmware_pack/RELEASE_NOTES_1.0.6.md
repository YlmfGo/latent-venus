# Latent Venus `v1.0.6` 发布说明 / Release Notes（CN & EN）

[中文](#中文) · [English](#english)

---

## 中文

### 1. 本版修复内容（`v1.0.5 → v1.0.6`）

**修复 `0x0118`（`HFR 3KOG 2880 120P`）与 `0x011B`（`HFR 2.3K 6:5 120P`）在 NTSC 下无法起录的问题：**

- **根因**：`TEST10`（沿用至 `v1.0.1–v1.0.5`）将 `0x0118`、`0x011B` 的 NTSC 载体从 `0x00FB`（FHD 100p）改为 `0x0177`（FHD 119.88p）。这两档均使用 `drv=0x09`（3968 行 2×2 读出 = 1984 有效行），并劫持 P06 时序行 `0x11E3F5910` 为 `(drv=0x09, fps=10000, 448×2142/ws60, vmax=2142 ≥ 1984)`。请求 `0x0177`（`fps=11988`）会错失该劫持行、落回原厂 **`0x11E3F5B70`（`455×1760/ws62, vmax=1760 < 1984`）**，导致无法正常起录。
- **修复**：
  - 将 `CARRIER_MAP` 中 **`0x0118`、`0x011B`** 的 NTSC 载体回退为 **`0x00FB`**（三制式均为 `0x00FB / 0x00FB / 0x00FB`；`0x0119`、`0x011A` 保持 `0x0177 / 0x00FB / 0x00FB`）。
  - `__carrier_set_qual_hook` 恢复隔离：`0x0118`、`0x011B` 仅放行 `0x00FB`（拒绝 `0x0177` 及全部 24–60p 载体）；`0x0119`、`0x011A` 放行 `0x00FB` / `0x0177` 并继续拦截 24–60p。
  - 菜单标题更新为 **`S9 1.0.6`**；`S9MOD.PKG`、`S9FONT.BIN`、`S9AUTO.BIN`、`S9MOD.CFG`、`S9GYRO.DAT`、`S9GYRO.CFG` 均与 `v1.0.5` **逐字节一致**（仍为 **7 文件**）。

> **重要预期行为说明（NTSC `0x0118` / `0x011B`）**：  
> 在 **NTSC** 频率下选择 **`0x0118`（`HFR 3KOG 2880 120P`）** 或 **`0x011B`（`HFR 2.3K 6:5 120P`）** 时，**相机原厂 HUD / 录制格式栏显示 `FHD 100p`（`0x00FB`）属于预期安全载体行为**，并非降帧。实机实录封装与码流仍为 **`119.88p`（`120000/1001`）全码率**；切勿手动将其改回 `FHD 120p`（`0x0177`），否则会触发上述 `vmax=1760` 时序不匹配导致无法拍摄。

### 2. 真机实拍验证（基于同代码 `HFRFIX_CN` 实录原片）

| 原片 | 档位 / 制式 | 分辨率 / 比例 | 编码 / 码率 | 帧率 / 时长 / 音画 | 严格解码与帧差排查 |
| --- | --- | --- | --- | --- | --- |
| `P1058192.MOV` | **`0x0118` NTSC**（HUD `FHD 100p`） | `2880×1920`（`3:2`） | HEVC 10-bit `yuv420p10le`, `285.76 Mbps`, V-Log | `120000/1001`（`119.88p`）, XML `119.88p`, `1260` 帧 / `10.5105s`, 音频 `504,504` 采样严格同步 | `1260/1260` 零报错、全部唯一，相邻重复 `0`，`phase6` 极差 `0.032`、`phase5` 极差 `0.049` |
| `P1058191.MOV` | **`0x011B` NTSC**（HUD `FHD 100p`） | `2304×1920`（`6:5`） | HEVC 10-bit `yuv420p10le`, `289.38 Mbps`, V-Log | `120000/1001`（`119.88p`）, XML `119.88p`, `720` 帧 / `6.0060s`, 音频 `288,288` 采样严格同步 | `720/720` 零报错、全部唯一，相邻重复 `0`，`phase6` 极差 `0.058`、`phase5` 极差 `0.035` |
| `P1058190.MOV` | `0x011B` PAL | `2304×1920`（`6:5`） | HEVC 10-bit, `288.82 Mbps` | `100/1`（`100.00p`）, XML `100p`, `1152` 帧 / `11.5200s`, PTS 步长 `[1000]` | — |
| `P1058189.MOV` | `0x011A` NTSC | `2880×960`（`3:1`） | HEVC 10-bit, `289.41 Mbps` | `120000/1001`（`119.88p`）, XML `119.88p`, `1080` 帧 / `9.0090s`, PTS 步长 `[1001]` | — |

> 注：离线帧差可排除重复帧与 5:6 / 4:5 插帧节奏；绝对独立曝光频率仍需毫秒计时器实拍最终确认。

### 3. 构建产物与校验和（`python` == `python -O` 确定性一致）

| 语言包 | 压缩包 | 大小 | `S9CORE.BIN`（软/硬余量） | ZIP SHA-256 |
| --- | --- | ---: | --- | --- |
| **中文（CN）** | [S9_0210_1.0.6_CN.zip](S9_0210_1.0.6_CN.zip) | `53,144 B`（7 文件） | `38,288 B`（`20,080 B` / `27,248 B`） | `e8d76d582876654195210681957b5dc578fcbacbaed68fcf11c01851d1fd6f77` |
| **English（EN）** | [S9_0210_1.0.6_EN.zip](S9_0210_1.0.6_EN.zip) | `53,334 B`（7 文件） | `38,328 B`（`20,040 B` / `27,208 B`） | `28440e9f7c5f20e3899c7db02333869a574422563a82cfea8a41af73d0354751` |

- `S9CORE.BIN` CN：`097b2e4adfef0a3f9ee406e35f6aaf215c22c2d0cfaf16165ea50435a5a64d1f`
- `S9CORE.BIN` EN：`ff6d7cf40667908e6cf9cc61ae94e2ae237c5416218d2786347662cb9311ee0e`
- `S9FONT.BIN`（共用，193 字形）：`20,088 B`（`ee72c799b5e25b86f0e9169e95160292ecfec36c862549fbc5b1159d3bc28f5e`）
- `S9MOD.PKG`（共用，23 档）：`84,664 B`（`18a25e63ea55616cb1cd2e0b05cab9df451c8bb42e76ee2b68597795883d7bd4`）

### 4. 离线回归验证

- **CN & EN 各 7 套 Unicorn 回归（50/50 PASS，0 EEPROM 写入）**：`verify_test6.py`（9/9，含 `0x0118/0x011B` 仅放行 `0x00FB` 与 `0x0119/0x011A` 放行 `0x00FB/0x0177` 隔离）、`verify_test7_fixes.py`（9/9）、`verify_test8_log.py`（8/8）、`verify_test9_wake.py`（6/6）、`test_sd.py`（4/4）、`test_ext_font.py`（7/7）、`test_v105_wake.py`（7/7）。
- 已直接核验两包 `S9CORE.BIN` 内置 `S9 1.0.6\0` 标题与 `CARRIER_TBL`。

### 5. 完整继承自 `v1.0.5`

包含 `S9F1` 外置字库（释放 `19.1 KiB`）、`~84ms` 唤醒 `10×` 提速、UHS-I SDR104 默认开启、17 点位拍照电子快门 `1/16000s`（`0x011C`）、分辨率降序 3 页视频菜单、`S9LOG.BIN` 可开关日志与 PR #5 陀螺仪共存（默认 `OFF`）。

### 6. 使用须知（关机后无法唤醒的恢复方法）

- **可能原因**：理论上可能是相机原厂某项设置抢占了扩展菜单的唤醒入口，目前暂未定位具体是哪一项设置引发冲突。
- **最稳定的恢复步骤**：① 相机**恢复默认出厂设置** → ② 关机、**断开数据线、拔出内存卡、扣下电池**（静置约 30 秒）→ ③ 装回电池**无卡开机一次** → ④ 关机重新插卡，切至**视频 M 档**开机即可正常唤醒。
- **欢迎反馈**：如果你确认了具体是哪一项原厂设置/模式导致关机后无法唤醒，欢迎提交 Issue 告知。

---

## English

### 1. What's Fixed (`v1.0.5 → v1.0.6`)

**Fixed recording failure on `0x0118` (`HFR 3KOG 2880 120P`) and `0x011B` (`HFR 2.3K 6:5 120P`) in NTSC:**

- **Root cause**: `TEST10` (carried into `v1.0.1–v1.0.5`) changed the NTSC carrier of `0x0118` and `0x011B` from `0x00FB` (FHD 100p) to `0x0177` (FHD 119.88p). Both profiles use `drv=0x09` (3968-line 2×2 readout = 1984 active lines) and hijack P06 timing row `0x11E3F5910` to `(drv=0x09, fps=10000, 448×2142/ws60, vmax=2142 ≥ 1984)`. Requesting `0x0177` (`fps=11988`) misses that hijacked row and falls back to stock **`0x11E3F5B70` (`455×1760/ws62, vmax=1760 < 1984`)**, preventing recording.
- **Fix**:
  - Reverted **`0x0118`** and **`0x011B`** NTSC carriers in `CARRIER_MAP` back to **`0x00FB`** (`0x00FB / 0x00FB / 0x00FB`; `0x0119` and `0x011A` remain `0x0177 / 0x00FB / 0x00FB`).
  - Restored `__carrier_set_qual_hook` isolation: `0x0118`/`0x011B` allow **`0x00FB` only** (reject `0x0177` and all 24–60p carriers); `0x0119`/`0x011A` allow `0x00FB`/`0x0177` and reject 24–60p.
  - Updated OSD title to **`S9 1.0.6`**. All other 6 files (`S9MOD.PKG`, `S9FONT.BIN`, `S9AUTO.BIN`, `S9MOD.CFG`, `S9GYRO.DAT`, `S9GYRO.CFG`) are **byte-identical** to `v1.0.5` (**7 files total**).

> **Expected Behavior Notice (NTSC `0x0118` / `0x011B`)**:  
> Under **NTSC**, the camera's stock HUD displaying **`FHD 100p` (`0x00FB`)** when **`0x0118`** or **`0x011B`** is active is **expected safe-carrier behavior** — actual recorded files are still full-bitrate **`119.88p` (`120000/1001`)**. Do not force the carrier back to `FHD 120p` (`0x0177`), or recording will fail due to the `vmax=1760` mismatch above.

### 2. Real-Camera Verification (Identical Logic on `HFRFIX_CN`)

| Clip | Mode / System | Resolution / DAR | Codec / Bitrate | Frame Rate / Duration | Decode & Cadence |
| --- | --- | --- | --- | --- | --- |
| `P1058192.MOV` | **`0x0118` NTSC** (HUD `FHD 100p`) | `2880×1920` (`3:2`) | HEVC 10-bit `yuv420p10le`, `285.76 Mbps` | `120000/1001` (`119.88p`), XML `119.88p`, `1260` f / `10.5105s`, audio synced | `1260/1260` 0 errors, all unique, 0 adj dups, `phase6` spread `0.032`, `phase5` `0.049` |
| `P1058191.MOV` | **`0x011B` NTSC** (HUD `FHD 100p`) | `2304×1920` (`6:5`) | HEVC 10-bit `yuv420p10le`, `289.38 Mbps` | `120000/1001` (`119.88p`), XML `119.88p`, `720` f / `6.0060s`, audio synced | `720/720` 0 errors, all unique, 0 adj dups, `phase6` spread `0.058`, `phase5` `0.035` |
| `P1058190.MOV` | `0x011B` PAL | `2304×1920` (`6:5`) | HEVC 10-bit, `288.82 Mbps` | `100/1` (`100.00p`), XML `100p`, `1152` f / `11.5200s` | PTS step `[1000]` |
| `P1058189.MOV` | `0x011A` NTSC | `2880×960` (`3:1`) | HEVC 10-bit, `289.41 Mbps` | `120000/1001` (`119.88p`), XML `119.88p`, `1080` f / `9.0090s` | PTS step `[1001]` |

> Note: Software cadence checks rule out duplicate frames and 5:6 / 4:5 pulldown; confirming independent sensor exposure frequency still requires filming a millisecond timer.

### 3. Artifacts & Checksums (`python` == `python -O`)

| Edition | Archive | Size | `S9CORE.BIN` (soft/hard free) | ZIP SHA-256 |
| --- | --- | ---: | --- | --- |
| **Chinese (CN)** | [S9_0210_1.0.6_CN.zip](S9_0210_1.0.6_CN.zip) | `53,144 B` (7 files) | `38,288 B` (`20,080 B` / `27,248 B`) | `e8d76d582876654195210681957b5dc578fcbacbaed68fcf11c01851d1fd6f77` |
| **English (EN)** | [S9_0210_1.0.6_EN.zip](S9_0210_1.0.6_EN.zip) | `53,334 B` (7 files) | `38,328 B` (`20,040 B` / `27,208 B`) | `28440e9f7c5f20e3899c7db02333869a574422563a82cfea8a41af73d0354751` |

### 4. Offline Regression Suites
CN & EN **50/50 PASS** each (0 EEPROM writes): `verify_test6.py` (9/9), `verify_test7_fixes.py` (9/9), `verify_test8_log.py` (8/8), `verify_test9_wake.py` (6/6), `test_sd.py` (4/4), `test_ext_font.py` (7/7), `test_v105_wake.py` (7/7).

### 5. Usage Notice (Menu Wake Recovery After Power Cycle)
If the menu fails to wake after a power cycle, a stock camera setting may be intercepting the wake trigger (exact setting not yet identified). Most reliable recovery:
1. **Reset the camera to factory default settings**.
2. Power off, **disconnect USB**, **remove the SD card**, and **remove the battery** (~30 seconds).
3. Reinsert the battery and **boot once without the SD card**.
4. Power off, reinsert the SD card, switch to **Video M mode**, and power on.

If you identify which exact stock setting or mode triggers this issue, please open an Issue to report it.
