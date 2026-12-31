# 车载音频自动化回归

更新 DSP 配置后，车机日志确认收到导航事件，前左扬声器却没有出声。要让自动化发现这类问题，用例要把业务触发和目标扬声器连起来，同时验证采集链是否正常。本文沿用[八通道参考映射](28-audio-channel-mapping.md)，用导航首声、逐槽映射和休眠恢复说明如何把同步录波变成可复跑的判定。

```mermaid
flowchart LR
    Case["用例与版本基线"] --> Prepare["建立状态、校验仪器并启动采集"]
    Prepare --> Trigger["触发业务或台架事件"]
    Trigger --> Trace["同时保存日志、总线与录音"]
    Trace --> Valid["验证证据是否完整"]
    Valid --> Judge["按用例计算并判定"]
    Judge --> Report["保存结论、波形和复测信息"]
```

## 1. 把用例写成可观察的约定

| 字段 | 导航首声示例 |
| --- | --- |
| 场景与前置条件 | 主音区、功放已运行、媒体正在播放。记录音量组、电源状态、DSP 配置和连接方式 |
| 输入与计时起点 | 发送带序号的导航事件，按用例在被测设备接收边界打时间戳。控制机发出请求的时刻也可记录，作为另一段耗时 |
| 预期证据 | AAOS 选中导航设备地址，DSP 将样本送目标槽，目标功放和前左测点出现标记。项目约定的禁止发声位置也要检查 |
| 计时终点 | 规定位置、频带和电平下首次满足持续条件的起点。后续用完整标记确认身份，并回到阈值首次满足的帧 |
| 判定参数 | 采样率、触发序号、搜索窗口、绝对电平门槛、持续时间、允许延时、测量不确定度和丢播规则 |

执行器使用固定版本的测试信号和独立的采集适配器。设备清单记录硬件、线束、AAOS/Linux 构建、MCU/DSP 版本及调音配置。保存判定脚本、阈值配置、仪器校准版本和每轮实际读回的状态。冷启动、热态和休眠恢复有不同的前置状态，应分别统计。

## 2. 统一时钟，先验证采集，再识别声音

