# macOS 27.3 (`26C5035r`) Bring-Up Progress — Xiaomi Pad 6 (`pipa`)

**Status:** Project paused / archived on **2026-12-30** by the repository owner. All local build outputs, firmware dumps, and temporary files have been cleaned up on the host machine; **all hardware tests were RAM-only (`fastboot boot`)**, leaving Android / HyperOS partitions untouched.

## Target Hardware

* **Device:** Xiaomi Pad 6 (`pipa`, model `23043RP34G` GLOBAL)
* **SoC:** Qualcomm SM8250-AC / Snapdragon 870 (ARMv8.2-A, no hardware `FEAT_PAuth`)
* **Memory / Storage:** 8 GB RAM (`0x100000000..0x276c00000` ≈ **5.86 GiB** usable high bank confirmed via `/proc/iomem`), 256 GB SKhynix UFS 3.1 (`sda34` `userdata`)
* **Panel:** Tianma NT36532 (`0x36`, Dual-DSI `1800×2880`, 32 bpp)

## Completed & Verified

### 1. Repository Customization & CI
* Customized fork (`Entahlah831/UniXNU-pipa-macos27`, branches `pipa-8gb-23043rp34g` & `main`, commit `121d142`):
  * Fixed Tianma (`0x36`) vs CSOT (`0x42`) panel maker IDs and aligned 8 GB DRAM geometry (`0x200000000`).
  * Fixed C11 / Python / CI checks, synced `14-macos-addon-daemons.patch` (`libexec` bind), and updated `Ath12kWifi` `scan_cache_updated` ABI.
  * `UniXNU pipa CI` passed green on both `pipa-8gb-23043rp34g` and `main`.
* Built **`gpuaddon`** (`libvulkan_freedreno.dylib` + `NativeAdrenoMetal.bundle` → `gpu-addon-macos27.bin`, SHA-256 `70750e08c702487ce9b0d7d246ce09b0dbd3f6f7d2349a40d3a96513b3b2ea4e`) via GitHub Actions `macos-26-intel` (run `52129499909`).

### 2. Full Local Linux Cross-Build (WSL2 Ubuntu 24.04)
* Built full `macos-27.3-26C5035r` (`arm64e`, XNU 12377) kernel + all 13 archives + `emit_prelink.py` with locally extracted real tablet firmware blobs (never committed to Git).
* Verified **SW-PAC Tier 1 static rewriter** (`rewrite-arm64e-pac.py --allow-arm64 --verify --stats --json`):
  * `22,827,695` instructions scanned, **`801,963` rewritten** (`800,897` PAC + `1,044` LDAPR + `22` PSTATE), **`0` fallbacks**, `"verified": true`.
* Local Linux cross-build patches required on Ubuntu 24.04 (not yet upstreamed):
  * `scripts/linux/prepare-xnu.py`: strip clang's 4th `__ptrauth` argument `"authenticates-null-values"` and build `libcc_kext.a` for `arm64e`.
  * `scripts/unixnu/kernel.py`: remove `-D__ARM_ARCH_8_3..8_5__=1` (SM8250 Cortex-A77 is ARMv8.2-A without `FEAT_DIT`).
  * `scripts/build-fileset-release-reference.py`: pass Linux host make args (`HOST_CC`, `MIGCOM`, `TIGHTBEAMC`, `BUILD_DSYM=0`, `MEMORY_SIZE`, `SYSCTL_HW_*`, `LD_KERNEL_LIBS`).
  * `scripts/unixnu/ipsw.py`: decrypt `.dmg.aea` via `blacktop/ipsw` (`ipsw fw aea`) on Linux.

