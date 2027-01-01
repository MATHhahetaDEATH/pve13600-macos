# 虚拟 SATA/AHCI：启动超时并非物理系统盘损坏

## 基线

macOS VM 使用 PVE 独立 ahci0 控制器接虚拟 SATA 系统盘、OpenCore 引导盘、Recovery 盘。Q35 自带另一个集成 AHCI 实例为空，不要混淆。系统盘 450 GiB 虚拟 SATA，实际稳定时 aio=threads、discard=ignore、ssd=1，宿主 LVM-thin。

## 故障与证据

不规律无法进入桌面，串口出现 READ FPDMA QUEUED (0x60) 与 SET FEATURES 超时，甚至 initproc 无法启动、自动重启。故障时 vCPU 多数睡眠（非 Wi-Fi panic 自旋）。正常状态 GHC=0x80000002；某次故障 GHC=0x80000000（全局 IE=0）且 IS/PxIS=1，存在待处理中断。单看屏幕 verbose 停住不能判断系统死机，串口输出可能已重定向。

早期怀疑 AIO、TRIM/discard，诊断配置改成 aio=threads/discard=ignore 后仍复现，因此不能归因于单个存储参数或系统盘损坏。

后续 QEMU trace 捕获 guest 写虚拟 PCI bridge control=0x42 后 resettable 下游 reset，包含实际系统 HBA；此前 GHC IE 已开启，reset 后清除且未恢复，确认本轮超时的故障传播路径。

## 治理

将实际 ahci0 从共享传统 PCI bridge 迁移到 pcie.0：


```text
-set device.ahci0.bus=pcie.0
```

本机 QMP 确认从 06:07.0 变为 00:07.0，保持盘、bootindex 和 EFI 不变。随后继续隔离 USB、Ethernet（详见 [PCI 拓扑](pci-topology.md)），多轮启停均正常。仍不能保证 discard/AIO 改回后无影响；不要把试验保留参数当作已证实根因。

操作前备份实际 VM 配置、EFI，关注 `lvs -o lv_name,lv_size,data_percent,metadata_percent`；thin provisioning 虚拟分配超过池物理容量与池已经满是不同概念，但需要监控。快照并非异机备份，完整 rollback 会丢失后续 guest 变化。

参考：[QEMU AHCI 源码](https://github.com/qemu/qemu/blob/master/hw/ide/ahci.c)。原始串口可能包含密钥，只抽取必要的状态及错误字段。
