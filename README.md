# BlackEngine-TeamVoice：开黑语音底层核心

本独立包是纯 Wang、AOT-ready 的**语音核心库**，不包含麦克风采集、扬声器渲染、编解码器实现、网络传输或任何平台音频后端。它只负责确定性会话状态、房间成员、PTT/VOX 门控、固定帧信封、抖动缓冲、丢包/乱序统计、定点增益与宿主桥接契约。真实音频设备与网络必须由宿主按本文档注入。

## 模块与 AOT 边界

| 文件 | 职责 |
|---|---|
| `src/Const.wang` | 协议常量、状态/模式编号、Q16 定点标尺、宏名 `FEATURE_TEAMVOICE`、桥接结果文案 |
| `src/Frame.wang` | `FramePacket`、固定 336 字节帧打包/解包、PCM16 样本读写、int64 Q16 定点增益 |
| `src/Types.wang` | `Member`、`BridgeResult`、`AudioBridge` 描述符、有界抖动环 `JitterBuffer` |
| `src/Session.wang` | `Session` 类及全部状态机/成员/PTT/VOX/丢包乱序/`Step` 方法 |
| `src/Bridge.wang` | 宿主桥接门面（未绑定时显式 `unsupported`） |
| `src/Lib.wang` | 包入口与统一转发 API |

- 独立入口 `src/Lib.wang`，包版本 0.1.0，无第三方依赖。声明 Wang 1.0.11 与 BlackEngine >=0.5.0（最低要求，不代表未来版本已经实际验收）。公共模块别名采用 PascalCase，使用 `const` 和 `var` 的当前所有权语义。
- 严格所有权下可变状态通过类方法与 `self` 修改；容器元素返回时显式复制（`CopyPacket` / `CopyMember` / `CopyBytes`），无悬垂借用。状态类可在 VM、native 测试与 `build-bin` AOT 之间同源码编译。
- 模拟入口统一为 `Step(s, dtTicks)`（或 `JitterBuffer.Step(dtTicks)`）：`dtTicks` 为唯一时间源，不读墙钟、不读随机源、不访问设备。同一初始状态 + 同一 tick 序列得到同一输出与统计。

### 状态机与帧格式

状态编号：`0 idle → 1 joining → 2 joined → 3 room ↔ 4 muted → 5 leaving → 0 idle`。`Join` 设置 `DeadlineTick = Tick + 50`，`Step` 到点转 `joined`；`EnterRoom` 进入 `room`；`SetMuted` 在 `room`/`muted` 间切换；`Leave` 设置 `DeadlineTick = Tick + 20`，`Step` 到点清理房间、成员与抖动环并回到 `idle`。非法转移返回 `false` 并记录 `LastError`。

固定帧长 336 字节（1 tick = 1 ms，16000 Hz，10 ms / 160 样本 PCM16 单声道）：

| 偏移 | 长度 | 内容 |
|---|---|---|
| 0–1 | 2 | magic `T V`（84, 86） |
| 2 | 1 | version = 1 |
| 3 | 1 | codec：1 = OPUS，2 = PCM16 |
| 4–7 | 4 | sequence（uint32 LE） |
| 8–11 | 4 | 时间戳 ticks（uint32 LE，来自 `Session.Tick`） |
| 12–13 | 2 | 标志位加权和：1 priority、2 PTT、4 VOX、8 end-of-talk |
| 14–15 | 2 | payload 长度 = 320 |
| 16–335 | 320 | PCM16 LE 固定载荷 |

标志使用加法和 `/` `%` 算术测试，不使用位运算。`ApplyGainQ16` 对每个 int16 样本做 `(sample * gainQ16 + 32768) / 65536`（负值对称四舍五入），再截断至 `[-32768, 32767]`；`gainQ16` 限幅 `[0, 262144]`（Q16，65536 = 1.0）。VOX 门槛为进入 4096、退出 2048，保持 120 ticks。

### 抖动缓冲与丢包/乱序

`JitterBuffer` 预分配 `Capacity` 个 `FramePacket` 槽（默认 16，播放目标深度默认 3），槽按 `Seq` 升序，头始终是最旧可播放帧。已满时丢弃头部最旧帧（`DroppedOldest`），不再分配内存。重复返回 `1`，已过期/过旧返回 `2`，触发 drop-oldest 返回 `3`，正常入队返回 `0`。`Step(dtTicks)` 累积到 10 ticks 才至多播放一帧，欠载记 `Underruns` 且不补发历史帧。

`SubmitFrame` 按会话级 `ExpectedInSeq` 统计 `LostFrames`（单次缺口封顶 64 并记 `loss:resync`）、`ReorderedFrames`、`DuplicateFrames`、`DroppedOldest`、`DroppedLate`；只把被抖动环接收的帧计入成员 `Speaking`/`LastSeq`。

## 宿主桥接契约（不伪造麦克风或网络音频）

未注入宿主桥时，`Capture` 与 `Render` **总是**返回：

