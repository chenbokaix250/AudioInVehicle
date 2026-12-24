# Linux 用户态音频服务与媒体管线

一台 Linux 座舱主机需要同时播放媒体和本地导航提示。媒体单独播放正常，第二个进程尝试打开声卡时却返回设备忙。另一些情况下，应用声称使用 44.1 kHz，板上实际 BCLK 对应的却是 48 kHz。解决这类问题需要知道用户态是否进行了混音、转换和路由，以及哪个进程拥有真正的硬件 PCM。

本文参考 ALSA PCM 插件文档、PipeWire 1.6 系列与 WirePlumber 0.5 系列公开文档，以及 GStreamer 1.x 的应用与插件资料。示例以可用的 Linux 调试板和一个已有的低电平 PCM WAV 测试文件为前提。目标 BSP 的服务版本、可用插件、设备地址和系统策略需实机确认。

## 1. 用户态的三个入口

```mermaid
flowchart LR
    App["媒体应用"] --> Gst["GStreamer：解码、格式转换与时间戳"]
    Gst --> Direct["ALSA 直接输出或插件 PCM"]
    Gst --> PW["PipeWire：共享的音频处理图"]
    Other["其他音源客户端"] --> PW
    WP["WirePlumber：会话与路由策略"] -.-> PW
    PW --> ALSA["实际 ALSA 硬件 PCM"]
    Direct --> ALSA
    ALSA --> HW["Linux ASoC / DMA / DAI / DSP"]
```

图中直连 PCM 与共享服务是项目可能采用的接入路径。若它们指向同一个仅支持一个活动播放子流的设备，需要明确运行时的使用权和切换方式。

| 层 | 主要工作 | 证据 |
| --- | --- | --- |
| GStreamer | 读取或接收媒体、解码、转换、缓冲和同步 | 元素、pad caps、pipeline clock、队列与错误消息 |
| PipeWire | 用 nodes、ports 和 links 构建并运行多媒体处理图 | 音源与目标节点、协商格式、处理周期和错误计数 |
| WirePlumber | 发现和管理设备，并按会话策略建立连接 | 设备配置、音频节点与实际选择的目标 |
| alsa-lib | 访问 PCM，同时可按插件配置完成格式转换、直接混音等操作 | PCM 名称及其插件链、实际打开的硬件设备 |
| ALSA / ASoC | 驱动真实的 PCM、DMA 与数字音频接口 | hw_params、运行状态、XRUN、BCLK 与最终输出 |