1. **把同一轮数据对齐。** 用共同硬件触发对齐事件、TDM 录波和麦克风。若跨设备转换时间戳，保存各设备的时钟类型、启动代次、偏移、漂移或同步误差估计。Linux ftrace 的 `boot` 时钟包含系统挂起时间，`mono` 基于 CLOCK_MONOTONIC。重启后重新建立映射。 [Linux ftrace 时钟](https://docs.kernel.org/trace/ftrace.html)
2. **验证仪器与触发。** 对独立采集通道做前后校验，确认触发沿、录音长度、量程、采样率和通道序号。时间窗应覆盖判定期限以及识别完整标记所需的尾部。若夹具未送达事件或录音设备发生溢出，记录为采集无效。若事件已到达约定接口、采集经校验有效，但目标测点始终没有信号，按用例记录丢播。
3. **先识别标记，再取首声。** 使用可区分的短测试序列，例如带限的伪随机噪声突发。按约定的时间窗相关匹配，并核对峰值质量、极性和绝对电平。归一化相关可能在很弱的信号上仍然很高。找出标记后，再按阈值与持续条件取声学首声，并检查非目标输出。 [AOSP 音频回环测量](https://source.android.com/docs/core/audio/latency/measure) · [同步录波及相关测量](19-audio-bench-measurement.md)

OboeTester 的 `latency` 测试可通过 Intent 自动启动并将结果写入文件，测量的是所选播放与采集端点的往返时延。执行器应固定 OboeTester 构建、记录实际打开的音频配置、等待该轮结果文件并检查测量状态。车载业务首声仍需独立的车辆触发和指定声学终点。若项目使用 ALSA，`/proc/asound/card*/pcm*/sub*/status` 与 `hw_params` 可提供测试期间的子流状态和实际参数，采集能力随构建和权限而定。 [OboeTester 自动测试说明](https://github.com/google/oboe/blob/main/apps/OboeTester/docs/AutomatedTesting.md) · [CTS Verifier 回环适用范围](https://source.android.com/docs/compatibility/cts/audio-loopback-latency) · [Linux ALSA proc 文件](https://docs.kernel.org/sound/designs/procfile.html)

## 3. 用同一套规则判定边界和丢播

假设教学用例规定目标首声不超过 **18.00 ms**。硬件触发和麦克风录在同一条 48 kHz 采集时基上，因此上限为 **864 帧**。若本轮不确定度区间半宽为 0.40 ms，换算为 19.2 帧，向外取整为 **20 帧**。示例规则在整个区间都满足上限时判通过，整个区间都超过上限时判失败，跨越上限的结果保留为待复测。该规则借用符合性评估的保护带思路，实际项目需预先确定不确定度口径与接受策略。 [JCGM 106:2012，第 8.3 节](https://doi.org/10.59161/JCGM106-2012)

| 本轮证据 | 首声计数及判定区间 | 结论 |
| --- | --- | --- |
| 目标输出符合声道和电平条件 | 836 帧，区间 816–856 帧 | 通过 |
| 目标输出符合声道和电平条件 | 858 帧，区间 838–878 帧 | 边界待复测 |
| 目标输出符合声道和电平条件 | 901 帧，区间 881–921 帧 | 失败，明确超过上限 |
| 触发到达且采集有效，搜索窗内无目标标记 | 无首声计数 | 失败，丢播 |
| 同一标记出现在明确禁止的输出上，超出用例阈值 | 即使目标输出首声及时 | 失败，路由错误或误出声 |
| 时钟同步或录音完整性校验失败 | 本轮时延读数不可用 | 采集无效 |

下面的标准库 Python 片段演示已完成标记识别后的判定。输入以帧为单位，`None` 表示在已经验证完整的搜索窗内没有检测到符合要求的目标标记。

```python
def verdict(frames, *, acquisition_ok, unexpected_output):
    limit_frames = 864
    uncertainty_frames = 20
    if not acquisition_ok:
        return "INVALID"
    if unexpected_output:
        return "FAIL_UNEXPECTED_OUTPUT"
    if frames is None:
        return "FAIL_NO_AUDIO"
    if frames + uncertainty_frames <= limit_frames:
        return "PASS"
    if frames - uncertainty_frames > limit_frames:
        return "FAIL_LATE"
    return "INCONCLUSIVE"


cases = [
    (836, True, False, "PASS"),
    (844, True, False, "PASS"),
    (858, True, False, "INCONCLUSIVE"),
    (884, True, False, "INCONCLUSIVE"),
    (901, True, False, "FAIL_LATE"),
    (None, True, False, "FAIL_NO_AUDIO"),
    (836, True, True, "FAIL_UNEXPECTED_OUTPUT"),
    (None, False, False, "INVALID"),
]

for frames, acquisition_ok, unexpected_output, expected in cases:
    result = verdict(
        frames, acquisition_ok=acquisition_ok, unexpected_output=unexpected_output
    )
    assert result == expected, (frames, result, expected)
```

## 4. 用例分层，结果按同一格式留档

| 测试层 | 用例与通过证据 |
| --- | --- |
| 离线自检 | 用合成波形和保存过的采集数据校验判定器。覆盖静音、错声道、反相、接近阈值、录音截断和触发缺失 |
| 台架逐槽 | 每次激励一个 TDM 槽，核对功放和夹具的八路响应。用差分电气测量判定非目标通道的串扰，再用业务触发验证实际发声位置 |
| 台架恢复 | 在受控环境中执行项目定义的休眠唤醒或 DSP 重启，核对电源、时钟、路由与一次有效发声。还要检查旧事件重复播放与恢复后通道重排 |
| 整车业务 | 触发实际的导航、媒体并播和允许验证的车辆提示，按指定座位测首声和声压。保留车型、环境及负载条件 |

每次重试保留原轮次及其结论。对计划 100 次触发的用例，若 92 次测得时延、5 次在有效采集下丢播、3 次采集无效，丢播率按有效触发计为 **5 / 97 ≈ 5.15%**，采集无效率为 **3 / 100 = 3.00%**。分位数只使用 92 次可测时延，同时报告分母和丢播数。发布报告保存预期端点、实测端点、原始 WAV、总线数据、阶段时间与判定原因，便于更换判定脚本后离线重放。

本章判定代码已用表中的教学数据验证，台架接入、目标车型的阈值与业务场景仍需实测。 [整车启动与故障矩阵](17-audio-startup-fault-matrix.md) · [音频电源与休眠唤醒](27-audio-power-suspend-resume.md)
