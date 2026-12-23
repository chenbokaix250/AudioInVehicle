# 车载收音机与外部媒体源：调谐、音频路由与焦点

驾驶员在蓝牙音乐播放期间选择 FM 收音机。车辆需要调到指定电台、将正确的节目音频接入当前音区，并按照媒体策略协调蓝牙音乐。随后导航提示或电话进入时，收音机还需参加相应的焦点与音量控制。这个过程可以同时发生在广播接收器、Android 系统服务及独立的音频 DSP 上。

本文参考 AOSP Broadcast Radio HAL 的 HIDL 2.0 与 AIDL 说明、AAOS 外部输入设备接入文档。硬件以 NXP TEF668X 家族公开资料为阅读实例。实际广播制式、区域频段、音频输出接口、硬件接线以及回调行为以目标产品的版本和配置为准。文中频率、数据格式与时序是教学案例。

## 1. 两条路径如何协同

```mermaid
flowchart LR
    App["Radio App：选台、媒体控制与焦点"] --> BRS["RadioManager / Broadcast Radio Service"]
    BRS --> RH["Broadcast Radio HAL"]
    RH -->|"调谐、查询状态"| Tuner["广播调谐与解调"]
    Tuner -.->|"节目、质量等信息"| RH
    Ant["天线与 RF 输入"] --> Tuner
    Tuner -->|"数字 PCM 或模拟音频"| In["本地输入端口或 DSP"]
    App -.->|"播放控制、设备与音区"| Policy["AAOS / Audio Policy"]
    Policy -.-> In
    In --> DSP["音频混音、增益与路由"]
    DSP --> Amp["功放与扬声器"]
```

