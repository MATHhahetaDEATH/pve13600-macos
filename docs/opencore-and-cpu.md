# OpenCore、CPU 与 EFI 管理

## 版本与配置边界

从 OSX-KVM 的 Tahoe 支持基线 (commit 4c378a4) 开始，Recovery 安装实际得到 Tahoe 26.7.5；Recovery 镜像版本不同于更新后的系统。虚拟磁盘中 OpenCore 引导盘、macOS 系统盘、Recovery 和 OVMF 变量盘完全不同。不要把旧实体机 EFI 或 staging 副本当成当前启动配置。

本机 OpenCore 1.0.6 RELEASE，iMac19,1 SMBIOS（实测可用，不是官方 Tahoe 支持机型结论）；Lilu 1.7.2、WhateverGreen 1.7.1、VirtualSMC 1.3.8，额外无线 kext 见各组件页。SIP enabled，未执行 OCLP 系统卷 root patch。启用 SSDT-EC，禁用不存在的 kext/ACPI 项。保留已有身份数据，本文不发布或建议复用其他机器的身份。

## CPU / PVE


```yaml
machine: q35
bios: ovmf
cores: 6
cpu: Skylake-Client
affinity: 0,2,4,6,8,10
memory: 16384
balloon: 0
vga: none
boot: order=sata1
onboot: 0
```

本机 lscpu 显示 0/1、2/3…10/11 是六个 P 核 SMT 对，12–19 是 E 核。当前 guest 每个 P 核选一线程，affinity 不是独占保留。12 vCPU 安装阶段曾高占用卡住，4 vCPU 下完成后调整到 6；不证明所有混合架构主机均需要该分配。

自定义 CPU 参数涉及 Skylake-Client、禁用 hle/rtm、kvm=on、GenuineIntel、invtsc、vmware-cpuid-freq 等；PVE 自动产生的 -cpu 与自定义 -cpu 可能同时存在，不能假设自动合并。检查实际命令及 guest CPUID。宿主早期使用 ignore_msrs=1，非本次 GPU 修复变量，不作为通用建议。

## EFI 最小变更方法

1. 正常关机并确认 VM stopped；备份 qm config 与实际 OC 整盘到权限受限目录。
2. 用 fdisk 核实分区，按实际第一 FAT 分区起始及长度只读挂载；不要固定抄本机偏移。
3. 在副本中修改 plist，使用 plistlib/ocvalidate 核对语义与版本，确认仅预期项目变化。
4. 写回时再次核对实际引导设备和原文件，写后 cmp/校验，sync 后卸载并释放 loop，再开机。
5. 通过 nvram、sysctl kern.bootargs、kmutil showloaded、IORegistry 核对实际生效；不能只看编辑器中的配置。

OpenCore Picker 默认项错误时，本机使用 Ctrl+Enter 选择 Macintosh HD，用户确认默认项修复。保留 AllowSetDefault、RequestBootVarRouting、WriteFlash 与 OpenRuntime；PVE 的启动磁盘顺序仍指向 OC。

现有 GPU 参数 agdpmod=pikera；媒体修复仅增加 unfairgva=4；无线自定义 opt-in 参数见对应页。不要整套移植任何其他 EFI，特别是改变 SMBIOS 会影响媒体框架选择。

参考：[OpenCore](https://github.com/acidanthera/OpenCorePkg)、[OSX-KVM](https://github.com/kholia/OSX-KVM)、[Lilu](https://github.com/acidanthera/Lilu)。
