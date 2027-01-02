# 已知限制与后续验收

截至 2027-01-02。以下是明确的测试边界，而非所有同型号硬件都存在相同缺陷。

| 项目 | 状态 |
|---|---|
| HEVC 硬件编码 | -12903，强制硬件+显式 encoder id / Main / 720p 均失败；HEVC/Main10 硬解正常 |
| AV1、8K、多路媒体 | 未验证 |
| GPU 真实整卡功耗 / 完整遥测 | 35W 等字段不具独立测量证据 |
| 高刷、多屏、HDR及实际10bit链路 | 未验证；当前60Hz HiDPI正常 |
| OBS 长时、复杂场景及画质 | 日常实用和短时实际硬编通过；严格压力测试未执行 |
| PCIe ×1 底层寄存器级机制 | 阶段复现、组合修复及性能证实；精确触发者未确定 |
| SBR 发起原因 | 复位连带影响有直接 trace，发起者尚未定位 |
| GPU reset warning / D3cold 历史异常 | 未证明永久消失；ROM已备份，未部署 |
| ASMedia D3 与 KVM EFAULT | 时间/行为关联；未证明故障 RAX 对应具体 BAR |
| USB 全端口、外置 hub | 部分未验证或曾不稳定 |
| Wi-Fi Auto-Join | 一个网络可自动连接，另一个需手动；原因未穷尽 |
| AirDrop/AWDL | 基础双向发现和文件传输、同账户模式已通过；长期稳定性、吞吐及其它接收模式未验收 |
| Apple Account / Continuity | 登录、App Store 下载已购应用、iCloud Drive、Universal Clipboard 实测；Handoff 正常显示，Universal Control 基本可用；Find My 默认关闭，其余子功能未逐项验证 |
| Apple 服务与安全硬件 | VM 服务限制提示仍曾出现；iMessage、FaceTime、DRM、Apple Pay 等未验收，不推断可用 |
| 板载模拟音频 | 6ch/48kHz，四声道实际输出通过；全7.1、板载麦克风、模拟音质及端到端延迟未测；本轮60秒无缓冲耗尽迹象，非零丢样证明 |
| GPU HDMI/DP 音频完整功能 | 显示器音频设备可枚举，完整输出功能未验收 |
| 休眠/唤醒 | 未验收 |

## 证据及后续

- PCI 隔离：5 次 warm reboot + 5 次完整关机/启动；独立 GPU 修复：5+5 次；最终仅 unfairgva=4 版本用户确认2+2次（两次 stopped/running 的宿主记录与始终 ×8 一致）。有限循环不能保证未来永不复发。
- PCI 隔离、GPU 拓扑、GPU/VT、音频及 AirDrop 阶段快照均已从快照列表确认；AirDrop 修复后一次重启正常，物理 PEG 仍为 Gen4 ×8。使用者需独立建立备份与恢复方案。
- 自定义 VMHide、AirportBrcmFixup patch 以及原生 Metal/VT 测试源码尚未归档到公开仓库；现有说明是可审查的调查证据、设计、结果及配置，不是完整源码交付。后续从真实工作目录提取、去除敏感内容、保留上游许可证和版本，并经检查发布。
- 2027-01-02 身份与账户阶段另外通过 2 次热重启 + 2 次完全停止后启动，GPU 仍为 ×8，已创建停止态稳定快照。参见 [Apple Account 与 Continuity 实测](apple-account-and-continuity.md)。不要把设备列表中“Supported”当成实际可用。
