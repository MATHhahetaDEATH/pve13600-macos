# AirDrop / AWDL：选择性处理 sharingd 的 VMM 检测

## 现象

macOS Tahoe 26.7.5 (25G450)，Fenvi T919 BCM4360 + BCM20702B0。SimpleBCM 1.2.1-alpha（加载版本 1.2.1）、自定义 AirportBrcmFixup 2.2.1、BlueToolFixup 2.7.2、原 Bluetooth-only VMHide 2.0.0。普通 Wi-Fi 已连接，蓝牙 On，AirDrop 接收 Everyone，wifip2pd 正在运行。AirDrop: Supported，但实体 Mac 与 VM 双向均不能发现。

```text
awdl0: flags=8802<BROADCAST,SIMPLEX,MULTICAST> mtu 1484
status: inactive
IPv6 addresses: 1
kern.hv_vmm_present: 1
```

sharingd 的 AirDrop not ready 日志包括 wifi、bluetooth、carplay、receivingEnabled、isVirtualMachine、isMulticastAdvertisementsDisabled；值均被系统标为 private，不能由该日志单独认定哪项为真。已有 VMHide 仅对 bluetoothd 生效，因此优先测试同一 sysctl 处理路径是否影响 sharingd，而非叠加 AWDL boot-arg。

## 单变量实验

基于此前本地 VMHide tag 2.0.0 的 Bluetooth-only 变体，仅在 kern_vmm.cpp 的现有 hv_vmm_present handler 处理分支增加 sharingd：同 bluetoothd 分支返回 0，其余进程调用原 handler。增加独立日志 AirDrop sharingd VMM override，保留原 Bluetooth-only 日志、原 vendor/CPUID 检查及 fail-safe。x86_64 Release，单独 derivedDataPath 构建。完整原始 patch 仍待从本地源工程审核归档，不以此说明代替实际源码。

停止 VM、备份完整 OpenCore 盘、校验原二进制与新产物，只替换 VMHide.kext 内可执行文件，config.plist 与其他 kext 不动。保留 SIP enabled、全局 VMM=1、SimpleBCM、-brcmfx-pve-noarmol、unfairgva=4、既有 GPU/PCI/音频配置；不添加 -sbcmawdlcc。

## 实测

| 项目 | 修改前 | 修改后 |
|---|---|---|
| 全局 kern.hv_vmm_present | 1 | 1 |
| AWDL flags | 8802 | 8843 (UP/RUNNING) |
| AWDL status | inactive | active |
| sharingd override 记录 | 未启用 | 1 次实测 |
| 实体 Mac ↔ VM 双向发现 | 失败 | 成功 |
| 双向文件传输 | 未进入阶段 | 用户确认双方均成功 |
| 系统内重启 | — | 用户确认无问题；宿主 PEG 16GT/s ×8 |

新 VMHide 实际加载 UUID 893FB6D9-C7EF-33E0-972B-8D822B79FB04；旧 Bluetooth-only UUID AC97A95F-659B-3449-8846-39A1EB6B9ABB。新二进制 SHA256 7e976572d03bcf752dda95751ea15e1411787d593c27f7d11a06e0579332adaf。最终稳定快照实际创建并回读，2027-01-01 22:35:57 JST。

该单变量干预及命中日志支持 sharingd VMM 检测为本机 AirDrop 不就绪的关键原因；未完整反编译全部 gating 条件，不声称所有 Tahoe + Broadcom 组合都可如此修复。未登录 Apple Account 或改变 SMBIOS 身份即可实际双向传输。未单独记录文件哈希、吞吐、长时/多设备稳定性和同账户自动接收。Handoff、Universal Clipboard、Auto Unlock、Continuity Camera、Apple Account 尚未验证；不把 AirDrop 成功外推为全部 Continuity 成功。

## 诊断命令及参考

```bash
ifconfig awdl0 | grep -E 'flags=|status:'
sysctl kern.hv_vmm_present
kmutil showloaded | grep VMHide
```

仅过滤所需日志，勿发布原始串口或含认证内容的日志。优先核查实际 USB BT、Wi-Fi、AWDL、sharingd；如设备发现正常但传输失败，再研究 DNS-SD/TLS/信道共存，而不是直接复用此 patch。

- [VMHide 上游](https://github.com/Carnations-Botanica/VMHide)
- [SimpleBCM 上游及 AWDL 参数说明](https://github.com/laobamac/SimpleBCM)
- [Apple AirDrop 使用说明](https://support.apple.com/en-au/guide/mac-help/mh35868/26/mac/26)

## 2027-01-02 后续验收

上述为 2027-01-01 未登录账户的独立历史实验。后续新身份、主账户登录、同账户 AirDrop 与 Universal Clipboard 实测通过；Handoff 正常显示、Universal Control 基本可用。保留原无线分支与全局 VMM=1；账户阶段的证据、回归与限制见 [Apple Account 与 Continuity 实测](apple-account-and-continuity.md)。
