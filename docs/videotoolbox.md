# VideoToolbox：区分硬件能力、实际编码与实际解码

## 问题与排查

GPU Metal 计算、渲染与 PCIe 性能已正常，但原生 VTCompressionSessionCreate 要求硬件时 H.264、HEVC 均返回 -12903。AppleGVA 日志提示找不到 IGPU、GPU renderer 初始化失败；VA driver 路径的 getattrlist ENOENT 不证明缺少驱动：AMDRadeonVADriver2.bundle 的独立二进制不在磁盘上，但 dyld_info 能解析当前 x86_64h 映像，普通进程 dlopen / dlsym AVD_CreateAVDAccelerator、AVD_DestroyAVDAccelerator 成功。未调用私有初始化函数，未替换系统驱动。

## 精确 A/B 对照

同一 iMac19,1，Lilu 1.7.2、WhateverGreen 1.7.1、SIP enabled、73ef spoof 73ff、无 codec-device-id，Gen4 ×8。硬件要求为 true，同样的测试二进制。

| 组 | -radcodec | unfairgva=4 | H.264 | HEVC |
|---|---|---|---|---|
| A | 无 | 无 | -12903 | -12903 |
| B | 有 | 无 | -12903 | -12903 |
| C | 无 | 有 | 硬件通过 | -12903 |
| D | 有 | 有 | 硬件通过 | -12903 |

最终保留 C，去除没有额外收益的 -radcodec。实际 IODeviceTree 出现 hwgva-id=Mac-7BA5B2D9E42DDD94，board-id 仍 Mac-AA95B1DDAB278B95，model iMac19,1。该值为机型公共 board ID，并非设备唯一身份。说明相关注入执行，不保证所有 AppleGVA 路径受益。参考 [WhateverGreen](https://github.com/acidanthera/WhateverGreen) 的相关实现；版本和 SMBIOS 改变后需重测。

HEVC HW encoder 虽然列在 VTCopyVideoEncoderList（IsHardwareAccelerated=1），显式 ID、Main profile 选择及 720p 都无法建立硬件 session。枚举 ≠ 可运行。HEVC 硬编未解决。

## 真实硬件解码验收

测试素材在单独机器用 FFmpeg testsrc2 生成 MP4，H.264 High / HEVC Main / HEVC Main10，60fps、6秒/360帧，GOP120，H264 CRF20、HEVC CRF22，preset fast；HEVC tag hvc1。示例生成命令（方法重述，未声称输出文件 SHA 与原测试相同）：


```bash
ffmpeg -f lavfi -i testsrc2=size=3840x2160:rate=60 -frames:v 360 \
  -c:v libx264 -profile:v high -pix_fmt yuv420p -g 120 -preset fast -crf 20 h264.mp4
ffmpeg -f lavfi -i testsrc2=size=3840x2160:rate=60 -frames:v 360 \
  -c:v libx265 -profile:v main10 -pix_fmt yuv420p10le -g 120 -preset fast -crf 22 -tag:v hvc1 hevc10.mp4
```

原生 AVAssetReaderTrackOutput(outputSettings:nil)，从有效压缩样本取 CMFormatDescription，跳过 samples=0/bytes=0 空 buffer。第一版误用空 buffer，导致 -12902；修订后 session 创建成功，负结果不能归因于 GPU。

VTDecompressionSessionCreate 强制 RequireHardwareAcceleratedVideoDecoder，实际读取 UsingHardwareAcceleratedVideoDecoder=YES，提交/回调计数、排空延迟帧、等待全部完成。各组 360/360，零错误/丢帧。

| 输入 | 1080p60 FPS | 4K60 FPS | 输出格式 |
|---|---:|---:|---|
| H.264 High | 816.29 | 265.02 | 420v |
| HEVC Main | 609.22 | 179.34 | 420v |
| HEVC Main10 | 608.13 | 179.61 | x420 |

Main10 输出为10bit双平面格式，非逐像素准确性或 HDR 验证。

## 真实 H.264 硬件编码验收

VTCompressionSessionCreate RequireHardwareAcceleratedVideoEncoder=true；读取 UsingHardwareAcceleratedVideoEncoder=YES。预分配 IOSurface-backed NV12 帧池；RealTime=false、ExpectedFrameRate=60、目标20Mbps、无帧重排、H264 High AutoLevel。输入为简单条纹、无复杂内容，计时为不节流处理吞吐。

| 输入 | 帧数 | FPS | 错误/丢帧 |
|---|---:|---:|---|
| 1080p60 | 3600/3600 | 331.91 | 0/0 |
| 4K60 | 120/120 | 93.24 | 0/0 |
| 4K60 | 3600/3600 | 93.37 | 0/0 |

Encoder GPU Registry ID 返回0不可用，唯一 Metal GPU Navi23；硬件要求+实际属性及输出计数排除软件 fallback，但未由 ID 进一步绑定物理设备。合成条纹输出码率远低于目标，不声称 20Mbps 复杂节目或画质验收；未保存独立可播放码流。

## OBS

33.1.0：PCIe 修复前打开 Screen Capture 即明显全系统掉帧，调低 HiDPI 只能缓解；修复后原 HiDPI 实用捕获正常。后续实际 H.264 录像日志出现：


```text
session created with hardware encoding
vt_encoder_id com.apple.videotoolbox.videoencoder.h264.gva
Recording Start
Total frames output: 412
Recording Stop
```

约13.9秒录像，实际硬编模式确认，未做严格长时统计、独立码流验证或给出4K60录制承诺。SpatialAdaptiveQPLevel -12900 为不支持可选设置的警告，不等于编码失败（[OBS encoder.c](https://github.com/obsproject/obs-studio/blob/33.1.0/plugins/mac-videotoolbox/encoder.c)）。初次 OBS 启动崩溃在接入 USB 麦克风后消失，支持音频设备缺失相关假说，非完整根因。

文档描述实际测试设计，不提供未经核实的探针源码。参考 [Apple VideoToolbox](https://developer.apple.com/documentation/videotoolbox)。
