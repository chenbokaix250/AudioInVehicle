# 车载音频技术笔记

面向首次接触座舱音频的嵌入式、Android 和系统集成工程师，从一段 PCM 如何到达扬声器开始，逐步梳理业务路由、时钟、功放管理和台架验证。

| 章节 | 解决的问题 |
| --- | --- |
| [01 系统架构与音频基础](docs/01-architecture.md) | PCM、采样、缓冲、音频链路、媒体与告警如何协同 |
| [02 Linux 音频](docs/02-linux.md) | ALSA、ASoC、用户态媒体管线与板级调试 |
| [03 Android Automotive 音频](docs/03-android.md) | CarAudioService、焦点、音区、音量组、两类 HAL |
| [04 MCU 音频与功放控制](docs/04-mcu.md) | SAI、DMA、提示音、启停状态机、故障恢复 |
| [05 功放与扬声器连接](docs/05-amplifiers.md) | 共享 TDM、A²B 菊链、模拟级联、BTL/PBTL |
| [06 协议与接口选型](docs/06-protocols.md) | I²S、TDM、PDM、A²B、以太网 AVB/TSN、CAN、UDS、蓝牙 |
| [07 八通道参考方案与台架排障](docs/07-integration.md) | 从业务、逻辑端口和 TDM 槽追到扬声器，并定义可观测的验收项 |
| [08 Linux 车载音频入门](docs/08-linux-audio-bringup.md) | 用可复现的播放和录音练习，把 ALSA、ASoC、时钟、设备树和功放排障串起来 |

文档以公开资料为依据。示例中的通道编号、优先级和参数用于讲解，实车集成时应核对 OEM 需求、硬件数据手册、BSP 和系统版本。

第一次接触 Linux 音频驱动可以直接从 [08 入门教程](docs/08-linux-audio-bringup.md) 开始。

## 后续专题

- [ ] Linux ASoC 板卡移植案例，追踪设备树、DAI link、时钟和 DAPM。
- [ ] AAOS 音区与音量组案例，将媒体、导航和外部提示音追到各自的输出端口。
- [ ] A²B 节点发现、上下行槽位分配、故障恢复与代际差异。
- [ ] MCU 提示音延迟预算、与主机交接及独立告警路径验证。
- [ ] 功放增益结构、削波、热降额、负载诊断与台架测量。
- [ ] 蓝牙媒体与通话、车内麦克风及回声消除、AVB/TSN 音频链路。

## 更新记录

- 2026-12-07 补充 Linux 车载音频入门教程，包含时钟演算、双声道测试和台架排查。
- 2026-12-07 建立知识目录并发布七篇基础笔记。
