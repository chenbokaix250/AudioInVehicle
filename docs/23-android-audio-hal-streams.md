# Android Audio HAL 深挖：AIDL 接口、输出流与车载路由

假设主驾导航已经获得 AAOS 音频焦点，但扬声器仍然无声。接下来要判断 Audio Policy Manager 是否选中了导航设备、AudioFlinger 是否建立了输出流、HAL 是否接收到并交付样本，以及 DSP 或功放是否让目标扬声器发声。

本文采用 Android 14 起的 Core Audio AIDL 架构，并结合 AOSP 当前公开的接口描述与 Android 13 的 AudioFlinger 源码说明版本边界。各接口的版本、支持的 flags 及实现以目标系统镜像与 BSP 为准。示例地址、缓冲与数据量是教学推导。

## 1. 从业务到 HAL 的分层

```mermaid
flowchart LR
  App["应用 AudioTrack / MediaPlayer"] --> AF["AudioFlinger：输出线程"]
  Car["CarAudioService：音区、焦点与音量组"] --> APM["Audio Policy Manager：设备与路由"]
  APM -.->|"选择输出和路由"| AF
  AF -->|"Core Audio HAL"| HAL["Vendor HAL：端点与 stream"]
  HAL -->|"PCM 或卸载数据"| Driver["ALSA、DSP 或网络端点"]
  Driver --> Spk["DSP / 功放 / 扬声器"]
  Car -.->|"AudioControl HAL：车载控制"| Driver
```

| 层或接口 | 工程职责 |
| --- | --- |
| CarAudioService | 维护车载音区、业务焦点和音量策略 |
| Audio Policy Manager | 根据设备与格式能力、音轨用途及策略确定输出和连接 |
| AudioFlinger | 创建输出线程，按选择的路径处理不同音轨和数据交付 |
| Core Audio HAL | 根据请求配置音频端口、连接和实际流，并向硬件交付数据 |
| Effects HAL | 提供受支持的效果接口，如音频预处理与其他效果 |
| AudioControl HAL | 处理车载控制，例如设备降音、静音、外部音源焦点与增益变更 |

