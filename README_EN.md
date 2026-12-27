# Latent Venus — LUMIX DC-S9 (FW 0210) · State 8 Base + SD Autostart Packs + Universal Multi-Language OSD Menu

[中文总览 (README.md)](README.md) · **English Edition** · [STABLE 1.0 Public Beta Release Notes (CN/EN)](03_osd_firmware_pack/RELEASE_NOTES_STABLE_1.0_BETA.md)

![Latent Venus STABLE 1.0 Public Beta Banner](03_osd_firmware_pack/previews/promo_stable10_beta_zh_16x9.png)

> **Latent Venus** is a LUMIX DC-S9 (FW 0210) / Venus Engine firmware research project. The name comes from the photographic **latent image** — capabilities already present inside the camera, waiting to be developed.

> **Sibling project**: [lumix-s9-mod](https://github.com/wlxz-v/lumix-s9-mod) focuses on **100% RAM-only runtime firmware modulation** (ProRes / All-Intra unlocks, true 0% noise reduction and sharpening, custom sensor readout modes). **latent-venus** provides the **persistent State 8 flash base**, **standalone SD-card autostart packs**, and the **universal 5-tab multi-language extended OSD firmware pack** (**STABLE 1.0 Public Beta**: `STABLE_1.0_BETA_EN` / `STABLE_1.0_BETA_CN`).

> ⚠️ **Important: requires a full-featured Type-C or USB 3.0 port and a data cable; otherwise flashing will fail.**

## Latest Release: STABLE 1.0 Public Beta (`EN` & `CN`) — 21 Visible (22 PKG) · 5 Tabs

| Edition | Archive | `S9CORE.BIN` | Zip SHA-256 |
| --- | --- | ---: | --- |
| **English UI · Latest (`STABLE 1.0 Public Beta`)** | [`03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_EN.zip`](03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_EN.zip) (`51,258 B`) | `54,788 B` (`1,532 B` soft free) | `0b3e67b369ba8bd2a39bfe13cf09282fee68c246e2040c7d0b32fc30c6c62db6` |
| **Chinese UI · Latest (`STABLE 1.0 Public Beta`)** | [`03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_CN.zip`](03_osd_firmware_pack/S9_0210_STABLE_1.0_BETA_CN.zip) (`51,024 B`) | `54,760 B` (`1,560 B` soft free) | `91f5ffd0013abd2a6efd888b35d7de7058f0bdfcd40f717f49edbee5071b0b59` |
| **Previous Fallback (`B_RC37_EN` / `B_RC37`, 18 profiles)** | [`EN`](03_osd_firmware_pack/S9_0210_B_RC37_EN.zip) / [`CN`](03_osd_firmware_pack/S9_0210_B_RC37.zip) | `53.2 KB` | Excludes RC38–39, low-fps fix & 4 HFR modes |
| **Android Base Flasher App (`v2.2.1`, Bilingual CN/EN)** | [`05_android_base_flasher/LatentVenus-BaseFlasher-2.2.1.apk`](05_android_base_flasher/LatentVenus-BaseFlasher-2.2.1.apk) (`117,967 B`) | Embedded `lv-plan/1` + 17 sectors | `f762d3eec30b01b22fe66f83276c5f05212db1c4307e48a733494d7920e202f5` |

### What Changed (`RC37 → STABLE 1.0 Public Beta`)
- **`RC38`**: Battery-pull-free soft-power-off wake recovery (3-hook `S9A2` self-heal + watchdogs + one-shot error backoff); C1/C2/C3 immunity via `SetRecQuality@0x11C8B65B0` hook + same-carrier bounce; full 16-slot `LUT_DRV_BASE` (`0x0C`) and `ISP_CROP` columns for true-crop `S4`/`S5`; hardware Plane `0x15` per-pixel Alpha translucent UI themes.
- **`RC39`**: Strict `[0x110000000, 0x120000000)` hook bounds, symmetric `__hm_wait` self-heal, warm-reboot stale-CB guard; P05 table-driven manual fps retention, automatic `NTSC/PAL/24Hz` & `MP4 → MOV` reconfigure, atomic rollback on carrier failure; **3.81× faster OSD draw** (`__osd_fill` `5.28×`, zero pixel diff).
- **`TEST1–TEST4`**: Rebuilt 3K/2.3K (`S6/S7/S9/S10/S22`) on the UHD 24–60p carrier family with full low-fps HEVC descriptors and `S22` 16:9→6:5 LV remap; hid duplicate `S12` (`0x010C`, kept dormant); added bit-7 force-refresh marker for manual fps changes; power-save wake button latch fix.
- **`TEST5`**: Fixed real-camera low-fps 16:9 stretch/squeeze bug (`P1058165.MOV` vs `P1058166.MOV` measured `ay/ax = 1.1812` vs `1.1877`) by NOPing **`0x11CBEA9C0`** (`b.ne → nop`, `FLAG_CODE`) in `calc_crop_wh@0x11CBE9F20` across all 6 UHD profiles; cleanly restores stock `6000×3368` on exit.
- **`RC51–RC52 → Public Beta 1.0`**: Added **4 independent HFR 100/120p modes** (`0x0118 HFR_OG`, `0x0119 HFR_CS`, `0x011A HFR_US`, `0x011B HFR_65`, IPC 834 `0x10AD/0x10AE` swap eliminating artifacts, donor carriers `251/251/251` & `375/251/251`), `__carrier_set_qual_hook` HFR isolation, `24Hz` refusal (`ST_M3_PRECHECK`, 0 writes), **resolution-sorted 3-page video menu** (`16` visible video paired regular-before-HFR + `5` unlocks = **`21` selectable items**), and kept stable refresh logic.

### Quick Start (`STABLE 1.0 Public Beta`)
1. Ensure the camera runs **FW 0210** with the **State 8** base installed (`01_state8_base/` on PC, or [`05_android_base_flasher/`](05_android_base_flasher/README.md) on Android via USB OTG).
2. Extract **one** archive: `S9_0210_STABLE_1.0_BETA_EN.zip` (English) **or** `S9_0210_STABLE_1.0_BETA_CN.zip` (Chinese).
3. Copy all **6 files** (`S9AUTO.BIN`, `S9CORE.BIN`, `S9MOD.PKG`, `S9MOD.CFG`, `S9GYRO.DAT`, `S9GYRO.CFG`) to the SD card root. Never mix with older versions or standalone `S9AUTO.BIN` packs.
4. Power off, **remove the battery for 30 seconds**, reinstall, and boot normally.
5. Default wake: **`BACK + Q`** (`SETUP → WAKE KEY` supports `BACK+Q` / `Q` / `2xBACK` / `2xQ`).
6. **Rollback**: delete the 6 SD-card files → pull the battery for 30 seconds → boot normally.

### Components Summary
| Directory | Purpose | Status |
| --- | --- | --- |
| `01_state8_base/` | Persistent State 8 flash base (8-step install, full rollback to State 0) | Offline 270/270 + 62/62; deployed on body |
| `02_sd_autostart_packs/prores_alli/` | Two-file SD autostart pack (ProRes & 43 All-Intra modes) | Offline 11/11 rehearsal |
| `02_sd_autostart_packs/sd_playback_fix/` | Single-file SD autostart pack fixing V60/UHS-II playback stalls (`@JimiZhou`, PR #2) | **Real-device verified 2026-12-20** |
| `02_sd_autostart_packs/gyro_ibis_logger/` | Standalone gyro + IBIS logger v1.7 (`@yshui1`, PR #5, MIT) | Camera-tested; co-packaged default `OFF` |
| `03_osd_firmware_pack/` | Universal 5-tab multi-language OSD (**STABLE 1.0 Public Beta**, 21 visible / 22 PKG) | **Unicorn 9/9 + Hesperus v0.8.1 PASS**; Public Beta field testing |
| `04_osd_developer_docs/` | 12 mirrored upstream manuals (2026-12-16 baseline) | Reference mirror |
| `05_android_base_flasher/` | Standalone Android USB OTG base flasher & RAM `0x9340` serial switch (`v2.2.1`) | Offline verified; real-phone OTG ongoing |

### Contributors & Acknowledgements
- **`@yshui1`** (`PR #5`, `gyro_ibis_logger` v1.7, MIT) · **`@blink1xxxx1`** (`lumix-s9-mod` PR #4, true 14-bit RAW photo `S18`) · **`@JimiZhou`** (`PR #2`, `sd_playback_fix`, merged by `@scope-mobile`) · **`hesperus-emulator`** (`v0.8.1`, `GPL-3.0-or-later`) · **`@wlxz-v`** (maintainer).

### Portability
Zero absolute paths are used anywhere in this repository. All links and commands are relative to the repository root.