```text
Supported = false, Code = 0, CapturedFrames = 0, RenderedFrames = 0
Message = "unsupported: platform audio bridge not bound"
```

宿主按以下顺序接入真实设备：

1. 用 `NewBridgeDescriptor(name, captureHandle, renderHandle)` 构造 `AudioBridge` 描述符。`CaptureHandle` / `RenderHandle` 是宿主自管的不透明整数，核心不解释、不解引用、不打开设备。
2. 调用 `BindBridge(session, descriptor, name)`：核心复制描述符标量字段并记 `bridge:bind:<name>` 事件；`Ready=false` 或空名拒绝。
3. 宿主读取 `session.Tick`、`session.GainQ16` 与 `session.Bridge.CaptureHandle`，用平台 API 采集真实 PCM；调用 `BuildOutboundFrame(session, pcm, endOfTalk)` 获得带序号和 tick 时间戳的 336 字节包，交由宿主真实传输层发送。
4. 收到远端包后调用 `SubmitFrame(session, senderId, data)`，由 `Step(session, dtTicks)` 驱动播放时钟；宿主对播放帧调用 `PrepareRender(session, packet)` 得到应用了成员定点增益的 PCM，再写到 `RenderHandle` 对应的真实输出设备。

绑定后 `Capture` / `Render` 返回 `Supported=true, Code=3, Message="host_bridge_active: platform host owns capture/render"`，`CapturedFrames` / `RenderedFrames` 仍为 0——核心**不生产也不消费**真实音频样本；实际字节流由宿主完成。渲染无效帧返回 `Code=2, Message="invalid_frame"`。

## 可选宏门控

公开常量 `FEATURE_TEAMVOICE = "FEATURE_TEAMVOICE"`（`FeatureMacroName()` 可查询）。外部引擎可使用显式宏门控本独立包，当前没有声明已集成进默认玩家包。未启用或未绑定真实宿主时不得假装支持语音。

## 多平台说明（App + 小游戏）

- **桌面 / 移动 App（Windows、macOS、Linux、Android、iOS）**：核心 Wang 库当前检查点已在 Apple Silicon macOS 官方 1.0.11 中通过原生 AOT；其他平台需分别验收。真实采集与渲染由各平台宿主桥实现（例如 Windows WASAPI、macOS CoreAudio、Android Oboe/AAudio、iOS AVAudioSession + AudioUnit）。核心规则一致，设备权限、后台中断和音频会话分类属于宿主职责。
- **微信 / 抖音小游戏**：核心仍为纯 Wang 逻辑，可随 WBC / AOT 分发；宿主需提供小游戏平台允许的原生音频录制/播放接口（不得降级为 WebView 或 HTML），并通过同一 `AudioBridge` 描述符合入。抖音仅允许 WebGPU 图形策略，与音频桥独立； AppID 不是凭据，认证材料不得写入包内。
- **线上热更**：仅下发签名 WBC / 元数据 / 资源并校验 target、WBC ABI、布局哈希、证书链与 anti-rollback；不向发布包下发 native slab、动态库或 JIT 映像。iOS/iPadOS/macOS 线上热更必须纯解释执行，禁止 `PROT_EXEC`、下载代码 `dlopen` 和 JIT。语音核心自身不加载任何代码。

## 验证与未验证边界

核对官方 Wang 1.0.11 发行摘要，使用 CWANG=0，在包根目录执行：

```sh
wang check . --ownership
wang check tests/Harness.wang --ownership
wang test tests --strict -j1
wang test tests --strict -j1 --wbc
wang test tests --strict -j1 --native
wang run tests/Harness.wang
wang build-bin tests/Harness.wang --backend native --no-plugins --target macos --out build/harness
```

当前 Mac ARM64 真实验收：主入口 6 模块 124 函数、Harness 7 模块 126 函数，严格所有权均零诊断。5 个独立合成测试文件 Source、WBC、native 各 14/14，无失败/无不支持。纯原生 Harness Mach-O arm64 在空 PATH 执行，和 Source 输出完整字节相同：`teamvoice ok digest=8971542768620064720 played=22 out=24 in=24 events=8`（stdout SHA256 2bcd8deb21bb5fb3b260e20ef7aa648f495a76818244787173bd8bb64d84a8c9）。无真实音频和网络。

**未验证 / 明确不支持**：

- 未绑定任何真实麦克风、扬声器、系统音频会话或网络传输；不存在真实录音或远端语音流。
- 未做真实 OPUS 编解码：帧头仅声明 `CODEC_OPUS`/`CODEC_PCM16`，载荷按固定 PCM16 帧打包；实际编码由宿主传输层负责。
- 尚未实现 Windows / macOS / Linux / Android / iOS 与微信/抖音小游戏的宿主桥、设备权限、回声消除、降噪、DTX、加密、信令或服务端混音。
- 尚未在真机、模拟器、耳机或浏览器小游戏宿主上验证延迟、丢包恢复与可懂度；这些项在宿主桥接入后按各平台文档单独验收。
