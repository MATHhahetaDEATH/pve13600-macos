# RX 6650 XT：从物理 Gen4 ×1 降级恢复至 ×8

## 初始症状

RX 6650 XT (1002:73ef) spoof 73ff 后能进入桌面，Metal 3、8GB 显存已识别，但 OBS Screen Capture 不录制也会让整个系统卡顿，非 HiDPI 明显缓解。GPU 跑分异常偏低。不能只看 Metal 字样判断驱动性能正常。

初期原生 PCIe（pcie=1）在 guest 重新枚举后无法映射 BAR；传统 PCI（pcie=0）曾是让显卡工作的重要绕行方案。

## 首先确认真实物理链路

宿主 PCI 路径为 CPU PEG 00:01.0 → GPU 内部 upstream port 01:00.0 → downstream port 02:00.0 → GPU 03:00.0/.1。后两者报告 ×16 是内部链路，并非显卡与主板之间电气宽度。本机外部 Gen4 ×8 是正确目标。


```bash
for dev in 00:01.0 01:00.0 02:00.0 03:00.0; do
  echo "=== $dev ==="
  lspci -s "$dev" -vv | grep -E 'LnkCap:|LnkSta:'
done
journalctl -k -b --no-pager | grep 'available PCIe bandwidth'
```

实际历史五次宿主启动均以 Gen4 ×8 初始化，但运行中降为 ×1，持续经过空闲、Metal 负载、VM 停止（D3hot）和重启。AER counters 为零，不能据此排除链路训练问题，也不能证明供电或硬件故障。

## 分阶段隔离

在有维护窗口时宿主正常重启，链路恢复 ×8。启用内核可用 pci:pcie_link_event、ras:aer_event 的独立 tracing instance，配合轮询和 marker。QEMU freeze 暂停 vCPU 的实验中，PCI 设备初始化/复位后仍 ×8；继续执行到 OpenCore Picker 仍 ×8；选择 macOS 后约18秒、verbose 转黑屏图形初始化附近变为 ×1。说明仅初始 VFIO reset 或 OVMF 并不足以触发降级；并不证明某条具体驱动寄存器写入是根因。

## 原生 PCIe 的负对照及最终修复

| 配置 | macOS GPU / 物理链路 |
|---|---|
| pcie=0 / legacy path | GPU 工作，图形初始化附近降到 Gen4 ×1 |
| pcie=1 / spoof 迁入新路径，ACPI hotplug 原样 | Picker BAR 正常；进入 macOS 后 GPU/audio BAR 未映射、AMD 驱动未加载，SSH 可达，链路仍 ×8 |
| pcie=1 + 禁用 ACPI bridge hotplug | 桌面驱动恢复、物理 Gen4 ×8，Metal 与 OBS 表现恢复 |

本机最终：


```yaml
hostpci0: 03:00,pcie=1
hostpci1: 06:00.0,pcie=0
hostpci2: 08:00.0,pcie=0
```

追加到本 VM 既有 args（保留 [四项 PCI 隔离修复](pci-topology.md)）：

```text
-global ICH9-LPC.acpi-pci-hotplug-with-bridge-support=off
```

QEMU 11.1.3 本地 `kvm -device ICH9-LPC,help` 验证该布尔属性确实存在。上游相似案例 [KVM-Opencore issue #42](https://github.com/thenickdude/KVM-Opencore/issues/42)。不编辑宿主全局 Q35 配置，不把该 flag 当成独立的物理链路强制指令。

OpenCore DeviceProperties 中同一 GPU 的 spoof 必须同时迁移：

- 旧：PciRoot(0x0)/Pci(0x1E,0x0)/Pci(0x1,0x0)/Pci(0x10,0x0)
- 新：PciRoot(0x0)/Pci(0x1C,0x0)/Pci(0x0,0x0)
- device-id Data：FF730000（0x73ff little-endian）。
- 保持 agdpmod=pikera；Booter.ResizeAppleGpuBars=0、UEFI.ResizeGpuBars=-1（本机值，不是普适要求）。

实际 QEMU GPU/audio 均位于 ich9-pcie-port-1 的 0.0/0.1。路径依据 guest 实际枚举调整，不要在其它拓扑硬抄。

## 结果、回退与限制

IORegistry GFX0 0x73ff，X6000 accelerator/framebuffer 及 IOAcceleratorFamily2 加载，Metal 3、8GB。macOS 报告 PCIe ×16，不代替宿主 PEG 实测。性能见 [GPU 定量报告](gpu-benchmarks.md)，启停 5+5 均通过。修复后的 PCIe 实际链路在 GPU benchmark 和 OBS 中保持 ×8。

GPU ROM 已提取备份但未部署；使用现有 ROM 能工作。宿主偶尔报 reset ioctl 不适用但能正常启动，不是本次降级原因的充分证据。未部署 vendor-reset、外置 ROM、全局 ASPM/IOMMU/VFIO 修改。组合修复成功，不将所有增益归因于单独一个参数。

回退需在 VM stopped 后配套恢复 hostpci0 与对应的 EFI DeviceProperties，保留原四项隔离；若需恢复物理链路，通过经协调的宿主维护重启（不要热 reset 主机关键总线）。
