# 协议与接口选型

| 接口或协议 | 典型用途 | 接口合同需记录 |
| --- | --- | --- |
| I²S | 板内 SoC、codec、DSP、功放之间传双声道 PCM | BCLK、WS 和数据的方向，字长和边沿。标准 I²S 在 WS 翻转后隔一位时钟发送下一声道 MSB |
| TDM | 板内一根数据线分时运送多路 PCM | 总槽数、槽宽、有效数据位、FS 宽度和极性、数据偏移和槽映射。对照发送端与接收端手册的具体模式 |
| PDM | 数字麦克风到 MCU、SoC 或音频收发器 | PDM 时钟、采样边沿、抽取滤波和目标 PCM 采样率 |
| I²C / SPI / GPIO | 配置 DSP 或功放，读状态，控制静音、复位和中断 | 控制方、地址或片选、逻辑电平、故障引脚极性及寄存器上电默认值 |
| A²B | 车内远端功放或麦克风等节点的双向同步音频链路 | 代际和器件、拓扑、线束、供电、上下行槽位与链路故障行为 |
| 汽车以太网 AVB / TSN | 基于交换网络在多个 ECU 间传输定时音频 | 车辆网络采用的 profile、802.1AS 时间同步、AVTP（IEEE 1722）封装、流量配置、时钟恢复和丢包策略 |
| CAN / CAN FD | 车辆状态、音频控制事件和诊断 | 信号定义、周期或事件触发、计数器、超时、网关行为和总线负载 |
| UDS / ISO-TP | ECU 诊断服务及其在 CAN 上的传输 | UDS 服务与故障码约定、诊断会话、地址和分段传输配置 |
| Bluetooth A2DP / HFP | 手机媒体流与免提通话两类业务 | Profile 角色、相应音频路径、编解码器协商、媒体与通话切换 |

CAN 上的控制命令通常描述要播放的提示音或要应用的增益，连续样本则由板内串行音频接口或同步音频网络承载。比如 48 kHz、8 通道、24 位的 PCM 有效数据就是 9.216 Mbit/s，尚未计入传输开销。对有严格时序约束的设计，还需算上仲裁、缓冲、时钟漂移以及错误恢复。

## 交接时核对

- 时钟约定应明确谁提供 BCLK 和 FS，是否使用 MCLK，采样边沿、数据对齐和失钟策略各是什么。
- 映射应逐项写清业务音源、业务端口、DSP 通道、传输槽、功放通道和扬声器位置。
- 跨 ECU 链路应有可观测的节点上线、时钟锁定、丢帧或断链状态，同时定义恢复后怎样重新加载路由与增益。
- 诊断应明确 GPIO 故障边沿、寄存器锁存状态与整车 DTC 的对应关系。

需要进一步推导远端功放和麦克风的槽位，可阅读 [A²B 音频网络](12-a2b-network.md)。

关于媒体到通话的业务切换及麦克风回声参考，可继续读 [蓝牙媒体与免提通话](15-bluetooth-voice-aec.md)。

使用交换网络时，见 [AVB/TSN 音频](16-avb-tsn-audio.md) 的定时播放、网络占用和验收示例。

## 资料

- [NXP I²S UM11732](https://www.nxp.com/docs/en/user-manual/UM11732.pdf)
- [NXP I²C UM10204](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [ST AN5027，PDM 数字麦克风](https://www.st.com/resource/en/application_note/an5027-interfacing-pdm-digital-microphones-using-stm32-mcus-and-mpus-stmicroelectronics.pdf)
- [Analog Devices A²B](https://www.analog.com/en/solutions/a2b-automotive-audio-bus.html)
- [Avnu Automotive Ethernet AVB Functional and Interoperability Specification v1.5](https://avnu.org/wp-content/uploads/2014/05/Automotive-Ethernet-AVB-Func-Interop-Spec-v1.5-Public.pdf)
- [CAN in Automation 国际标准化参考](https://www.can-cia.org/cia-groups/international-standardization)
- [Linux 内核 ISO-TP 文档](https://docs.kernel.org/networking/iso15765-2.html)
- [Bluetooth SIG A2DP](https://www.bluetooth.com/specifications/specs/advanced-audio-distribution-profile-1-4/)
- [Bluetooth SIG HFP](https://www.bluetooth.com/specifications/specs/hands-free-profile-1-8/)
