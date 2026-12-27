# MT7922 AirPods A2DP clock — Sequoia 15.8.1 (24H32)

**Community field report and experimental v2.4.8 backport reference; not an official release.**

Device owner / hardware testing: **Dream-Jiaozi**. Diagnosis, disassembly-assisted patch design and documentation: **GPT (OpenAI), AI-assisted**. Thanks to the upstream AirportMtkWlan maintainers and contributors, and to Acidanthera/BrcmPatchRAM.

## Why this report is useful

The released [v2.4.8](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.8) (`3764f6fbdc04c506e9cf43c77a2aabf4a0eff504`) had AAC-LC forcing but not the subsequent HCI clock fix. Independently, while debugging a machine on 2026-12-27, we found that forcing AAC-LC alone did not restore sound. The Bluetooth log still reported `Failed to read BT clock`.

Upstream had already implemented a related, more minimal link-check bypass in [f455fda](https://github.com/Arxusion/AirportMtkWlan/commit/f455fda8fd8a57d47778600a7a2c43b8bb846d5c) on 2026-12-26 (UTC), after the v2.4.8 release; its documented test was MT7921 / Sequoia 15.8.3 (24H241). We discovered that commit while preparing this report, not during the original fix. Our field result extends the observed workaround to different hardware and an older OS build. We do not claim priority over upstream or that its current one-byte patch has been validated on our 24H32 machine.

## Test environment and observations

- MECHREVO Jiaolong 16 Pro, Ryzen 7 H255, RTX 5050 Laptop.
- MediaTek MT7922, Bluetooth USB VID:PID `13D3:3585`, existing ID mask to `0489:E0D8`.
- macOS Sequoia 15.8.1 (24H32), x86_64, OpenCore 1.0.8 DEBUG.
- Full AirportMtkWlan 2.4.8 with experimental `-mtkawdl=1`, Patcher 2.4.8 otherwise; BlueToolFixup and firmware-upload kext disabled in final tested setup.
- AirPods connected but audio was silent even after AAC-LC selection. A generic FastConnect signature from [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/commit/9fa6e54d85) had two matches. The identified target was associated with the clock-failure string; the unrelated match was left unchanged.
- The local Patcher test build (bundle version 2.4.9, NOT an upstream release) used an opt-in exact signature with only two differing bytes, via the existing runtime page-patching path. It did not replace the on-disk Apple binary.
- User reported sound at 21:04 China time, tested system and music output; subsequent internal-SSD reboot at 21:18 confirmed basic wireless operation. Same-account AirDrop both directions and Universal Clipboard also passed in the final setup; those are overall wireless results, not proof that this audio patch alone caused them.
- Long-run audio stability, sleep/wake, unrelated-account AirDrop discovery and AirPlay are not certified. Independent reproduction has not been performed.

Original test record: [Jiaolong16Pro-Hackintosh wireless report](https://github.com/Dream-Jiaozi/Jiaolong16Pro-Hackintosh/blob/2c56331632a262f0568a81c7edb7598316bf6ea8/WIRELESS-2026-12-27.md).

## Backport reference (original source verified 2026-12-28)

[MT7922-24H32-v2.4.8-experimental.patch](MT7922-24H32-v2.4.8-experimental.patch) now contains the **exact original local git diff**, retrieved directly from the test computer on 2026-12-28 (China time), against the pinned v2.4.8 commit. The original Patcher binary SHA-256 was rechecked and matches the historical record below; `git diff --check` passed. The earlier reconstructed reference was replaced after confirming its two 42-byte arrays and opt-in guard agree with the original. No new build was made.

The original local binary SHA-256 was `90e4e69ab5d562b26715f1880b9979a374d784974401184b3d7b4d944140060f`; this was independently rechecked against the original local build on the test computer, not a checksum for a new build.

The original build used the pinned MacKernelSDK submodule (`3f750085caa17ec3a7880f11c11bf4f48cd6a164`), and the upstream `bluetooth/build-bluetooth.sh` with only the firmware-building section removed, invoked as `MODULE_VERSION=2.4.9 bash bluetooth/build-patcher-only-local.sh`. No firmware installer was deployed. The original build script differs only by skipping the firmware build.

### Additional finding from direct inspection (2026-12-28)

On the running 24H32 system, read-only inspection of the on-disk `/usr/sbin/bluetoothd` found exactly one match for our full original signature, zero patched-signature matches, and one exact match for the upstream 24H241 `kClkFind` pattern. This shows the upstream newer, one-byte patch pattern also matches 24H32 on this machine; we have **not** booted or audio-tested the upstream build itself. Prefer upstream's one-byte solution when independently validated; our two-byte opt-in patch is a historical v2.4.8 experiment, not a proposed replacement for upstream main.

The reference is only for v2.4.8 / the recorded 24H32 signature. Do not apply it to current main or stack it with upstream's A2dpClock patch. Prefer upstream supported releases when available. The guard is kernel family plus exact instruction pattern, not a blanket assertion of compatibility with all Sequoia builds. No Apple system files, EFI, personal identifiers, or new binary distribution are included.

Preserve a known-good boot path and do not enable forced firmware reset or duplicate Bluetooth patchers based on this report. Driver development and system modification carry risk.

License: GPL-3.0-or-later consistent with the upstream project; existing upstream copyright and acknowledgments remain unchanged.
