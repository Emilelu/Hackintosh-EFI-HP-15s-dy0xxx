# 2026-12-23: all kexts updated upstream and RealtekBTPatcher migration

Every third-party kext under `EFI/OC/Kexts` was compared with its upstream repository HEAD on 2026-12-23. The ESP and this repository were updated together. No reboot has happened yet, so the new kexts are not loaded yet.

## Updated kexts

Also: the test-only `PC611Probe.kext` / `PC611ProbeLegacy.kext` added by another agent were removed from the live ESP, EFI repo and `Kernel → Add` on 2026-12-23; this machine does not need them.

| Kext | Old | New | Source |
|:---|:---|:---|:---|
| `AirPortRTW.kext` | 1.3.1-beta.4-coex | **1.3.1** | [AirPort-RTW v1.3.1](https://github.com/JoMei9019-real/AirPort-RTW/releases/tag/v1.3.1): Beta 5 TX pull/resume fixes and PR #9 coexistence fix |
| `WhateverGreen.kext` | 1.7.1 | **1.7.2** | Built in Release from upstream master `17a7874` (no 1.7.2 GitHub release yet) |
| `SimpleHDA.kext` | 1.0.1 | **1.0.4** | [v1.0.4-alpha](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.4-alpha) RELEASE package |
| `PC711ProbeForce.kext` | 1.8.1 | **1.8.2** | [PC711ProbeForce-1.8.2](https://github.com/hrx114514x/PC711Probe/releases/tag/v1.8.2), keeping the Force variant |
| `RealtekRTL8111.kext` | 2.4.2 | **3.0.0** (CFBundleVersion 3.0.4) | [RTL8111 v3.0.0](https://github.com/Mieze/RTL8111_driver_for_OS_X/releases/tag/v3.0.0) |
| `RealtekBluetoothFirmware.kext` | 1.0.2 (old `thegwchr` build) | **1.0.1** | Built from [Nguyen12345tt/RealtekBluetoothFirmware](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware) main `6a07c44` (latest GitHub release asset is still 1.0.0) |
| `IntelBTPatcher.kext` (2.6.2) → `RealtekBTPatcher.kext` | 2.6.2 | **1.0.1** | Built from upstream `RealtekBluetoothFirmware` main (with user [PR #1](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/pull/1) merged as `23ae8e1`) + local [PR #2](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/pull/2) fix branch `707c462`, `1d9c3c8` (fixes the 1.0.1 HCI length-gate regression and the cancel-complete suppression race) |

New Mach-O SHA-256:

```text
AirPortRTW              e869081abd7bd61326f213a64a313c8e2fd4a33cf282095ac7e37355eecb1dd6
WhateverGreen           01fca1136137bebadc4e064853d4dc2ecf900f24f0e627ad76bbd63741689b3f
SimpleHDA               9c8a67de53bf56f80c01108ee07f9d1515cfc312b0c45cd64137924a18172b84
PC711ProbeForce         2cc0b7cb241f981af667bb4c62677f396e171b15773b0783ec9fe6a5f1893e04
RealtekBluetoothFirmware ff9cdbdeaed3b6daf7ee5295a3dff3db60e2ea74254b510a0481e143bd59d0f1
RealtekBTPatcher        902388203f1d5e4781dc07814bb0ed91d8b9a53afe1acaa1b4d146d6c2b0d3a7
RealtekRTL8111         a9a99d105518bf2e1905321e35c68d127bb0414bca9ec0d40ad50cc43b55ef16
```

## RealtekBTPatcher migration

- Old: `IntelBTPatcher.kext` came from `Emilelu/RealtekBTPatcher` (derived from OpenIntelWireless IntelBTPatcher, v2.6.2). It worked for BLE HID pairing and the toggle-hang fix on this machine but is a duplicate implementation.
- Now: upstream `Nguyen12345tt/RealtekBluetoothFirmware` includes its own `RealtekBTPatcher` subproject. The user's [PR #1](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/pull/1) (branch `fix/rtl8821ce-tahoe-le-hid`, `85bc394`) was APPROVED and merged into `main` on 2026-12-23 (merge `23ae8e1`); follow-up `508f5e1` credits Emilelu in the README and `6a07c44` bumps to **1.0.1** and polishes RealtekBTPatcher pipe capture; however 1.0.1's descriptor-path HCI length gate regressed BLE HID on this machine and was fixed by [PR #2](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/pull/2) (branch `fix/rtl8821ce-descriptor-length`, commits `707c462`, `1d9c3c8`).
- This machine now uses `RealtekBluetoothFirmware.kext` **1.0.1** built from upstream `main` (`6a07c44`, docs HEAD `68a9c47`) and `RealtekBTPatcher.kext` **1.0.1** rebuilt from `68a9c47` + PR #2 (`707c462`, `1d9c3c8`); the old `IntelBTPatcher.kext` was removed from `config.plist` and the ESP.

### Config changes

- `Kernel → Add`: `IntelBTPatcher.kext` → **`RealtekBTPatcher.kext`** (executable `Contents/MacOS/RealtekBTPatcher`).
- Load order is now `Lilu.kext` → `RealtekBluetoothFirmware.kext` → `BlueToolFixup.kext` → `RealtekBTPatcher.kext`.
- boot-args: removed old `-ibtpwrap` and `-ibtcompatdbg`; added **`-rtbtlefix`** (single-event LE HID / cancel fix) and **`-rtbtcompatdbg`** (debug log). The old disable argument `-ibtpcompatoff` corresponds to `-rtbtcompatoff`.
- The new `RealtekBTPatcher` currently publishes only `IdlePolicyMs` in IORegistry; old `IBTP*` counters do not apply. See the upstream [RealtekBluetoothFirmware README](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware) and `docs/RTL8821CE-LE-HID-Tahoe.md`.


## PR #1 review 6482302198 fixes (2026-12-24)

All five points from Nguyen12345tt's CHANGES_REQUESTED review are fixed in PR branch commit `85bc394` and rebuilt: Interrupt IN completions are always wrapped (remoteReadSCount only gates the 0x3E/0x04 injection inside rewriteHciEvent), completion status checks and bundled AsyncOwnerData leak fix, drop the 0x2003 DLE bit-5 clear, suppress duplicate LE Connection Complete (0x02) after a synthetic cancel-complete, use DBGLOG in resetLeGate and request/length validation plus newAsyncIO cleanup. The new RealtekBTPatcher.kext is synced to the live ESP and repo; rebuilt Mach-O SHA-256 `dfd24b24361710d7da2cfd673ae10ecd21d2122717023d4012d2a0dda3e91a6c`.
## PR #1 merged and upstream 1.0.1 (2026-12-24)

PR #1 was APPROVED by Nguyen12345tt and merged at 2026-12-23T16:19:56Z (merge commit `23ae8e1b7f4451a52538eb9419e0043db8f342da`). Upstream `6a07c44` bumps the version to **1.0.1** and polishes RealtekBTPatcher pipe capture; both kexts were rebuilt from upstream main and synced to the ESP and repo: `RealtekBTPatcher.kext` Mach-O SHA-256 `206ef786…36b3`, `RealtekBluetoothFirmware.kext` Mach-O SHA-256 `ff9cdbde…0f1`. That 1.0.1 `RealtekBTPatcher.kext` then regressed BLE HID on this RTL8821CE machine and was fixed and rebuilt via [PR #2](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/pull/2) (`707c462`); current Mach-O SHA-256 is `902388203f1d5e4781dc07814bb0ed91d8b9a53afe1acaa1b4d146d6c2b0d3a7`.

## 1.0.1 BLE HID regression fix (PR #2, 2026-12-25)

Building upstream 1.0.1 regressed the RTL8821CE BLE HID keyboard: the LE link connected and `Remote Features` arrived (`EDL [remote 1, local 1]`), but no `LE Data Length Change` was ever delivered; after 30 s the device stayed in `LE_READY_WAIT_FOR_LENGTH` and was disconnected with reason 722. Root cause: on the `IOMemoryDescriptor` path of `newHostDeviceRequest`, `length` is an out parameter that is still 0 at hook entry, so the `length >= sizeof(HciCommandHdr)` gate added in review 6482302198 filtered out every command; `0x2016 LE Read Remote Features` never armed the rewriter and no event was injected. The fix validates the descriptor-backed `readLen` instead (measured `readLen=9..10`); the `data != nullptr` path keeps the class-request and length validation. After rebuilding and rebooting, the keyboard connects and `bluetoothd` logs `Data Length Changed`. Fix commit `707c462` is in upstream [PR #2](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/pull/2); new Mach-O SHA-256 `e48413f76103854a2443658381c467915928139ea40a1355fe2c41014bb7363e`, synced to the live ESP and this repo.

A second regression was found and fixed the same day (follow-up commit `1d9c3c8` in PR #2): after a manual BLE HID disconnect and the auto-reconnect cancel, the immediate `LE Create Connection` (0x200D) cleared the duplicate-suppression flag, letting the controller's delayed `LE Connection Complete (status 0x02)` through as a failed new connection. That produced consecutive status 712 (Command Disallowed), `Firmware crashed` (reason 654), an HCI Reset timeout and a `Transport layer initialization failed` restart loop. The flag now stays armed for a 500 ms protection window across the immediate `0x200D` and clears when the duplicate is consumed, the window expires, or on HCI Reset. Verified: manual disconnect -> auto-reconnect cancel yields a single status 702, zero status 712, no `Firmware crashed` / reason 654, and `bluetoothd` did not restart. Rebuilt `RealtekBTPatcher.kext` Mach-O SHA-256 `902388203f1d5e4781dc07814bb0ed91d8b9a53afe1acaa1b4d146d6c2b0d3a7`, synced to the ESP and repo.

## Confirmed already current (upstream HEAD == installed version)

`Lilu 1.7.3`, `AppleALC 1.9.9`, `VirtualSMC 1.3.9` (including SMCBatteryManager / SMCLightSensor / SMCProcessor / SMCSuperIO), `BlueToolFixup 2.7.3`, `NVMeFix 1.1.4`, `RestrictEvents 1.1.7`, `BrightnessKeys 1.0.4`, `VoodooPS2Controller 2.3.8` (with VoodooInput 1.1.7), `VoodooI2C 2.9.1`, `VoodooI2CHID`, `VoodooI2CELAN`, `VoodooGPIO 1.1`, `VoodooI2CServices`.

Not applicable to upstream updating: `USBMap.kext` (machine-specific USB port map), `IO80211FamilyLegacy` / `IOSkywalkFamily` / `AirPortBrcmNIC` (Apple system components); `AMFIPass 1.4.1` and `CtlnaAHCIPort 341.0.2` are already the latest available versions.

## Verify after reboot

```bash
ioreg -l -w0 -c RealtekBTPatcher | grep -E 'CFBundleIdentifier|CFBundleVersion'
ioreg -l -w0 -c RealtekBluetoothFirmware | grep -E 'CFBundleIdentifier|CFBundleVersion'
ioreg -l -w0 -c AirPortRTW | grep DriverBuild
```

Expected: `RealtekBTPatcher` / `RealtekBluetoothFirmware` are `com.realtek.*` 1.0.1, and `AirPortRTW` `DriverBuild` is `1.3.1`. Treat it as verified only after reboot when ioreg, Bluetooth HID, audio and network checks pass.
