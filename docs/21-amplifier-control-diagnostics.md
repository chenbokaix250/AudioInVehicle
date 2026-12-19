# 车载功放控制与诊断通信：从 I²C 到 UDS

后排右扬声器突然无声，诊断仪读到了音频 ECU 的故障码。系统集成工程师需要判断是功放检测到负载异常、通信失联、DSP 路由错误，还是某个软件状态还没同步。本章用一颗数字输入功放说明器件寄存器如何经过 MCU 诊断逻辑，最后成为整车可查询的事件。

器件实例基于 TI TAS6424E-Q1（SLOSE73A 修订版）。诊断软件概念参考 AUTOSAR Classic Platform R24-11 的 Dem/DCM 规格，示例传输采用 UDSonCAN 与 ISO-TP。项目的 DTC 编码、监测条件、报文、恢复规则和安全需求按车型实现。以下寄存器样例为构造数据，尚未访问实际功放。

## 1. 区分样本、控制与维修诊断的接口

```mermaid
flowchart LR
    DSP["DSP / SoC"] -->|"I²S / TDM 样本"| Amp["数字功放"]
    Amp --> Speaker["扬声器与负载"]
    MCU["MCU：功放状态机"] <-->|"I²C 配置与状态"| Amp
    Amp -.->|"WARN / FAULT GPIO"| MCU
    MCU --> Monitor["诊断监测、事件确认与状态存储"]
    Monitor <-->|"UDS / ISO-TP / CAN"| Tester["诊断仪或整车诊断网关"]
```

