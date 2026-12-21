# AAOS 多音区：从导航焦点到扬声器

假设前舱和后排各在播放音乐。主驾收到导航提示时，只让前舱媒体暂时降音，后排音量保持原样。要落实这个体验，需要对上四件事：应用的音频用途、用户所属音区、AAOS 选择的输出设备，以及 DSP 最后实际调整的输入增益。

本文沿用[系统设计框架](09-system-design.md)的假想车辆，采用启用动态路由、使用静态 CarAudioContext 的 AAOS 方案。Android 10 起采用 `car_audio_configuration.xml`。文中的配置片段使用 Android 14 引入的 v3 音区结构，未开启可选的 CAP 路由和音量管理。移植时先确认目标版本、配置版本、功能开关和 OEM 实现。 [AOSP Car Audio Configuration](https://source.android.com/docs/automotive/audio/audio-policy-configuration)

## 1. 先看四个概念各决定什么

| 概念 | 在本例中决定 | 一个可观测的值 |
| --- | --- | --- |
| AudioAttributes usage | 这条音轨是媒体还是导航 | `USAGE_MEDIA`、`USAGE_ASSISTANCE_NAVIGATION_GUIDANCE` |
| CarAudioContext | 把相近用途归到同一套路由与交互规则 | 默认静态上下文 `music`、`navigation` |
| 音区 Audio Zone | 用户当前使用哪套路由、焦点和降音状态 | 主音区、后排音区。音区可关联乘员区 |
| 音量组 Volume Group | 哪些设备共享用户音量控制 | 前舱媒体组、前舱导航组、后排共享组 |

同样是 `USAGE_MEDIA`，前舱和后排用户可以被送到不同输出设备。焦点决定并播、暂停等交互。调音量组改变用户设定的增益，ducking 则是在并播等条件下临时衰减。三者需要分别观测，才能解释“导航一响，音乐到底去哪了”。

```mermaid
flowchart LR
    FM["前舱媒体"] -->|"主音区 / music"| FB["bus_front_media"]
    NAV["主驾导航"] -->|"主音区 / navigation"| NB["bus_nav"]
    RM["后排媒体"] -->|"后排音区 / music"| RB["bus_rear_media"]
    Policy["CarAudioService：音区、焦点、设备"] -.->|"AudioControl HAL 可下发降音"| DSP["DSP：输入增益、混音、路由"]
    FB --> DSP
    NB --> DSP
    RB --> DSP
    DSP -->|"TDM 0、1"| Front["前左、前右"]
    DSP -->|"TDM 2"| Driver["主驾定向扬声器"]
    DSP -->|"TDM 4、5"| Rear["后左、后右"]
```

## 2. 把逻辑地址和物理输出接起来

| 音区 / 音量组 | 本文追踪的上下文 | Car Audio 设备地址 | 后端路径 |
| --- | --- | --- | --- |
| 主音区 / 前舱媒体 | `music` | `bus_front_media` | DSP 媒体增益 → TDM 0、1 → 前左、前右 |
| 主音区 / 导航 | `navigation` | `bus_nav` | DSP 导航增益 → TDM 2 → 主驾定向扬声器 |
| 后排音区 / 后排共享 | `music`，以及按后排车型配置的其他上下文 | `bus_rear_media` | DSP 后排增益 → TDM 4、5 → 后左、后右 |

配置需要两个层次相互对应。

1. `car_audio_configuration.xml` 声明音区、音区配置、音量组，以及上下文对应的设备地址。每个音区配置都要覆盖系统要求的全部上下文。同一音量组下的设备应使用一致的增益配置。v3 主音区只有一个配置，非主音区可按产品需要配置多个。
2. Core Audio HAL 的设备端口应与这些地址对应。HIDL 方案通常由 `audio_policy_configuration.xml` 描述，AIDL 方案由 HAL 接口向框架提供实际配置。下方 XML 是产品内部配置的一种示例。还应核对输出 mix port、连接 route、格式能力和增益范围。地址由产品约定，Vendor Audio HAL 负责把该逻辑端口对应到实际驱动端点或 DSP 输入。

以下是教学用节选，只保留本例要追踪的上下文和端口地址。量产配置还要补齐上下文、设备参数、mix ports 与 routes。

```xml
<carAudioConfiguration version="3">
  <zones>
    <zone name="front" isPrimary="true" occupantZoneId="0">
      <zoneConfigs>
        <zoneConfig name="front_default" isDefault="true">
          <volumeGroups>
            <group>
              <device address="bus_front_media">
                <context context="music"/>
              </device>
            </group>
            <group>
              <device address="bus_nav">
                <context context="navigation"/>
              </device>
            </group>
          </volumeGroups>
        </zoneConfig>
      </zoneConfigs>
    </zone>
    <zone name="rear" audioZoneId="1" occupantZoneId="1">
      <zoneConfigs>
        <zoneConfig name="rear_default" isDefault="true">
          <volumeGroups>
            <group>
              <device address="bus_rear_media">
                <context context="music"/>
              </device>
            </group>
          </volumeGroups>
        </zoneConfig>
      </zoneConfigs>
    </zone>
  </zones>
</carAudioConfiguration>
```

```xml
<devicePorts>
  <devicePort tagName="Front media" type="AUDIO_DEVICE_OUT_BUS"
              role="sink" address="bus_front_media"/>
  <devicePort tagName="Driver navigation" type="AUDIO_DEVICE_OUT_BUS"
              role="sink" address="bus_nav"/>
  <devicePort tagName="Rear media" type="AUDIO_DEVICE_OUT_BUS"
              role="sink" address="bus_rear_media"/>
</devicePorts>
```

如果设备存在、导航也拿到了焦点，但提示仍从后排播放，沿“当前用户 → 音区 → 上下文 → Audio Policy 地址 → HAL/DSP 输入 → 输出槽位”逐段定位。地址查对之后，还要测实际扬声器。 [AOSP Car Audio Configuration](https://source.android.com/docs/automotive/audio/audio-policy-configuration)

## 3. 推演一次导航并播

1. 两个音区的媒体各自在自己的输出设备上播放。导航应用以导航 usage 请求 `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK`。
2. 在默认 AAOS 焦点策略下，导航和前舱媒体可以满足并播条件。若现有焦点持有方要求暂停降音或接收相应降音事件，焦点结果会不同。实际行为还会受 OEM 策略影响。
3. 采用 HAL ducking 且启用 `audioUseHalDuckingSignals` 时，可沿 `onDevicesToDuckChange` 观察受影响的音区和输出地址。Vendor 实现负责落实增益变化和斜坡。示例只在 DSP 前舱媒体输入做衰减，导航和后排输入保持各自增益。
4. 导航释放焦点后，核对前舱媒体恢复。若用户在导航过程中调了媒体音量，验收时要确认恢复的是当前用户设定。本例可以把用户增益和临时衰减设计成两个可分别观测的状态。

例如用户增益 −12 dB，导航期间临时衰减 −9 dB，同一媒体路径的两项增益相加为 −21 dB。若用户在此期间调高 3 dB，衰减仍在时为 −18 dB，导航结束后为 −9 dB。该示例用于设计恢复逻辑，项目的实际衰减量与斜坡由音效策略决定。

AudioControl HAL 传的是控制信息。Core Audio HAL 负责交付实际音频流。导航和媒体在 Android 中已经混成一个输出时，后级只有混合后的样本，无法靠总增益仅调低其中的媒体。 [AOSP Audio Focus](https://source.android.com/docs/automotive/audio/audio-focus) · [AOSP AudioControl HAL](https://source.android.com/docs/automotive/audio/audio-control-hal) · [AOSP Volume Management](https://source.android.com/docs/automotive/audio/volume-management)

## 4. 把外部提示音接入同一套验证

带严格可用性要求的声音，可以由外部控制器产生 PCM，通过独立 DSP 输入播放。整车按自己的优先级决定何时让车机流降音，并在适用的 HAL 版本和实现中同步外部焦点。验证时要分别确认控制通知和实际发声路径。

| 用例 | 同步采集什么 | 本例期望 |
| --- | --- | --- |
| 两个乘员同时播放媒体 | 用户与音区映射、逻辑设备地址、前后排实测 | 各自的声音出现在所分配的音区 |
| 主驾导航开始和结束 | 焦点事件、HAL 降音地址、DSP 分路增益、扬声器输出 | 主驾收到提示，前舱媒体按策略降音后恢复，后排维持原增益 |
| 导航过程中调前舱媒体音量 | 用户音量组索引、临时衰减状态、恢复后的增益 | 恢复到更新后的用户设定 |
| 播放时切换后排乘员或音区配置 | 生效配置、重新选路结果、旧地址和新地址的输出 | 路由与焦点按产品规则切换，无意外串音或残留降音 |
| Android 重启期间触发外部提示音 | 外部触发、DSP 输入、供电与时钟、扬声器输出 | 实际可用性符合项目对该重启窗口的要求 |

可先从 `adb shell dumpsys car_service` 检查音区、焦点和音量状态，再用 `adb shell dumpsys media.audio_policy` 与 `adb shell dumpsys media.audio_flinger` 追设备及活动流。最后从 Vendor HAL、DSP 和台架采样做交叉验证。调试字段和权限随构建而异。台架测后排是否受影响时，记录后排设备的输出电平和音区内的声学结果，便于区分数字串路与车厢内的声学泄漏。 [AOSP Automotive Audio Overview](https://source.android.com/docs/automotive/audio)

关联阅读：[AAOS 音频入门](03-android.md) · [MCU 音频与功放控制](04-mcu.md) · [ASoC 与 TDM 集成](10-asoc-board-integration.md)

[Android Audio HAL 深挖](23-android-audio-hal-streams.md) 介绍端口、流生命周期与输出线程的版本差异。
