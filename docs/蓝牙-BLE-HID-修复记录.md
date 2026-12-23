> ⚠️ **历史记录（2026-12-21）**：本文的 `IntelBTPatcher.kext` / `RealtekBTPatcher` 2.6.2 与 `IBTP*`、`-ibtpwrap`、`-ibtcompatdbg` 是迁移前实现。2026-12-23 起已改用上游 `RealtekBTPatcher.kext`（现为 1.0.1；`-rtbtlefix` / `-rtbtcompatdbg`）。当前状态见 [Kext 上游更新（2026-12-23）](./Kext上游更新-2026-12-23.md)。

# 蓝牙 BLE HID 修复记录（RTL8821CE / macOS Tahoe 26.7.3）

> 机型：HP 15s-dy0xxx（i7-8565U / RTL8821CE `0BDA:B00A`）｜系统：macOS Tahoe 26.7.3（25G342）
> 当时驱动（历史）：**IntelBTPatcher.kext（RealtekBTPatcher）2.6.2**（2026-12-21）

## 1. 结论速览

- `LE_READY_WAIT_FOR_LENGTH`：`bluetoothd` 等 `LE Data Length Change (0x07)`，RTL8821CE 不发 →
  `RealtekBTPatcher` 在第一条真实 `LE Read Remote Features Complete (0x04)` 后向同一 transfer 追加 13 字节合成事件。
- **26.7.3 起不再注入 `LE PHY Update Complete (0x0C)`**：它会让 RTL8821CE 重跑 PHY 协商并软复位整个蓝牙栈。`IBTP_EMIT_PHY=0`。
- 无条件的 EDL bit 清理：`LE Read Local Supported Features` Command Complete 的 bit 5 清掉（不受 `-ibtpwrap` 门控）。
- **2.6.2 修复“蓝牙开关卡住、要重开几次”**：`LeConnectionManager::stackWillStop` 在 `LE Create Connection Cancel`
  Command Complete 后等不到 `LE Connection Complete`，5 s 超时 → `Bluetooth error - restarting reason=141` → 重启循环。
  2.6.2 在 Cancel 的 Command Complete 后追加合成 `LE Connection Complete`（status 0x02, handle 0）。
