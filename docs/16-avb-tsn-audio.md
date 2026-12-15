# 汽车以太网音频：AVB/TSN、共同时间与定时播放

假设座舱主机把同一条音频流送给两个远端功放，数据经过车载交换机。两个功放接收包的时刻可以不同，但对应的样本仍需要在约定时刻送到各自的输出。要做到这一点，需要同时约定音频封装、共同时间、交换机的队列行为和接收端的播放缓冲。

本文以采用 IEEE 1722 AVTP 的二层 AAF PCM 流为例。阅读汽车 profile 时，以 Avnu Automotive Ethernet AVB 公开 v1.5 的时间参数为示例，并列出 v1.6 的资料入口。项目采用的标准版本、车厂 profile、流类别和设备支持须逐项确认。文中带宽与时序是教学计算，尚未在车载交换机和功放上实测。 [IEEE 1722 标准入口](https://standards.ieee.org/ieee/1722/11685/) · [Avnu Automotive AVB v1.5](https://avnu.org/wp-content/uploads/2014/05/Automotive-Ethernet-AVB-Func-Interop-Spec-v1.5-Public.pdf) · [Avnu Automotive AVB v1.6](https://avnu.org/resource/automotive-ethernet-avb-functional-and-interoperability-specification-revision-1-6/)

## 1. 每层解决一个不同的问题

| 技术 | 在音频链路中的职责 | 调试时先核对 |
| --- | --- | --- |
| IEEE 802.1AS / gPTP | 在时钟域内分发共同时间基准 | grandmaster、域、端口同步状态、路径时延和时钟偏差 |
| IEEE 1722 / AVTP | 封装时间敏感媒体。AAF 是可用于 PCM 的媒体格式 | Stream ID、序号、格式、采样率、每帧通道数，以及呈现时间与有效标记 |
| IEEE 802.1Q 相关机制 | 分类与管理队列。CBS（源于 802.1Qav）用信用整形。计划流量门控（源于 802.1Qbv）按调度控制队列的发送机会 | VLAN、PCP、逐跳队列映射、整形或门控配置、丢包和配置生效范围 |
| 选定的汽车 profile | 约定端点、交换机、时钟、流配置与互操作规则 | 静态配置或项目规定的预留方式、启动时间、允许拓扑和验收边界 |

AVB 相关机制属于 TSN 标准体系的一部分。实际网络选择哪些机制，要看项目 profile。VLAN 优先级标签只是分类依据之一。确定性送达仍依赖端到端配置、带宽预算和对竞争流量的约束。 [IEEE 802.1 TSN 工作组](https://1.ieee802.org/tsn/) · [IEEE 802.1AS](https://standards.ieee.org/ieee/802.1AS/11284/)

```mermaid
flowchart LR
    PCM["座舱主机 PCM"] --> Talker["Talker：组包、填写呈现时间"]
    Talker -->|"AVTP / AAF"| Bridge["时间感知交换机：分类和排队"]
    Bridge --> L1["前舱 Listener：解包、缓冲"]
    Bridge --> L2["后舱 Listener：解包、缓冲"]
    L1 -->|"本地 TDM"| A1["前舱功放和扬声器"]
    L2 -->|"本地 TDM"| A2["后舱功放和扬声器"]
    GM["gPTP 时间基准"] -.-> Talker
    GM -.-> Bridge
    GM -.-> L1
    GM -.-> L2
```

图中前后舱 Listener 可以接收同一条多播流。各端点如何选择本地声道，以及扬声器的电声延迟是否需要补偿，是另外一层的设计。这里的呈现点由流和端点实现定义，以实际测点验收。

## 2. 区分收到包、呈现样本和持续采样

Talker 为媒体标注呈现时间，Listener 以同步的时间判断何时交付对应样本。到得早的包可以暂存，到得太晚的包要按接收端策略处理。例如约定某包的呈现时刻为 `t0 + 2.0 ms`，其中 `t0` 是本例选定的发端观察时刻。若前舱在 `t0 + 0.7 ms` 收到，后舱在 `t0 + 1.4 ms` 收到，二者分别有 **1.3 ms** 和 **0.6 ms** 的剩余时间，用于校验、解包和安排输出。在 `t0 + 2.2 ms` 才到的包，已比目标晚 **0.2 ms**。项目需定义补静音、隐藏丢失或重新缓冲等处理，并记录迟到包与丢失序号。

用共同时间可以对齐某一时刻的输出。持续播放还需要处理媒体时钟。如果接收端本地 I²S/TDM 的采样速率长期快于或慢于来流，接收缓冲仍会逐步见底或积满。实现可选可调媒体时钟、显式媒体时钟参考或异步采样率转换，按既定 profile 和器件能力确认。对齐一次呈现时间、网络传输抖动与长期采样频偏，分别用输出时间差、包到达裕量和缓冲水位趋势来验证。 [Avnu Automotive AVB v1.5，第 6、8 节](https://avnu.org/wp-content/uploads/2014/05/Automotive-Ethernet-AVB-Func-Interop-Spec-v1.5-Public.pdf) · [NXP GenAVB/TSN 实现与媒体时钟](https://github.com/NXP/GenAVB_TSN/releases)

## 3. 手算一条八声道流

假设 48 kHz、8 声道、16 位交错 PCM，每包 6 个 PCM 帧，即每声道有 6 个样本。每 125 μs 发一包，因此每秒 8,000 包。以下按单 VLAN 标签的二层 AAF 流估算一个端口的线速占用。

| 项目 | 算式 | 结果 |
| --- | --- | --- |
| 音频载荷 | 6 帧 × 8 声道 × 2 字节 | 96 字节/包 |
| 有效 PCM 速率 | 48,000 × 8 × 16 | 6.144 Mbit/s |
| 头部和线速开销 | 24 字节 AVTP AAF 头 + 18 字节带单 VLAN 的以太网头 + 4 字节 FCS + 8 字节前导码/SFD + 12 字节帧间隙 | 每包等效 66 字节 |
| 链路占用 | (96 + 66) × 8 × 8,000 | 10.368 Mbit/s |

这个值按持续发送估算，不含其他音频流、gPTP 和控制流量，也未加入链路设计余量。多播经过交换机复制后，每个需要该流的出口都要核算占用。这里的 125 μs 和 2.0 ms 都属于示例假设。具体包间隔和呈现偏移须对照项目 profile、拓扑、队列配置及端点能力。 [ALSA AAF 插件说明](https://github.com/alsa-project/alsa-plugins/blob/master/doc/aaf.txt) · [Avnu libavtp AAF 头部定义](https://github.com/Avnu/libavtp/blob/master/include/avtp_aaf.h)

## 4. 先从 Linux 端点和交换机同时取证

Linux 端点把网卡 PTP 硬件时钟（PHC）、应用用于排程的时间和声卡实际采样时钟分别列出。可以用 `ethtool -T eth0` 检查示例网口的时间戳与 PHC 能力。接口改用台架的实际名称。用符合项目 profile 的 `ptp4l` 配置收集同步状态和时钟偏差。若应用使用系统时间排程，还要查 PHC 与应用时基的映射或同步关系。已有 gPTP 日志后仍需查 Talker 的实际包和 Listener 的本地音频时钟。 [Linux PHC 接口](https://www.kernel.org/doc/html/latest/driver-api/ptp.html) · [linuxptp gPTP 示例](https://www.linuxptp.org/documentation/configs/gptp/) · [linuxptp phc2sys](https://www.linuxptp.org/documentation/phc2sys/)

| 场景 | 同步收集的证据 | 能定位什么 |
| --- | --- | --- |
| 上电后无声 | 物理链路、gPTP 锁定、首个有效 AVTP 包、Listener 路由和功放使能 | 区分各就绪阶段，定位首个未就绪环节 |
| 有背景网络负载时断音 | 每跳出口队列、丢包与迟到计数、包序号、接收缓存水位 | 区分队列拥塞、错误配置、已收但来不及播放 |
| 两个 Listener 相差越来越多 | 共同时间偏差、各自输出采样时钟、缓冲水位和同步录波 | 判断是 gPTP 未稳、媒体时钟偏差还是固定的输出链路延迟 |
| 时钟源变化或端点重启 | 同步失效与恢复时间、时间戳有效性、重新缓冲过程和实际发声 | 验证项目要求的静音、恢复时间与输出连续性 |

故障报告应附拓扑、软件版本、流配置、背景负载和各测量点的时间基准。逐一记录链路就绪、时间同步、媒体就绪和扬声器首声。这样即使链路已通，也能判断声音为什么还没到。

## 5. 与 A²B 的比较维度

A²B 章节讨论沿菊链分配上、下行音频槽，以及远端节点发现和断链后的影响。这里的以太网方案通过交换机分发带时间信息的媒体帧，评审重点转到交换拓扑、时间域、队列、监听端缓冲与媒体时钟。两者都要定义音频到达物理扬声器的路径、冷启动时间和故障恢复证据。 [A²B 音频网络](12-a2b-network.md) · [系统设计框架](09-system-design.md)
