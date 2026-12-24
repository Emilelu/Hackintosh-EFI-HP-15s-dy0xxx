[简体中文](./CHANGELOG.md) | **English**

# Changelog

This project follows [Semantic Versioning](https://semver.org/); dates use local time (Asia/Shanghai).

## [Unreleased]

### Planned

- Complete the measured records for the BIOS version, codec model, and AppleALC layout-id
- Finish full testing of sleep / wake / lid close / HDMI hot-plug
- Add HDMI audio listening test results
- Verify the actual version numbers of OpenCore and all kexts against the final EFI binaries

## [1.3.0] - 2026-12-23

### Changed

- Audited and updated the third-party kexts against upstream: `AirPortRTW.kext` → 1.3.1 official release (includes PR #9 coexistence fix and Beta 5 TX fixes); `WhateverGreen.kext` → 1.7.2 (built in Release from upstream master `17a7874`); `SimpleHDA.kext` → 1.0.4; `PC711ProbeForce.kext` → 1.8.2; `RealtekRTL8111.kext` → 3.0.0.
- `RealtekBluetoothFirmware.kext` → 1.0.0 official release (`Nguyen12345tt/RealtekBluetoothFirmware`).
- **BTPatcher migration**: removed `IntelBTPatcher.kext` 2.6.2 (old `Emilelu/RealtekBTPatcher` fork) and switched to upstream `RealtekBluetoothFirmware`'s own `RealtekBTPatcher.kext` 1.0.0 (built from user PR #1 branch with RTL8821CE Tahoe BLE HID / cancel-complete fixes). `Kernel → Add` and the ESP are synced; boot-args are now `-rtbtlefix -rtbtcompatdbg` (removed `-ibtpwrap -ibtcompatdbg`).
- Bluetooth load order changed to `Lilu → RealtekBluetoothFirmware → BlueToolFixup → RealtekBTPatcher`; corrected the `-igfxmpc=600` note (Lilu ignores the value; WEG uses its 675 MHz default).
- Docs: added `Kext-Upstream-Update-2026-12-23.md` (and Chinese); updated versions/arguments in README, Wi-Fi docs and the complete checklist; old BTPatcher investigations are marked historical at the top. No reboot has happened, so actual loading of the new kexts remains to be verified.

- 2026-12-24: `RealtekBTPatcher.kext` 1.0.0 rebuilt with all five PR #1 review 6482302198 fixes (PR branch commit `85bc394`; Mach-O SHA-256 `dfd24b24361710d7da2cfd673ae10ecd21d2122717023d4012d2a0dda3e91a6c`), synced to the live ESP and repo.
- 2026-12-24: PR #1 was approved and merged into upstream `main` (merge commit `23ae8e1`); follow-ups `508f5e1` credit Emilelu in README and `6a07c44` bumps to **1.0.1** and polishes RealtekBTPatcher pipe capture. Rebuilt from `6a07c44` and synced `RealtekBTPatcher.kext` / `RealtekBluetoothFirmware.kext` 1.0.1 (Mach-O SHA-256 `206ef7861b0260aef458c047cab41a6c9ad08d73a3d919afc7e10b039d8c36b3` / `ff9cdbdeaed3b6daf7ee5295a3dff3db60e2ea74254b510a0481e143bd59d0f1`) to the live ESP and repo; GitHub release assets are still 1.0.0.
- 2026-12-25: fixed the 1.0.1 BLE HID regression on RTL8821CE ([PR #2](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/pull/2)): on the descriptor path of `newHostDeviceRequest`, `length` is still 0 at hook entry, so the `length >= sizeof(HciCommandHdr)` gate added in review filtered out HCI commands, `0x2016` never armed the injection, no `LE Data Length Change` was delivered, and the keyboard stalled in `LE_READY_WAIT_FOR_LENGTH` before disconnecting with reason 722. Now the descriptor-backed `readLen` is validated; after reboot the keyboard connects and `bluetoothd` logs `Data Length Changed`. Rebuilt `RealtekBTPatcher.kext` Mach-O SHA-256 `e48413f76103854a2443658381c467915928139ea40a1355fe2c41014bb7363e`, synced to the live ESP and repo; upstream PR #2 awaits merge (this build was superseded by the cancel-suppression race fix below).
- 2026-12-25: fixed the cancel-complete suppression race (follow-up commit `1d9c3c8` in PR #2): after a manual BLE HID disconnect, macOS auto-reconnect times out and cancels; the immediate `LE Create Connection` (0x200D) issued after the synthetic cancel-complete cleared `g_suppressDuplicateLeConnComplete`, so the controller's delayed `LE Connection Complete (status 0x02)` was accepted as a failed new connection. That produced a burst of status 712 (Command Disallowed), `Firmware crashed` (reason 654), an HCI Reset timeout and a `Transport layer initialization failed` restart loop. Now the 500 ms protection window survives the immediate `0x200D`; on this machine a manual disconnect followed by auto-reconnect cancel yields a single status 702, no 712 / 654 events, and `bluetoothd` does not restart. Rebuilt `RealtekBTPatcher.kext` Mach-O SHA-256 `902388203f1d5e4781dc07814bb0ed91d8b9a53afe1acaa1b4d146d6c2b0d3a7`, synced to the live ESP and repo; upstream PR #2 awaits merge.

### Removed

- Removed `PC611Probe.kext`, `PC611ProbeLegacy.kext` and their `Kernel → Add` entries, which another agent added only for testing; this machine does not need them.

## [1.2.0] - 2026-12-21

### Changed

- `EFI/OC/Kexts/AirPortRTW.kext` updated to **1.3.1-beta.4-coex**: upstream AirPort-RTW `1.0.0-beta` @`40e04c4` (AirPortRTW 1.3.1 Beta 4, 2026-12-15) + the RealtekAirPortRTWFix Bluetooth coexistence patch (disables `rtw88_force_wifi_only()`, keeps eFuse btcoex). Includes 1.3.0 live firmware TX rate/MCS/NSS reporting, the RTL8821C noise estimate, Private Wi-Fi Address, and 1.3.1 Beta 1–4 TX throughput fixes.
- Docs: all current-version references changed from 1.2.1-coex to 1.3.1-beta.4-coex; added WiFi-300M speed-test and throughput doc (Chinese + English); fixed the incorrect "repository archived" wording for BlueToolFixup-Fix26; completed the repository-structure file list with the missing docs and config backups.
- `EFI/OC/Kexts/AirPortRTW.kext` Mach-O sha256: `2fe296459387c7cb66fbdc76fc736fa9215629b1e4aced4c994871751d327ed1` (previous 1.2.1-coex: `7fcf133f…`).

### Notes

- 300M broadband measured only 77–154 Mbps on 1.2.1-coex; 1.3.1-beta.4-coex is installed in the ESP and **needs a re-test after reboot** — do not mark it solved until then.

## [1.1.0] - 2026-12-21

### Changed

- OS baseline updated to macOS Tahoe 26.7.3 (Darwin 25.6.0, build `25G342`)
- `EFI/OC/Kexts/IntelBTPatcher.kext` updated to **2.6.2** (RealtekBTPatcher, sha256 `100a7cd5604c4b44b9224305ff4107ec300c5de807443c720af544ffc55c77c1`)

### Fixed

- Occasional Bluetooth connect failures, Bluetooth toggle hangs and needing several toggles: `LeConnectionManager::stackWillStop` misses the `LE Connection Complete` after the `LE Create Connection Cancel` Command Complete -> 5 s timeout -> `Bluetooth error - restarting reason=141` -> bluetoothd restart loop. 2.6.2 appends a synthetic `LE Connection Complete (status 0x02, handle 0)`; new `IBTPCancelComplete` counter.
- Docs: the Bluetooth BLE HID notes are rewritten for the 26.7.3 / 2.6.2 state (removed the obsolete PHY Update injection, corrected the `-ibtpwrap` gating); added the Bluetooth-toggle-hang note.

## [1.0.0] - 2026-11-10

### Added

- Initial release: OpenCore EFI documentation set for the HP 15s-dy0xxx (i7-8565U / UHD 620 / RTL8821CE)
- `README.md`: hardware / system summary, feature matrix, quick start, DeviceProperties, boot-args, known issues, and Credits
- [`docs/en/HDMI-Fix-Notes.md`](./docs/en/HDMI-Fix-Notes.md): VBT extraction and parsing, triple evidence for `con1 busId=1`, the 36-byte connector table, log evidence, failed attempts, and the 4K limitation analysis
- [`docs/en/Bluetooth-BLE-HID-Fix.md`](./docs/en/Bluetooth-BLE-HID-Fix.md): `LE_READY_WAIT_FOR_LENGTH` root cause, the three `IOUSBHostIOSource::io` hooks in `RealtekBTPatcher`, HCI event injection, and verification results
- [`docs/en/WiFi-Bluetooth-Coexistence.md`](./docs/en/WiFi-Bluetooth-Coexistence.md): RF coexistence for the RTL8821CE combo card, driver selection, the incompatibility of `AirPort_RTW88` / `AirPortRTW`, and the requirement to use the official `RealtekBluetoothFirmware` release
- [`docs/en/Troubleshooting-and-Fixes.md`](./docs/en/Troubleshooting-and-Fixes.md): `disable-agdc` 20-minute boot, `CNConnectorAlwaysConnected` black screen, connector byte misalignment, `framebuffer-patch-enable` side effects, Safari 120Hz, and more
- [`docs/en/BIOS-Settings.md`](./docs/en/BIOS-Settings.md): recommended settings for Secure Boot, VT-d, CFG Lock, DVMT, boot entries, and hidden options
- [`docs/en/Complete-Configuration-and-Fixes.md`](./docs/en/Complete-Configuration-and-Fixes.md): Bluetooth NVRAM, backlight / boot black screen, SSDT list, Booter/Misc quirks, dual boot, and incident lessons
- MIT `LICENSE` (Copyright © 2026 Emilelu)

### Verified

- macOS Tahoe 26.7.3 (Darwin 25.6.0, build `25G342`) boots
- Intel UHD 620 internal display 1920×1080 @ 60Hz
- HDMI output 2560×1440 @ 120Hz (`con1 busId=1` + force-online / force-modeset group)
- Wi-Fi WPA3-Personal (AirPortRTW 1.2.0 + RealtekAirPortRTWFix)
- Bluetooth firmware loading and BLE HID keyboard pairing (RealtekBluetoothFirmware 1.0.2 + BlueToolFixup 2.7.3 + RealtekBTPatcher)
- Xbox controller (Classic BR/EDR) requires no patch
- VoodooI2C trackpad / VoodooPS2 keyboard
- MX250 disabled by `SSDT-Disable_GPU_RP05.aml`

### Known Limitations

- 4K output not implemented: this machine has no LSPCON, the Tahoe native HDMI path has a 300MHz `fMaxPixelClock` limit, and 4K30 is also restricted by the mode table
- Sleep / wake has not been fully verified
- HDMI audio only has the `fEnableAudio=1` log entry; no independent listening test has been recorded
- Internal audio codec model and layout-id to be confirmed
- The OpenCore version is determined by the released EFI's `EFI/OC/OpenCore.efi`; verify and record it before release

### Notes

- This release covers documentation repository content only; EFI binaries, SMBIOS credentials, and raw bytes of the real EDID are not published with the documentation
- Version and license information for third-party kexts is governed by their respective upstream repositories; see the Credits section of `README.md` for details