### 3. Real-Hardware Milestones (`fastboot boot`, RAM-Only)
1. **UEFI & Boot Menu:** `SILICIUM_UEFI.fd` + Tianma GOP framebuffer (`1800×2880`) + `UniXNU v0.1.0` boot menu + FAT payload + `DarwinBoot` loaded cleanly on physical hardware.
2. **Fixed `DarwinBoot` `Load Error`:** Disassembling `DarwinBoot` inside `SILICIUM_UEFI.fd` showed `DarwinBoot.c:260` rejects `com.apple.kernel` when its Mach-O `cpusubtype` differs from the root `MH_FILESET` header. Linux `ld64` emitted `0x80000002` for `com.apple.kernel` while root + 82 Apple kexts use `0xc0000002`. Patching `com.apple.kernel` `cpusubtype` (`0x198000 + 8`) to `0xc0000002` made all **83/83** fileset members consistent and passed all `DarwinBoot` validation checks.
3. **Kernel Hand-Off:** Reached `DARWINBOOT: hand-off to the kernel` on real hardware:
   * `kernel va 0xFFFFFFF007004000 pa 0xFFE04000`, `entry pa 0x104AD3490`, `args pa 0x108924000`, `window 0x170000000` (`5.75 GiB`, fits the real `5.86 GiB` bank), `excluded ranges 0`, `video base 0x9C000000 1800x2880 row 7200 32 bpp`, `ExitBootServices` OK (green square).
4. **Hands-Free USB `PIPALOG` Ramoops Reader:**
   * Discovered stock HyperOS DTB sets `/reserved-memory/ramoops` to `reg = 0xB0000000 0x100000` (`record-size = 0x100000`, `console-size = 0`, `pmsg-size = 0`), causing empty `/sys/fs/pstore/console-ramoops-0`.
   * Patching `package/linux-log/build-log-reader.py` to rewrite `/reserved-memory/ramoops` to `reg = 0x0 0xb0000000 0x0 0x400000`, `console-size = 0x200000`, `pmsg-size = 0x200000`, `record-size = 0x0` enabled `ramoops: using 0x400000@0xb0000000` and mounted `PIPALOG` cleanly over USB Mass Storage on Windows, proving `0xB0000000` RAM persists across warm reset.
   * Note: `--cold` mode should be used on the custom 4.19 kernel so `reader.img` reboots cleanly after capture instead of hanging on `qcom,force-warm-reboot`.
5. **XNU 12377 Early Boot & MMU Enable Verified on SM8250:**
   * Stage 1–3 early-boot probe (`XNU:S1` → `XNU:S2` → `PSCI_SYSTEM_RESET`) auto-rebooted back to `fastboot` in **18 seconds** and recorded both `XNU:S1` and `XNU:S2` in `0xB0000000`.
   * **Proven on real Xiaomi Pad 6 hardware:** XNU 12377 (`arm64e` + SW-PAC) entered `_start`, built bootstrap page tables, programmed `TCR_EL1`/`TTBR0`/`TTBR1`/`MAIR_EL1`/`VBAR_EL1`, **enabled the MMU + caches (`SCTLR_EL1 = 0x3454593d`)**, and executed post-MMU code cleanly.
   * Full `__TEXT_EXEC` scan confirmed **0** remaining illegal `AP*Key*` / `DIT` / `ERETAB` / `PAC` instructions on the boot path (4 `mrs API*Key*` occur only inside `_arm64_ropjop_test`).

## Remaining Open Items / Blockers (To Resume Later)

1. **Post-MMU hang before console init:** Execution passes `common_start` MMU enable, but hangs before visible console output.
   * *Note:* On `macos-27.3`, `macos-verbose-text-console.patch` activates framebuffer text output via **`vc-text=1`** (not `-v`).
   * A linked (`ld.lld -Ttext=0`) `_arm_init` + `_panic` + EL1 sync/SError `ramoops` breadcrumb probe (which maps `0xB0000000` in `TTBR0` before MMU enable) was built and verified locally, but not yet run on the tablet.
2. **Non-destructive dual-boot rootfs lookup:** `drivers/PipaUfs/RootLayout.h:118` currently hardcodes GPT partition name `"userdata"` instead of checking `"unixnu"` first (needed to avoid overwriting Android `userdata` when testing side-by-side).
3. **APFS Data seed (`data.dbr`):** `scripts/make-macos-data-seed.py` still requires macOS `hdiutil`/`diskutil` (not yet reproducible natively on Linux).
4. **Live demo limitation:** Full `macos-27.3` rootfs (`OS` + `SystemOS` + `App`, >16 GiB) exceeds 8 GB RAM and requires a dedicated UFS partition (USB-C external SSD rootfs boot is not implemented).
5. **GitHub Actions on fork:** Account-level Actions quota/lock returned `HTTP 422: Actions has been disabled for this repository` during the session, which is why builds moved to local WSL2.
