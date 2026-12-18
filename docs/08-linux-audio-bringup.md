# Linux 车载音频入门：从一段 PCM 到扬声器

沿一条典型的板内播放链路学习：Linux SoC 把内存中的音频经 I²S 送给 codec，codec 的模拟输出连接外部功放，功放驱动扬声器。掌握这条链路后，再把它扩展到 AAOS、MCU 和多通道数字功放。例子采用 48 kHz、16 位、双声道 PCM，读者可以先算参数，再在 Linux 开发板上按步骤验证。

## 1. 先看样本怎么走

```mermaid
flowchart LR
    App["播放器或 aplay"] -->|"PCM 帧"| PCM["ALSA PCM 环形缓冲区"]
    PCM --> DMA["DMA"]
    DMA --> FIFO["SoC I²S 控制器 FIFO"]
    FIFO -->|"BCLK、LRCLK、SD"| Codec["Codec 的 DAC 与模拟输出"]
    Codec -->|"模拟音频"| Amp["外部功放"]
    Amp --> Speaker["扬声器"]
    Control["驱动或 MCU"] -.->|"I²C 配置 codec"| Codec
    Control -.->|"GPIO 使能、静音"| Amp
```

应用先把媒体解码成 PCM。ALSA 提供设备接口和缓冲管理，DMA 按外设请求搬运数据到 SoC 音频控制器，控制器按线上的时钟逐位发送。Codec 在这条链路里负责数字到模拟转换，可能还包含混音、音量和输入选择。数字输入功放可以直接接收 I²S/TDM，转换和功率输出都发生在功放模块内。

录音方向是模拟麦克风 → codec 的 ADC → I²S 接收端 → DMA → 内存 → ALSA → 应用。数字麦克风也可用 PDM 接到有抽取滤波能力的外设或音频处理器。Playback/Capture 描述样本流向，BCLK 和 LRCLK 的驱动方要按实际电路单独确定。

一路 PCM 在搬运。同时，I²C/SPI 可用于写增益和读状态，GPIO 可用于拉复位或使能。出现“能读到 codec 寄存器却没有声音”时，至少已经证明控制通信的一部分可用，仍要检查数字音频、模拟输出和功放状态。

## 2. 明白应用交给驱动的是什么

| 名词 | 含义 | 48 kHz 双声道例子 |
| --- | --- | --- |
| sample | 一个声道在某时刻的采样值 | 16 位整数表示左声道的瞬时幅度 |
| PCM frame | 同一时刻的全部声道样本 | 一个左样本加一个右样本，S16_LE 交错存储时共 4 字节 |
| period | 缓冲区的一段，供硬件位置通知和应用唤醒配置 | 240 帧对应 5 ms、960 字节 |
| buffer | 应用和硬件共享进度的环形缓冲区 | 960 帧容量对应 20 ms、3,840 字节 |
| TDM slot | 总线上分配给一个时隙的位置 | 每槽可以是 32 个 BCLK，承载一个有效 16 位样本 |

48 kHz 表示每声道每秒 48,000 个样本。播放时，应用推进写入位置，硬件推进读取位置。若硬件追上已写入的数据就会发生 underrun。录音时若应用来不及取走数据，缓冲区可能 overrun。两者都可表现为 ALSA 的 XRUN。周期越短，补充数据越及时，调度开销也通常更高。20 ms 是示例缓冲容量折算的时长，实际等待时间取决于缓冲水位，端到端还需计入上游处理、DSP、链路和声学输出。

PCM 格式、内存容器、线上时隙可以分别配置。比如有效 24 位 PCM 在 ALSA 中可采用四字节容器的 `S24_LE` 或三字节打包的 `S24_3LE`。用到 32 位线上槽时，还要核对驱动和芯片如何把有效位对齐。调试时分别记录应用参数、ALSA 实际参数和 DAI 线上的帧格式。 [ALSA PCM 接口](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)

## 3. 把 ALSA 和 ASoC 的职责对上

ALSA 给应用提供两类常用接口。PCM 用于播放或录音的样本传输，Control 用于读写诸如音量、静音和输入选择的控件。应用通常经 alsa-lib 访问接口。嵌入式平台通过 ASoC 将分离的 SoC 控制器、DMA、codec 等组织成 ALSA 声卡。

