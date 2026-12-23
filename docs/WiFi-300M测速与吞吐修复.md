> [English](./en/WiFi-300M-Speedtest-and-Throughput.md)

# RTL8821CE Wi-Fi 300M 宽带测速与 1.3.1 吞吐修复

> 返回 [主 README](../README.md)｜日期：2026-12-21 20:18–20:50（Asia/Shanghai）

## 结论

在 **AirPortRTW 1.2.1-coex** 上，本机 300M 宽带的实测下载只有 **77–154 Mbps**（平均 108.79，最高 154.28 = 300 的 51.4%），上传 49.19 Mbps。RTL8821CE 是 1x1 802.11ac 80MHz 网卡（规格最高约 433Mbps），当前 5GHz 信道 149 / 80MHz，RSSI −56~−61 dBm、Noise −95 dBm，**不是硬件规格或信号问题**。

`wdutil info` 在 1.2.1-coex 显示的 `MCS Index 0` / `Tx Rate 108.0 Mbps` **不是实际链路值**：`AirPortRTW.cpp` 的 MCS 查询直接写死 `d->index = 0`（注释 `live TX-MCS export is not wired yet`），`handleRequestRATE()` 取 AP beacon legacy supported-rates IE 最大值 54Mbps×2=108。1.3.0 起改为读取 firmware RA（`ra_report`）的 live TX rate / MCS / NSS。

上游 **AirPortRTW 1.3.1**（[正式版 v1.3.1](https://github.com/JoMei9019-real/AirPort-RTW/releases/tag/v1.3.1)，2026-12-23）就是针对这条吞吐问题的修复线：Beta 1–4 的 full-ring TX retry、TX wakeup recovery、AWDL hop 默认门控、DMA bounce buffer、RX latency/DMA bounds、BlockAck gap 清理，加上 Beta 5 的 TX pull 限流与更早恢复待发帧，以及正式版已合并的 PR #9 蓝牙共存修复。本机已把正式版 **1.3.1** 装入 ESP，**重启后需复测确认**。

## 1.2.1-coex 的实测数据

### speedtest-go → 中国电信上海服务器 [3633]（直接走 en0）

| 轮次 | 下载 (Mbps) | 备注 |
:---|---:|:---
1 | 78.30 | 默认线程
2 | 76.82 | 默认线程
3 | 141.18 | 默认线程
4 | 95.97 | `--thread 16`
5 | **154.28** | `--thread 32`（最高）
6 | 124.83 | `--thread 64`
7 | 90.13 | `--thread 128`

- 7 轮：最低 76.82 / 平均 108.79 / 最高 **154.28 Mbps**
- 上传：**49.19 Mbps**；延迟 30–36ms，Jitter 通常 3–6ms（高负载时 100–600ms）
- 多线程到 64/128 反而掉速（124.83 / 90.13），抖动明显。

| 其他源（均走 en0 直连） | 方式 | 结果 |
:---|:---|---:
阿里云 mirrors.aliyun.com /ubuntu/ls-lR.gz（41MB） | 单连接 | 30.4 Mbps
阿里云镜像 | 4 并流 | 87.2 Mbps
阿里云镜像 | 8 并流 | 104.5 Mbps
阿里云镜像 | 16 并流 | 38.0 Mbps（拥塞）
清华 TUNA 镜像 ls-lR.gz（41MB） | 单连接 | 13.4 Mbps
macOS networkQuality -I en0 | 内置 | 下 76.94 / 上 23.89 Mbps，idle 76.0ms

> 测速须绕开 Clash Verge 的 TUN（utun1024/198.18.0.1）：临时给测速服务器 IP 加 `route ... 192.168.2.1` 主机路由，并临时把 Wi-Fi DNS 指到 192.168.2.1；测完已删除并恢复 DNS=114.114.114.114。`networkQuality` 默认走隧道到日本节点（57.67Mbps），不能算 Wi-Fi 测速。

## AirPortRTW 1.3.1 的修复

- **1.3.0**：live firmware TX rate/MCS/NSS 上报（取代 1.2.1 的静态 `0`/`108` 占位）、RTL8821C link noise 估计、Private Wi-Fi Address、开放网络修复、恢复周期性 Wi-Fi/BT 共存检查。
- **1.3.1 Beta 1**：QoS HT Control RX 处理与计数。
- **1.3.1 Beta 2**：AWDL off-channel hops 默认门控、full-ring TX retry、BE 进度诊断。
- **1.3.1 Beta 3**：DMA bounce buffer 复用与物理映射索引。
- **1.3.1 Beta 4**：TX wakeup recovery、RX latency/DMA copy 上界、BlockAck gap 过期清理，并在 IORegistry 暴露 queue/drop/reorder/DMA 计数。
- **1.3.1 Beta 5 / 正式版**：bound TX pulls、更快恢复 pending packets；合并 PR #9（去掉启动时多余的 `rtw88_force_wifi_only()`，保留硬件 eFuse btcoex）。

## 升级后验证

重启后：

```bash
ioreg -lw0 -c AirPortRTW | grep DriverBuild
# 应显示 1.3.1
```

然后按上面的直连办法重跑 speedtest-go（`--server 3633`，各线程数），记录是否恢复到 300M 级别。**未复测前不要记为已解决。**
