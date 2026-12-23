# Android Automotive 音频

AAOS 运行在车机上。典型播放链路是应用携带 `AudioAttributes` 的音轨 → Android 音频策略选择逻辑设备 → AudioFlinger 输出 → Audio HAL → 本地 ALSA、DSP 或远程功放链路。实际输出也可能走 direct 或 offload 路径，具体要核对设备能力和配置。

| 层 | 作用 |
| --- | --- |
| CarAudioService | 处理车载焦点交互、音区、音量组，以及上下文到设备的配置 |
| Core Audio HAL | 将 Android 的音频流交付给底层实现，承接实际播放和录音 |
| AudioControl HAL | 在受支持的版本和实现上处理车载控制交互，如外部焦点、设备闪避降音、静音及增益变化 |
| DSP 或外部混音器 | 按系统设计混合 Android 和外部音源，落实物理路由、定向播放和增益 |

## 从应用用途追到扬声器

以主驾导航为例，应用使用导航对应的 usage。动态路由配置下，先核对该 usage 所映射的 CarAudioContext，再查 `car_audio_configuration.xml` 中所在音区、音量组和输出设备地址。以 `bus_nav` 为示例，地址要与 Android Audio Policy 暴露的端口对应，随后要追踪 vendor HAL 和 DSP 如何把它送到主驾扬声器。地址名称由项目约定。

焦点是交互策略，路由是样本的路径。导航获得焦点之后，可能与媒体并播并触发 ducking，结果取决于焦点交互、应用及车厂实现。若媒体和导航已混为一路，后端仅得到混合样本，通常无法从该数据中独立调整原始媒体流。需要分别调节时，可以把它们送到独立端口或在混音前执行策略。

外部收音机等媒体源可以由 Android 应用代表其请求焦点。对于有严格时序和可用性要求的提示音，整车架构可以把生成与混音放在 Android 音频栈之外，同时按需同步车机的降音或静音状态。

双音区配置、导航并播与降音恢复的完整示例见 [AAOS 多音区专题](11-aaos-zones-routing.md)。

## 调试入口

```bash
adb shell dumpsys car_service
adb shell dumpsys media.audio_policy
adb shell dumpsys media.audio_flinger
```

先用焦点与当前用户/音区信息确认业务选路，再核对设备地址和物理输出线程，最后看 vendor HAL、DSP 和功放状态。各版本和产品构建的 dump 字段、权限和服务实现可能不同。

## 资料

- [AOSP Automotive Audio Overview](https://source.android.com/docs/automotive/audio)
- [AOSP Car Audio Configuration](https://source.android.com/docs/automotive/audio/audio-policy-configuration)
- [AOSP Audio Focus](https://source.android.com/docs/automotive/audio/audio-focus)
- [AOSP AudioControl HAL](https://source.android.com/docs/automotive/audio/audio-control-hal)
- [AOSP Volume Management](https://source.android.com/docs/automotive/audio/volume-management)

关于外部收音机的 Broadcast Radio HAL、音源接入与业务切换，见 [车载收音机与外部媒体源](25-radio-external-media.md)。
