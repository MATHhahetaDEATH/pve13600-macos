# 组件相互作用：如何避免误判

本项目最有价值的经验不是“某个 boot-arg 可以解决全部”，而是故障出现在不同层级，需要分离对照。

## 实证关系图

```mermaid
flowchart TD
  SBR["共享虚拟 PCI bridge SBR"] --> AHCI["系统 AHCI 连带 reset / IE 清除"]
  SBR --> NET["VirtIO reset 后未恢复初始化"]
  SBR --> USB["共享段内 USB 等设备被复位"]
  AHCI --> BOOT["磁盘命令超时 / 启动失败"]
  NET --> OFF["Ethernet 不通"]
  USB -. "D3/MMIO 关联仍属假说" .-> KVM["KVM Bad address"]
  LEG["legacy PCI GPU 路线"] --> X1["macOS 图形初始化附近物理 PEG 降至 ×1"]
  PCIE["原生 PCIe 路线"] --> BAR["guest BAR 枚举失败（hotplug on）"]
  FIX["关闭 VM ACPI bridge hotplug"] --> OK["原生 PCIe + GPU BAR 正常 + ×8"]
  OK --> PERF["Metal 提升 / OBS 卡顿消失"]
  GVA["unfairgva=4"] --> H264["H.264 实际硬编"]
  SMC["QEMU SMC + VirtualSMC"] --> RECUR["AppleSMC 回调自递归"]
  VMM["bluetoothd 虚拟机检测"] --> BT["不初始化蓝牙硬件"]
  SHARE["sharingd 虚拟机检测（疑似阻断）"] -.-> AWDL["AWDL inactive / 无法互相发现"]
  SEL["仅扩展 VMHide 至 sharingd"] --> AIR["AWDL active / AirDrop 双向传输"]
  PME["VFIO 屏蔽 PME"] --> WLAN["WOWL/ARM offload 不一致"]
  WLAN --> PANIC["Wi-Fi 密钥安装 panic"]
  HUB["USB Audio 自动挂至模拟 Hub"] --> NOAUD["guest 不枚举声卡"]
  DIRECT["原有 USB2 xHCI 空闲端口直连"] --> AUD["原生 USB Audio + ALSA"]
  AUD --> QUAD["6ch PCM / CH1–4 Quadraphonic"] 
```

图中的实线反映已观测故障链或有效干预，不是对所有内部触发机制的证明。legacy/原生 PCIe 与 ACPI 枚举变化互依，未单独证明驱动写哪个寄存器导致外部 ×1。虚拟 bridge SBR 与物理 PEG link event 是不同对象。

## 快速分层诊断

| 现象 | 首选检查 | 不应直接推断 |
|---|---|---|
| 物理显示器 verbose 停住 | SSH/ping、QEMU info pci、串口是否继续 | kernel 已死 |
| SSH 通但无图形 | GPU BAR 是否映射、IORegistry、AMD kext 加载 | 系统盘坏 |
| 全核高占用、关机卡死 | AppleSMC callback 与实际 SMC 实例 | GPU reset |
| Wi-Fi 连接瞬间全 VM 冻结 | panic 栈与 offload/PM capability | Wi-Fi 密码错误 |
| 磁盘超时、vCPU 多数睡眠 | AHCI GHC/IE、QEMU reset trace | 主机物理盘坏 |
| Ethernet reset 后无 IPv4 | VirtIO backend 状态和桥隔离 | DNS |
| Metal 分数低、HiDPI 卡顿 | 完整物理 PCIe 链路和实际 H2D/D2H | 显示分辨率不合理 |
| 声卡可枚举但无声 | 主机 Master、实际 PCM 状态/指针、物理输出 | 驱动肯定损坏 |
| AirDrop 显示 Supported 但无法发现 | AWDL 状态、sharingd、选择性 VMM 对照 | 必须登录 Apple 账户或更换 Wi-Fi 驱动 |
| 多声道后置无声 | 逐通道映射、guest/ALSA 实际格式 | 硬件不支持 |
| 只有 HW encoder 列表 | VT 强制硬件、session 属性及帧回调 | 已启用硬编 |

## 最终片段如何组合

- VirtualSMC-only 与其余 GPU、PCI、无线修复独立。
- AHCI→pcie.0、ASMedia x-no-mmap + pci.2、net0→pci.3 的四项先保留。
- GPU pcie=1 时同步修改 EFI 路径；关闭本 VM ACPI bridge hotplug。不要直接把 USB、Wi-Fi 一并改成 pcie=1。
- H.264 媒体路径在 GPU 性能稳定之后才独立增加 unfairgva=4；不保留无收益的 -radcodec。
- 板载 HDA 保留宿主驱动，USB Audio 接已验证 USB2 xHCI 空闲端口，ALSA 后端关闭 mixing-engine 与 fixed-settings；不改变全局 PCI、EFI 或其它 USB 位置。见 [音频](onboard-audio.md)。
- 2027-01-01 AirDrop 阶段 VMHide 仅对 bluetoothd 和 sharingd 改写 VMM 查询；2027-01-02 账户阶段进一步进行局部受控实验，保留原无线分支与全局 VMM=1；BCM4360 noarmol 仅处理特定驱动能力路径。见 [AirDrop](airdrop.md) 与 [Apple Account 和 Continuity](apple-account-and-continuity.md)。
- 不将某一功能的修复推断为其它功能已完成；每次只改一个逻辑变量，用停止态备份和实测结果决定是否保留。

验证顺序推荐：宿主 VFIO/IOMMU → guest PCI 枚举 → 驱动匹配 → 物理链路及性能 → 媒体或无线端到端 → 正常启动和关闭。保留其它 VM 的运行环境，不通过全局参数替代单 VM 配置。
