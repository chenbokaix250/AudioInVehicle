# 车载音频技术笔记

面向座舱音频的嵌入式、Android 和系统集成工程师。从一段 PCM 到扬声器，逐步理解整车业务、软件架构、硬件连接和验证方法。

## 阅读路线

| 你想解决的问题 | 阅读路线 |
| --- | --- |
| 第一次接触车载音频 | [01 系统与 PCM 基础](docs/01-architecture.md) → [08 跟着音频样本走一遍](docs/08-linux-audio-bringup.md) → [09 看懂整车音频架构](docs/09-system-design.md) |
| 负责 Linux/BSP 或板级集成 | [02 Linux 音频栈](docs/02-linux.md) → [08 双声道入门与排障](docs/08-linux-audio-bringup.md) → [10 ASoC 与 TDM 集成](docs/10-asoc-board-integration.md) |
| 负责 AAOS 或 MCU 业务 | [09 业务如何映射到硬件](docs/09-system-design.md) → [11 AAOS 多音区](docs/11-aaos-zones-routing.md) 或 [13 MCU 提示音](docs/13-mcu-chime-availability.md) → [07 八通道验证](docs/07-integration.md) |
| 选功放、接口或车载网络 | [05 功放连接](docs/05-amplifiers.md) → [06 协议选型](docs/06-protocols.md) → [12 A²B 网络](docs/12-a2b-network.md) → [14 DSP 与功放增益](docs/14-dsp-amplifier-gain.md) |

## 知识地图

| 领域 | 必须能回答的问题 | 章节 |
| --- | --- | --- |
| 音频基础 | 采样率、有效位宽、容器、槽宽与延迟如何换算？ | [01 系统架构与音频基础](docs/01-architecture.md)、[08 Linux 车载音频入门](docs/08-linux-audio-bringup.md)、[22 时钟漂移与 ASRC](docs/22-audio-clock-drift-asrc.md) |
| 整车系统设计 | 谁决定播放，样本去哪里，什么故障会影响声音可用性？ | [09 系统设计框架](docs/09-system-design.md) |
| AAOS 业务策略 | 媒体、导航、通话与告警如何参与焦点、音区、音量和路由？ | [03 Android Automotive 音频](docs/03-android.md)、[11 AAOS 多音区](docs/11-aaos-zones-routing.md)、[23 Android Audio HAL](docs/23-android-audio-hal-streams.md)、[25 收音机与外部媒体](docs/25-radio-external-media.md) |
| Linux 板级实现 | 声卡、DAI、DMA 和 DAPM 如何关联？如何验证 TDM 多功放？ | [02 Linux 音频](docs/02-linux.md)、[10 ASoC 板级集成](docs/10-asoc-board-integration.md)、[20 PCM DMA 与 XRUN](docs/20-linux-pcm-dma-xrun.md)、[26 Linux 用户态音频](docs/26-linux-userspace-media-pipeline.md) |
| MCU 与运行状态 | 上电、静音、提示音、休眠唤醒和远端 ECU 更新时如何协同？ | [04 MCU 音频与功放控制](docs/04-mcu.md)、[13 MCU 提示音](docs/13-mcu-chime-availability.md)、[21 功放控制与诊断通信](docs/21-amplifier-control-diagnostics.md)、[27 音频电源管理与休眠唤醒](docs/27-audio-power-suspend-resume.md)、[34 远端音频 ECU 更新与恢复](docs/34-remote-audio-ecu-update.md) |
| DSP、传输与功放 | 在哪里混音、分频和限幅？板内总线与跨 ECU 网络各怎样交付样本？ | [05 功放与扬声器连接](docs/05-amplifiers.md)、[06 协议与接口选型](docs/06-protocols.md)、[09 系统设计框架](docs/09-system-design.md)、[12 A²B 音频网络](docs/12-a2b-network.md)、[14 DSP 与功放增益](docs/14-dsp-amplifier-gain.md)、[24 DSP 参数与配置](docs/24-dsp-configuration-lifecycle.md)、[30 功放压降、削波与热降额](docs/30-amplifier-supply-clipping-thermal.md) |
| 车载以太网音频 | 多个 ECU 如何共用时间基准、控制排队并按时播放？ | [16 AVB/TSN 音频](docs/16-avb-tsn-audio.md) |
| 通话与车内扩声 | 蓝牙通话与乘员扩声如何接入麦克风、扬声器和回声参考？ | [15 蓝牙通话与 AEC](docs/15-bluetooth-voice-aec.md)、[18 车内麦克风阵列](docs/18-microphone-array.md)、[33 车内乘员通话与分区扩声](docs/33-in-car-communication.md) |
| 座舱声学 | 扬声器在同一座位怎样叠加？怎样用振动参考和扬声器降低路噪？ | [29 扬声器分频与时延对齐](docs/29-speaker-crossover-time-alignment.md)、[31 主动降噪与路噪控制](docs/31-cabin-road-noise-control.md) |
| 集成与验证 | 从用户听感怎么追到端口、槽位和硬件，怎样测试正常及故障场景？ | [07 八通道参考方案](docs/07-integration.md)、[10 ASoC 板级集成](docs/10-asoc-board-integration.md)、[17 整车启动与故障矩阵](docs/17-audio-startup-fault-matrix.md)、[19 音频台架测量](docs/19-audio-bench-measurement.md)、[28 通道映射与诊断联调](docs/28-audio-channel-mapping.md)、[32 音频自动化回归](docs/32-audio-regression-automation.md) |

