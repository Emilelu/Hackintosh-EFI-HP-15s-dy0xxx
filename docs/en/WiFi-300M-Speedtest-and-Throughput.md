> [简体中文](../WiFi-300M测速与吞吐修复.md)

# RTL8821CE Wi-Fi 300M Broadband Speed Test and the 1.3.1 Throughput Fix

> Back to [main README](../../README.en.md) | Date: 2026-12-21 20:18–20:50 (Asia/Shanghai)

## Summary

On **AirPortRTW 1.2.1-coex**, this machine's 300M broadband measured only **77–154 Mbps** download (average 108.79, maximum 154.28 = 51.4% of 300), upload 49.19 Mbps. The RTL8821CE is a 1x1 802.11ac 80MHz card (up to ~433Mbps); the link was 5GHz channel 149 / 80MHz with RSSI −56 to −61 dBm and Noise −95 dBm — **not a hardware-spec or signal limit**.

`wdutil info` on 1.2.1-coex showed `MCS Index 0` / `Tx Rate 108.0 Mbps`, which **are not live link values**: the MCS query in `AirPortRTW.cpp` writes `d->index = 0` (comment: `live TX-MCS export is not wired yet`), and `handleRequestRATE()` takes the largest legacy supported-rate IE from the AP beacon, 54Mbps×2=108. Since 1.3.0 the driver reads live TX rate / MCS / NSS from the firmware RA `ra_report`.

Upstream **AirPortRTW 1.3.1** ([official v1.3.1](https://github.com/JoMei9019-real/AirPort-RTW/releases/tag/v1.3.1), 2026-12-23) is the throughput-fix line: Beta 1–4 full-ring TX retry, TX wakeup recovery, AWDL hop gating by default, DMA bounce buffers, RX latency/DMA bounds, BlockAck gap cleanup, plus Beta 5 bounded TX pulls / earlier resume of pending packets and the merged coexistence PR #9. The machine now has the official **1.3.1** in the ESP; **re-test after reboot**.

## 1.2.1-coex measurements

### speedtest-go → China Telecom Shanghai server [3633] (direct on en0)

| Run | Download (Mbps) | Note |
:---|---:|:---
1 | 78.30 | default threads
2 | 76.82 | default threads
3 | 141.18 | default threads
4 | 95.97 | `--thread 16`
5 | **154.28** | `--thread 32` (best)
6 | 124.83 | `--thread 64`
7 | 90.13 | `--thread 128`

- 7 runs: min 76.82 / average 108.79 / max **154.28 Mbps**
- Upload: **49.19 Mbps**; latency 30–36ms, jitter usually 3–6ms (100–600ms under load)
- 64/128 threads were slower (124.83 / 90.13) and jitter was obvious.

| Other source (all direct on en0) | Method | Result |
:---|:---|---:
Aliyun mirror /ubuntu/ls-lR.gz (41MB) | single connection | 30.4 Mbps
Aliyun mirror | 4 streams | 87.2 Mbps
Aliyun mirror | 8 streams | 104.5 Mbps
Aliyun mirror | 16 streams | 38.0 Mbps (congested)
Tsinghua TUNA mirror ls-lR.gz (41MB) | single connection | 13.4 Mbps
macOS networkQuality -I en0 | built in | 76.94 down / 23.89 up Mbps, idle 76.0ms

> Tests must bypass the Clash Verge TUN (utun1024/198.18.0.1): temporarily add a host route for the test server via 192.168.2.1 and temporarily set Wi-Fi DNS to 192.168.2.1, then remove them and restore DNS=114.114.114.114. `networkQuality` by default took the tunnel to Japan (57.67Mbps) and is not a Wi-Fi test.

## Fixes in AirPortRTW 1.3.1

- **1.3.0**: live firmware TX rate/MCS/NSS reporting (replaces the static `0`/`108` placeholders), RTL8821C link-noise estimate, Private Wi-Fi Address, open-network fix, restored periodic Wi-Fi/BT coexistence checks.
- **1.3.1 Beta 1**: QoS HT Control RX handling and counters.
- **1.3.1 Beta 2**: AWDL off-channel hop gating by default, full-ring TX retry, BE progress diagnostics.
- **1.3.1 Beta 3**: DMA bounce-buffer reuse and physical-map indexing.
- **1.3.1 Beta 4**: TX wakeup recovery, RX latency/DMA-copy bounds, BlockAck gap expiry cleanup, and IORegistry queue/drop/reorder/DMA counters.
- **1.3.1 Beta 5 / final**: bound TX pulls and resume pending packets sooner; merged PR #9 (removes the redundant `rtw88_force_wifi_only()` startup call and keeps hardware eFuse btcoex).

## Verification after upgrade

After reboot:

```bash
ioreg -lw0 -c AirPortRTW | grep DriverBuild
# expected: 1.3.1
```

Then repeat speedtest-go (`--server 3633`, various thread counts) via the direct routing above and record whether it reaches 300M. **Do not mark it solved until the re-test.**

