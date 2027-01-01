# GPU 性能验收：计算、渲染、PCIe 传输与显示

## Geekbench Metal 双次对照

同一 RX6650XT、macOS 26.7.5、iMac19,1、6 vCPU、16 GiB、Geekbench 6.7.1 macOS AVX2、2560×1440 HiDPI（5K framebuffer）。A=传统 PCI/物理 Gen4 ×1；B=原生 PCIe + ACPI bridge hotplug off/物理 Gen4 ×8。

| 项目 | A1 | A2 | B1 | B2 | 均值改善 |
|---|---:|---:|---:|---:|---:|
| Metal 总分 | 101631 | 105983 | 131992 | 132433 | 27.36% |
| Background Blur | 39402 | 39393 | 56642 | 56025 | 42.99% |
| Face Detection | 62178 | 64489 | 74527 | 74774 | 17.87% |
| Horizon Detection | 67547 | 81208 | 128452 | 127851 | 72.30% |
| Edge Detection | 156001 | 156124 | 162459 | 162041 | 3.96% |
| Gaussian Blur | 56622 | 61069 | 128955 | 124590 | 115.43% |
| Feature Matching | 37610 | 37568 | 38270 | 38788 | 2.50% |
| Stereo Matching | 514518 | 534759 | 535326 | 549990 | 3.43% |
| Particle Physics | 402383 | 402836 | 395845 | 410188 | 0.10% |

所有改善按两次成绩算术均值计算。

公开记录：[A1](https://browser.geekbench.com/v6/compute/7034362)、[B1](https://browser.geekbench.com/v6/compute/7034467)、[B2](https://browser.geekbench.com/v6/compute/7034471)。A2 为本地报告。每组仅两次，不是统计显著性检验；选择性增益与传输瓶颈解除一致，不证明每个子项都由 PCIe 单独决定，也不是裸机性能的严格证明。

## 实际 Metal 数据传输

macOS Command Line Tools 26.6、SDK 26.5、Apple clang 21。测试使用独立非 unified-memory MTLDevice；256 MiB 随机数据，Shared 与 Private MTLBuffer，MTLBlitCommandEncoder copy，commit/wait，核验 command 状态；3 次预热、7 次样本，端到端与 GPU timestamp 两类中位数。每方向测试后全缓冲 memcmp 验证（并非每个样本均比对）。

| 方向 | commit + wait GB/s | GPU-time GB/s | 完整性 |
|---|---:|---:|---|
| Shared → Private | 13.14 | 13.21 | PASS |
| Private → Shared | 14.24 | 14.32 | PASS |
| Private → Private | 114.44 | 118.50 | PASS |

Gen4 ×8 单向编码后理论有效速率约 15.75 GB/s，×1 约 1.97 GB/s。前两项实际吞吐显著超过 ×1 上限，与物理链路 ×8 一致。D2D 是有效复制字节速率，不是实际显存控制器计数；读写总流量不能直接等同标称显存带宽。

## 3D 渲染

GravityMark 1.89，指定 Metal、Render Default（Rasterization）、AA Off、1920×1080、100000 asteroids（不是默认200000）、单 GPU。用户提供两轮最终画面结果 25136/150.5 FPS、25165/150.7 FPS，平均 25150.5/150.6 FPS；未独立读取完整设置和 frame time 报告。[相近 RX 6600 XT 公开参考](https://gravitymark.tellusim.com/report/?id=7853b777953b4fd3268aee1706c18cc1a453d7a3) 为 23373/139.9 FPS，跨型号与 OS 不作为严格裸机对照。

## 显示、遥测和稳定性

- 当前 2560×1440 UI、5120×2880 framebuffer、60Hz，ARGB2101010；CoreGraphics 枚举 3840×2160 60Hz 与多种 HiDPI。framebuffer ≠ DP 线缆实际信号；30-bit framebuffer ≠ 已验证端到端 10-bit 输出。
- 两轮连续 GravityMark 中 IOAccelerator 报 1944MHz 核心、2182MHz 显存、72–95% device utilization、51°C、GPU Activity 59%，Total Power 35W，vramEvictionWaitTime=0。部分字段不变或重复，35W 不能当作已验证整卡功率。
- 结束后 PEG 和 GPU upstream 均 16GT/s ×8，独立 trace 未见 GPU root link event/AER。未进行数小时极限负载；未测更高刷新率、多屏或 HDR。

macOS 检查：

```bash
system_profiler SPDisplaysDataType
kmutil showloaded | grep -Ei 'AMDRadeon|IOAccelerator'
ioreg -r -c IOAccelerator -d 1 -w0
```

IORegistry PerformanceStatistics 的字段可能有缓存或不可信，结合 benchmark、真实 PCIe 链路，不凭单一读数下结论。

参考：[Apple Metal storage modes](https://developer.apple.com/documentation/metal/choosing-a-resource-storage-mode-for-intel-and-amd-gpus)、[GravityMark](https://gravitymark.tellusim.com/)、[AMD RX 6650 XT](https://www.amd.com/en/products/graphics/desktops/radeon/6000-series/amd-radeon-rx-6650-xt.html)。原生探针的源码和原始结果保存于测试 VM，本仓库当前发布方法和成绩，未冒充已公开源码。
