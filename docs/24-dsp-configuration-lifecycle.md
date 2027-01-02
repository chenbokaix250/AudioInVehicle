# 车载 DSP 参数下发与配置生命周期

驾驶员调整音量时，DSP 需要平滑改变目标增益。切换音效时，混音矩阵、EQ 和分频参数可能成组更新。DSP 重启后，控制方还要确认当前固件、参数地址和路由是否与上次一致。下面从车载业务控制到 DSP 实际执行，梳理这些操作的依赖关系与验证方法。

本文用 ADI ADAU1452 Rev. A 的程序和参数加载机制作为器件阅读实例。配置包、运行代次、增益斜坡与故障场景采用教学模型。真实接口协议、内存地址、定点格式和启动顺序必须以具体 DSP、编译器导出的映射和目标 BSP 为依据。

## 1. DSP 里有哪些配置

```mermaid
flowchart LR
    Car["AAOS / MCU：用户与业务控制"] --> Owner["配置控制方：选择配置、版本、请求序号"]
    Owner -->|"I²C / SPI 或厂商 IPC"| Target["DSP：控制与参数更新"]
    Sources["媒体、导航、提示音"] --> Signal["DSP：路由、混音、EQ、分频"]
    Target -.-> Signal
    Signal --> Amp["功放 / 扬声器"]
    Target -.->|"状态、应用结果和故障"| Owner
```

| 配置对象 | 例子 | 依赖与生效范围 |
| --- | --- | --- |
| 程序或算法拓扑 | 混音器、滤波器、延迟线及输出模块 | 决定 DSP 执行流程和参数空间的布局 |
| 初始化参数 | 默认路由、EQ、分频、增益及外设设置 | 通常与程序和采样率约定绑定 |
| 运行参数 | 用户音量、导航降音、静音和座位相关配置 | 在规定处理边界生效，有些可以连续变化 |
| 硬件与控制状态 | DSP 时钟、外设数据格式、功放状态与诊断结果 | 影响算法是否运行及输出能否发声 |