| 对象或层 | 要回答的问题 | 读代码或查问题时的线索 |
| --- | --- | --- |
| ALSA 声卡 `snd_card` | 内核注册了哪张卡？ | `/proc/asound/cards`、`/dev/snd/` |
| PCM `snd_pcm` | 可打开哪些流，各支持什么参数？ | `aplay -l`、`arecord -l`、流运行时的 `hw_params` |
| Control `snd_kcontrol` | 哪个开关、增益或选择器影响当前路径？ | `amixer -c 0 contents`，嵌入式镜像也可能用 `tinymix` |
| CPU DAI | SoC 的哪组 I²S/SAI 接口工作，格式和时钟怎么设？ | 设备树的控制器节点、pinmux 和 CPU DAI 驱动 |
| PCM/DMA 组件 | 样本怎样在内存和控制器 FIFO 之间搬运？ | DMA 请求、方向、缓冲区参数、XRUN |
| Codec 组件 | 哪颗芯片接收或产生数字音频，怎样控制转换和增益？ | Codec DAI、控件、供电与 DAPM 路由 |
| Machine driver 与 DAI link | 这块板怎样连接各组件，谁驱动时钟？ | `snd_soc_card`、`snd_soc_dai_link`、设备树声卡节点 |

板级驱动把这些部件绑定起来。通用的 `simple-audio-card` 可描述某些标准连线，`audio-graph-card` 用设备树的端口和端点表达拓扑。更复杂的板可以使用专用 machine driver。DAI link 描述数字音频接口如何连接。DAPM routes 还要描述声卡内外实际的信号与电源依赖，例如 codec 的输出引脚通往扬声器路径。 [Linux ASoC Machine Driver](https://docs.kernel.org/sound/soc/machine.html)

### 开一次播放流，驱动大致做什么

1. 应用打开 PCM 设备，查询并协商采样率、格式、通道数、period 和 buffer。
2. 硬件参数配置阶段，驱动设置本链路需要的外设格式、时钟、缓冲区和 DMA 参数，具体动作分散在板级和各组件驱动中。
3. PCM 准备完成后，应用写入样本或通过 mmap 更新缓冲区。达到启动条件或显式启动后，硬件开始运转，DMA 和外设持续处理样本。
4. 播放结束按应用调用执行排空或停止，相关路径在空闲或满足驱动延时策略后关断。发生 XRUN 时需恢复流，并定位负载、DMA 或时钟异常。

看代码时可以沿 `startup`、`hw_params`、`prepare`、`trigger` 找各层负责的操作。实际回调由驱动按需要实现，平台可以在不同阶段启停时钟或电源。 [Linux ALSA PCM 驱动开发](https://docs.kernel.org/sound/kernel-api/writing-an-alsa-driver.html)

## 4. 用四根信号读懂 I²S/TDM

| 信号 | 观察什么 |
| --- | --- |
| BCLK / SCLK | 每位所用的时钟。实测与采样率的比值可以推断连续时钟下每帧的总位时钟数 |
| LRCLK / WS / FS | I²S 中 WS 用于标识左、右槽，完整周期对应一个采样帧。TDM 的 FS 用于标记帧起点，脉宽和极性取决于两端配置 |
| SDOUT / SDIN | 从被观察芯片的角度描述数据方向。验证有效位、左右槽号和对齐关系 |
| MCLK | 某些 codec 或功放所需的参考时钟。频率和引脚要求取决于器件与时钟方案 |

连续位时钟且帧由固定宽度时隙组成时，可以按 `BCLK = 采样率 × 每帧总槽数 × 每槽位数` 计算。

| 配置 | 计算 | 预期 BCLK |
| --- | --- | --- |
| 48 kHz，2 槽，每槽 16 位 | 48,000 × 2 × 16 | 1.536 MHz |
| 48 kHz，2 槽，每槽 32 位 | 48,000 × 2 × 32 | 3.072 MHz |
| 48 kHz，8 槽，每槽 32 位 | 48,000 × 8 × 32 | 12.288 MHz |

因此应用播放 16 位音频时，测到 3.072 MHz 很可能意味着总线上每帧有 64 个位时钟。继续数每个左右槽的边沿并检查有效位对齐。若某器件还配置 `MCLK = 256 × Fs`，48 kHz 时 MCLK 也恰好等于 12.288 MHz。相同频率需要结合信号名称、连接与相位来解释。

标准 I²S 的下一声道 MSB 相对 WS 翻转延后一位时钟，Left Justified 的 MSB 与槽边界对齐。两端格式、极性、采样边沿或时钟方向不一致，都可能造成失真、错声道或无声。时钟提供方应按接线核对，双端都输出会争用，双端都等待输入则可能没有 BCLK/FS。 [NXP I²S 规范](https://www.nxp.com/docs/en/user-manual/UM11732.pdf) · [Linux Audio Clocking](https://docs.kernel.org/sound/soc/clocking.html)

## 5. 从原理图读设备树，再看 DAPM

拿到一块新板，先标出 SoC 的 I²S 控制器、codec 的控制总线地址、时钟提供方、复位与供电，以及 codec 输出到功放的连接。然后在该产品的内核与设备树里逐项对照。

| 先看哪里 | 对照什么 |
| --- | --- |
| SoC 音频控制器 | 节点是否启用、GPIO 复用、时钟、DMA 与接线是否对应 |
| codec 或数字功放 | `compatible`、总线地址、供电、时钟、复位、驱动可绑定的 DAI |
| 声卡节点 | CPU 与 codec DAI 引用、`i2s` 等格式、BCLK/帧同步的提供方、板级路由 |
| 物理功放 | 上电和静音时序、EN/SHDN/MUTE 极性、GPIO 控制归属与故障状态 |

以 `simple-audio-card` 为例，`sound-dai` 引用两端 DAI，`format` 指定格式，`bitclock-master` 和 `frame-master` 用于描述两种时钟的提供方。在声卡级写法中常见带 `simple-audio-card,` 前缀的对应属性。具体属性层级、合法取值和 `#sound-dai-cells` 要以目标内核的绑定和驱动为准。重点查运行中加载的 DTB 是否来自这份 DTS，以及 CPU、codec 和声卡是否全部 probe 成功。 [Linux simple-card 设备树绑定](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/sound/simple-card.yaml)

DAPM 根据活动流、控件选择和路由图给需要的部件供电。**Widget** 是可管理的部件，例如 DAC、Mixer、SPK 或电源。**Route** 描述它们的连接。举例来说，PCM 已开始播放，I²S 上也有数据，但输出 MUX 仍选向耳机，扬声器支路可能保持关闭。先读控件，再在支持 debugfs 且允许访问的调试机上比较播放前和播放中 `/sys/kernel/debug/asoc/` 的相关状态。控件名称由实际声卡或 codec 决定。 [Linux DAPM](https://docs.kernel.org/sound/soc/dapm.html)

## 6. 做一次可复现的播放和录音

需要带 ALSA 工具的 Linux 开发板。先使用低增益、接线已确认的台架。以下测试文件每秒交替输出 1 kHz 左声道和右声道，峰值约 −25 dBFS，用来识别声道互换、单侧无声和映射错误。在有 Python 3 的机器上生成，再复制到板卡。

```bash
python3 - <<'PY'
import math
import struct
import wave

rate = 48_000
with wave.open("lr-test.wav", "wb") as output:
    output.setparams((2, 2, rate, 0, "NONE", "not compressed"))
    for second in range(4):
        frames = bytearray()
        for index in range(rate):
            sample = round(1800 * math.sin(2 * math.pi * 1000 * index / rate))
            left, right = (sample, 0) if second % 2 == 0 else (0, sample)
            frames.extend(struct.pack("<hh", left, right))
        output.writeframes(frames)
PY
```

```bash
cat /proc/asound/cards
aplay -l
arecord -l
amixer -c 0 contents
aplay -D hw:0,0 --dump-hw-params lr-test.wav
```

`hw:0,0` 表示示例中的第 0 张卡、第 0 个 PCM 设备，实际编号从设备列表取。`hw:` 用来尝试硬件原生参数。如果产品只接受其他格式，先确认能力，再用匹配的文件验证。也可以用 `plughw:` 观察经过 alsa-lib 的格式适配后能否播出。两种播放结果有差异时，在流运行期间读取实际参数。

```bash
cat /proc/asound/card0/pcm0p/sub0/hw_params
cat /proc/asound/card0/pcm0p/sub0/status
```

录音也要独立用 `arecord -l` 确认有效设备和输入控件。以下示例假设采集设备支持 48 kHz、单声道 S16_LE，并有选中的麦克风输入路径。

```bash
arecord -D hw:0,0 -t wav -f S16_LE -r 48000 -c 1 -d 5 mic-test.wav
```

用已验证的回放设备或波形工具确认 `mic-test.wav` 随说话出现变化，再跟踪麦克风音量、底噪和削波。回放成功只覆盖输出路径。麦克风偏置、捕获 MUX、ADC 和 DMA 接收须单独检查。 [alsa-utils aplay / arecord 手册](https://github.com/alsa-project/alsa-utils/blob/master/aplay/aplay.1)

## 7. 从“播放成功但无声”找第一个断点

| 观察 | 下一步 |
| --- | --- |
| 无声卡或预期 PCM 未出现 | 看完整的驱动绑定日志。从 DTB、pinmux、时钟、供电、DMA 和 DAI link 找缺失的组件 |
| 设备出现但打不开 | 核对卡号与播放/录音方向、原生参数、设备占用和访问权限 |
| PCM 在跑，但播放时无 BCLK/FS | 从 CPU DAI 格式、时钟源、pinctrl 和 clock gate 入手。对照播放状态，部分设计空闲时停钟 |
| 时钟存在，数据引脚始终为零或解码错槽 | 用已知的非静音测试信号核对 DMA、FIFO、实际数据引脚、时序偏移和声道映射 |
| 数字时序正确，codec 模拟端无信号 | 看 DAC、Mixer/MUX、静音、DAPM、器件时钟锁定与供电 |
| Codec 模拟端有波形，功放无输出 | 核对功放输入、供电、EN、SHDN、MUTE、故障寄存器与负载状态 |
| 有声但嘶哑、声道错位或间歇断音 | 依症状检查有效位对齐、BCLK 采样边沿、增益削波、XRUN、失钟与热保护，按时间对齐日志 |

例如 `aplay` 正常退出，实测 LRCLK = 48 kHz、BCLK = 3.072 MHz，codec 模拟端可以随左右测试信号交替输出，而功放 EN 引脚仍指向停机。此时应查 GPIO 极性、引脚复用、板级路由或 MCU 控制归属。修正前后分别记录 EN 的实际电平、功放状态和扬声器输出。先读取驱动已暴露的控件和状态，寄存器访问遵循芯片手册与台架流程。BTL 功放输出使用符合条件的差分测量方案，避免将任一有源输出端用普通地夹接地。

## 8. 把板卡实验放回车载架构

| 车载场景 | 从这条入门链路向上或向外追 |
| --- | --- |
| 媒体和导航 | AAOS 为音轨匹配用途、焦点和输出设备。再从设备地址查 vendor Audio HAL、DSP 输入和底层 PCM 路径 |
| 低延迟提示音 | MCU 可以经 DMA/SAI 向 DSP 或功放送本地音效。验证主机未起机或重启时，事件、供电、时钟、混音和扬声器是否都可用 |
| 八通道、多颗功放 | 用 TDM 槽位表对应 DSP 输出、功放输入和扬声器位置。同一数字流可被多颗功放取不同槽 |
| 远端功放 | A²B 可沿车内线束连接多个节点，远端收发器再经 I²S/TDM 接功放。断链验证要关注受影响的下游节点 |
| 整车诊断 | 功放状态经本地 I²C 或故障 GPIO 采集，控制 ECU 可以通过整车网络上报，UDS 诊断由项目定义 |

学完后可以用三个问题自测。

1. **48 kHz、16 位、双声道为什么会测到 3.072 MHz？** 有效样本是 16 位，但总线每帧包含两个 32 位槽。
2. **播放命令成功、I²S 数据正常，第一步还需测哪里？** 在模拟 codec 方案先验证 codec 模拟输出，再逐级检查功放输入、使能、输出和负载。在数字功放方案直接核对槽位、器件状态与负载。
3. **导航能让音乐自动降音，哪层负责？** AAOS 和 OEM 策略决定交互，实际衰减可由应用、平台音频栈或外部 DSP 落实，取决于路由拓扑和产品实现。

完成本章的双声道实验后，可用 [ASoC 板级集成](10-asoc-board-integration.md) 将路径扩展到 TDM 多功放。

关联阅读：[AAOS 业务路由](03-android.md) · [MCU 音频](04-mcu.md) · [功放连接](05-amplifiers.md) · [协议选型](06-protocols.md) · [八通道案例](07-integration.md)

阅读线索参考了一口吃懂硬件的《Linux音频驱动图解》。本文的计算、台架示例与 Linux 术语分别按公开规范和上文所列资料核对。

缓冲水位、DMA 通知和断音恢复的深入分析见 [PCM DMA 与 XRUN](20-linux-pcm-dma-xrun.md)。
