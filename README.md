# latent-venus — DC-S9 FW 0210 · State 8 持久化底座 + SD 卡自启包 + 通用 5 栏多语言 OSD 扩展菜单

> **Latent Venus** 是一个 LUMIX DC-S9（FW 0210）/ Venus Engine 固件研究项目。名字取自摄影中的「潜影」（latent image）——能力早已存在于机器之中，只是等待显影。

[中文](#中文) · [English](#english) · [Standalone English Edition (README_EN.md)](README_EN.md) · [稳定版公测 1.0 发布说明 (CN/EN)](03_osd_firmware_pack/RELEASE_NOTES_STABLE_1.0_BETA.md)

![Latent Venus 稳定版公测 1.0 宣传图](03_osd_firmware_pack/previews/promo_stable10_beta_zh_16x9.png)

## 中文

> ⚠️ **重要提示：需要全功能 TYPE-C 或 USB 3.0 接口及数据线，否则会导致无法刷入。**

> **兄弟项目**：[lumix-s9-mod](https://github.com/wlxz-v/lumix-s9-mod) 专注 **100% RAM-only 运行期固件调制**（ProRes / All-Intra 解锁、真 0% 降噪与锐化、自定义传感器读出模式等）；本仓库 **latent-venus** 负责 **Flash State 8 持久化底座、SD 卡自启功能包、以及通用 5 栏多语言 OSD 扩展菜单固件包（最新：稳定版公测 1.0 `STABLE_1.0_BETA_CN` / `STABLE_1.0_BETA_EN`，22 档载荷 / 21 项菜单按分辨率排序，含 4 档独立 HFR 100/120p 与低帧几何修复）**。

### 可移植性约定

仓库内**不含任何绝对路径**。所有文档链接、命令示例、构建入口均以**仓库根目录**为基准，clone 到任意位置（Windows / macOS / Linux）后按原样执行即可。

### 目录结构

```text
latent-venus/                                  [根目录：总项目]
├── README.md                                  本总览（中英双语）
├── README_EN.md                               独立英文总览
├── S9_一键刷入工具.bat                         Windows 纯 ASCII 启动器（自检 / 探测 / 刷入 / SD 部署 / 卸载）
├── 01_state8_base/                            [① State 8 Flash 持久化底座（全依赖独立备份）]
│   ├── README.md                              底座清单、离线验证与刷写/回滚命令
│   ├── archive/                               state8 270/270 离线自证归档 + loader/wrapper 权威字节
│   ├── build/                                 _install.py / _fnv8.py / _flashprobe.py / S9PERS.BIN / state0 备份
│   ├── data/                                  flash_layout.json
│   ├── kit/                                   完整 kit.s9mod 运行与仿真工具包
│   ├── res/                                   16 份持久化步骤 blob + loader/wrapper
│   ├── tools/                                 s9_tool.py / selftest_base.py / exit_service.py
│   └── s9.py                                  CLI 入口（hookcheck 等）
├── 02_sd_autostart_packs/                     [② SD 卡独立自启功能包总目录]
│   ├── README.md                              功能包索引与开发规范
│   ├── gyro_ibis_logger/                      [陀螺仪 + IBIS 记录器 v1.7（6K30 / 6KOG / 6K65 已上机）]
│   ├── prores_alli/                           [ProRes + All-Intra 双文件自启包]
│   └── sd_playback_fix/                       [高速卡回放秒进 + V60 开机直进 UHS-II 单文件包，真机已验证]
├── 03_osd_firmware_pack/                      [③ 通用 5 栏多语言 OSD 固件包（稳定版公测 1.0，21 可见 / 22 载荷）]
│   ├── README.md                              中英双语索引、SHA-256 清单与部署步骤
│   ├── RELEASE_NOTES_STABLE_1.0_BETA.md       稳定版公测 1.0 发布说明（RC37 → 公测 1.0 全量更新）
│   ├── S9_0210_STABLE_1.0_BETA_CN.zip         最新中文 UI 6 文件包 51,024 B
│   ├── S9_0210_STABLE_1.0_BETA_CN.json        中文版 SHA-256 清单
│   ├── S9_0210_STABLE_1.0_BETA_EN.zip         最新纯英文 UI 6 文件包 51,258 B
│   ├── S9_0210_STABLE_1.0_BETA_EN.json        英文版 SHA-256 清单
│   ├── S9_0210_B_RC37.zip / _EN.zip           上一版回退包（18 档）
│   └── previews/                              宣传图与 Hesperus 实跑截图（CN / EN）
├── 04_osd_developer_docs/                     [④ OSD 开发者文档（2026-12-16 基线镜像：12 份手册）]
└── 05_android_base_flasher/                   [⑤ Android 手机端底座刷写 App（v2.2.1 · 中英双语 · Material Design 3）]
    ├── README.md                              中英双语安装与四步使用指南
    ├── LatentVenus-BaseFlasher-2.2.1.apk      免电脑 USB OTG 底座刷写与串口开关 APK（117,967 B）
    └── android_src/                           零依赖纯 Java Android 工程源码（AGP 8.5.2 / minSdk 24）
```

### 最新版本：稳定版公测 1.0（`STABLE_1.0_BETA_CN` 中文 & `STABLE_1.0_BETA_EN` 英文）— 21 可见项（22 载荷）· 5 栏 · 6 文件

| 语言包 / 组件 | 压缩包 | 核心大小 | Zip SHA-256 |
| --- | --- | ---: | --- |
| **中文界面 · 最新（稳定版公测 1.0）** | [S9_0210_STABLE_1.0_BETA_CN.zip](03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_CN.zip) (`51,024 B`) | `54,760 B`（软余量 `1,560 B`） | `91f5ffd0013abd2a6efd888b35d7de7058f0bdfcd40f717f49edbee5071b0b59` |
| **English UI · Latest (STABLE 1.0 Public Beta)** | [S9_0210_STABLE_1.0_BETA_EN.zip](03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_EN.zip) (`51,258 B`) | `54,788 B`（软余量 `1,532 B`） | `0b3e67b369ba8bd2a39bfe13cf09282fee68c246e2040c7d0b32fc30c6c62db6` |
| **回退版本（`B_RC37` / `B_RC37_EN`，18 档）** | [CN](03_osd_firmware_pack/S9_0210_B_RC37.zip) / [EN](03_osd_firmware_pack/S9_0210_B_RC37_EN.zip) | `53.2 KB` | 不含 RC38–RC39、低帧修复与四档独立 HFR |
| **Android 手机端底座刷写 App（`v2.2.1` · 双语）** | [LatentVenus-BaseFlasher-2.2.1.apk](05_android_base_flasher/LatentVenus-BaseFlasher-2.2.1.apk) (`117,967 B`) | 内置 `lv-plan/1` + 17 扇区 | `f762d3eec30b01b22fe66f83276c5f05212db1c4307e48a733494d7920e202f5` |

#### `RC37 → 稳定版公测 1.0` 重要更新摘要

- **`RC38`**：**关机免拔电池**（三钩子同版/跨版 `S9A2` 原地自愈 + 状态机超时看门狗 + 单次错误退避）；**C1/C2/C3 稳锁**（改钩唯一入口 `SetRecQuality@0x11C8B65B0`，免疫 `memcpy` 误撤防 + 同载体两段式 Bounce）；**`S4`/`S5` 真裁切**（补齐全部 16 槽 `LUT_DRV_BASE` 与遗漏 `ISP_CROP` 列）；**Plane `0x15` 硬件半透明主题**（深色半透 `0xB8` / 纯黑实底 `0xFF` / 通透悬浮 `0x68`）。
- **`RC39`**：严格收紧 `__hook_is_ours` 边界与 `body_len <= 0x10000`；对称化 `__hm_wait` 自愈与暖重启防复用；P05 只读表驱动手动帧率保活、跨 `NTSC/PAL/24Hz` 与 `MP4 → MOV` 自动重配、载体失败原子回滚；**OSD 渲染提速 `3.81×`**（`__osd_fill` `5.28×` 加速，像素零差异）。
- **`TEST1–TEST4`**：3K/2.3K 全切 UHD 底座并补齐低帧 HEVC 描述符，`S22` LV 输入契约修正为 16:9→6:5；隐藏重复 `S12`（`0x010C`）仅留原厂 `S6`（`0x0106`）；原生换帧率触发 bit7 强制重建；省电唤醒按键 latch 修复。
- **`TEST5`**：**根治低帧录制 16:9 拉伸/压缩变形 Bug**——实拍对照定位 `calc_crop_wh@0x11CBE9F20` 在 `0x12..0x24` 且 `w2 != 1` 时跳过 `ISP_CROP[blk0]` 硬编码返回 16:9；在 6 个 UHD 配置中追加单指令 **`0x11CBEA9C0: b.ne → nop`**，全帧率恢复准确裁切并在退出时自动还原原厂 `6000×3368`。
- **`RC51–RC52 → 稳定版公测 1.0`**：**新增 4 档独立 HFR 100/120p 实拍档位**（`0x0118 HFR_OG`、`0x0119 HFR_CS`、`0x011A HFR_US`、`0x011B HFR_65`，保留 IPC 834 码控交换 `0x10AD/0x10AE` 消除伪影，支持无还原键直接互切）；增加 `__carrier_set_qual_hook` 高帧隔离与 `24Hz` 拒绝防护；**视频菜单按分辨率严格降序重排**（常规 24–60p 在 HFR 120p 之前，共 16 可见视频 + 5 解锁 = **21 项**）；同步发布**中文版**与**纯 ASCII 英文版**双语包。

#### Android 手机端底座刷写 App（`v2.2.1` · 中英双语 · Material Design 3）

- 免电脑通过 Android USB OTG 直连 **LUMIX DC-S9（FW 0210）**，提供独立 RAM 串口开关（`0x9340` 开/关）与 **State 8 底座刷入 / State 0 还原 / 只读探测与七扇区备份**，详见 [05_android_base_flasher/README.md](05_android_base_flasher/README.md)。

![稳定版公测 1.0 中文菜单第 2/3 页](03_osd_firmware_pack/previews/STABLE_1.0_BETA_CN_page2.png)
![稳定版公测 1.0 中文菜单第 3/3 页](03_osd_firmware_pack/previews/STABLE_1.0_BETA_CN_page3.png)

### 快速开始

1. 确认相机为 **FW 0210** 且已刷入 **State 8** 底座（电脑端见 [01_state8_base/README.md](01_state8_base/README.md) 或 [S9_一键刷入工具.bat](S9_一键刷入工具.bat)；Android 手机端可使用 [05_android_base_flasher/](05_android_base_flasher/README.md)）。
2. 按需**任选一个**语言包解压：`S9_0210_STABLE_1.0_BETA_CN.zip`（中文）或 `S9_0210_STABLE_1.0_BETA_EN.zip`（英文）。
3. 将包内全部 **6 个文件**（`S9AUTO.BIN`、`S9CORE.BIN`、`S9MOD.PKG`、`S9MOD.CFG`、`S9GYRO.DAT`、`S9GYRO.CFG`）复制到 **SD 卡根目录**；切勿与旧版或其他独立 `S9AUTO.BIN` 混拷。
4. 拔 USB → 关机 → **拆下电池静置 30 秒彻底断电** → 装回电池正常开机。
5. 默认同时按 **`BACK + Q`** 唤醒 5 栏菜单（可在「扩展设置」改为 `单按Q` / `2xBACK` / `2xQ`）。
6. **回滚**：删除 SD 卡根目录 6 个文件并拔电池 30 秒；彻底卸载 Flash State 8 请运行 `S9_一键刷入工具.bat` 菜单 `[6]`。

### 分层组件与状态

| 目录 | 作用 | 状态 |
| --- | --- | --- |
| `01_state8_base/` | State 8 Flash 持久化底座（8 步刷写、断点续传、完整卸载回 State 0） | 离线 270/270 + 62/62；已上机部署 |
| `02_sd_autostart_packs/prores_alli/` | 独立双文件自启包（ProRes + 43 项 All-Intra） | 离线 11/11 彩排通过 |
| `02_sd_autostart_packs/sd_playback_fix/` | 独立单文件自启包（`S9AUTO.BIN` `1,896 B`，修复高速卡回放黑屏卡顿；@JimiZhou · PR #2） | **2026-12-20 真机已验证** |
| `02_sd_autostart_packs/gyro_ibis_logger/` | 独立陀螺仪 + IBIS 记录包 v1.7（`1,384 B` + `33,280 B` + CFG；@yshui1 · PR #5） | `6K30` (1.3)、`6KOG` (1.5)、`6K65` (1.7) **已上机**；已并入稳定版公测 1.0 共存（默认 `OFF`） |
| `03_osd_firmware_pack/` | 通用 5 栏多语言 OSD（**稳定版公测 1.0**，21 可见 / 22 载荷，含 4 档独立 HFR 与低帧修复） | **Unicorn 9/9 + Hesperus v0.8.1 PASS**；公测实拍征集中 |
| `04_osd_developer_docs/` | 12 份开发者手册（2026-12-16 基线镜像） | 参考镜像 |
| `05_android_base_flasher/` | Android 手机端底座刷写与串口开关 App（`v2.2.1`，Material Design 3，中英双语，含源码） | 离线构建与载荷 SHA-256 校验通过；真机 OTG 持续适配中 |

### 安全红线

- 严禁写入 EEPROM 禁区 `0x10F810000..0x10F9163FF`（所有补丁站点已自动校验隔离）。
- 严禁覆写原厂 wrapper 控制块 `0x11E5AAA00` 及服务模式非零区 `0x11E5B4000..0x11E5B6000`。
- 写入前校验 `DC-S9 / FW 0210` 指纹与全站点预检；任何不符零字节写入并安全退出。

### 贡献者与致谢

| 贡献者 / 项目 | 内容与引用 | 说明 |
| --- | --- | --- |
| **`@yshui1`** | [`PR #5`](https://github.com/wlxz-v/latent-venus/pull/5)（合入 `c4a8bfa`，MIT） | 贡献 `02_sd_autostart_packs/gyro_ibis_logger/` v1.7；已逐字节集成 `S9GYRO.DAT` 并做内存隔离与默认 `MODE=OFF` |
| **`@blink1xxxx1`** | [`lumix-s9-mod` PR #4](https://github.com/wlxz-v/lumix-s9-mod/pull/4)（`eed6470`） | 贡献**真 14-bit RAW 静态读出**（`S18` / `0x0112`，`画质解锁 → RAW14bit`） |
| **`@JimiZhou`** | [`PR #2`](https://github.com/wlxz-v/latent-venus/pull/2)（`5745124`，由 **`@scope-mobile`** 合并） | 贡献 `02_sd_autostart_packs/sd_playback_fix/`（`S9AUTO.BIN` `1,896 B`），修复高速卡回放黑屏卡顿 |
| **`hesperus-emulator`** | [`hesperus-project/hesperus-emulator`](https://github.com/hesperus-project/hesperus-emulator)（`GPL-3.0-or-later`，`v0.8.1`） | Rust 开源 4 核 LUMIX DC-S9 硬件级仿真器，用于冷启、UI、跨档切换与运行态 DRAM 验证 |
| **`@wlxz-v`** | 项目维护者 | State 8 底座、`prores_alli`、稳定版公测 1.0（CN/EN 双包、分辨率排序、低帧裁切修复、四档独立 HFR 集成与防护）及 Android Base Flasher `v2.2.1` |

---

## English

> ⚠️ **Important: requires a full-featured Type-C or USB 3.0 port and a data cable; otherwise flashing will fail.**

See the standalone English overview in **[README_EN.md](README_EN.md)** and the full bilingual **`RC37 → STABLE 1.0 Public Beta`** changelog & checksums in **[03_osd_firmware_pack/RELEASE_NOTES_STABLE_1.0_BETA.md](03_osd_firmware_pack/RELEASE_NOTES_STABLE_1.0_BETA.md)**.

- **Latest English UI (`STABLE 1.0 Public Beta`, pure ASCII, 21 visible / 22 PKG profiles)**: [`03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_EN.zip`](03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_EN.zip) (`51,258 B`, SHA-256 `0b3e67b369ba8bd2a39bfe13cf09282fee68c246e2040c7d0b32fc30c6c62db6`)
- **Latest Chinese UI (`STABLE 1.0 Public Beta`, 21 visible / 22 PKG profiles)**: [`03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_CN.zip`](03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_CN.zip) (`51,024 B`, SHA-256 `91f5ffd0013abd2a6efd888b35d7de7058f0bdfcd40f717f49edbee5071b0b59`)
- **Android Base Flasher App (`v2.2.1`, Bilingual CN/EN, Material Design 3)**: [`05_android_base_flasher/LatentVenus-BaseFlasher-2.2.1.apk`](05_android_base_flasher/LatentVenus-BaseFlasher-2.2.1.apk) (`117,967 B`, SHA-256 `f762d3eec30b01b22fe66f83276c5f05212db1c4307e48a733494d7920e202f5`)
- **Portability**: zero absolute paths anywhere in this repository.