Core Audio HAL 和 AudioControl HAL 是不同接口。AudioControl HAL 从 Android 9 起提供车载控制能力，功能逐代扩展。导航获得焦点的控制结果需要与 Core Audio HAL 的实际路由和数据流分别验证。 [AOSP Audio HAL](https://source.android.com/docs/core/audio/implement) · [AOSP AudioControl HAL](https://source.android.com/docs/automotive/audio/audio-control-hal)

## 2. HIDL 与 AIDL 的接口迁移

AOSP 在 Android 14 起以 Stable AIDL 定义 Audio HAL，新功能的 HAL API 通过 AIDL 提供。在旧版或升级产品中，仍需确认实际运行的 HAL 类型。AIDL 实现将核心音频策略硬件配置提供给框架，Vendor 内部仍可能继续读取旧的 XML 作为配置来源。

| HIDL 方案常见入口 | AIDL 方案对应入口 | 验证内容 |
| --- | --- | --- |
| `IDevicesFactory`、`IDevice` | `IModule` 注册及服务查询 | 实际 HAL 模块以及声明的接口版本 |
| 设备和 mix port、routes 的 XML 描述 | `IModule.getAudioPorts()`、`getAudioRoutes()` | 逻辑端口、可用格式与连接 |
| 创建或更新 Audio Patch | `IModule.setAudioPortConfig()`、`setAudioPatch()` | 端口配置和连接是否生效 |
| 打开流和准备读写 | `IModule.openOutputStream()`、`openInputStream()` | 打开返回的流对象、缓冲与描述符 |
| 播放位置、延迟与缓冲属性 | `StreamDescriptor.Reply`、缓冲字段及相关查询 | 时间戳、数据交付进度和实际格式 |

对于前文的 `bus_nav`，AAOS 音区配置应与 Core Audio HAL 向框架公布的设备地址对应。HIDL 方案通常检查 `audio_policy_configuration.xml` 中的端口，AIDL 方案还要验证服务暴露的 port、route 和 config。这一步只解决逻辑端点的匹配，后续仍要追到实际 DSP 端口与物理通道。 [AOSP AIDL Audio HAL](https://source.android.com/docs/core/audio/aidl-implement) · [AIDL/HIDL 接口对照](https://source.android.com/docs/core/audio/aidl-hidl-comp)

## 3. 一条 AIDL 输出流怎样运转

以下以普通、同步、非 MMAP 输出为例。框架对端口进行配置，并按实际连接需要设置 patch。打开输出流后，`IModule` 返回 `IStreamOut` 与 `StreamDescriptor`。流的数据和部分控制通过共享的 fast message queue（FMQ）交互。

```mermaid
sequenceDiagram
  participant AF as AudioFlinger HAL 客户端
  participant S as Vendor HAL 流工作线程
  participant H as PCM / DSP 端点
  AF->>S: openOutputStream 后建立流
  AF->>S: start 及后续 burst
  Note over AF,S: 普通输出通过 audio FMQ 提交数据
  S->>H: 交付实际可接受的样本
  S-->>AF: reply，报告已消费字节及状态
  AF->>S: drain 或按适用状态机停止
  AF->>S: close 并释放流资源
```

实际允许的命令和转换需看相应接口版本的状态机。打开后的初始状态为 STANDBY。启动、读写后会经过 IDLE、ACTIVE 等状态，暂停和排空也有对应状态，硬件异步传输还涉及 TRANSFERRING 与回调。MMAP No IRQ 使用共享缓冲，与普通输出的 FMQ 数据交换机制有区别。关闭流通过 `IStreamCommon.close()` 完成，并且要处理资源、回调和客户端状态的一致性。

假设 HAL 为某条 PCM 流返回 `frameSizeBytes = 4` 和 `bufferSizeFrames = 960`，流格式为 48 kHz 双声道 16 位 PCM。缓冲描述大小为 3840 字节，对应 20 ms 的样本容量。一轮 burst 提交 480 帧，也就是 1920 字节。若 HAL 返回已消费 1440 字节，则本轮实际消费 360 帧，剩余 120 帧由客户端按接口规定在后续传输中重新提交。本轮字节消费情况、XRUN 字段与播放时刻是不同观测数据。报告时还应核对状态、位置时间戳及下游实际输出。

普通 audio FMQ 是针对单次 burst 的临时搬运区。HAL 要取出本次队列数据，并通过 reply 报告实际消费量。缓冲描述容量不等于扬声器的端到端延迟，DSP、DMA、串行链路与功放仍可能有各自的排队和处理耗时。 [AOSP StreamDescriptor.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/audio/aidl/android/hardware/audio/core/StreamDescriptor.aidl) · [IModule.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/audio/aidl/android/hardware/audio/core/IModule.aidl) · [IStreamCommon.aidl](https://android.googlesource.com/platform/hardware/interfaces/+/refs/heads/main/audio/aidl/android/hardware/audio/core/IStreamCommon.aidl)

## 4. 普通混音、Direct 和 Offload 的区别

| 路径 | 典型用途 | 座舱集成时重点 |
| --- | --- | --- |
| MixerThread | 常见 PCM 音轨，通过软件混音后交给 HAL | 混音格式、音量变化与应用的并播 |
| DirectOutputThread | 需要直接输出能力或特殊格式的流 | HAL 接受的格式与设备能力、资源冲突及业务优先级 |
| OffloadThread | 将可支持的压缩流交给后端解码处理 | 支持的格式、异步写入和排空、暂停与业务降音的实现 |
| MMAP No IRQ | 支持该路径的低延迟场景 | 共享缓冲、硬件位置与应用、权限和端点能力 |

Android 13 的 AudioFlinger 输出创建逻辑展示了上述部分线程如何根据输出 flags 与格式选择。Direct 可以传送 PCM，压缩 Offload 则需要后端相应的解码能力。业务是否能独立调节导航和媒体，取决于这些流在何处混音，以及后端支持的控制接口。因此验收除检查是否成功打开某种线程之外，还要覆盖导航、通话与多音区下的并播、暂停和恢复。 [AOSP Android 13 AudioFlinger.cpp](https://android.googlesource.com/platform/frameworks/av/+/refs/heads/android13-release/services/audioflinger/AudioFlinger.cpp) · [AAOS 多音区](11-aaos-zones-routing.md)

## 5. 调试时从 HAL 一直追到物理声音

在授权的 AAOS 调试板上先取以下状态。具体构建支持的 dump 字段和权限可能不同。

```bash
adb shell dumpsys car_service
adb shell dumpsys media.audio_policy
adb shell dumpsys media.audio_flinger
```

| 症状 | 先对照 | 后续实测 |
| --- | --- | --- |
| 有焦点但导航无声 | 音区、设备地址、output 线程与目标 patch | HAL 是否有实际 burst 或写入，DSP 是否在对应输入收到了样本 |
| PCM 正常，Direct 或 Offload 无声 | 输出 flags、编码及格式能力、流状态 | 后端解码或传输状态、端口资源、功放输出，并验证正常路径是否按策略接管 |
| 压缩媒体与导航并播异常 | 两个输出的路由、实际混音点和业务控制状态 | 降音是否在混音前作用于目标源，挂断或导航结束后是否恢复 |
| 播放停止后有尾音或重新播放旧数据 | drain、flush、异步回调与关闭流的顺序 | 每个流的时间戳、配置代次及下游缓冲状态 |

保留 HAL 版本、BSP、音区配置、设备地址、输出类型、数据帧数及受影响通道。根据逻辑端口至物理输出的映射，逐段确认实际交付数据与测量时间。这些观测点可与 Linux PCM 和整车故障矩阵结合使用。 [Linux PCM DMA 与 XRUN](20-linux-pcm-dma-xrun.md) · [整车启动与故障矩阵](17-audio-startup-fault-matrix.md)