编译器或调音工具可能在修改拓扑后重新分配参数地址。一个旧版本使用的内存位置可能已属于新版本中的其他逻辑模块。因此配置记录要把程序标识、参数映射版本、目标采样率和通道布局关联起来。ADI ADAU1452 数据手册明确提示某些软件 Safeload 地址由编译器分配，需要查询导出记录。 [ADI ADAU1452 数据手册，Program/Parameter Loading 与 Software Safeload](https://www.analog.com/media/en/technical-documentation/data-sheets/adau1452.pdf) · [ADI SigmaStudio+ Host Controller Guide](https://wiki.analog.com/resources/tools-software/sigmastudiov2/targetintegration/ssplushostcontrollerguide)

## 2. 用配置包与运行状态说明一致性

以下是一个概念性的配置清单。字段名供项目设计时参考。

| 字段 | 示例 | 验证内容 |
| --- | --- | --- |
| 目标平台与程序版本 | DSP A / programme 4 | 程序文件、目标芯片和工具链相符 |
| 参数映射版本 | map 4 | 每个逻辑参数的地址、数据格式、范围与程序匹配 |
| 场景 | 前排与后排独立播放 | 混音矩阵、每路滤波和物理输出槽位 |
| 速率与通道 | 48 kHz，八个输出槽 | 滤波系数、延迟样本数、串行接口一致 |
| 文件完整性信息 | 项目定义的长度及摘要 | 在装载时检查文件内容与版本是否一致 |
| 运行代次与配置序号 | 启动代次 8，配置代次 15 | 重启前后的请求与应用状态可区分 |

以 Linux 负责加载为例，内核的 `request_firmware()` 可取得目标固件，再由具体驱动将数据送到设备。它提供加载文件的机制。完整的 DSP 装载仍要验证 DSP 的启动、程序与参数匹配，以及音频配置是否已生效。 [Linux request_firmware API](https://docs.kernel.org/driver-api/firmware/request_firmware.html)

对于运行参数，可以在控制方记录**请求值、已确认生效值和生效代次**。例如请求增益从 0 dB 改成 −12 dB，通信层返回成功后，DSP 仍可能处于 20 ms 的增益变化过程中。若由后端支持状态读取，可以再确认处理进度或当前值。对多个控制请求使用同一个明确的顺序，避免媒体音量和导航临时衰减互相覆盖。

## 3. 为什么有些参数需要成组更新

Biquad（二阶 IIR）的一组系数共同决定滤波器响应。如果正在运行时逐个写入五个系数，算法可能短时间使用来自两个不同方案的系数组合。工程上可按器件支持的原子更新、双缓冲或静音配置机制处理，并验证更新后稳定性与瞬态。

例如 ADAU1452 Rev. A 的软件 Safeload 段描述一种由参数数据、目标地址和触发信息组成的更新方法。该默认机制每个音频帧执行一次，支持一次提交至多五个参数字。在 48 kHz 下，一个音频帧是约 20.83 μs，两个触发之间需满足器件所述的帧间隔条件。实际控制总线通信、软件调度和其他配置步骤还会占用时间。

Safeload 地址、数据格式以及程序中是否存在适用机制，应由当前编译输出确认。若需要对多组滤波器或多个模块做一致配置，还要定义整体配置何时允许投入使用。每组系数更新后，也应确认切换滤波器状态可能引起的瞬态，例如通过渐变增益或双路径淡入淡出处理。 [ADI ADAU1452 数据手册，Software Safeload](https://www.analog.com/media/en/technical-documentation/data-sheets/adau1452.pdf) · [ADI SigmaStudio+ Custom Module Creation](https://wiki.analog.com/resources/tools-software/sigmastudiov2/usingsigmastudio/designermodule/custommodulecreation)

## 4. 用 20 ms 斜坡理解音量控制

假设导航开始时媒体增益需要从 0 dB 变化到 −12 dB。本例采用 dB 域线性插值。48 kHz 下 20 ms 对应 960 个采样间隔，每个间隔下降 0.0125 dB，再将该 dB 值转换成乘样本的线性振幅。

```python
sample_rate = 48_000
duration_ms = 20
start_db = 0.0
target_db = -12.0
intervals = sample_rate * duration_ms // 1000

for sample in [0, intervals // 2, intervals]:
    gain_db = start_db + (target_db - start_db) * sample / intervals
    multiplier = 10 ** (gain_db / 20)
    print(f"{sample:3d}: {gain_db:5.1f} dB, gain={multiplier:.6f}")
```

| 到达斜坡后的时间 | 增益 | 线性振幅乘数 |
| ---: | ---: | ---: |
| 0 ms | 0 dB | 1.000000 |
| 10 ms | −6 dB | 0.501187 |
| 20 ms | −12 dB | 0.251189 |

斜坡的形状、长度和是否从当前生效值重新起算会影响听感。本例说明 dB 域线性变化。实际 DSP 也可能使用线性振幅变化或滤波型平滑器。若在斜坡中途出现新的音量或降音请求，应从实际当前状态连续过渡，并核对最终用户设定。

## 5. 程序或配置发生重启时怎样恢复

1. **核对运行代次。** 在控制方发现 DSP 重启、通信重建或程序切换后，之前的参数生效记录需重新验证。
2. **核对程序与参数映射。** 对照固件文件、DSP 版本、时钟、采样率、端口和默认配置。如果程序有变化，重新取得相应的参数地址与格式。
3. **恢复配置。** 按项目定义应用路由、初始化参数和业务设定，检查配置是否完整生效。需要独立发声的提示音使用项目所规定的可用路径。
4. **接回实际样本。** 核对时钟、输入与输出槽，恢复目标增益及静音状态，验证声音位置和首声。

ADI 数据手册提供对应器件的上电和程序参数装载流程。整车还需明确 AAOS、MCU 和 DSP 各自拥有的控制范围与失联状态。 [ADI ADAU1452 数据手册](https://www.analog.com/media/en/technical-documentation/data-sheets/adau1452.pdf) · [MCU 提示音恢复](13-mcu-chime-availability.md)

| 台架场景 | 应记录的证据 |
| --- | --- |
| 连续快速调音量，导航同时请求降音 | 用户增益、临时衰减、实际 DSP 生效值和输出包络 |
| 播放中切换多组 EQ | 参数版本、每组生效时间、瞬态峰值和稳定频响 |
| 参数下发后反馈丢失 | 请求序号、实际生效状态、重试是否导致重复操作 |
| DSP 中途重启 | 启动代次、程序与参数匹配、控制状态、时钟与样本 |
| 复位恢复后重新触发提示音 | 事件、目标路由、首声和实际声压 |

本文的斜坡计算已通过软件验证，实际参数传输时序、DSP 行为及声学测量待产品台架完成。

关联阅读：[DSP 与功放增益](14-dsp-amplifier-gain.md) · [Android Audio HAL](23-android-audio-hal-streams.md) · [整车启动与故障矩阵](17-audio-startup-fault-matrix.md)。

主机和远端功放节点需要跨版本协同时，见 [远端音频 ECU 更新与兼容性恢复](34-remote-audio-ecu-update.md)。
