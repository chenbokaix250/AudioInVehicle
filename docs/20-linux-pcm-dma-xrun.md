# Linux PCM 与 DMA 深挖：缓冲水位、调度与 XRUN

车机播放音乐时偶尔断音，日志里出现 ALSA 的 `-EPIPE`。下一步要确定应用没有按时补充样本，还是 DMA 位置异常、外设断钟或下游处理失去同步。本章以 48 kHz、双声道 PCM 的普通硬件播放为例，沿着应用、ALSA、DMA 和 I²S/TDM 控制器解释如何定位。

以下接口基于 ALSA PCM 文档及阅读时的 Linux 上游 DMAengine 实现。具体 BSP 可能使用自有 DSP、独立共享内存或其他 DMA/PCM 组件。缓冲参数与时序案例为教学数据，尚未在产品板上测量。

## 1. 两个指针如何跟踪一段 PCM

```mermaid
flowchart LR
    App["应用 / HAL：生成并提交 PCM"] --> Ring["ALSA 环形缓冲"]
    Ring --> DMA["DMA：从内存向外设搬运"]
    DMA --> FIFO["音频控制器 FIFO、串行接口"]
    FIFO --> HW["Codec、DSP 或功放"]
    DMA -.->|"周期通知与位置"| Core["ALSA PCM core"]
    Core -.->|"可写空间及唤醒"| App
```

| 对象 | 在本例中的含义 |
| --- | --- |
| `appl_ptr` | 应用已经提交到环形缓冲中的数据位置 |
| `hw_ptr` | PCM core 根据驱动报告的硬件进度维护的位置 |
| `buffer_size` | 缓冲区总容量，以 PCM 帧为单位 |
| `period_size` | 通常对应硬件报告进度的一个周期 |
| `avail` | 对播放而言，是应用当前可继续写入的帧数 |
| `delay` | 以帧表示的排队播放延迟，依 PCM 实现和驱动报告的链路延迟而定 |

在普通运行中的硬件 PCM 理想模型中，按解卷后的累计进度计算，播放待消费帧数为 `appl_ptr - hw_ptr`，可写帧数为缓冲容量减去待消费帧数。应用通过 `snd_pcm_writei()` 写入交错 PCM，或使用 mmap 取得区域后通过 `snd_pcm_mmap_commit()` 提交，ALSA 才能更新对应应用进度。硬件的位置通常会经过缓冲回绕，调试时注意驱动返回的位置和 PCM core 的累计位置。

