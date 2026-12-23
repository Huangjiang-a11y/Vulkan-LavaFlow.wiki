# 验证与诊断

### Vulkan 验证层（`lavaflow.validation`）

加上 `-Dlavaflow.validation=true` 即可让 LavaFlow 请求 Khronos 验证层与 `VK_EXT_debug_utils`。该开关对两个
后端都生效：Minecraft 适配器（`LavaFlowVulkanContext`）与独立渲染器（`LavaFlowRenderer`），两者都把验证层
消息以 `[LavaFlow Vulkan validation]` 前缀打到 stderr。

设计上，**一项无法被满足的请求会被报出来，而不是被丢掉**：

| 情况 | 输出 |
| --- | --- |
| 层与调试扩展均可用 | `INFO: Vulkan validation enabled through the VK_LAYER_KHRONOS_validation layer` |
| 层不可用 | `WARNING: lavaflow.validation is set, but the VK_LAYER_KHRONOS_validation layer is not available, so this run will not be validated.` |
| 调试扩展不可用 | `WARNING: VK_EXT_debug_utils is unavailable, so validation messages have no way of reaching the log` |

**所以"没有验证层消息"并不等于"没有问题"**：要确认它真的在验证，必须看见那条 INFO。曾经有一版实现是静默的——
开关打开、什么都不发生，读起来与"验证通过"完全一样。

Linux 桌面上需要**单独安装层本身**，只装驱动不够：

```sh
sudo apt-get install vulkan-validationlayers
```

**Android 上目前用不了。** 实测环境（见"已实测环境"）里既没有验证层也没有 `VK_EXT_debug_utils`，开关在移动端
只会打印上面那两条 WARNING。要在手机上拿到验证输出，需要自行把验证层按 arm64 装进设备。

验证层的覆盖范围就是这次运行**真正做过的事**：

- 它能覆盖 `createInstance → selectDevice → createDevice → createSurface` 这段：`LavaFlowVulkanContextTest`
  会在验证层下真的走一遍（2026-10 实测：MC 侧 69 个用例全过、0 跳过，**0 条验证消息**）。
- 它**不能**用来判定 descriptor 路径是否 API 干净：独立 smoke 渲染器（`src/main/java/dev/lavaflow/vulkan/`）
  没有任何 descriptor 代码，现有用例也不驱动 `LavaFlowRenderPass.pushDescriptors`。本地要走到那次崩溃
  所在的调用（`vkUpdateDescriptorSets`），只能新写一个真设备用例把 `LavaFlowRenderPipeline` +
  `LavaFlowRenderPass` 跑起来。


### 在桌面上复现移动端画像（`lavaflow.baselineDevice`）

`-Dlavaflow.baselineDevice=true` 把选中的设备描述成"除 `VK_KHR_swapchain` 外什么都没有"的样子：dynamic
rendering、push descriptors、multi-draw indirect、非 solid fill mode、顶点属性除数一并置为不可用。它存在的目的
是在桌面上走通 LavaFlow 为移动端准备的回退路径，而不必每次真机试。

五项各自还有独立的开关（`lavaflow.forceDescriptorSets`、`lavaflow.forceLegacyRenderPass`、
`lavaflow.forceNoMultiDrawIndirect`、`lavaflow.forceNoVertexAttributeDivisor`、`lavaflow.forceNoFillModeNonSolid`），
用于单独隔离一条路径。

实测的 vivo PD1962 / Mali-G76 上报的能力集与此**完全一致**（五项全 false），所以这个开关是那台设备的忠实模拟。


### 资源 churn 的实测基线（`lavaflow.frameStats`）

`-Dlavaflow.frameStats=true` 每周期汇总一行计数器，用来看“有没有东西在每帧被创建/退役”。字段分两类，改动时别弄混：**描述前端行为的一律只加不减**（binds、rebind、uniform 变化、vertex bind 调用——藏掉重复调用等于把温度计砸了），**只有真录进命令缓冲的才允许变小**。`gpu_ms` 是唯一来自 GPU 的数字，其余全是 CPU 录命令次数——它是“还有没有优化空间”的尺子：帧长由较慢的一侧决定，没有 `gpu_ms` 时“少录了 N 条命令”只是陈述的一半。设备不能计时时该字段是 `-`，不要读成 0。

`pass_splits_per_frame` 是渲染通道被中途拆开重开的次数：通道的第一个 draw 不该拆（`ensureBegun` 已在 begin 前转换采样纹理），这个数只在“通道已开、又绑了一张没采样过的纹理”时涨；在 tiled GPU 上一次拆开是一次 tile 回写加重载。

Mali-G76 实测（渲染距离 2 区块，故 fps 不代表正常视距）：加载期 `retired_view≈24.8/帧`、`invalidations≈24.85/帧`——一次性资源加载摊在几秒里；稳态主菜单 `retired_buffer≈12.2/帧`、`invalidations=0.00`——完全不碰 descriptor 缓存；世界内两者均归零、descriptor 稳态 churn 不存在（2026-10-02 两轮复现，UUID `7f1f48a`）。

