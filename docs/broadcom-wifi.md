# BCM4360 Wi-Fi：VFIO PME 能力与 ARM offload 不一致

## 设备识别和首次崩溃

Fenvi T919 的 PCI 14e4:43a0，Apple subsystem 106b:0111。pcie=1 时 guest BAR 不映射，pcie=0 后资源分配正常。使用 [SimpleBCM](https://github.com/laobamac/SimpleBCM) v1.2.1-alpha（实际加载1.2.1），保留原生 IOSkywalkFamily（不手动叠加 OCLP root patch、AMFIPass 或其它 legacy 框架），SIP enabled。Wi-Fi 能扫描，但 WPA2/WPA3 安装密钥时全 VM 冻结，宿主正常。

## 根因：运行时证据

故障栈（简化）：

```text
RSNSupplicant::installPTK
  -> SetCryptoKey
  -> wlc_ioctl / wlc_doiovar
  -> _wlc_ol_armtx
  -> _wlc_wowl_get_replay_counter
```

取证确认最后函数读取空指针 +0x160，ARM offload 对象仍存在、WOWL 对象不存在。原版 [AirportBrcmFixup](https://github.com/acidanthera/AirportBrcmFixup) 2.2.1 禁用 WOWL 的两个 hook 实际安装并返回 false，但仍 panic。

进一步对照 PCI PM capability：物理 BCM4360 CAP_PM.L=0xfe035801，guest 为0x06035801；差异恰为 PMC 中 PME support bits 0xf800。与 VFIO 屏蔽 PME 能力的行为相符。_wlc_wowl_cap 与 _wlc_ol_cap 各自判断能力，ARM offload 仍初始化，后续访问缺失的 WOWL context。不要伪造 PME、replay counter、跳过密钥安装或降低 WPA 安全。

## 解决方案（版本特定的自定义驱动）

基于 AirportBrcmFixup 2.2.1 tag (e716949c20027afa6264cdd19023a7a7823ec902)，在 kern_brcmfx.cpp 的现有 processKext 路由中增加 opt-in `-brcmfx-pve-noarmol`：仅 AirPort_BrcmNIC、Darwin25、显式参数时，解析 _wlc_ol_cap 并检查目标位于正确范围、实际前48字节签名一致，再通过 Lilu routeMultiple 将能力查询改为 false。签名不一致或路由失败则退出，不盲目 patch。保留原 WOWL hook、NIC injector 和原认证逻辑。Xcode 26.6 x86_64 Release，Lilu 1.7.2 DEBUG SDK 仅用于构建，EFI 中仍用 RELEASE。

这是对可选 ARM offload 初始化的兼容性处理，不是认证绕过，也不是 AirportBrcmFixup 上游正式功能。当前仓库不含原始 patch 源文件/二进制，不能只添加 boot-arg 就期待官方 kext 出现该行为；必须先取得并审查原始 patch、签名保护及构建环境。源码待后续提交，禁止用未经验证的新签名适配别的 OS。

## 实测结果

定制 hook installed 后，WPA2、WPA3 Personal 实际连接成功、绑定 Wi-Fi 接口 ping 网关 0% loss。WPA3 802.11ac 5GHz/80MHz，单次 128MiB HTTP TCP 下/上传约457.9/461.9 Mbps（通过绑定接口及 en1 字节计数确认，不混入 Ethernet）。手动断开重连正常；一个已保存网络 Auto-Join 失败，另一个可以自动连接，未分离频段、安全协议或 scan ABI 的影响。禁止将一个网络的失败推广为所有 WPA3/Auto-Join 不支持。

后续保持无线驱动及 boot-arg 不变，只扩展 VMHide 至 sharingd 后，[AWDL active 及 AirDrop 双向传输](airdrop.md) 已独立验证。其它 Continuity、长期无线压力及全部 offload 功能尚未验证。Wi-Fi panic 与 [AHCI 超时](storage-and-ahci.md) 独立：前者全 vCPU 自旋、内核 panic，后者磁盘中断/复位异常。保留已验证的无线配置，先恢复系统稳定再调查其它功能。
