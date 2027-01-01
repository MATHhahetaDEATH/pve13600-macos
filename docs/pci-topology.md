# PCI 拓扑：隔离 Secondary Bus Reset 的连带故障

## 故障与证据

初期 PVE Q35 的传统 pci.0 下同时存在 GPU/audio、ASMedia、BCM4360、VirtIO Ethernet 和系统 AHCI。两次启动 trace 捕获 guest 向虚拟 PCI bridge 05:01.0 的 bridge control (0x3e) 写入 0x42，含 Secondary Bus Reset (0x40)。QEMU resettable 将下游设备复位，AHCI 已开启的 GHC.IE 被清除且未恢复，系统盘命令超时。不是由“看到 GPU reset warning”推导出的结论。

## 单变量实验

| 操作 | 结果 |
|---|---|
| AHCI 迁至 pcie.0 | 避免共享 bridge 连带 HBA reset；另见 ASMedia D0→D3 附近 KVM Bad address |
| ASMedia x-no-mmap=on | 启动不再出现该轮 KVM internal-error，但网络仍失效 |
| ASMedia 移到 pci.2 | USB 不再被原 bridge reset 波及，Ethernet/Wi-Fi 仍失效 |
| VirtIO net0 移到 pci.3 | 正常进桌面，两种网络恢复 |

ASMedia D3 时 VFIO BAR mmap 撤销与并行 MMIO 的关联是合理假说，没有捕获全部故障地址映射，不能写成已证明根因。VirtIO 被 reset 后 QMP 查询显示 started=false、guest-features 为空，说明不是单纯 DHCP/DNS 故障。

## 验证过的配置片段

本机原有 PVE Q35 配置定义 pci.0–pci.3，以下片段追加到该 VM 的既有 args，不覆盖原 CPU、USB、串口等参数：


```text
-set device.ahci0.bus=pcie.0
-set device.hostpci1.x-no-mmap=on
-set device.hostpci1.bus=pci.2
-set device.net0.bus=pci.3
```

随后 GPU 单独迁回原生 PCIe root port（见 [GPU](gpu-passthrough.md)），另新增 VM 专用 ACPI hotplug 参数。Wi-Fi 保留原传统 PCI bridge；未验证将所有设备改 pcie=1 是否可用。


```bash
qm config <VMID>
qm showcmd <VMID> --pretty
qm monitor <VMID>
# 在 monitor 中执行 info pci / info status
# 收集完仅退出客户端，不执行 quit（会终止 VM）
```

命令中的 VMID 与地址替换为实际值，完整命令可能含敏感数据，不公开。用 QEMU info pci 核对拓扑与 BAR，不能只看 qm showcmd 中的初始设备声明（后续 -set 会覆盖它）。

## 验收和限制

四项隔离后 5 次系统重启 + 5 次完整关机再启动均成功。SBR 在 trace 中仍可能发生，但未再造成此次 AHCI/网络故障。未定位 macOS 内部发出 SBR 的调用者；不要为消除所有标准复位而继续叠加补丁。本机配置是隔离故障传播的策略，不是全平台固定参数。

源码参考：[QEMU PCI bridge](https://github.com/qemu/qemu/blob/master/hw/pci/pci_bridge.c)、[QEMU resettable](https://github.com/qemu/qemu/blob/master/hw/core/resettable.c)。