- 全部事件改写以 `-ibtpwrap` 为门控（EDL bit 清理除外）；`-ibtpcompatdbg` 调试；`-ibtpcompatoff` 停用。
- 2.6.2 的完整日志证据与状态机时序见仓库 [Bluetooth-Power-Off-Hang-2026-12-21.md](https://github.com/Emilelu/RealtekBTPatcher/blob/main/docs/Bluetooth-Power-Off-Hang-2026-12-21.md)。

## 2. 环境

| 项目 | 值 |
|:---|:---|
| 机型 | HP 15s-dy0xxx |
| CPU | Intel Core i7-8565U |
| 无线 / 蓝牙组合卡 | Realtek RTL8821CE（Wi-Fi PCI `10EC:C821`，蓝牙 USB `0BDA:B00A`） |
| macOS | Tahoe 26.7.3（Darwin 25.6.0，build 25G342） |
| 蓝牙协议栈 | `bluetoothd`（用户态） |
| 相关 kext | `RealtekBluetoothFirmware` 1.0.2、`BlueToolFixup` 2.7.3、`IntelBTPatcher`（RealtekBTPatcher）2.6.2 |
| 复现设备 | BLE HID 键盘，static random address（`D3:0E:D1:FA:CA:CA`） |

## 3. 原始问题：`LE_READY_WAIT_FOR_LENGTH`（2.6.x 一直保留的修复）

`bluetoothd` 的 LE 连接初始化在 `LE Read Remote Features Complete (0x04)` 之后等
`LE Data Length Change (0x07)`。RTL8821CE 从不发它，`ready-state` 卡在 `LE_READY_WAIT_FOR_LENGTH`，
SMP 不开始，无 passkey，30 秒后 `reason 722` 断开。

`RealtekBTPatcher` 在第一条真实 `0x04` 后同 transfer 追加 13 字节：

```
LE Data Length Change : 3E 0B 07 <h_lo> <h_hi> 1B 00 48 01 1B 00 48 01
```

handle 从真实事件 `data[2]`/`data[3]` 取，不能硬编码。实测 `IBTPInjected=1`、`IBTPHandle=0x0010`、
`ready-state: LE_READY_IDLE`、`smpPairingCompleted status=0`。

> 历史：2026-11-09 首版曾在 `0x0C` 上注入 `LE PHY Update Complete`。2026-11-10 在 26.7.3 发现它会引起
> 蓝牙软复位，已彻底移除（`IBTP_EMIT_PHY=0`）。**不要重新打开。**

排除过的假线索：`STATUS 4803` / `isPairing=0`（成功日志同样有）、RPA/LL Privacy（键盘是 static random）、
旧 bond、缺 `rtl8821c_config.bin`、USB 枚举/固件上传失败。

## 4. 2.6.2 修复：蓝牙开关卡住 / bluetoothd 重启循环

2026-12-21 现场（`log show --style compact`，18:10:51–18:11:22）：

- 04:37:43 `LE Link disconnected ... reason 719` 后 `LeConnectionManager` 停 `Connecting(1)`（至 18:10:51，48782.159 s）。
- 18:10:51.200 `SetPowerState: PoweredOff` → `LeConnectionManager::stackWillStop` →
  `Trying to cancel all pending connections (1)` → 18:10:51.534 `connectionCancelCb ... OI_OK` →
  18:10:51.535 `Pending connection(s) canceled successfully` → `Cancelled(3)`。
- 18:10:56.538 `Timed out while cancelling all pending connections` →
  `Bluetooth error - restarting { build=release, reason=141, context="" }` → `exit(1)` →
  49518 → 49538 → 49550 连续重启；18:11:21.875 `SetPowerState: PoweredOn` → 18:11:23.407 `LE_READY_IDLE` 才恢复。
- 同一 boot 的 5 次正常 cancel（04:27:57 / 04:31:05 / 04:33:27 / 04:34:20 / 04:37:49）都紧跟
  `Outgoing LE Connection complete ... status 702` → `Cancelled(3) → Idle(0)`；**只有 18:10:51 那次缺这一行**。

根因：`stackWillStop` 的 `LeConnectionManager` 期望 Cancel 的 Command Complete（0x0E / opcode 0x200E / status 0）
之后有一条 `LE Connection Complete`（status 0x02、handle 0）把 `Cancelled(3)` 带回 `Idle(0)`；
对长时间 `Connecting(1)` 的自动回连请求控制器不会补发。5 s 后超时走 fatal error（reason=141）。

2.6.2 修法：`rewriteHciEvent()` 在 Cancel 的 Command Complete 尾部追加 21 字节
`3E 13 01 02 00 ...`（status 0x02 Unknown Connection Identifier、handle 0、地址/参数全 0）→ `bluetoothd`
正常 `Idle(0)`，`stackWillStop` 不再超时。新增 `IBTPCancelComplete` 计数。
同时 `resetLeGate()` 在 LE Create Connection / Cancel、HCI Disconnection Complete、
LE Connection Complete 时清 `remoteReadSCount` / `g_leMetaStage`，并修正 `allocLen` 的 PHY 预留。

## 5. 安装 / boot-args

Kernel → Add 顺序：`Lilu.kext` → `RealtekBluetoothFirmware.kext` → `BlueToolFixup.kext` → `IntelBTPatcher.kext`。

boot-args（本机实际）：`-btlfxa2dpcheck -ibtcompatdbg -ibtpwrap`
（`-btlfxa2dpcheck` 是 BlueToolFixup 的 A2DP 补丁，不是本 kext；`-ibtpguard` 60 s 诊断开关默认关；
`-ibtcompatoff` 停用；不要再加 `-ibtpguard`，实测无效）。NVRAM 的 `bluetoothExternalDongleFailed=00` 和
`bluetoothInternalControllerInfo=00×14` 必须存在（config NVRAM Add/Delete 都写）。

## 6. 观测 / 验证

`ioreg -lw0 | grep -oE '"IBTP[A-Za-z]+" = <[^>]*>'`

| 属性 | 含义 |
|:---|:---|
| `IBTPRouteErr` | 7 个 route 的错误码，全 0 为 OK：`dev=0 async=0 iosC=0 iosR=0 iosB=0 initCfg=0 initPipe=0` |
| `IBTPPipeCaptured` / `IBTPPipeAddr` | 中断 pipe 是否捕获 / 地址 |
| `IBTPIOSourceHits` | 三路 `IOUSBHostIOSource::io` 命中 |
| `IBTPWrapEnabled` / `IBTPArmed` / `IBTPUptimeMs` | `-ibtpwrap` / guard 状态 / uptime |
| `IBTPReqLRF` | 见到 `LE Read Remote Features` 命令数 |
| `IBTPInjected` | 追加的 `LE Data Length Change` 批次 |
| `IBTPHandle` | 最近一次注入的 connection handle |
| `IBTPEDLClear` | EDL bit 清理次数（无条件） |
| `IBTPCancelComplete` | 2.6.2：Cancel Command Complete 后补的 `LE Connection Complete` 次数 |

验证：成功后 `Le topology ... ready-state: LE_READY_IDLE`；2.6.2 复测再看 `IBTPCancelComplete>0`、
日志无 `Timed out while cancelling all pending connections`。本地构建：`RealtekBTPatcher/scripts/build-local.sh 2.6.2`。

## 7. 已知限制

- 只在 HP 15s-dy0xxx / RTL8821CE / macOS Tahoe 26.x 验证；其他 Realtek 型号不保证。
- 主要验证 BLE HID 键盘；耳机 / 多设备并发 / 睡眠唤醒后的重连未全面验证。
- 合成事件是对控制器缺失行为的兼容层，固件/系统更新可能改变事件序列。
- 2.6.2 的 `stackWillStop` 修复已构建待实机重启复测（2026-12-21）；若无效请保留 `-ibtcompatoff` 回滚。
- `bluetoothd` 的 `codesign` 失败是 `-btlfxa2dpcheck` 的内存页补丁（预期），不是故障；压缩标志已去掉（见
  [bluetoothd-Code-Page-Corruption.md](https://github.com/Emilelu/RealtekBTPatcher/blob/main/docs/bluetoothd-Code-Page-Corruption.md)）。

## 8. 参考资料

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