例如环形缓冲有 960 帧，设累计写入 1100 帧、累计硬件消费 800 帧，则仍有 300 帧待消费，660 帧可写。此时写入位置模 960 是 140，硬件位置模 960 是 800。实际 API 在缓冲边界、状态和插件路径上还会考虑自己的规则，应用应查询状态而非直接相减两个来源不明的数值。 [ALSA PCM 接口](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html) · [ALSA PCM Timestamping](https://docs.kernel.org/sound/designs/timestamping.html)

## 2. 先算缓冲，再看启动约束

设 PCM 采用 48 kHz、双声道 S16_LE 交错存储，每帧 4 字节。

| 参数 | 本例值 | 时间与容量 |
| --- | ---: | --- |
| period_size | 240 帧 | 5 ms，960 字节 |
| buffer_size | 960 帧 | 20 ms，3840 字节 |
| avail_min | 240 帧 | 达到该可用空间时具备相应的应用传输条件 |
| start_threshold | 720 帧 | 自动启动前的预填示例为 3 个 period，即 15 ms |

`hw_params` 用来协商采样率、声道、访问方式、样本格式与缓冲大小等能力，`sw_params` 则控制启动、停止和可用空间通知等行为。实际支持的值要从打开的 PCM 查询。Period 并不直接决定应用每次必须写多少帧，应用要处理部分写入、阻塞或 `-EAGAIN` 等结果。预填阈值提高会增加启动之前的缓冲量，但对首声和后续可用余量的影响还要结合真实水位。 [ALSA PCM 参数与状态](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)

假设启动时已经排队 720 帧，硬件此后以 48 帧/ms 连续消费，并且暂时没有新数据写入。

| 启动后的时间 | 已消费 | 仍待消费 |
| ---: | ---: | ---: |
| 0 ms | 0 帧 | 720 帧 |
| 5 ms | 240 帧 | 480 帧 |
| 10 ms | 480 帧 | 240 帧 |
| 15 ms | 720 帧 | 0 帧 |

理想情况下，15 ms 后原有样本已经用完。若在 12 ms 及时写入 240 帧，旧水位 144 帧会增加为 384 帧，此时后续连续消费还有 8 ms 余量。如果没有及时补足数据，继续播放便可能触发 underrun。在录音方向，硬件不断填入而应用取走太慢，缓冲最终会 overrun。

实际触发 XRUN 的时间受驱动的位置报告、停止阈值和 FIFO 状态等影响。这个例子解释水位与时限之间的关系。

## 3. 沿内核代码找到 DMA 与周期通知

普通循环 DMA 方案会按如下顺序把 PCM 缓冲交给 DMA 控制器。平台需要设置外设地址、传输方向以及相应 DMA 宽度、突发长度与内存区域。

| 关键动作 | 通用实现入口 | 排查时对照 |
| --- | --- | --- |
| 创建循环传输 | `dmaengine_prep_dma_cyclic()`，描述总缓冲与 period 字节数 | DMA 请求、方向与外设 FIFO 是否相符 |
| 提交并启动 | `dmaengine_submit()` 与 `dma_async_issue_pending()` | 触发之后 DMA 是否实际进入传输状态 |
| 进度通知 | 驱动达到规定边界时调用 `snd_pcm_period_elapsed()` | 周期通知时间、硬件位置、应用何时被唤醒 |
| 查询位置 | PCM 的 `pointer` 回调，通用 DMAengine 实现读取硬件转移状态 | 驱动返回的帧位置是否与实际 DMA 进度一致 |

在上游 `sound/core/pcm_dmaengine.c` 的普通 DMAengine 路径，`snd_dmaengine_pcm_trigger()` 启动时准备循环描述符。周期完成回调会更新其软件记录的位置并通知 PCM core。实际 `pointer` 的精度依赖驱动和 DMA 控制器能力。新驱动通常应核对支持的 residue 机制，内核源码也注明仅依靠周期软件计数的 no-residue 回调可能不可靠。 [Linux DMAengine Client API](https://docs.kernel.org/driver-api/dmaengine/client.html) · [上游 PCM DMAengine 实现](https://github.com/torvalds/linux/blob/master/sound/core/pcm_dmaengine.c)

应用完成写入、DMA 完成一次搬运和扬声器发声对应不同的时间点。DMA 可能突发搬运，控制器 FIFO 还有数据，随后还会经过 DSP、功放以及声学传播。ALSA timestamping 文档区分应用、DMA、串行链路及模拟输出的时间参考，查询实际支持的 timestamp 类型，再结合录波判断完整链路延迟。 [ALSA PCM Timestamping](https://docs.kernel.org/sound/designs/timestamping.html)

## 4. 观察 XRUN，并验证恢复

在支持 ALSA proc 接口的调试板上先确认卡号、PCM 设备和子流编号。以下命令只读取示例 PCM 的运行状态。播放过程中采样才可以与业务日志对照。

```bash
cat /proc/asound/pcm
cat /proc/asound/card0/pcm0p/sub0/hw_params
cat /proc/asound/card0/pcm0p/sub0/sw_params
cat /proc/asound/card0/pcm0p/sub0/status
```

部分调试内核启用了 `CONFIG_SND_DEBUG` 与 `CONFIG_SND_PCM_XRUN_DEBUG`，可提供 `xrun_debug`。如果要捕捉调度变化，可查看 tracefs 的 `available_events`，按可用事件将调度唤醒、线程运行、DMA 通知和故障时间对齐，并评估跟踪本身的开销。 [Linux ALSA Proc Files](https://docs.kernel.org/sound/designs/procfile.html) · [Linux Event Tracing](https://docs.kernel.org/trace/events.html)

| 现象 | 优先交叉检查 |
| --- | --- |
| 应用写入间隔突然拉长，硬件位置按稳定速率推进，水位降到零 | 调度唤醒到实际运行的延迟，阻塞锁、文件解码或其他高负载工作 |
| 位置跳跃、周期通知丢失、FIFO 错误 | DMA residue、控制器状态和 IRQ，必要时对照 BCLK/FS 实测频率 |
| 跨时钟域缓冲持续单向漂移 | 同一时间基准下的生产和消费速率、重采样和时钟恢复 |
| ALSA 正常运行，但物理声音中断 | DSP 路由、传输、功放静音与故障寄存器，结合声学输出判断 |

应用收到 `-EPIPE` 时应记录 XRUN 位置与时间。ALSA 提供 `snd_pcm_recover()` 作为常见流错误恢复入口。恢复成功后按应用策略重新准备和提交播放数据，必要时重新预填及启动。还需重建相应媒体时间轴、确认是否丢失过期样本，并处理仍在进行的业务提示。错误返回、重新开始的 PCM 以及扬声器真正恢复应分别记录。对于系统 suspend，常见的是 `-ESTRPIPE`，处理按设备恢复能力决定。 [ALSA PCM 状态与错误说明](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)

可用受控的持续负载、暂停生产样本和已支持的 XRUN 注入接口复现实验。记录最小水位、应用最大补充间隔、XRUN 次数、恢复时间和声学中断长度，并用多个缓冲配置重复比较。对于主机重启期间的独立提示音，还需验证其路径的资源是否仍可用。

关联阅读：[Linux 音频入门](08-linux-audio-bringup.md) · [ASoC 板级集成](10-asoc-board-integration.md) · [音频台架测量](19-audio-bench-measurement.md)。

独立采样时钟引起的长期缓冲水位变化与转换方法见 [时钟漂移与 ASRC](22-audio-clock-drift-asrc.md)。
