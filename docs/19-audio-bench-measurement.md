# 车载音频台架测量与结果判读

同一辆车的导航声音开始稍晚，可能来自业务请求排队、PCM 缓冲、DSP 处理、跨 ECU 传输或功放退出静音。因此测量前要确定起点和终点，再决定采集哪些信号。本章给出通用台架布置、可复算的信号分析和结果记录方法，并将延迟、频响、噪声与失真关联到具体测试条件。

AOSP 的音频时延文档以 Android 播放至采集的回环为例。电气性能测量则参考 TI 文档 SLOA068A（2019 年修订版）。以下数字为教学示例，验收限值、仪器带宽、负载与测试条件按项目确定。 [AOSP Audio Latency Measurement](https://source.android.com/docs/core/audio/latency/measure) · [TI SLOA068A](https://www.ti.com/lit/an/sloa068a/sloa068a.pdf)

## 1. 先明确每个时延指标

```mermaid
flowchart LR
    Start["事件触发"] --> App["应用或 MCU 音源"]
    App --> Bus["PCM / DSP / 传输"]
    Bus --> Amp["功放输出"]
    Amp --> Mic["约定位置麦克风"]
    Mic --> Cap["采集端应用或算法"]
    Start -.-> Scope["共同时间基准下的录波与日志"]
    Bus -.-> Scope
    Amp -.-> Scope
    Mic -.-> Scope
```

| 指标 | 起点 → 终点 | 测试目的 |
| --- | --- | --- |
| 事件到首声 | 事件抵达约定接口 → 指定位置声学信号满足阈值及持续条件 | 含待机唤醒、数据准备与退出静音 |
| 单向播放链路延迟 | 已知测试信号送入约定测点 → 对应输出出现 | 测稳定播放时缓冲、处理和传输链路 |
| 回环延迟 | 测试信号开始播放 → 对应采集信号回到应用 | 包含播放、回环介质和采集路径，适用于相应 Android 回环测试 |
| 多端点输出时间差 | 同一测试信号在端点 A 出现 → 在端点 B 出现 | 检查网络呈现、采样时钟或下游处理差异 |

AOSP 提供 OboeTester 和 CTS Verifier 的回环方法。若项目需测跨 ECU 的车辆提示首声，仍应采集车辆事件与指定扬声器输出的证据。回环总时延包含播放和采集两部分，除非有额外测点或可靠的对称性依据，否则不能用总时延的一半作为单向结果。 [AOSP Audio Loopback Latency Test](https://source.android.com/docs/compatibility/cts/audio-loopback-latency) · [整车启动与故障矩阵](17-audio-startup-fault-matrix.md)

## 2. 用同步录波测一个已知测试信号

假设用同一设备同步保存参考信号和输出信号，两通道均为 48 kHz，测试信号使用短的非周期性序列。对于稳定、近似线性的路径，可以在指定时延范围内比较参考与输出窗口的归一化相关系数，找最匹配的偏移。该方法用于识别测试信号到达时刻。事件到声学首声另外按预先约定的声学阈值定义。

下面的标准库 Python 示例生成一段确定性的测试序列，并模拟延后 600 帧、幅值减半的输出。把相应数据换成同步采样的两个待比较序列，可以用于理解实际相关测量。实际路径可能有滤波、反射、反相、噪声和采样率差异，应验证相关峰以及搜索窗口，选择与实际算法和信号相符的检测方法。

```python
from math import sqrt
from random import Random

sample_rate = 48_000
max_delay = 1_200
rng = Random(7)
reference = [rng.choice((-1.0, 1.0)) for _ in range(240)]

# 教学数据，模拟 600 帧延迟和 0.5 倍幅值。
capture = [0.0] * 600 + [0.5 * x for x in reference] + [0.0] * 1_200

def normalized_correlation(left, right):
    numerator = sum(x * y for x, y in zip(left, right))
    denominator = sqrt(sum(x * x for x in left) * sum(y * y for y in right))
    return numerator / denominator if denominator else 0.0

scores = []
for lag in range(max_delay + 1):
    window = capture[lag:lag + len(reference)]
    if len(window) != len(reference):
        break
    scores.append(normalized_correlation(reference, window))

best_lag = max(range(len(scores)), key=scores.__getitem__)
print(f"delay={best_lag * 1000 / sample_rate:.2f} ms, correlation={scores[best_lag]:.3f}")
```

预期输出为 `delay=12.50 ms, correlation=1.000`。48 kHz 每帧约 20.83 μs。采样间隔只是时间分辨率的一部分，通道同步误差、仪器滤波延时、触发点及相关峰的不确定度也要计入。跨 ECU 测量可用共同硬件触发或符合项目配置的共同时间，与网络包、GPIO 事件、功放状态和录波对齐。

## 3. 重复实验与边界值

假设 10 次热态触发分别测得如下首声时间（ms）：12.4、12.1、13.0、12.7、12.2、14.1、12.6、12.5、13.2、12.8。平均值为 12.76 ms，中位数为 12.65 ms，最大观测值为 14.1 ms。按最近秩定义，P95 是有序样本的第 `ceil(0.95 × 10) = 10` 项，因此本例 P95 也是 14.1 ms。这么少的样本主要用于演示统计方法，无法充分描述量产场景的尾部时延。丢播与超时还需独立统计，并记录总触发数。

测试报告要区分业务本身多次触发的变化和测量链路的不确定度。例如同一声学事件的触发时钟对齐、采集通道间偏差和仪器校准都可能影响读数。若用标准不确定度合成，应根据误差相关性与测量模型计算。 [NIST TN 1297 不确定度分量分类](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-2-classification-components-uncertainty) · [NIST TN 1297 扩展不确定度](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-6-expanded-uncertainty)

## 4. 电气和声学测点对应的指标

| 指标 | 输入与测点 | 报告中保留的信息 |
| --- | --- | --- |
| 频率响应 | 规定输入电平的扫频或其他合适激励，采数字、差分电气输出或规定位置声压 | 参考频率、范围、平滑方式、DSP 配置和测点位置 |
| 输出功率 | 规定供电和电阻假负载上的差分音频 RMS 电压 | 负载、频率、带宽、功率及失真条件 |
| THD+N | 剩余谐波及噪声的 RMS 电平相对基波 RMS 电平的比值 | 基波频率、信号幅值、分析带宽、负载和电源 |
| 底噪 / SNR | 输入与输出状态可控时的噪声，以及约定参考信号 | 参考电平、增益、带宽、计权与静音状态 |
| 通道串扰 | 单路正常激励，测其他未激励通道的对应频率分量 | 两个测点、相对电平、频率、路由和输入条件 |

例如 4 Ω 电阻假负载上测得 4 V RMS 的音频电压，输出功率为 4 W。如果基波为 4 V RMS，滤除基波后测得规定带宽下的谐波与噪声合计为 4 mV RMS，则 THD+N 约为 `0.004 / 4 × 100% = 0.1%`，用幅度比的 dB 表示为 −60 dB。Class-D BTL 输出须使用满足设备额定要求的差分测量和相应输出滤波方案，记录测试带宽。车内麦克风测出的失真还可能包含扬声器及声学链路的影响。 [TI SLOA068A](https://www.ti.com/lit/an/sloa068a/sloa068a.pdf) · [DSP 与功放增益](14-dsp-amplifier-gain.md)

## 5. 用一份记录把问题留给后续复测

| 项目 | 示例填写 |
| --- | --- |
| 场景与版本 | 热态导航，车机、MCU、DSP、功放固件与音频配置版本 |
| 信号与路由 | 采样率、位宽、实际音区、设备端口、槽位与参考电平 |
| 仪器与环境 | 校准日期、测点、负载、电源、温度和车厢条件 |
| 验收范围 | 指标定义、上下限、重复次数、超时与未呈现计数 |
| 原始结果 | WAV 或波形、同步日志、相关峰和每次测量读数 |
| 结论 | 按项目要求判定并保留测量不确定度，边界值复测 |

结合[整车启动与故障矩阵](17-audio-startup-fault-matrix.md)，可以在同一组录波中定位从业务事件到声学输出的延迟，并用单独的电气与声学测试解释音质变化。本文计算和合成信号分析示例已作软件验证，实际板卡、仪器和车辆测试待完成。

将测量方法用于持续回归时，见 [车载音频自动化回归](32-audio-regression-automation.md)，其中包含采集完整性、边界判定与重试记录。
