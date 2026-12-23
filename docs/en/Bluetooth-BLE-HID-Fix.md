> ⚠️ **Historical note (2026-12-21)**: the `IntelBTPatcher.kext` / `RealtekBTPatcher` 2.6.2 references, `IBTP*` counters and `-ibtpwrap` / `-ibtcompatdbg` arguments below describe the pre-migration implementation. Since 2026-12-23 this machine uses the upstream `RealtekBTPatcher.kext` (now 1.0.1; `-rtbtlefix` / `-rtbtcompatdbg`). For the current state see [Kext upstream update (2026-12-23)](./Kext-Upstream-Update-2026-12-23.md).

# Bluetooth BLE HID fix notes (RTL8821CE / macOS Tahoe 26.7.3)

> Machine: HP 15s-dy0xxx (i7-8565U / RTL8821CE `0BDA:B00A`) | OS: macOS Tahoe 26.7.3 (25G342)
> Driver at the time (historical): **IntelBTPatcher.kext (RealtekBTPatcher) 2.6.2** (2026-12-21)

## 1. Summary

- `LE_READY_WAIT_FOR_LENGTH`: `bluetoothd` waits for an `LE Data Length Change (0x07)` the RTL8821CE
  never sends; `RealtekBTPatcher` appends a 13-byte synthetic event after the first real
  `LE Read Remote Features Complete (0x04)` in the same transfer.
- **Do not inject `LE PHY Update Complete (0x0C)` on 26.7.3** — it makes the RTL8821CE re-run PHY
  negotiation and soft-reset the stack. `IBTP_EMIT_PHY=0` in all builds.
- Unconditional EDL bit clear: clears bit 5 of the `LE Read Local Supported Features` Command
  Complete (not gated by `-ibtpwrap`).
- **2.6.2 fixes the Bluetooth-toggle hang (“toggle several times before it works”)**:
  `LeConnectionManager::stackWillStop` calls `LE Create Connection Cancel`; the Command Complete
  arrives but no `LE Connection Complete` follows → 5 s timeout → `Bluetooth error - restarting
  reason=141` → restart loop. 2.6.2 appends a synthetic `LE Connection Complete` (status 0x02,
  handle 0) after the Cancel Command Complete.
- All event rewriting is gated by `-ibtpwrap` (except the EDL bit clear); `-ibtpcompatdbg` debug;
  `-ibtpcompatoff` disable.
