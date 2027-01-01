# AppleSMC 关机死循环：双 SMC 回调自递归

## 故障

macOS 内关机后 PVE 仍显示 running，vCPU 持续运行且无法正常停机。与另一些 AHCI 超时、Wi-Fi panic 或 GPU reset 不同。本机当时同时有 QEMU isa-applesmc 与 EFI VirtualSMC.kext。

## 根因证据

通过 QEMU monitor/QMP 只读检查同一 boot 的运行时内核状态，结合 AppleSMC 调用点与对象字段，确认当前 PE_halt_restart 回调与对象保存的旧回调指向同一地址。AppleSMC 包装后再调用其保存的旧回调，自身递归。该解释与 [VirtualSMC kern_vsmc.cpp](https://github.com/acidanthera/VirtualSMC/blob/master/VirtualSMC/kern_vsmc.cpp) 中多 SMC 设备注册的说明相符。不同 macOS build、KASLR 地址不可照抄；不发布原始内存与地址转储。

## 最小修复

1. 在故障取证后确认 VM stopped，私密备份完整 args 和 EFI。
2. 仅从此 VM 的自定义 QEMU args 移除整个 isa-applesmc 设备项（包括其相应参数）；保留已经加载的 VirtualSMC 1.3.8，不变更其他参数。
3. 检查实际 qm showcmd 不再含 isa-applesmc；启动并用 macOS 检验 AppleSMC、VirtualSMC 与 SMC 服务。
4. 再次只读读取同构建的当前回调与 saved callback，两个地址不同；证明已知自递归消失，而不是只靠“能关机”。

5 次完整关机启动全部正常；以后 PCI 拓扑修复后也多轮通过。曾有个别启动禁止符号/自动重启，不能把 SMC 修复当作所有引导问题消失。

其他版本移除 QEMU SMC 可能无法启动（例如 [VirtualSMC 相关讨论](https://github.com/acidanthera/bugtracker/issues/2480)）；需要独立验证。回退仅恢复对应原 args，不恢复整个系统盘，不公开 OSK。
