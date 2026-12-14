# 物理终端隔离体检原型与 RTOS 扩展验证（CanMV-K230 & Zephyr QEMU）

本目录沉淀了针对两类扩展边界的原型实现与实测证据：
1. `k230_physical/`：**CanMV-K230 V3.0（RISC-V64 Ubuntu 24.04 + OV5647 + 480×800 MIPI-DSI 原生 DRM 中文看板）** 物理网口直连宿主机隔离影子网关的三阶段入网体检闭环（观察取证 → `nftables` 最小权限拦截 → 0 残留一键撤回）。
2. `zephyr_qemu/`：**Zephyr RTOS 4.5.0-rc3（`qemu_riscv64` + VirtIO 网卡 + 隔离 `netns`）** 无文件系统 RTOS 终端的影子观测与限权扩展验证。

## 2026-12-13 物理实机录屏复测结果（20s + 20s）

- **E1 红线主动探测**：`admin` 空密码登录 `http://192.168.100.2/` 返回 `HTTP 200`（见 `k230_physical/evidence/admin_probe.json`）。
- **Phase 1 观察取证（`k230_phase1_observe.pcap`，362 包）**：完整捕获合法 NTP（11 次）、合法 API（12 次）、未登记明文遥测 TCP 9090（11 次）与无 SNI 隐蔽外联 TCP 8443（11 次）。
- **Phase 2 策略拦截（`k230_phase2_enforce.pcap`，74 包）**：下发独立 `nftables` 表 `k230_shadow_policy` 后，合法业务新增放行 DNS 12 + NTP 3 + API 3（累计放行 NTP 14 / API 15，**0 误杀**）；12 个未登记外联 TCP SYN 包（9090 计 6 包 + 8443 计 6 包）全部被内核丢弃（**`SYN-ACK = 0`**，网关未登记触达定格在 11/11，新增 **0 漏放**）。
- **Phase 3 一键撤回**：临时 `nftables` 表与 `enp8s0` 临时 IP 残留均为 **0**。

## 复现入口

```bash
# 终端 1：启动录屏实时看板镜像（http://127.0.0.1:18999）
python3 materials/k230-physical/k230_physical/k230_live_mirror.py

# 终端 2：执行三阶段物理真机入网体检
sudo OBSERVE_SECS=20 ENFORCE_SECS=20 materials/k230-physical/k230_physical/run_k230_physical_test.sh
```