- Full log evidence: [Bluetooth-Power-Off-Hang-2026-12-21.md](https://github.com/Emilelu/RealtekBTPatcher/blob/main/docs/en/Bluetooth-Power-Off-Hang-2026-12-21.md).

## 2. Environment

| Item | Value |
|:---|:---|
| Model | HP 15s-dy0xxx |
| CPU | Intel Core i7-8565U |
| Wi-Fi / BT combo | Realtek RTL8821CE (Wi-Fi PCI `10EC:C821`, BT USB `0BDA:B00A`) |
| macOS | Tahoe 26.7.3 (Darwin 25.6.0, build 25G342) |
| Bluetooth stack | `bluetoothd` (user space) |
| Related kexts | `RealtekBluetoothFirmware` 1.0.2, `BlueToolFixup` 2.7.3, `IntelBTPatcher` (RealtekBTPatcher) 2.6.2 |
| Test device | BLE HID keyboard, static random address (`D3:0E:D1:FA:CA:CA`) |

## 3. Original issue: `LE_READY_WAIT_FOR_LENGTH` (kept in 2.6.x)

After `LE Read Remote Features Complete (0x04)`, `bluetoothd` waits for `LE Data Length Change (0x07)`.
The RTL8821CE never sends it; `ready-state` stays `LE_READY_WAIT_FOR_LENGTH`, SMP never starts,
no passkey, `reason 722` after 30 s.

`RealtekBTPatcher` appends this 13-byte event after the first real `0x04` in the same transfer:

```
LE Data Length Change : 3E 0B 07 <h_lo> <h_hi> 1B 00 48 01 1B 00 48 01
```

Handle is copied from the real event's data[2]/data[3], never hard-coded. Measured: `IBTPInjected=1`,
`IBTPHandle=0x0010`, `ready-state: LE_READY_IDLE`, `smpPairingCompleted status=0`.

> History: the 2026-11-09 first version also injected a synthetic `LE PHY Update Complete (0x0C)`.
> On 2026-11-10 / 26.7.3 this was found to soft-reset the controller and was removed (`IBTP_EMIT_PHY=0`).
> **Do not re-enable it.**

Ruled out: STATUS 4803 / isPairing=0 (also in successful logs), RPA/LL Privacy (static random),
stale bond, missing `rtl8821c_config.bin`, USB enumeration/firmware upload.

## 4. 2.6.2 fix: Bluetooth toggle hang / bluetoothd restart loop (2026-12-21)

- 04:37:43 `LE Link disconnected ... reason 719` → `LeConnectionManager` stays `Connecting(1)`
  (until 18:10:51, 48782.159 s).
- 18:10:51.200 `SetPowerState: PoweredOff` → `stackWillStop` → `Trying to cancel all pending
  connections (1)` → 18:10:51.534 `connectionCancelCb ... OI_OK` → 18:10:51.535
  `Pending connection(s) canceled successfully` → `Cancelled(3)`.
- 18:10:56.538 `Timed out while cancelling all pending connections` →
  `Bluetooth error - restarting { build=release, reason=141, context="" }` → exit(1) → PIDs
  49518 → 49538 → 49550 → 18:11:21.875 `SetPowerState: PoweredOn` → 18:11:23.407 `LE_READY_IDLE`.
- The five normal cancels in this boot (04:27:57 / 04:31:05 / 04:33:27 / 04:34:20 / 04:37:49) all
  show `Outgoing LE Connection complete ... status 702` → `Cancelled(3) → Idle(0)`; it is absent
  only at 18:10:51.

2.6.2: after the `LE Create Connection Cancel` Command Complete (0x0E / opcode 0x200E / status 0),
`rewriteHciEvent()` appends the 21-byte synthetic `LE Connection Complete` `3E 13 01 02 00 ...`
(status 0x02 Unknown Connection Identifier, handle 0) → `bluetoothd` returns to `Idle(0)`.
New counter `IBTPCancelComplete`. Also adds `resetLeGate()` for `remoteReadSCount` / `g_leMetaStage`
on LE Create Connection/Cancel, HCI Disconnection Complete, LE Connection Complete; and fixes
`allocLen` to include the optional 8-byte PHY event.

## 5. Install / boot-args

Kernel → Add order: `Lilu.kext` → `RealtekBluetoothFirmware.kext` → `BlueToolFixup.kext` → `IntelBTPatcher.kext`.

Actual boot-args: `-btlfxa2dpcheck -ibtcompatdbg -ibtpwrap` (`-btlfxa2dpcheck` belongs to BlueToolFixup;
`-ibtpguard` is an opt-in 60 s diagnostic, off by default; `-ibtpcompatoff` disables).
NVRAM `bluetoothExternalDongleFailed=00` and `bluetoothInternalControllerInfo=00×14` must be present in
both NVRAM Add and Delete.

## 6. Observability / verification

`ioreg -lw0 | grep -oE '"IBTP[A-Za-z]+" = <[^>]*>'`

| Property | Meaning |
|:---|:---|
| `IBTPRouteErr` | 7 route errors, all 0 = OK: `dev=0 async=0 iosC=0 iosR=0 iosB=0 initCfg=0 initPipe=0` |
| `IBTPPipeCaptured` / `IBTPPipeAddr` | interrupt pipe captured / address |
| `IBTPIOSourceHits` | hits on the three `IOUSBHostIOSource::io` hooks |
| `IBTPWrapEnabled` / `IBTPArmed` / `IBTPUptimeMs` | `-ibtpwrap` / guard state / uptime |
| `IBTPReqLRF` | LE Read Remote Features commands seen |
| `IBTPInjected` | synthetic LE Data Length Change batches appended |
| `IBTPHandle` | last injection connection handle |
| `IBTPEDLClear` | EDL bit clears (unconditional) |
| `IBTPCancelComplete` | 2.6.2: synthetic LE Connection Complete after Cancel Command Complete |

Success: `Le topology ... ready-state: LE_READY_IDLE`. For 2.6.2 also watch `IBTPCancelComplete>0` and
no `Timed out while cancelling all pending connections` in the log.
Local build: `RealtekBTPatcher/scripts/build-local.sh 2.6.2`.

## 7. Known limitations

- Verified only HP 15s-dy0xxx / RTL8821CE / macOS Tahoe 26.x; other Realtek models not guaranteed.
- BLE HID keyboard is the main tested device; audio/multi-device/sleep-wake reconnect not fully tested.
- Synthetic events are a compatibility layer for missing controller behaviour; OS/firmware updates may change it.
- The 2.6.2 `stackWillStop` fix is built and awaiting a real reboot test (2026-12-21); keep `-ibtpcompatoff` to roll back.
- `codesign -v /usr/sbin/bluetoothd` fails by design with `-btlfxa2dpcheck` (in-memory page patch); the compression flag was removed.
  See [bluetoothd-Code-Page-Corruption.md](https://github.com/Emilelu/RealtekBTPatcher/blob/main/docs/bluetoothd-Code-Page-Corruption.md).

## 8. References

[OpenIntelWireless/IntelBluetoothFirmware #514](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/issues/514) ·
[PR #515](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/pull/515) ·
[issue #497](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/issues/497) ·
[if-lensman/Hackintosh-MacPro7-1-EFI](https://github.com/if-lensman/Hackintosh-MacPro7-1-EFI) ·
[Nguyen12345tt/RealtekBluetoothFirmware](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware) ·
[acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) ·
[soyeoning94/hackintosh-logitech-k251-bluetooth-pairing-fix](https://github.com/soyeoning94/hackintosh-logitech-k251-bluetooth-pairing-fix) ·
[flxxxxddd/SimpleMtkBtFw](https://github.com/flxxxxddd/SimpleMtkBtFw) ·
[watchthelight-labs/WTLLegionBtFix](https://github.com/watchthelight-labs/WTLLegionBtFix) ·
[Emilelu/RealtekBTPatcher](https://github.com/Emilelu/RealtekBTPatcher) ·
[Emilelu/BlueToolFixup-Fix26](https://github.com/Emilelu/BlueToolFixup-Fix26)
