# 板载模拟音频：ALSA 后端与原生多声道 USB Audio

## 环境与目标

ASUS TUF GAMING B660M-PLUS D4、Intel PCH HDA 8086:7ad0（00:1f.3）、Realtek ALC897 10ec0897。PVE 9.3.1 / QEMU 11.1.3 / macOS Tahoe 26.7.5。目标是不用 USB DAC 即实现绿色前置与黑色后置接口四声道独立播放，保留 SIP 和现有 PCI 稳定配置。

## 为什么不直接 PCI 直通

本机 HDA 位于 IOMMU group 13，同组还有 LPC/eSPI、SMBus、SPI。宿主已由 snd_hda_intel 正常识别 ALC897；不拆组、不解绑芯片组设备、不改变全局 ACS/VFIO。传统 AppleHDA/AppleALC 路线在 Tahoe 也有版本限制。由 Linux 驱动物理声卡、QEMU 模拟标准音频设备可绕开这些问题。

## 实验及故障分层

1. QEMU virtio-sound-pci + ALSA（2 streams）：macOS 原生 AppleVirtIO 显示 Apple Virtual Sound Device，2 输入/2 输出，48 kHz；实际 Spotify 无声。宿主 PCM 已打开但 SETUP 状态、指针不动。发现 Master 默认 0% 且 mute，解除后 VirtIO 仍无声；未定位 VirtIO 无声的具体机制，不保留这条路线。
2. 关闭 VM 后通过 Linux speaker-test 验证绿色/黑色接口双声道及四声道均实际发声。VM 运行时 PCM 被 QEMU 占用，Device or resource busy 不是硬件故障。
3. QEMU usb-audio,multi=on 最初自动接在 macusb.0 的模拟 Hub 下（Port 3.1）。QEMU info usb 有设备，macOS IOUSB 仅见 Hub、无声卡。
4. 改为现有 USB2-only xHCI macusb2.0 的空闲 Port 4 直连，保持其他 USB 设备位置不变。macOS 枚举 QEMU USB Audio，AppleUSBAudio 原生识别，音频设备初始显示 Audio Output - Disabled（描述符名称，不等于实际故障）。Format 提供 2/6/8 ch，Spotify 实际前置播放正常。

## 最终配置（本机示例）

将两个参数追加至已验证的 VM args（不要覆盖已有 args；先停止 VM、备份配置，确保目标 USB 端口空闲）：

```text
-audiodev alsa,id=macalsa,out.dev=plughw:PCH,out.mixing-engine=off,out.fixed-settings=off
-device usb-audio,id=macsound,bus=macusb2.0,port=4,audiodev=macalsa,multi=on
```

本机已有 `-device qemu-xhci,id=macusb2,p2=6,p3=0`。QEMU 内部混音只支持单/双声道，关闭 mixing-engine 时也须关闭 fixed-settings。不要再指定固定 2ch。不要同时保留使用相同独占 ALSA PCM 的旧 VirtIO 声卡。

宿主安装 alsa-utils（先模拟安装确认无升级/删除），声卡 Master 设置 0 dB、unmute；Front/Surround 已为 0 dB。先调低外部音箱音量。

```bash
amixer -c PCH sset Master 100% unmute
amixer -c PCH scontents
# VM 关机后才能独占硬件测试：
speaker-test -D front:CARD=PCH,DEV=0 -c 2 -r 48000 -F S16_LE -t wav -l 1
speaker-test -D surround40:CARD=PCH,DEV=0 -c 4 -r 48000 -F S16_LE -t wav -l 1
# 保存混音器状态（需确认下次宿主正常启动后自动恢复）
alsactl store PCH
```

## 声道映射

USB 默认布局与 ALSA 硬件排列不同。实测八声道格式的 CH1/2 对应 FL/FR，CH3/4 虽被 macOS 默认标为 FC/LFE，实际对应 RL/RR。后置无声原来是错误的扬声器映射，不是传输失败。

Audio MIDI Setup 选 **6 ch, 16-bit, 48 kHz**，Configure Speakers 选择 Quadraphonic，手动指定 FL/FR/RL/RR 为 CH1/2/3/4；逐声道测试通过。无需双声卡聚合。其余四声道物理映射及完整 7.1 未验收，也未证明 8 ch 在宿主硬件可无转换传输。

## 客观验收

播放期间读取 `/proc/asound/card0/pcm0p/sub0/{hw_params,sw_params,status}`。

| 项目 | 实测 |
|---|---|
| macOS / 硬件 PCM 声道 | 6 / 6 |
| 格式 | S16_LE / 48000 Hz / MMAP_INTERLEAVED |
| Period / buffer | 743 / 4458 frames（15.48 / 92.88 ms） |
| 两次状态指针增量 | hw 96127 / appl 96192 frames，间隔约2秒 |
| 60秒每秒采样 | RUNNING 60/60；trigger_time 不变 |
| 最大 avail_max | 4206 frames；达到 buffer limit 0 次 |
| Master | 100%, 0 dB, on |

此前一次 avail_max 4938 超过 4458，不能排除历史短暂耗尽；本次连续监测未再观察到。内核未提供匹配的 XRUN tracepoint，因此不是零丢样的严格证明。用户确认四声道正常、日常播放稳定；不根据不明确的听感继续调缓冲。模拟信噪比、THD+N、端到端延迟、板载麦克风及全 7.1 尚未测量。USB 模拟声卡主要提供播放。完整 GPU/PCI 配置保留；稳定音频快照由用户确认创建。

## 参考

- [QEMU 音频参数](https://www.qemu.org/docs/master/system/invocation.html)
- [QEMU USB Audio 实现](https://github.com/qemu/qemu/blob/master/hw/usb/dev-audio.c)
- [QEMU VirtIO Sound](https://www.qemu.org/docs/master/system/devices/virtio/virtio-snd.html)
- [ALSA PCM 插件](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm_plugins.html)
- [Apple Audio MIDI Setup 扬声器布局](https://support.apple.com/zh-hans/guide/audio-midi-setup/ams1005/mac)
