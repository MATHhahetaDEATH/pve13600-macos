# Fenvi T919 Bluetooth：选择性修复 bluetoothd 的 VMM 检测

## 现象

Fenvi T919 Wi-Fi 为 BCM4360 PCIe，蓝牙 BCM20702B0 为独立 USB (05ac:828d)。蓝牙 USB 可枚举、BlueToolFixup 加载，但 macOS 报 APPLE_VIRTUAL / NULL / Off / firmware v0，日志显示 bluetoothd 跳过虚拟机芯片初始化。全局隐藏 hypervisor 可能影响其余功能，不是必要前提。

## 实际修复

在 [VMHide](https://github.com/Carnations-Botanica/VMHide) tag 2.0.0 (0db5b28) 制作 Bluetooth-only 变体：kern_vmm.cpp 的 sysctl handler 仅对 bluetoothd 返回非虚拟机值，其他进程调用原 handler；符号查找/内核写入失败则退出，kern_start.cpp 对缺失 _sysctl__children 也退出。保留其它 vendor/CPUID 检查。

Xcode 26.6，x86_64 Release 构建，Lilu 依赖；OC Kernel.Add 仅新增 VMHide（Lilu 后加载），Arch x86_64，MinKernel 25.0.0，MaxKernel 25.99.99。保留 BlueToolFixup 2.7.2、全局 CPUID/VMM 和 SIP。原始改动源码需从原工作目录取出后再发布，目前这里是改动说明而非可直接下载的补丁。

## 验收

- kern.hv_vmm_present 仍为1。
- BlueToolFixup 与定制 VMHide 2.0.0 实际加载。
- SPBluetoothDataType 变为 BCM_20702B0 / USB / On / firmware v150 c9317；bluetoothd 报 Stack initialization complete。
- Magic Trackpad 2 实际发现、配对并使用，正常关机启动后恢复连接。初次搜索不到是另一台实体 Mac 已连接，非 VM 扫描故障。


```bash
sysctl kern.hv_vmm_present
kmutil showloaded | grep -Ei 'VMHide|BlueTool'
system_profiler SPBluetoothDataType
```

公开输出前去除设备 MAC/名称等信息。不等同于蓝牙音频、Auto Unlock、Handoff 或睡眠唤醒均通过。随后仅扩展相同 handler 至 sharingd，独立验证了 [AirDrop 双向传输](airdrop.md)，仍保留全局 VMM。回退新加 kext/对应 plist，保留 SMC 和 PCI 修复。