每个深入专题从场景、部件职责和信号流讲起，再展开接口参数、可观测证据和验证案例。例子用于讲解，实车集成时应核对 OEM 需求、硬件数据手册、BSP 和系统版本。

## 后续专题

- [x] Linux ASoC 板级移植方法，追踪设备树、DAI link、时钟和 DAPM，案例待实板验证。
- [x] AAOS 音区与音量组案例，将媒体、导航和外部提示音追到各自的输出端口。
- [x] A²B 节点发现、上下行槽位分配、故障恢复与代际差异。
- [x] MCU 提示音延迟预算、与主机交接及独立告警路径，案例待实板验证。
- [x] DSP 信号处理与功放增益结构，覆盖 EQ、分频、削波、热降额和负载诊断，案例待台架验证。
- [x] 蓝牙媒体与通话、车内麦克风及回声消除，案例待台架验证。
- [x] AVB/TSN 音频链路，覆盖时间同步、排队、端点和跨 ECU 验证，案例待台架验证。
- [x] 整车音频启动与故障矩阵，串联 AAOS、MCU、DSP、网络与功放的观测点，案例待实车验证。
- [x] 车内麦克风阵列与语音采集，覆盖通道同步、标定和算法输入，案例待台架验证。
- [x] 音频延迟与音质台架测量，覆盖跨 ECU 同步录波、重复性和结果判读，案例待台架验证。
- [x] 深挖 Linux PCM DMA、XRUN 与缓冲调度，覆盖实时性、缓冲与流恢复，案例待上板验证。
- [x] 车载功放控制与诊断通信，覆盖 I²C、GPIO、故障映射和 UDS，案例待台架验证。
- [x] 音频采样率转换与时钟漂移，覆盖独立时钟域、缓冲水位和 ASRC，实际音频转换待台架验证。
- [x] Android Audio HAL 分层接口与 stream 生命周期，覆盖 AIDL/HIDL 版本及正常、直通和卸载路径，案例待车机验证。
- [x] DSP 参数下发与配置版本，覆盖增益斜坡、配置一致性和故障恢复，案例待产品台架验证。
- [x] 车载收音机、外部媒体源与业务焦点，覆盖调谐器接入及与导航、通话并播，案例待车机验证。
- [x] Linux 音频用户态服务与媒体管线，覆盖 ALSA 插件、PipeWire、GStreamer 与独占硬件端点，命令待 Linux 目标板验证。
- [x] 车载音频电源状态与休眠唤醒，覆盖 DAPM、MCU、时钟和功放静音时序，案例待目标台架验证。
- [x] 车载音频通道映射与诊断联调，建立从业务、DSP、槽位到实物通道的核对方法，案例待目标台架验证。
- [x] 座舱多扬声器的极性、分频与时延对齐，覆盖分频点相加、测量基准和座位间的取舍，案例待实车验证。
- [x] 功放供电压降、削波与热降额的联合验证，覆盖电源与输出波形同步采集及故障区分，案例待目标台架验证。
- [x] 座舱主动降噪与路噪控制，覆盖参考传感器、误差麦克风、低时延路径和异常回退，案例待台架及实车验证。
- [x] 车载音频自动化回归，覆盖测试信号、配置版本、总线与录音数据的统一判定，案例待目标台架验证。
- [x] 车内乘员通话与分区扩声，覆盖麦克风到远座扬声器的反馈环路、时延和增益，案例待台架及实车验证。
- [x] 远端音频 ECU 更新与兼容性恢复，覆盖控制协议、槽位配置和固件版本不一致时的启动行为，案例待目标台架验证。
- [ ] 提示音、媒体与导航的跨层音量仲裁，覆盖 AAOS 音量组、DSP 降音、功放限幅与恢复顺序。
- [ ] 车载 USB 音频与外接端点，覆盖格式协商、时钟、热插拔和音区路由恢复。

