# PVE13600 macOS 虚拟机实战记录

在 Intel Core i5-13600KF / ASUS TUF GAMING B660M-PLUS D4 / Sapphire RX 6650 XT 上构建 Proxmox VE macOS 虚拟机的经验分享。本文档以实际故障、证据、修复和验收为主，**不是通用一键安装教程，也不提供可直接覆盖的 EFI**。

测试基线：PVE 9.3.1、Linux 7.0.14-36-pve、QEMU 11.1.3、macOS Tahoe 26.7.5 (25G450)、OpenCore 1.0.6、SIP enabled。记录截止 2027-01-02；后续功能持续补充。

## 已验证的阶段成果

| 组件 | 结果 |
|---|---|
| GPU | RX 6650 XT 8GB、Metal 3；真实 PCIe Gen4 ×8 |
| GPU 性能 | Geekbench 6.7.1 Metal 平均 103807 → 132212.5（+27.36%）；GravityMark 150.6 FPS |
| Metal 传输 | 主机→显存 13.14、反向 14.24 GB/s；256 MiB 字节一致 |
| VideoToolbox | H.264 / HEVC / HEVC Main10 4K60 硬解通过；H.264 4K60 硬编通过；HEVC 硬编尚失败 |
| OBS | HiDPI 捕获严重掉帧消失；短录像实际 H.264 硬编确认 |
| 启停 | PCI 隔离后 5+5、GPU 拓扑修复后 5+5、最终媒体配置 2+2、身份与账户阶段 2+2 次通过 |
| USB | ASMedia 整控制器 + Intel USB 端口转发 |
| Bluetooth | BCM20702B0 实际 Magic Trackpad 2 配对、冷启动恢复 |
| Wi-Fi | BCM4360，WPA2/WPA3 实际连接；WPA3 局域网双向约 458/462 Mbps |
| 板载模拟声卡 | 原生 USB Audio + ALSA；6ch/48kHz 实际 PCM，Quadraphonic 四声道独立输出，60秒监测通过 |
| AirDrop | 选择性 VMHide（bluetoothd + sharingd）；AWDL active，双向发现与文件传输通过，未登录 Apple 账户 |
| Apple Account / iCloud | 独立 iMac19,1 身份；主账户登录、App Store 下载已购应用、iCloud Drive 实测；跨重启保持 |
| 其它 Continuity | 同账户 AirDrop、Universal Clipboard 实测；Handoff 正常显示，Universal Control 基本可用；其它功能未逐项验收 |

## 按部件阅读

- [硬件、系统及 VFIO 基线](docs/hardware-and-environment.md)
- [OpenCore、CPU 与 EFI 管理](docs/opencore-and-cpu.md)
- [PCI 拓扑与 Secondary Bus Reset 隔离](docs/pci-topology.md)
- [GPU 直通：Gen4 ×1 降级与修复](docs/gpu-passthrough.md)
- [GPU 定量测试及显示](docs/gpu-benchmarks.md)
- [VideoToolbox 与 OBS](docs/videotoolbox.md)
- [AppleSMC 关机自递归](docs/shutdown-and-applesmc.md)
- [USB 直通及映射](docs/usb-passthrough.md)
- [板载多声道模拟音频](docs/onboard-audio.md)
- [Bluetooth 虚拟机检测](docs/bluetooth.md)
- [Broadcom Wi-Fi 认证崩溃](docs/broadcom-wifi.md)
- [AirDrop：选择性 VMM 检测修复](docs/airdrop.md)
- [Apple Account 与 Continuity 实测](docs/apple-account-and-continuity.md)
- [虚拟 SATA/AHCI 启动超时](docs/storage-and-ahci.md)
- [各组件相互影响及排障顺序](docs/component-interactions.md)
- [已知缺陷及适用边界](docs/known-limitations.md)

## 阅读须知

所有 PCI 地址、QEMU 设备 ID、OpenCore 路径和版本只适用于本机实测拓扑，复用前必须检查实际配置。先备份，停机修改，每次仅改变一个逻辑变量，保留能启动的回退点。不要因为一条 reset warning 就修改宿主全局 VFIO、ACS 或 PCI 寄存器，更不要在其他 VM 运行时进行总线复位。

文档不含 Apple 账户身份字段、OSK、原始串口日志、完整 EFI、ROM 或第三方二进制。定制 kext 的原始源码尚未在本仓库发布；相应页面明确区分已实测方案与可下载源码。请自行确认软件许可和使用条件。