在使用 AAOS 的系统中，Android 自己有 Audio Policy、AudioFlinger 和 Vendor HAL。具体产品也可以集成其他 Linux 用户态音频服务，需要明确它们连接的端点和控制归属。[PipeWire Overview](https://docs.pipewire.org/page_overview.html) · [WirePlumber ALSA configuration](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/alsa.html) · [Android Audio HAL](23-android-audio-hal-streams.md)

## 2. 读懂 ALSA 的 PCM 名称

| 示例名称或插件 | 行为 | 工程注意点 |
| --- | --- | --- |
| `hw:0,0` | 直接打开 card 0 的 PCM device 0 | 应用使用硬件接受的参数。设备的可用子流数受驱动和硬件约束 |
| `plughw:0,0` | 通过 plug 适配后访问该硬件 PCM | 可以进行格式、速率或通道转换，仍需符合底层设备的访问条件 |
| `dmix` | 配置为共享目标 PCM 时，可将多个客户端的流混合 | 需核对 IPC 配置、底层统一的 PCM 格式和流间增益 |
| `default` | 系统配置的默认 PCM | 可能指向硬件、插件、多流混音或其他音频服务。要看镜像配置 |

例如硬件 PCM 只接受 48 kHz、S16_LE、双声道，而现有测试文件为 44.1 kHz、S16_LE、双声道。直接使用 `hw:` 可能因参数不支持而打开失败。通过 `plughw:` 播放若成功，实际硬件也可能运行在 48 kHz。这时应在播放期间查询实际参数。配置允许时，转换可由 ALSA 插件或上游媒体管线完成。若多级同时转换，应核对最终格式及处理延迟。 [ALSA PCM Plugins](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm_plugins.html) · [Linux 时钟漂移与 ASRC](22-audio-clock-drift-asrc.md)

## 3. 用 GStreamer 验证格式协商

GStreamer 的 pad caps 描述每个元素连接处的数据能力。对一个音频源，解析或解码器输出原始 PCM，`audioconvert` 与 `audioresample` 负责所需转换，然后通过 caps 约束送到 sink 的格式。

以下命令适用于安装相关 GStreamer 插件的 Linux 调试环境。先使用已有且已授权的低电平 PCM WAV 测试文件 `test.wav`，硬件设备参数以实际板卡为准。第一条只检查管线运行和格式协商，第二条连接示例 ALSA 硬件 PCM，会尝试播放。

```bash
gst-launch-1.0 -v filesrc location=test.wav ! wavparse ! audioconvert ! audioresample \
  ! 'audio/x-raw,format=S16LE,rate=48000,channels=2' ! fakesink sync=true

gst-launch-1.0 -v filesrc location=test.wav ! wavparse ! audioconvert ! audioresample \
  ! 'audio/x-raw,format=S16LE,rate=48000,channels=2' ! alsasink device=hw:0,0
```

第一条通过后，可以检查第二条是否建立兼容的 ALSA stream，以及运行中实际接受的格式。若两条都失败，优先查插件、输入文件及 caps 协商。若仅第二条失败，再观察设备占用、硬件支持参数和路由。例如 10 ms 的 44.1 kHz 双声道 16 位输入包含 441 帧、1764 字节，转换成 48 kHz 后同样 10 ms 对应 480 帧、1920 字节，实际采样数还需考虑流起止与滤波器管理。 [GStreamer Pads and Capabilities](https://gstreamer.freedesktop.org/documentation/application-development/basics/pads.html) · [audioconvert](https://gstreamer.freedesktop.org/documentation/audioconvert/index.html) · [audioresample](https://gstreamer.freedesktop.org/documentation/audioresample/index.html) · [alsasink](https://gstreamer.freedesktop.org/documentation/alsa/alsasink.html)

GStreamer 还需要根据 pipeline clock、运行时间和媒体时间戳安排播放。`queue` 可隔离上下游线程，并通过 buffer、byte 或 time 限制队列容量。其实际水位和上下游处理速度会影响延迟。可以从 GStreamer 的队列属性、消息及 sink 状态追到下游 PCM 的实际缓冲。 [GStreamer clocks](https://gstreamer.freedesktop.org/documentation/application-development/advanced/clocks.html) · [GStreamer queue](https://gstreamer.freedesktop.org/documentation/coreelements/queue.html)

## 4. 共享音频服务怎样判断负载

在 PipeWire 方案中，客户端通过音频图连接活动的输出节点，而实际的 ALSA 硬件 PCM 常由音频服务的设备节点访问。WirePlumber 管理发现与会话策略。多个流的路由和并播仍要按照产品需求配置，例如导航与媒体应该在混音前分别控制增益。

```bash
aplay -l
aplay -L
pw-dump
pw-top -b -n 5
```

在支持这些工具的调试板上，前两个分别列出硬件设备和配置可见的 PCM。后两个用于检查 PipeWire 对象与实时节点统计。选择真实节点和目标 PCM，确认音源是否已经连接，实际格式与时钟是什么。

假设活动图的 driver 节点显示 QUANT 为 256、RATE 为 48,000，一次处理周期的时间为 **5.333 ms**。若 QUANT 为 128，则周期约 **2.667 ms**。减小 quantum 会缩短单次处理周期，也使每个周期可用处理时间变少。后级 ALSA period 还可能具有自己的大小和位置关系。图周期、队列水位与声学延迟要分别测量。pw-top 的 ERR 统计还包含 XRUN 和其他错误，若持续增加，应同步检查具体进程的调度和硬件状态。 [PipeWire pw-top](https://docs.pipewire.org/page_man_pw-top_1.html) · [Linux PCM DMA 与 XRUN](20-linux-pcm-dma-xrun.md)

## 5. 用相同音源复现实例

| 场景 | 要比较的证据 | 验证目标 |
| --- | --- | --- |
| 一个客户端直接打开 PCM，另一个客户端同时访问 | 实际硬件子流、占用者、打开参数与错误码 | 找到端点资源冲突，确认使用权是否符合项目配置 |
| 两个客户端通过共享服务播放 | 实际 links、音源与目标节点、每路增益 | 两路都参与预期混音，导航降低正确的媒体增益 |
| 44.1 kHz 应用经 48 kHz 混音器 | GStreamer caps、服务节点格式、ALSA hw_params | 记录转换发生的位置与最终样本格式 |
| 加载较多业务或处理任务后断音 | PipeWire driver/follower 的统计、GStreamer 队列和 ALSA XRUN | 定位图处理、应用补数或后端设备的首个异常 |
| 音频服务重启后重连 | 应用恢复、节点连接、PCM 重新打开和 DSP 状态 | 根据当前业务重新选路，无错误残留音源 |

可以用同一测试文件、同一输出设备与相同电平分别执行直连和共享服务路径的测试，记录最终 PCM、实际路由、声学首声、XRUN 和恢复时间。本文已复核样本数、数据量和周期计算。本机缺少上述 Linux 音频工具，命令及目标板行为待实际环境验证。

关联阅读：[Linux 板级入门](08-linux-audio-bringup.md) · [整车启动与故障矩阵](17-audio-startup-fault-matrix.md) · [音频台架测量](19-audio-bench-measurement.md)。