加载期那批 churn 的身份已实测清楚：`retired_texture` 与 `retired_view` 逐位相等、`partial_clears=0.0`、尺寸/RGBA8_UNORM/mips=1/layers=1 与 `ReloadableTexture.doLoad` 字节码逐项吻合；第二轮按名字确认是逐张 PNG 资源名（`block/…`、`item/…`，绝大多数恰好 1 次；`minecraft:missingno` 12 次是唯一多次的占位）。结论：加载期的 view/descriptor churn 是 Minecraft 重载纹理资源造成的，加载结束归零——既不是泄漏，也不该由 LavaFlow 回收。`top_retired_view` 分布是平的（约 3200 个身份各一次），只列前三说不清，故加了 `(distinct=N)`。

唯一一次抓到 LavaFlow 自己制造的 churn：打开物品栏前后 `partial_clears×2 == retired_view` 逐位成立，身份是 `UI items atlas`/`depth`——`clearColorAndDepthTextures` 每次造两个临时 view，属于我们自己。代价有限（不碰 descriptor 缓存、≤1 次清屏/帧、只在图集重建时）。


### F3 上的 GPU 时间（`lavaflow.debug` 条目）

装了这个模组，F3 上会多出一行自己的 GPU 读数：

```
GPU (LavaFlow): 12.69 ms, 98% of a 12.88 ms frame
```

**比例才是要读的数**：接近 100% 说明 GPU 在顶着这一帧，那么 CPU 侧再省命令也换不来帧率；明显小于 100%
（且帧率没被 60 上限锁住）才是 CPU 受限度。这是 0.1.5 起 `report` 里那个 `gpu_ms` 的同一份数据，只是搬到
眼前——Minecraft 自己那栏 GPU% 来自前端自己 poll 的 timer query，在 Mali 上会算出负数，所以两栏并排放着，
谁不可信一眼可见。

它是一个**独立的调试条目**（`lavaflow:gpu_time`，分类 RENDERER），不是往 Minecraft 那行后面追加的一行：
追加等于写进别人的集合，而那个集合可能已被别的模组换成拒绝写入的实现（固定长度列表在渲染期抛
`UnsupportedOperationException` 是真实发生过的事故），也没法让使用者把这一行关掉。作为条目它出现在调试
选项屏里，可以像其它条目一样开合。

几个实现上的取舍：

· 注册走的是 Minecraft 自己的私有 `register(Identifier, DebugScreenEntry)`（`@Invoker`），和它自己的条目
  同一条路——没有官方口子：`fabric-debug-api-v1` 只管实体调试订阅，`allEntries()` 返回的是
  `Map.copyOf` 副本，`PROFILES` 是 `Map.of` 不可变。
· 默认状态用 `putIfAbsent(IN_OVERLAY)` 加在 `resetStatuses` 末尾：不在 profile 里的 id 状态默认是 NEVER，
  只注册等于看不见；用 `putIfAbsent` 而不是 `put`，是为了不覆盖使用者自己保存的选择（`resetStatuses` 是
  `clear` + `putAll`，保存过的自定义状态会覆盖 profile）。
· 注册与状态写在同处，且**注册失败就不写状态**：重建启用列表时会拿每个启用 id 去 `getEntry()` 查，有状态
  没条目等于在 Minecraft 自己的代码里空指针。这个功能不能把自己变成崩溃源。
· 它单独占一个 `lavaflow-debug.mixins.json`，**`required: false`**：诊断功能不该有能力让游戏启动失败，配置
  真出问题只在日志里留一条警告，那一行不出现而已。
· 数据侧的滚动窗口（120 帧的 GPU 样本与帧间隔）**不看 `lavaflow.frameStats` 开关**：F3 打开时每帧都要有数，
  只在传了 JVM 参数时才存在的读数是"要用的时候恰恰没有"的典型。采样本身是常开的（时间戳每帧本来就在写），
  所以这一行不增加每帧开销。

`tools/check_mixin_targets.py <minecraft-merged-deobf.jar>` 按 javap 核对每个 Minecraft 目标的 `@Mixin`/
`@Inject`/`@Shadow`/`@Accessor`/`@Invoker` 名字与静态形式，外部模组目标按名字跳过；CI 会在构建后跑它。
mixin 目标漂移编译期无感、只有启动时才炸，这个脚本就是为这件事存在的。


## 日志：不带 `-D` 参数时会打印什么

没有每帧无条件打印的日志。性能行（`[lavaflow:frame]` / `[hot]` / `[map]` / `[gpu]` / `[draw]`）
全在 `-Dlavaflow.frameStats=true` 后面；其余诊断是"每个标签只打一次"的一次性输出。

一次典型会话（960 行日志里属于本模组的约 55 行）：

| 行 | 条数 | 触发条件 |
| --- | --- | --- |
| `[pass] ...` | 25 | 每个通道标签第一次建通道时一行 |
| `[bind] ...` | 28 | 每条管线第一次绑定时一行 |
| `[split] ...` | 1 | 通道被拆时 |
| `[cache] ...` | 2 | 进程启动/退出各一行 |
| `[pipe] ... 编译耗时` | 0～8 | 单条管线编译超过 50ms（首次启动、换画质设置时才有） |

真机上那 8 条 `[pipe]` 出现在新实例第一次启动——`lavaflow-pipeline-cache.bin` 还不存在，全部重编。
第二次启动应当消失；如果还在，说明缓存没被用上或画质设置变了。