## 更新记录

- 2027-01-02 新增远端音频 ECU 更新与兼容性恢复专题，覆盖版本矩阵、服务暂停预算、逐槽验证和中断恢复。
- 2027-01-01 新增车内乘员通话与分区扩声专题，覆盖播放参考、闭环增益、耳位时延和并播回退。
- 2026-12-31 新增车载音频自动化回归专题，覆盖统一采集时基、首声边界判定、丢播与恢复测试。
- 2026-12-30 新增座舱主动降噪与路噪控制专题，覆盖前馈控制、次级路径、时延预算和异常退出。
- 2026-12-29 新增功放压降、削波与热降额专题，覆盖 BTL 功率余量、器件保护边界与台架变量隔离。
- 2026-12-28 新增座舱扬声器分频与时延对齐专题，覆盖声压矢量相加、延时取整和多测点验证。
- 2026-12-27 新增车载音频通道映射与诊断联调专题，覆盖八槽映射、功放通道重排、逐级打点和故障位置核对。
- 2026-12-26 新增车载音频休眠唤醒专题，覆盖 AAOS、Linux DAPM、MCU 与功放时序及首声预算。
- 2026-12-24 新增 Linux 用户态音频服务与媒体管线专题，覆盖 ALSA 插件、GStreamer 格式协商与 PipeWire 图调度。
- 2026-12-23 新增车载收音机与外部媒体源专题，覆盖调谐、HwAudioSource、音频 patch 及焦点切换。
- 2026-12-22 新增 DSP 参数与配置生命周期专题，包含 Safeload、配置一致性、平滑增益与恢复。
- 2026-12-21 新增 Android Audio HAL 专题，涵盖 AIDL/HIDL、端口和流生命周期以及输出线程。
- 2026-12-20 新增音频采样率转换与时钟漂移专题，用独立时钟和缓冲水位模拟分析 ASRC。
- 2026-12-19 新增车载功放控制与诊断通信专题，覆盖寄存器解码、事件确认与 UDS 查询。
- 2026-12-18 新增 Linux PCM DMA 专题，覆盖环形缓冲指针、周期通知、XRUN 和流恢复。
- 2026-12-17 新增车载音频台架测量专题，包含回环与单向延迟、合成信号相关分析、THD+N 及复测记录。
- 2026-12-16 新增车内麦克风阵列专题，覆盖 PDM 抽取、通道同步、阵列时延和标定。
- 2026-12-16 新增整车音频启动与故障矩阵，覆盖冷启动、跨 ECU 录波、断链与恢复验收。
- 2026-12-15 新增车载以太网 AVB/TSN 音频专题，覆盖共同时间、呈现时间、队列及带宽计算。
- 2026-12-14 新增蓝牙媒体与免提通话专题，包含来电切换、麦克风采集和回声消除。
- 2026-12-11 新增 DSP 与功放专题，涵盖并播余量、限幅、差分测量及负载诊断。
- 2026-12-10 新增 MCU 提示音专题，涵盖独立链路、首声延迟、主机恢复与台架验收。
- 2026-12-09 新增 A²B 音频网络专题，包含双向槽位、节点发现、断链恢复及跨代选型。
- 2026-12-08 新增 AAOS 多音区专题，贯通音频用途、焦点、音量组、输出地址与 DSP 验证。
- 2026-12-07 新增阅读路线和知识地图，补充整车系统设计框架与 ASoC 板级集成。
- 2026-12-07 补充 Linux 车载音频入门教程，包含时钟演算、双声道测试和台架排查。
- 2026-12-07 建立知识目录并发布七篇基础笔记。
