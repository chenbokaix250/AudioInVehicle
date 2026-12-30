# 车内麦克风阵列与语音采集

假设顶棚上有两颗面向前排的麦克风。通话或语音助手需要收清近端乘员的声音，同时尽量抑制车内播放的声音与背景噪声。单独听每路录音时都正常，仍可能因为通道互换、采样时间错位或相位不一致，导致阵列算法偏向错误方向。本章沿麦克风到算法输入说明怎样量出这些问题。

案例采用共享采集时钟的数字 MEMS 麦克风，示例值用于推导。PDM 的接线、边沿、抽取格式与时钟范围以器件数据手册和 SoC 外设能力为准。ST AN5027 的适用范围是其所述 STM32 MCU/MPU。具体产品的远端音频、ALSA 映射与算法接口需分别确认。 [ST AN5027](https://www.st.com/resource/en/application_note/dm00380469-interfacing-pdm-digital-microphones-using-stm32-mcus-and-mpus-stmicroelectronics.pdf)

## 1. 从麦克风走到算法

```mermaid
flowchart LR
    A["Mic A"] -->|"PDM"| PDM["共享时钟的 PDM 接口"]
    B["Mic B"] -->|"PDM"| PDM
    PDM --> Dec["逐通道低通和抽取"]
    Dec --> PCM["同步多声道 PCM"]
    PCM --> Algo["通道校准与阵列算法"]
    Ref["扬声器播放参考"] --> Algo
    Algo --> Voice["通话上行或语音识别"]
```

PDM 用高速一位比特流表达信号。采集端先滤除带外噪声，再抽取成常用的 PCM。器件支持双边沿复用时，两颗麦克风可共享时钟和数据线，分别在约定的边沿传输。驱动和外设要按正确边沿拆出两个通道，并核对它们从 PDM 接收到 PCM 的群时延。模拟麦克风方案则需把偏置、前置放大和多通道 ADC 一并纳入链路。 [ST AN5027](https://www.st.com/resource/en/application_note/dm00380469-interfacing-pdm-digital-microphones-using-stm32-mcus-and-mpus-stmicroelectronics.pdf) · [ST 双麦克风板卡说明](https://www.st.com/resource/en/user_manual/um2631-getting-started-with-the-digital-mems-microphone-expansion-board-based-on-mp34dt06j-for-stm32-nucleo-stmicroelectronics.pdf)

把 PDM 采集放在远端节点时，可在节点端转换为 PCM，再经 A²B 等链路送回主处理器。中间经过几次映射，都要能追到原始的物理麦克风。 [A²B 节点与上行槽位](12-a2b-network.md)

## 2. 建立一份通道与时钟表

| 记录项 | 教学案例 | 台架上的证据 |
| --- | --- | --- |
| 物理 ID 与座标 | Mic A / Mic B，沿横向相距 80 mm | 安装图、线束端子和坐标原点 |
| PDM 来源 | 同一时钟，每颗麦克风使用器件约定的一个有效边沿 | 逻辑分析仪、外设配置、逐路激励 |
| PCM 槽和设备 | A = PCM 0，B = PCM 1 | 同一轮双声道录波和实际通道映射 |
| 中间节点与缓冲 | 本例共享采集时钟，双通道作为一帧交付 | 帧计数、共同起点、长时间缓冲水位 |
| 算法输入 | PCM 0/1 对应约定坐标，另有播放参考 | 算法配置、增益、延迟和路由版本 |

例如每颗麦克风的有效 PDM 速率为 3.072 Mbit/s，抽取比为 64，可以得到每声道 48 kHz PCM。若抽取结果通过一根 TDM 数据线进入后端，配置为每帧 4 槽、每槽 32 位，连续 BCLK 为 48,000 × 4 × 32 = **6.144 MHz**。这时两个有效麦克风通道和四个物理时隙可以同时存在。记录 PDM 时钟、实际使用的 PCM 槽和 I²S/TDM 时钟，方便定位究竟是哪一段的配置有误。

ALSA 端可以在驱动支持时读取 PCM channel map。阵列算法通常还需要物理坐标、极性和校准数据，项目应维护通道编号到传感器位置的映射。 [Linux ALSA PCM Channel Mapping](https://docs.kernel.org/sound/designs/channel-mapping-api.html)

## 3. 用 80 mm 间距理解延时与相位

在理想远场平面波下，从沿阵列轴线的方向入射时，两个麦克风的最大到达时间差约为 `d / c`。取间距 0.080 m、声速 343 m/s，得到约 **233 μs**，在 48 kHz 下约 **11.2 帧**。从垂直于阵列轴线的方向入射时，理想几何时间差接近零。算法若用整数帧近似，余下的分数时延仍会产生相位误差。实际还要考虑近场、温度、车内反射和器件滤波差异。

用等间距阵列的半波长准则作粗估，`c / (2d)` 在本例约为 **2.14 kHz**。这是空间混叠风险的几何尺度。它随间距和声速变化，最终可用频段还要看阵列布置、方向范围、算法和车辆实测。波束形成可利用跨麦克风的时间或相位关系来突出目标方向。AEC 则利用扬声器参考估计声学回声，二者解决的输入条件各不相同。 [ADI 车载 A²B 与数字麦克风阵列](https://www.analog.com/en/resources/analog-dialogue/articles/how-a2b-technology-and-digital-microphones-enable-superior-performance-in-automotive-applications.html) · [车载蓝牙通话与 AEC](15-bluetooth-voice-aec.md)

## 4. 标定和故障验证

| 待确认事项 | 怎么测 | 如何理解结果 |
| --- | --- | --- |
| 通道身份与极性 | 分别在两颗麦克风附近用可重复声源激励，再用共模激励检查两路相关性 | 把录音索引追到实际座标。排查索引互换、边沿配置和反相 |
| 幅频与灵敏度 | 在规定测点用已知声源同步录两路，比较幅度和响应 | 在假定参考条件一致时，若 A 为 −28 dBFS、B 为 −30 dBFS，B 的相对校准量示例为 +2 dB。先确认余量和频段内的一致性 |
| 固定时延 | 用对称入射的激励估计相对时延，再用不同入射方向验证趋势 | 将测得固定偏差与麦克风和外设链路比对。保留真实的方向时差 |
| 长时同步 | 在固定路由和稳定环境重复定时激励，观察峰值偏移与缓冲水位 | 时间差持续变化时，核对独立时钟、抽取与重采样策略 |
| 业务效果 | 分别录制近端单讲、远端回放、双讲、背景噪声和座位变更 | 对照多通道原始 PCM、播放参考和处理输出，分别验收方向性、回声与语音保留 |

同一轮保存原始多声道 PCM、处理输出、参考流、声源位置、各时间基准和配置版本。先验证原始通道和采样同步，再比较阵列算法生效前后的结果。厂商评估板资料也把麦克风间距与电平校准列为阵列设计因素。本文案例已核对速率与几何计算，待台架验证。 [ADI 麦克风阵列评估板指南](https://www.analog.com/media/en/technical-documentation/user-guides/eval-miccanvasz-ug-1296.pdf)

麦克风用作主动路噪控制的误差测点时，还需核对次级路径、对时和异常退出，见 [座舱主动降噪与路噪控制](31-cabin-road-noise-control.md)。
