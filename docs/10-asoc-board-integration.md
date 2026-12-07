# ASoC 板级集成：从原理图到 TDM 多通道

承接 [Linux 入门教程](08-linux-audio-bringup.md)，将一条已知的双声道路径作为基线，再扩展为 SoC 发送 48 kHz 的八槽 TDM、功放 A 和 B 各接收四槽。案例使用抽象的 SoC 和功放名称，目的是推导配置并验证每一级。目标 BSP 的设备树绑定、驱动能力、器件时序和原理图是落地依据。

## 1. 在原理图上把三条链路分清

| 链路 | 本案例的约定 | 移植前查什么 |
| --- | --- | --- |
| 音频数据 | SoC 通过一个 SDOUT 向两颗功放发送样本 | SAI/I²S 控制器支持所需帧长，两个功放支持同一帧格式和所需槽组 |
| 音频时钟 | SoC 提供 BCLK 和 FS，MCLK 由器件要求确定 | pinmux、时钟源、时钟方向、极性、芯片最大输入频率与 FS 脉宽 |
| 器件控制 | 两颗功放各有可区分的 I²C 地址，系统按电路管理供电、复位和静音 | 地址绑带、供电、电平与 GPIO 极性，Linux/MCU 的控制归属 |

若器件的播放能力、GPIO 或故障管理要由 Linux 驱动承担，先确认具体型号和目标内核的绑定。已有同系列驱动时，应核对型号、寄存器与功能差异。以 TI TAS6424E-Q1 为例，厂商资料分别提供 TDM8 框图、分组选择和时序约束，可作为阅读数据手册的练习。 [TI TAS6424E-Q1 数据手册，第 9.3.1 节](https://www.ti.com/lit/ds/symlink/tas6424e-q1.pdf)

## 2. 选择最符合硬件的声卡模型

| 板级模型 | 何时适用 | 观测入口 |
| --- | --- | --- |
| 普通 DAI link | 用户打开 PCM 后直接驱动固定的物理接口 | 卡和 PCM、CPU/codec DAI 的协商、DMA、时钟和 DAPM |
| 含 DSP 的 Dynamic PCM（DPCM） | 用户态 PCM 与物理端点之间经过可动态选路的 DSP | 前端 FE PCM、DAPM/mixer 路径、实际启用的后端 BE DAI |
| 专用 machine driver | 需要板级定制的多组件连接、时钟配置、启停或路由 | 声卡的 DAI links、板级回调、GPIO/regulator 与 DSP 路由 |

`simple-audio-card` 可以先用于描述 BSP 支持的单链路基线。实际接入两颗功放时，先核对目标内核的声卡描述能否表达同一 CPU DAI 对应多个 codec，以及驱动能否为各接收端配置不同槽。如果需要，使用该 BSP 支持的多组件 DAI link 或专用机器驱动。应用能打开几个 PCM 和外部有几颗功放是两个独立的设计决定。

DPCM 中 FE 是应用看到的 PCM 入口，BE 是 DSP 到物理端点的数字链路。DSP 可以在 FE 与 BE 之间进行转换，因而 FE 的 PCM 参数和物理 BE 参数可能不同。平台若使用 `be_hw_params_fixup`，调试时同时查 FE 实际参数、修正后的 BE 约束和物理波形。FE 进入运行态时，也要确认预期 BE 被 mixer 和 DAPM 路由激活。 [Linux ASoC Machine Driver](https://docs.kernel.org/sound/soc/machine.html) · [Linux DPCM](https://docs.kernel.org/sound/soc/dpcm.html)

## 3. 从需求推到设备树和驱动参数

### 先确定帧格式

| 参数 | 示例约定 | 上板核对 |
| --- | --- | --- |
| 采样率 | 48 kHz | FS 每秒 48,000 个周期 |
| 槽数与槽宽 | 8 个槽，每槽 32 位 | 连续时钟下每帧 256 个 BCLK，实测 12.288 MHz |
| 有效数据 | 示例为 24 位 | 核对 ALSA 容器选择、线上有效位范围和符号/填充 |
| 帧同步 | 按 CPU 与功放共同支持的格式配置 | 宽度、极性、起帧与 MSB 的偏移都要匹配 |
| 槽位 | CPU 发送 0–7，A 接收 0–3，B 接收 4–7 | 一次只发一个槽的测试音，建立实际映射 |
| MCLK | 可选，按硬件约定 | 是否需要、频率与 FS 的比例、启动时序 |

时隙编号从 0 开始。CPU TX 的槽位掩码以位图表示时为 `0xff`，功放 A RX 为 `0x0f`，功放 B RX 为 `0xf0`。这些是逻辑示例，接收端是否按掩码选择要对照器件。有些功放用控制寄存器选固定槽组。在线上的空白槽、八通道 ALSA PCM 与 DSP 映射之间也可能有独立约定。

### 再对照设备树和回调

| 位置 | 描述的内容 | 跟到哪里 |
| --- | --- | --- |
| CPU 控制器节点 | pinctrl、控制器时钟、DMA、节点启用状态 | 控制器的 probe 和 DAI 驱动 |
| 功放或 codec 节点 | 型号、控制地址、电源、复位、codec DAI 提供者 | 器件 probe 和寄存器配置 |
| 声卡 / DAI link | CPU 与 codec 的 DAI 引用、格式、时钟提供者和槽位 | machine driver 的 link 注册与流参数设置 |
| stream `hw_params` 等阶段 | 协商并应用格式、速率、声道或后端约束 | `snd_soc_dai_set_fmt()`、`snd_soc_dai_set_sysclk()`、`snd_soc_dai_set_tdm_slot()` 等调用和返回值 |
| DAPM | 有效路由、依赖的时钟电源和输出部件 | 控件、widget 和 route，以及实际功放使能信号 |

通用绑定使用 `dai-tdm-slot-num` 和 `dai-tdm-slot-width` 时，可选的 `dai-tdm-slot-tx-mask` / `dai-tdm-slot-rx-mask` 接受**逐槽数组**，第一个元素对应槽 0。与之对应，DAI API 传入掩码时使用位图。比如功放 B 接收 4–7，在通用绑定的逐槽表示是 `<0 0 0 0 1 1 1 1>`，在相应 API 中是 `0xf0`。节点位置和属性支持取决于所用的具体声卡绑定、解析代码和驱动。不要把 `<0xf0>` 写成逐槽数组，通用解析会把第一个非零数组元素当作槽 0。

最好针对目标 BSP 编译 DTB 后运行相应的设备树校验，并确认实机加载的是该产物。通过校验后仍要比较实测总线时序和器件状态。 [Linux TDM 槽位绑定](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/sound/tdm-slot.yaml) · [Linux simple-card 绑定](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/sound/simple-card.yaml) · [Linux 音频时钟 API](https://docs.kernel.org/sound/soc/clocking.html)

## 4. 按观测点逐级上板

1. **声卡注册。** 确认 SoC 控制器、codec/功放组件以及 machine driver 都已绑定。没有声卡时，从 probe 日志、时钟、电源和 DAI 引用找原因。
2. **先验证已知基线。** 如果硬件支持同一路径的双声道模式，可用入门教程的左右交替测试音。若模块只支持目标 TDM 格式，直接用一个已知的低电平单槽测试向量。
3. **确认运行态。** 先从 `aplay -l` 确定设备，播放时读相应 PCM 的 `hw_params` 与 `status`。使用 DPCM 的平台同时检查 mixer 路由、实际 BE 和 DAPM 状态，调试节点随内核和权限而异。
4. **在接收端量信号。** 同时采 BCLK、FS 和 SD，数帧长、观察 FS 与 MSB 的间隔并解码单槽数据。接收端的有效信号与 CPU 引脚附近的信号都可作为定位证据。
5. **按通道追踪功放。** 确认功放当前状态、槽组选项、故障与负载。依次检查所有槽，记录声道映射，最后跑重启、休眠、长时间播放和恢复测试。

| 故障现象 | 首先验证哪一组证据 |
| --- | --- |
| I²S 双声道正常，TDM 无声 | CPU 的 TDM 模式及 BE 参数、两端的 FS 偏移和槽数量、功放是否接受这套时序 |
| 功放 A 四路正常，B 四路无声 | 槽 4–7 的数据、B 的槽组/地址、B 的电源、静音和保护状态 |
| 48 kHz 正常，44.1 kHz 打不开 | CPU/codec 能力交集、时钟族和分频、固定 MCLK、后端是否允许转换 |
| 开始播放和停止时有爆音 | I²S 数据有效、静音动作和功放状态切换分别发生在什么时候，是否符合手册 |
| 休眠恢复后静音 | 状态保存、供电和时钟恢复、寄存器或 DSP 路由是否重建、控制权是否交回 |

最终应保留声卡设备信息、DAI 参数、时序截图、逐槽结果和故障复现记录。把“八路都响”进一步具体化为“每个输入槽在预期扬声器输出，未选扬声器没有误出声”。对于 MCU 独立控制功放的方案，把 Linux 的流状态与 MCU 的实际功放状态并列记录。
