# USB：整控制器与虚拟端口结合

## 分工

本机 ASMedia 1b21:2142 独立 IOMMU group，整个 06:00.0 给 macOS；Intel PCH XHCI 必须保留给宿主，选择其物理端口和 Fenvi 蓝牙 USB 单独转发。保留至少一个宿主应急输入端口。按物理口插 USB2/USB3 设备分别确认路径；同一插座可能对应两套 hostport。


```bash
udevadm monitor --kernel --subsystem-match=usb
lsusb -t
for d in /sys/bus/usb/devices/usb[0-9]*; do
  echo "$(basename "$d"): $(readlink -f "$d")"
done
```

## 典型问题

- PVE ostype:other 的标准 usb5 等编号受到 machine/ostype 限制，不意味着 USB-C 硬件不支持。
- 早期标准虚拟 USB hub 将 USB3 设备报告为12Mbps，guest 无法枚举；另用 qemu-xhci 直连后报告5000Mbps且正常识别。
- 使用两个 qemu-xhci：一个给 USB3 和虚拟键盘，另一个 p2=6,p3=0 给 USB2 与内部蓝牙。例如：

```text
-device qemu-xhci,id=macusb
-device usb-kbd,bus=macusb.0
-device qemu-xhci,id=macusb2,p2=6,p3=0
# 每个 usb-host: bus/port/hostbus/hostport 由实际物理映射决定
```

不能直接套用本机 hostbus/hostport：USB 枚举可能变化。macOS system_profiler SPUSBDataType 偶尔空白，ioreg -p IOUSB 与实际挂载、设备输入更可靠。

## 与 PCI 拓扑的关系

曾观察 ASMedia D0→D3 后 KVM Bad address；试用单 VM -set device.hostpci1.x-no-mmap=on，之后将它放到 pci.2，见 [PCI 隔离](pci-topology.md)。不是对所有 USB 控制器默认应有的配置。

已验证后板/前面板部分 USB2/3 设备、键鼠、USB 麦克风以及 Magic Trackpad。外接 hub 曾不稳定；某 USB-C 扩展坞未能正常枚举。全端口长期、高速存储压力和所有设备兼容性未验收。

## 模拟 USB Audio 实例

多声道 QEMU USB Audio 自动挂到模拟 Hub 时，QEMU 有设备而 macOS 只见 Hub；移到已有 USB2 xHCI 的空闲 Port 4 直连后原生 AppleUSBAudio 正常识别和播放。这个端口必须确认未被实际 USB 设备使用。见 [板载音频](onboard-audio.md)。
