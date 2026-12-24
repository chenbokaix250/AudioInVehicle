# Linux 音频

典型播放路径是应用或 GStreamer 管线 → ALSA 用户态库或音频服务器 → ALSA PCM 设备 → ASoC CPU DAI / DMA → I²S 或 TDM → codec、DSP 或功放。录音方向从麦克风、ADC 或数字麦克风接口返回应用。带 PipeWire 的方案可以由其处理音频图，WirePlumber 负责会话策略。嵌入式镜像也可由应用直接使用 ALSA。

| 组件 | 职责与观测点 |
| --- | --- |
| alsa-lib 与 PCM | 打开播放或录音设备，协商采样率、格式、通道、period 和 buffer |
| CPU DAI 与 DMA | 配置 SoC 串口与时钟，按缓冲周期搬运数据 |
| codec / 功放组件 | 描述接口能力、增益控制、时钟和器件级电源路由 |
| 声卡与 DAI link | 把 CPU、平台和 codec 绑定到板级链路。由设备树和机器驱动等描述实际连接 |
| ASoC DAPM | 根据流和路径控制器件电源。排查有 PCM 流但输出端路径未上电的情况 |

## 台架进入点

以下命令用于已安装 ALSA 工具的 Linux 调试机或板卡。替换卡和设备编号，先确保测试文件电平适合台架及当前功放增益。

```bash
cat /proc/asound/cards
aplay -l
arecord -l
amixer -c 0 scontents
aplay -D hw:0,0 --dump-hw-params test.wav
```

最后一条会尝试播放。用 `hw:` 排查硬件原生能力时，需要提供目标设备能接受的格式。它拒绝文件可能只是参数不匹配。若使用 `plughw:` 成功，核对是否发生了重采样、通道或格式转换。必要时读 `/proc/asound/card0/pcm0p/sub0/hw_params`，确认流打开期间的实际参数。

1. 无声卡时先查 probe、DAI link、时钟和设备树。
2. 声卡存在且 PCM 打开失败时，比对 CPU DAI、codec DAI 与所选硬件参数。
3. PCM 在运行时测 FS、BCLK 和 SD，核对线上帧格式和实际样本。
4. 线上采样正确时查 DAPM、DSP 槽位映射、功放静音、故障寄存器和负载。
5. 出现间歇断音时收集 XRUN、DMA 错误、DSP 队列水位和功放故障时间戳，先定位最早出现异常的一层。

## 资料

- [Linux Kernel ASoC Overview](https://docs.kernel.org/sound/soc/overview.html)
- [Linux Kernel DAPM](https://docs.kernel.org/sound/soc/dapm.html)
- [PipeWire Overview](https://docs.pipewire.org/page_overview.html)
- [GStreamer Application Development](https://gstreamer.freedesktop.org/documentation/application-development/basics/index.html)

用户态媒体管线、共享音频服务及硬件 PCM 占用的详细说明见 [Linux 用户态音频](26-linux-userspace-media-pipeline.md)。
