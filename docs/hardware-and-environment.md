# 硬件、系统及 VFIO 基线

## 实测平台

| 部件 | 型号 / 版本 |
|---|---|
| CPU | Intel Core i5-13600KF |
| 主板 | ASUS TUF GAMING B660M-PLUS D4 |
| RAM | 32 GiB DDR4-3200，2×16 GiB；VM 使用 16 GiB |
| GPU | Sapphire Radeon RX 6650 XT 8GB，Navi 23 |
| USB | Intel PCH XHCI + ASMedia 1b21:2142 |
| 网络 | RTL8125 宿主管理；VirtIO guest Ethernet；Fenvi T919 |
| Wi-Fi / BT | BCM4360 PCIe (14e4:43a0) / BCM20702B0 USB |
| 系统盘 | NVMe、LVM-thin；guest 系统盘为虚拟 SATA |
| 宿主 | PVE 9.3.1 / 7.0.14-36-pve / QEMU 11.1.3 |
| Guest | Tahoe 26.7.5 (25G450) / OpenCore 1.0.6 |

## 本机 PCI 分工

| BDF | 设备 | 用途 |
|---|---|---|
| 03:00.0 / .1 | 1002:73ef / 1002:ab28 | GPU 与 HDMI/DP 音频，同 VM |
| 06:00.0 | ASMedia XHCI | 整控制器直通 |
| 08:00.0 | BCM4360 | Wi-Fi 直通 |
| 00:14.0 | Intel PCH XHCI | 宿主保留，按物理 USB 端口转发 |
| 07:00.0 | RTL8125 | 宿主管理 |
| 00:1f.3 | 8086:7ad0 HDA | 与关键 PCH 设备同 IOMMU 组，未直通 |

首次实际检查 GPU 两函数分别在 IOMMU group 16/17，ASMedia 19，Wi-Fi 21。分组会因机器/固件而变。本机 VT-d、DMAR、IRQ remapping 已正常工作，无需 ACS override。宿主唯一 GPU 被 guest 使用，不能把显示器保留旧启动画面直接判断为宿主死机。

## 宿主检查（只读）


```bash
lspci -nnk
dmesg | grep -Ei 'DMAR|IOMMU'
for d in 0000:03:00.0 0000:03:00.1 0000:06:00.0 0000:08:00.0; do
  p=/sys/bus/pci/devices/$d
  echo "$d"
  readlink "$p/driver"
  ls "$p/iommu_group/devices"
done
```

本机 GPU 启动时绑定 vfio-pci，原配置为 `options vfio-pci ids=1002:73ef,1002:ab28`，配合先于 amdgpu/snd_hda_intel 加载 vfio-pci；同型号设备共用 ID 时不能盲用全局绑定。ASMedia 由 PVE 动态分配。本机关闭 ReBAR 后物理 BAR0 从 8GiB 变为 256MiB、BAR2 从 256MiB 变为 2MiB；该改变本身没有解决 guest PCIe 枚举失败。无证据要求其他机器统一关闭 ReBAR。

参考：[Proxmox PCI Passthrough](https://pve.proxmox.com/wiki/PCI_Passthrough)、[Linux VFIO](https://docs.kernel.org/driver-api/vfio.html)。