GPIO 能使 MCU 快速注意到异常，寄存器读取提供更详细的故障类型和通道。诊断服务需要结合监测条件、发生历史与整车配置对外提供故障状态。一次器件告警、当前硬件保护状态和长期 DTC 记录可能具有不同生命周期，所以要分别记录。 [TI TAS6424E-Q1，第 9.3 节](https://www.ti.com/lit/ds/symlink/tas6424e-q1.pdf) · [AUTOSAR R24-11 Diagnostic Event Manager](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_DiagnosticEventManager.pdf#page=86)

## 2. 看懂一次 I²C 寄存器读取

TAS6424E-Q1 通过地址引脚区分最多四个器件。数据手册表 9-8 对地址选择 `00` 列出写地址字节 0xD4 和读地址字节 0xD5。去掉最低位的读写标记，7 位地址为 0x6A。使用 MCU HAL 或 Linux I²C API 之前，核对其参数需要 7 位地址还是左移后的表示方式。

以设备 0 读取寄存器 0x0C 为例，概念上的一次组合读取可写成：

```text
START → 0xD4 → ACK → 0x0C → ACK
      → repeated START → 0xD5 → ACK → data → NACK → STOP
```

地址、寄存器和数据共 4 个字节，每个字节还需一位应答，因此本例占用 36 个 SCL 周期。假设 400 kHz 且没有时钟拉伸，位时钟对应约 90 μs，实际还要计入 START、STOP、软件排队、驱动与其他设备占用。这个推导可以作为轮询预算的输入，故障确认的实际耗时仍需端到端测量。 [NXP UM10204 I²C 规范](https://www.nxp.com/docs/en/user-guide/UM10204.pdf) · [TI TAS6424E-Q1，第 9.5 节](https://www.ti.com/lit/ds/symlink/tas6424e-q1.pdf)

## 3. 把寄存器值还原为真实通道

| 地址 | 器件报告内容 | 系统如何使用 |
| --- | --- | --- |
| 0x0C | CH1、CH2 的直流负载诊断结果 | 识别开路、负载短路、对电源或地短路 |
| 0x0D | CH3、CH4 的直流负载诊断结果 | 对应另外两路负载 |
| 0x0F | 每路实际通道状态 | 核对播放、高阻、静音和诊断状态 |
| 0x10 | 各通道过流与 DC 检测故障 | 关联运行保护、实际功放状态和恢复条件 |

构造一个教学场景，器件 0 已按配置完成直流诊断，读到 0x0C = 0x02，0x0F = 0x10。根据该数据手册的表 9-19 和表 9-22，前者的 bit 1 表示 CH2 开路，后者的 bits 5:4 为 `01`，对应 CH2 高阻状态。下面的 Python 示例仅解析上述构造值。

```python
dc_report = 0x02
state_report = 0x10

channel = 2
# CH2 的开路标志在 DC Load Diagnostic Report 1 的 bit 1。
open_load = bool(dc_report & (1 << 1))
# 每路状态字段占 2 位，通道编号为 1 到 4。
shift = (4 - channel) * 2
state = (state_report >> shift) & 0b11
names = {0b00: "PLAY", 0b01: "Hi-Z", 0b10: "MUTE"}
print(f"CH{channel}: open_load={open_load}, state={names.get(state, 'DIAGNOSTIC')}")
```

预期输出为 `CH2: open_load=True, state=Hi-Z`。现场还需读取诊断执行和完成状态、通道状态及其他相关故障，并确认寄存器来自对应时间窗口。通信错误或诊断未完成的情况下，软件应保留状态未知或结果过期的信息。不同芯片的地址、位定义与锁存清除规则可能不同。 [TI TAS6424E-Q1，第 9.6.10 至 9.6.14 节](https://www.ti.com/lit/ds/symlink/tas6424e-q1.pdf)

将器件 0 的 CH2 映射到实际线束端子与扬声器，并关联 DSP 输出通道。这样可以识别硬件编号正确但软件上报位置错误的故障。如果 I²C 无法读到响应，优先记录通信失败、供电和地址配置。由于开路诊断本身尚不可读，不能由 NACK 直接推断扬声器开路。

## 4. 从运行事件到诊断码

设音频 ECU 以 10 ms 周期读取适合周期监测的状态，并在发现异常引脚变化时立即安排读取。可以先为每次故障保留原始快照，包括器件 ID、通道、寄存器原值、时间戳、运行代次和音频路由版本。对需要去抖的监测项，按车型配置确认规则。例如连续 3 次有效样本报告失败才置为监测失败，如果故障刚好出现在首次采样之后，周期采样的确认耗时可接近 30 ms。保护动作与诊断确认需要各自满足项目的时间要求。器件自身的过流保护等动作不需要等待软件 DTC 确认。

以 AUTOSAR Classic Platform 为例，监测方可将诊断事件状态交给 Dem。DTC 状态位记录当前测试结果、在运行周期内的失败历史及确认状态等信息。确认、老化和清除规则由具体配置以及采用的标准定义。DCM 处理对外的 UDS 服务，同 Dem 协作查询或清除已记录的信息。一个器件寄存器位不能直接对应全部 DTC 状态位。 [AUTOSAR R24-11 Diagnostic Event Manager](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_DiagnosticEventManager.pdf#page=86) · [AUTOSAR R24-11 Diagnostic Communication Manager](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_DiagnosticCommunicationManager.pdf#page=115)

| 服务或层 | 作用 |
| --- | --- |
| UDS 0x19 ReadDTCInformation | 查询受支持的 DTC 与相关信息，具体子功能以诊断配置为准 |
| UDS 0x14 ClearDiagnosticInformation | 按诊断协议与配置清除相应故障信息 |
| ISO-TP | 当 UDS 载荷超过 CAN 单帧可承载的大小时进行分段、流控及重组 |

例如采用经典 CAN、正常寻址时，UDS 请求 `19 02 01` 一共 3 字节，可以用 ISO-TP 单帧表示为 `03 19 02 01`，后面是否填充至 DLC 8 由配置决定。这里的子功能 0x02 用于按状态掩码查询 DTC，0x01 选择相应的 testFailed 状态位。CAN ID、具体 DTC 以及会话条件由车型规定。 [AUTOSAR DCM 0x19](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_DiagnosticCommunicationManager.pdf#page=115) · [Linux ISO-TP 文档](https://docs.kernel.org/networking/iso15765-2.html)

## 5. 设计台架故障矩阵

| 场景 | 要采集的证据 | 本例验证点 |
| --- | --- | --- |
| 功放 CH2 负载异常 | 控制状态、诊断完成、原始寄存器、GPIO 与实际输出 | CH2 物理通道、软件事件与故障码对应 |
| I²C NACK 或超时 | 供电、总线波形、读取结果、重试及上报记录 | 通信异常可见，之前的寄存器值标记为过期 |
| 功放温度预警或保护 | 原始状态、功放输出、降额和恢复日志 | 按器件和系统策略降低增益、保护或恢复 |
| 清除历史码但故障仍在 | 诊断请求、返回结果、重新监测与输出状态 | 监测重新报告实际故障，清除历史不能替代物理恢复 |
| MCU 或主机重启 | 启动代次、当前通道状态、已存故障及重新同步 | 现场状态能重建，各节点不会误用旧的配置和告警 |

用批准的负载工装和测试环境模拟故障，先采原始状态，再按数据手册和项目流程执行恢复。对于独立提示音的通道，还要把实际可听性放进故障覆盖矩阵。

关联阅读：[功放与增益诊断](14-dsp-amplifier-gain.md) · [MCU 车载提示音](13-mcu-chime-availability.md) · [整车启动与故障矩阵](17-audio-startup-fault-matrix.md)。