Broadcast Radio HAL 主要管理调谐器的控制与节目状态。音频样本由实际硬件接口传给 Core Audio HAL 或外部 DSP。NXP TEF668X 的公开资料包含 AM/FM 接收、解调、立体声处理、RDS 以及数字和模拟音频输出。接收质量也可能影响调谐器内部音频处理，因此即使目标 audio route 正确，弱信号、天线或调谐器内部静音仍会影响实际输出。 [AOSP Radio Overview](https://source.android.com/docs/automotive/radio) · [NXP TEF668X 产品资料](https://www.nxp.com/docs/en/brochure/75017468.pdf)

## 2. Broadcast Radio HAL 如何选台

| 接口 | 作用 | 调试时记录 |
| --- | --- | --- |
| RadioManager / RadioTuner | 系统应用使用的调谐入口和回调 | 模块、会话、目标节目以及用户最新选择 |
| Broadcast Radio Service | 协调多个客户端与实际 HAL 实例 | 连接的 HAL、会话及转发的节目状态 |
| Broadcast Radio HAL | 执行 tune、step、seek/scan 等控制 | 支持的节目类型、请求结果、异步完成或失败 |
| ProgramSelector / ProgramInfo | 描述选台标识及当前节目相关信息 | 主标识、辅助标识、实际调谐结果和元数据 |

HAL 的 HIDL 2.0 方案通过 tuner session 接收相应控制，AIDL 方案由 HAL 实例提供调谐与 callback 管理。框架侧仍可对应用提供 tuner 会话抽象。AOSP 文档还说明在支持两种接口的 Broadcast Radio Service 中，发现 AIDL 服务时会优先使用 AIDL。因此做版本迁移或集成时，应检查产品实际使用的服务与接口类型。

选台可能需要异步完成。比如请求 `tune()` 已被接受，随后仍要等待 `onCurrentProgramInfoChanged()` 或 `onTuneFailed()` 等结果。快速切台时，应按最新用户意图和当前会话核对回调，避免将先前请求的结果错误显示或用于打开音频。 [AOSP Broadcast Radio HAL](https://source.android.com/docs/automotive/radio/broadcast-radio-hal) · [AOSP Radio Overview](https://source.android.com/docs/automotive/radio)

### 用一个 FM 频率理解节目标识

假设用户指定 99.5 MHz 的模拟 FM 电台。对于 AIDL ProgramSelector 的 `AMFM_FREQUENCY_KHZ` 标识，换算值为 **99,500 kHz**。频段、步进和区域设置按当地产品配置判断。带 RDS 或 DAB 的节目还可能使用服务标识、辅助频率等信息。一个节目可能由多个物理频道承载，日志应区分节目身份与硬件当前调谐的频道。 [AOSP ProgramSelector.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/broadcastradio/aidl/android/hardware/broadcastradio/ProgramSelector.aidl) · [AOSP Android 15 ProgramInfo.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/tags/android-platform-15.0.0_r9/broadcastradio/aidl/android/hardware/broadcastradio/ProgramInfo.aidl)

## 3. 调谐器的音频怎样进入 Android

以数字输入为例，假设调谐器输出 48 kHz、16 位双声道 PCM，板内 I²S 使用每声道 32 位槽。有效样本速率为 **1.536 Mbit/s**，连续 BCLK 为 **3.072 MHz**。节目调谐的 RF 频率和该 PCM 接口速率分别属于广播接收与音频传输环节。实际调谐器的接口配置、时钟方向与支持格式按器件核对。

| 方案 | 样本路径 | 需要联动的控制 |
| --- | --- | --- |
| HwAudioSource | 系统应用通过音频源设备建立通向 Android 混音路径的连接 | usage 映射、焦点、媒体状态和设备路由 |
| 设备到设备的硬件音频 patch | 调谐器直接接入后端设备或 DSP 混音器 | 确认应用代表外部源参与焦点，后端能执行暂停、静音和降音 |
| 先采集再播放 | 将音源抓取为 PCM，经应用或服务送入播放路径 | 样本缓冲、输入权限、采样率转换以及双侧状态和延迟 |

AOSP 的 AAOS 外部输入文档介绍了系统应用的 `HwAudioSource`，通过指定音频源设备和 AudioAttributes 参加 Android 音频路由。对硬件 patch，后端混音与增益需要额外实现业务所需的控制。项目还要根据 Core Audio HAL 的版本核对端口、格式与 patch 接口。若调谐器使用独立采样时钟，需检查源数据进入混音域时的速率匹配。 [AOSP Connect an input device in AAOS](https://source.android.com/docs/automotive/audio/optional-player) · [Android Audio HAL](23-android-audio-hal-streams.md) · [时钟漂移与 ASRC](22-audio-clock-drift-asrc.md)

## 4. 从蓝牙音乐切换到收音机

以收音机应用作为媒体源的代表，在主音区请求媒体焦点，并根据实际焦点结果和最新播放意图打开或停止音源。调谐就绪、audio route 就绪和实际发声需要分别观测。若导航与收音机可以并播，要确保衰减发生在正确的媒体路径上。如果电话需要排他地占用相应音区，收音机应用及后端按产品策略执行暂停或静音。

| 场景 | 本例的体验目标 | 采集点 |
| --- | --- | --- |
| 从蓝牙音乐选择 FM | 停止原媒体的发声，收音机接入当前音区 | 媒体源身份、焦点结果、音频 patch、实际扬声器 |
| 播放 FM 时快速切台 | 最后选择的节目成为当前音源 | 调谐请求和回调时序、实际节目及静音恢复 |
| FM 播放中插入主驾导航 | 导航在目标声道发声，FM 根据策略降音 | 音区、输出地址、DSP 分路增益与录波 |
| 通话开始与结束 | 按通话焦点策略暂停或静音收音机，结束后根据当前意图恢复 | 通话状态、焦点、选台状态、DSP 实际输入 |
| 乘员切换其他媒体或关闭收音机 | 停止对应源并清理其播放状态 | 活动媒体源、patch、焦点释放与残留声音 |

AAOS 对焦点的交互可能是排他、拒绝或并存，具体行为受当前场景与 OEM 策略影响。物理 DSP 若直接混入调谐器音频，也应有办法落实应用焦点变化。 [AOSP 外部音源](https://source.android.com/docs/automotive/audio) · [AOSP Audio Focus](https://source.android.com/docs/automotive/audio/audio-focus) · [AAOS 多音区](11-aaos-zones-routing.md)

## 5. 分开测调谐时间和可听首声

假设一次选台触发后，调谐器报告目标节目需要 80 ms，音频路由配置需要 45 ms，二者从触发时并行进行。两者都就绪后，功放与静音斜坡到目标声学阈值再需 20 ms。该教学模型的预计首声为 `max(80, 45) + 20 = 100 ms`。实际顺序与依赖应通过统一时间戳测量。

| 时间或状态 | 本案例记录点 |
| --- | --- |
| 应用收到选台操作 | 用户事件，计时起点 |
| 调谐请求成功返回 | HAL 接受控制的时间 |
| 当前节目回调或调谐失败 | 目标识别与结果时间 |
| 音频源与路由可用 | patch 状态、输入 PCM 及对应 DSP 节点 |
| 实际首声 | 约定位置的扬声器录波与声学阈值 |

若界面显示正确台名而声音不存在，优先看调谐器音频输出、实际端口与静音状态，再对照策略和功放。弱信号、调谐失败、服务重启时，记录状态变化和恢复后的实际音源，避免仅凭某一条节目回调判定成功。以上计算已复算，尚未使用真实射频信号源或车机完成测试。

关联阅读：[AAOS 多音区](11-aaos-zones-routing.md) · [车载蓝牙媒体与通话](15-bluetooth-voice-aec.md) · [音频台架测量](19-audio-bench-measurement.md)。
