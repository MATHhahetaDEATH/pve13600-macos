# 独立 SMBIOS 身份、Apple Account 与 Continuity 实测

2027-01-02；PVE 9.3.1 / QEMU 11.1.3 / Tahoe 26.7.5 (25G450) / OpenCore 1.0.6。延续 [AirDrop](airdrop.md) 和 [VideoToolbox](videotoolbox.md) 稳定基线。本页是特定机器的调查记录，不是 Apple 官方支持的 VM 登录教程，也不保证任意账户或系统版本均可复现。

## 身份配置：先验证，再登录

- 初始 OpenCore Generic 身份仍含示例值与空 UUID，不能视为独立设备身份。保留 iMac19,1，只更新 SystemSerialNumber、MLB、SystemUUID、ROM；采用独立生成的身份，不复制真实 Mac 或其它在用黑苹果身份。
- 停机备份 OpenCore 盘、OVMF 变量盘及 VM 配置，核对原始文件与摘要；使用对应 OpenCore 版本的 ocvalidate，证明候选只改变预期四项、部署后读回一致。
- 实际运行时确认 model、board-id、序列号及 NVRAM 身份字段；以不输出具体值的 MATCH/MISMATCH 检查。注意系统原始 system-id 和 XNU 派生的 IOPlatformUUID 不一定字面一致；通用枚举未找到 NVRAM 项也不等于变量不存在。应按 OpenCore/XNU 实际编码与直接查询结果核对。
- en0 的 IOBuiltin、MAC 与配置的 ROM 一致；保留既有 SIP、GPU、媒体、PCI、音频与无线配置。

## 认证调查的证据与边界

初次输入密码后出现 Verification Failed / An unknown error occurred，未进入双因素认证。时间及基础 HTTPS/TLS 探测未显示明显故障，但探测普通 URL 的 HTTP 状态不能证明全部认证接口可用。筛选日志发现 AuthKit、ADI、Anisette 以及设备 attestation 相关错误。

在原 Bluetooth/AirDrop 变体的基础上，先进行了无行为改变的观察构建，再逐项隔离变量；两轮实验后此前主要认证错误未再出现在采样窗口。此后实际完成账户登录。采样窗口不同，不能把日志条数视为严格的定量对照，也不能证明服务端内部判定机制或账号信誉差异。

最终系统仍保持 SIP enabled、全局 kern.hv_vmm_present=1；系统曾明确显示 VM 服务限制提示。没有进一步扩大修改范围；不提供认证规避代码、策略细节、第三方定制二进制或原始认证日志。参见 [Apple 官方 VM 服务说明](https://support.apple.com/en-us/120468)：官方支持的环境及限制与本项目并不相同。

## 功能验收

| 功能 | 实测状态 |
|---|---|
| Apple Account | 登录成功，重启后保持 |
| App Store | 真实下载已购应用 |
| iCloud Drive | 实际验证 |
| AirDrop | 账户登录前后均实际传输；同账户模式通过 |
| Universal Clipboard | 双向实际共享，重启后正常 |
| Handoff | 正常显示；未记录单独应用接续测试 |
| Universal Control | 基本可用，灵敏度一般 |
| Find My | 默认关闭，未验收 |
| iMessage / FaceTime | 未测试 |
| 钥匙串、Photos、AirPlay、Sidecar、其它 Continuity、Apple Pay、DRM | 未逐项验收 |

## 回归及结项

- GPU 上游链路始终 16GT/s ×8；8GB、Metal 3、5K HiDPI；OBS 实际捕获与四声道输出正常。
- VideoToolbox H.264/HEVC 硬解能力声明为 true；强制 H.264 4K 硬编会话创建、初始化及使用硬件属性均通过；这次不是完整帧吞吐测试。此前 HEVC Main10 硬解、H.264 4K60 实际硬编结果保留，HEVC 硬编仍未解决。
- SIP、AWDL、USB Bluetooth 与所需 kext 均正常；两次热重启、两次完全停止后启动通过，未见此前关机挂起或链路降速复发。
- 2027-01-02 12:27:55 JST 停止态稳定快照已实际创建并读回；保留此前所有快照。登录后的磁盘快照可能内含认证令牌与私人数据，不应分享、公开或克隆用于其它设备。

仅记录必要结论，不包含任何账户标识、完整身份字段、MAC、私人路径、完整 EFI、原始日志、凭证或第三方二进制。已满足本机实际需求，不追求全部 Apple 服务；单项成功不代表其它服务可用。有限重启测试也不是无限期可靠性证明。

参考：[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)、[Apple Continuity 系统要求](https://support.apple.com/en-us/108046)。
