# MCU 音频与功放控制

MCU 可以只管理功放的电源、复位、静音和诊断，也可以生成提示音并通过 SAI + DMA 输出 PCM。若 SoC 与 MCU 都能供给声音，需定义在 DSP 混音还是在硬件切换，以及谁驱动 BCLK/FS、拥有功放控制权。切换时要等待有效时钟与数据，并对增益做斜坡，避免由于复位失步出现突变。

## 本地提示音实现

1. 根据业务事件选择音效、输出目标、增益和允许的抢占关系。
2. 将采样或实时合成结果填入 DMA 缓冲，按目标外设配置样本和槽的顺序。
3. 使用循环 DMA 的半传输和完成事件交替填充两半，保留超时、DMA 错误和欠载计数。带数据缓存的 MCU 要按平台要求处理 DMA 可达区域和缓存一致性。
4. 播放后按适当斜坡淡出，等待必要的输出状态，再按器件手册静音或进入低功耗。

例：48 kHz、每半区 120 帧时，填充周期为 2.5 ms。持锁、解码以及被高优先级中断打断的时间都算入最坏填充预算。首声延迟还包括唤醒、时钟锁定、功放诊断与退出静音。

## 启停与故障处理

可用状态来描述硬件生命周期，比如关机 → 配置中 → 就绪静音 → 播放。进入就绪前确认电源、复位、控制链路和时钟要求。进入播放前确认数据有效并按器件时序平滑打开输出。发生故障时读取并保存原始状态，再根据原因进入降额、静音或高阻，恢复策略由故障类型及整车要求决定。

| 场景 | 应记录或验证的行为 |
| --- | --- |
| 上电、低压重启 | 各电源和时钟何时稳定，配置回读是否与期望一致 |
| SoC 重启或失联 | MCU 是否保有供电、触发源、时钟和实际发声链路，重连后如何同步状态 |
| I²C 超时或器件复位 | 有界重试，故障上报，重新配置时保持输出处于预定状态 |
| 功放过温或扬声器负载故障 | 记录器件状态、通道、时间戳和恢复次数，按策略执行降额或隔离 |

对主机与 MCU 的状态同步，可让控制方返回已实际生效的状态、最近故障和运行代次，并定义命令超时及重复命令的处理。这样主机重启后能重建实际状态。

主机重启期间的发声依赖、首声预算与恢复验收见 [MCU 提示音专题](13-mcu-chime-availability.md)。

## 资料

- [ST AN5593，SAI 的 GPDMA 配置](https://www.st.com/content/st_com/en/technical-documents/an5593-how-to-use-the-gpdma-for-stm32-mcus-stmicroelectronics_asset/chunk-004-topic-an5593-gpdma-config-comm-audio-math-periphs.html)
- [ST STM32CubeH7 SAI 播放示例](https://github.com/STMicroelectronics/STM32CubeH7/blob/master/Projects/STM32H7B3I-EVAL/Examples/SAI/SAI_AudioPlay/Src/main.c)
- [TI TAS6424E-Q1 数据手册](https://www.ti.com/lit/ds/symlink/tas6424e-q1.pdf)
