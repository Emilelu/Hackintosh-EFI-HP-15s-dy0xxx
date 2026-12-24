> [English](./CHANGELOG.en.md)

# Changelog

本项目遵循 [Semantic Versioning](https://semver.org/)；日期使用本地日期（Asia/Shanghai）。

## [Unreleased]

### Planned

- 补齐 BIOS 版本、codec 型号与 AppleALC layout-id 的实测记录
- 完成睡眠 / 唤醒 / 合盖 / HDMI 热插拔的完整测试
- 补充 HDMI 音频实听结果
- 根据最终 EFI 二进制核对 OpenCore 与所有 kext 的实际版本号

## [1.3.0] - 2026-12-23

### Changed

- 全量核对三方 kext 上游后更新：`AirPortRTW.kext` → 1.3.1 官方 release（已含 PR #9 共存修复与 Beta 5 TX 修复）；`WhateverGreen.kext` → 1.7.2（上游 master `17a7874` Release 构建）；`SimpleHDA.kext` → 1.0.4；`PC711ProbeForce.kext` → 1.8.2；`RealtekRTL8111.kext` → 3.0.0。
- `RealtekBluetoothFirmware.kext` → 1.0.0 官方 release（`Nguyen12345tt/RealtekBluetoothFirmware`）。
- **迁移 BTPatcher**：移除 `IntelBTPatcher.kext` 2.6.2（旧 `Emilelu/RealtekBTPatcher` fork），改用上游 `RealtekBluetoothFirmware` 自带的 `RealtekBTPatcher.kext` 1.0.0（用户 PR #1 分支构建，含 RTL8821CE Tahoe BLE HID / cancel-complete 修复）。`config.plist` 的 `Kernel → Add` 与 ESP 已同步；boot-args 改为 `-rtbtlefix -rtbtcompatdbg`（移除 `-ibtpwrap -ibtcompatdbg`）。
- 蓝牙 kext 加载顺序改为 `Lilu → RealtekBluetoothFirmware → BlueToolFixup → RealtekBTPatcher`，并修正 boot-args 的 `-igfxmpc=600` 说明（Lilu 忽略数值，实际用 WEG 默认 675 MHz）。
- 文档：新增《Kext上游更新-2026-12-23.md》及英文版；修正 README、WiFi 文档、完整配置清单的版本/参数；旧 BTPatcher 调查文档顶部标注“历史记录”。未重启，所有新 kext 的实际加载仍待验证。

- 2026-12-24：`RealtekBTPatcher.kext` 1.0.0 已按 PR #1 评审 6482302198 的 5 项意见修复并重建（PR 分支 commit `85bc394`；Mach-O SHA-256 `dfd24b24361710d7da2cfd673ae10ecd21d2122717023d4012d2a0dda3e91a6c`），本机 ESP 与仓库已同步。
- 2026-12-24：PR #1 已获上游批准并合并进 `main`（merge commit `23ae8e1`）；随后上游 `508f5e1` 在 README 致谢、`6a07c44` 升版 **1.0.1** 并改进 RealtekBTPatcher pipe 捕获。已按 `6a07c44` 重建并同步 `RealtekBTPatcher.kext` / `RealtekBluetoothFirmware.kext` 1.0.1（Mach-O SHA-256 `206ef7861b0260aef458c047cab41a6c9ad08d73a3d919afc7e10b039d8c36b3` / `ff9cdbdeaed3b6daf7ee5295a3dff3db60e2ea74254b510a0481e143bd59d0f1`）到本机 ESP 与仓库；GitHub release 资产仍为 1.0.0。
- 2026-12-25：修复 1.0.1 在 RTL8821CE 上的 BLE HID 回归（[PR #2](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/pull/2)）：`newHostDeviceRequest` 的 descriptor 路径在 hook 入口 `length` 仍为 0，评审新增的 `length >= sizeof(HciCommandHdr)` 门控导致 HCI 命令不被解析、`0x2016` 未置位、未注入 `LE Data Length Change`，键盘卡在 `LE_READY_WAIT_FOR_LENGTH` 后以 reason 722 断开。改为按 descriptor 实际读取的 `readLen` 校验；重启实测键盘连接成功且 `bluetoothd` 记录 `Data Length Changed`。`RealtekBTPatcher.kext` 重建后 Mach-O SHA-256 为 `e48413f76103854a2443658381c467915928139ea40a1355fe2c41014bb7363e`，已同步本机 ESP 与仓库；上游 PR #2 待合并（该构建随后被下方的 cancel 去重竞态修复取代）。
- 2026-12-25：修复 cancel-complete 去重竞态（PR #2 追加提交 `1d9c3c8`）：手动断开 BLE HID 后自动回连超时取消时，macOS 在合成 cancel-complete 后立即发送 `0x200D` 会清掉 `g_suppressDuplicateLeConnComplete`，控制器迟到的 `LE Connection Complete (status 0x02)` 被当作新连接失败，随后连续 status 712（Command Disallowed）→ `Firmware crashed`（reason 654）→ HCI Reset 超时 / `Transport layer initialization failed` 重启循环。改为合成事件后保留 500ms 去重保护窗口、跨过紧随的 `0x200D`；实测手动断开后自动回连正常取消，仅一条 status 702，无 712 / 654 与 `bluetoothd` 重启。重建 `RealtekBTPatcher.kext` 的 Mach-O SHA-256 为 `902388203f1d5e4781dc07814bb0ed91d8b9a53afe1acaa1b4d146d6c2b0d3a7`，已同步本机 ESP 与仓库；上游 PR #2 待合并。

### Removed

- 删除其他 agent 测试时加入的 `PC611Probe.kext`、`PC611ProbeLegacy.kext` 以及 `config.plist` 中对应的 `Kernel → Add` 项（本机不需要）。

## [1.2.0] - 2026-12-21

### Changed

- `EFI/OC/Kexts/AirPortRTW.kext` 更新为 **1.3.1-beta.4-coex**：上游 AirPort-RTW `1.0.0-beta` @`40e04c4`（AirPortRTW 1.3.1 Beta 4，2026-12-15）+ RealtekAirPortRTWFix 的蓝牙共存补丁（禁用 `rtw88_force_wifi_only()`，保留 eFuse btcoex）。包含 1.3.0 的 live firmware TX rate/MCS/NSS 上报、RTL8821C 噪声估计、Private Wi-Fi Address，以及 1.3.1 Beta 1–4 的 TX 吞吐修复。
- 文档：所有当前版本引用由 1.2.1-coex 改为 1.3.1-beta.4-coex；新增《WiFi-300M测速与吞吐修复.md》及英文版；修正 README 中 BlueToolFixup-Fix26 “已归档”的错误说法，补齐仓库结构里漏列的文档与 config 备份。
- `EFI/OC/Kexts/AirPortRTW.kext` 的 Mach-O sha256：`2fe296459387c7cb66fbdc76fc736fa9215629b1e4aced4c994871751d327ed1`（旧 1.2.1-coex 为 `7fcf133f…`）。

### Notes

- 300M 宽带在 1.2.1-coex 上实测仅 77–154 Mbps；1.3.1-beta.4-coex 已装入 ESP，**重启后复测**，未复测前不记为已解决。

## [1.1.0] - 2026-12-21

### Changed

- 系统基线更新为 macOS Tahoe 26.7.3（Darwin 25.6.0，build `25G342`）
- `EFI/OC/Kexts/IntelBTPatcher.kext` 更新为 **2.6.2**（RealtekBTPatcher，sha256 `100a7cd5604c4b44b9224305ff4107ec300c5de807443c720af544ffc55c77c1`）

### Fixed

- 偶发蓝牙连不上、蓝牙开关卡住、要反复开关几次才恢复：`LeConnectionManager::stackWillStop` 在 `LE Create Connection Cancel` 的 Command Complete 后缺 `LE Connection Complete` → 5 s 超时 → `Bluetooth error - restarting reason=141` → bluetoothd 重启循环。2.6.2 在 Cancel Command Complete 后追加合成 `LE Connection Complete (status 0x02, handle 0)`；新增 `IBTPCancelComplete` 计数。
- 文档：蓝牙 BLE HID 记录按 26.7.3 / 2.6.2 现状重写（删除已废除的 PHY Update 注入、修正 `-ibtpwrap` 门控描述）；新增《蓝牙-开关卡住-2026-12-21》记录。

## [1.0.0] - 2026-11-10

### Added

- 初始版本：HP 15s-dy0xxx（i7-8565U / UHD 620 / RTL8821CE）的 OpenCore EFI 文档集
- `README.md`：硬件 / 系统摘要、功能矩阵、快速开始、DeviceProperties、boot-args、已知问题与 Credits
- [`docs/HDMI-修复记录.md`](./docs/HDMI-修复记录.md)：VBT 提取与解析、`con1 busId=1` 的三重证据、36 字节连接器表、日志证据、失败尝试与 4K 限制分析
- [`docs/蓝牙-BLE-HID-修复记录.md`](./docs/蓝牙-BLE-HID-修复记录.md)：`LE_READY_WAIT_FOR_LENGTH` 根因、`RealtekBTPatcher` 三路 `IOUSBHostIOSource::io` hook、HCI 事件注入与验证结果
- [`docs/WiFi-与蓝牙共存.md`](./docs/WiFi-与蓝牙共存.md)：RTL8821CE 二合一卡的 RF 共存、驱动选型、`AirPort_RTW88` / `AirPortRTW` 不可同时加载、`RealtekBluetoothFirmware` 必须使用官方 release
- [`docs/疑难问题与修复记录.md`](./docs/疑难问题与修复记录.md)：`disable-agdc` 20 分钟开机、`CNConnectorAlwaysConnected` 黑屏、connector 字节错位、`framebuffer-patch-enable` 副作用、Safari 120Hz 等
- [`docs/BIOS-设置.md`](./docs/BIOS-设置.md)：Secure Boot、VT-d、CFG Lock、DVMT、启动项与隐藏选项处理建议
- [`docs/完整配置清单与已修复项.md`](./docs/完整配置清单与已修复项.md)：蓝牙 NVRAM、背光/开机黑屏、SSDT 清单、Booter/Misc Quirks、双系统与事故教训
- MIT `LICENSE`（Copyright © 2026 Emilelu）

### Verified

- macOS Tahoe 26.7.3（Darwin 25.6.0，build `25G342`）可启动
- Intel UHD 620 内屏 1920×1080 @ 60Hz
- HDMI 外接 2560×1440 @ 120Hz（`con1 busId=1` + force-online / force-modeset 组）
- Wi-Fi WPA3-Personal（AirPortRTW 1.2.0 + RealtekAirPortRTWFix）
- 蓝牙固件加载与 BLE HID 键盘配对（RealtekBluetoothFirmware 1.0.2 + BlueToolFixup 2.7.3 + RealtekBTPatcher）
- Xbox 手柄（Classic BR/EDR）无需补丁
- VoodooI2C 触控板 / VoodooPS2 键盘
- MX250 由 `SSDT-Disable_GPU_RP05.aml` 禁用

### Known Limitations

- 4K 输出未实现：本机无 LSPCON，Tahoe 原生 HDMI 分支存在 300MHz `fMaxPixelClock` 限制，4K30 亦受模式表限制
- 睡眠 / 唤醒尚未完整验证
- HDMI 音频仅有 `fEnableAudio=1` 日志，未做独立实听记录
- 内置音频 codec 型号与 layout-id 待核对
- OpenCore 版本以发布 EFI 的 `EFI/OC/OpenCore.efi` 为准，发布前请核对并记录

### Notes

- 本版本为文档仓库内容；EFI 二进制、SMBIOS 凭据与真实 EDID 原始字节不随文档公开
- 第三方 kext 的版本与许可证以各自上游仓库为准，详见 `README.md` 的 Credits 章节
