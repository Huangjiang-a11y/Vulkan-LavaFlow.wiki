# 实测数据、状态与历史问题

## 实测数据（Exynos 980 + PanVK）

| 场景 | 后端 | fps | `p50` | 备注 |
| --- | --- | --- | --- | --- |
| 填充压力（渲染距离 8） | LavaFlow 动态渲染 | 34.4 | 29.10 / 29.03 ms | 两次相隔 19 分钟，数值一致 |
| 同上 | LavaFlow 旧版渲染通道 | 32.7 | 30.55 ms | 屏障 12.8 条 vs 9.6 条，**差 1.45 ms（约 5%）** |
| 同上 | 原版 Vulkan 后端 | 34～35 | — | 外部 FPS 显示读数 |
| 同上 + Mellow v3.5.1 光影 | 原版 Vulkan 后端 | **7** | ~143 ms | 技术上能跑，体验不可用 |
| 渲染距离 32 | LavaFlow 动态渲染 | 13.6 | 73.65 ms | 见下节 |

**结论要诚实写**：动态渲染在这台设备上相对旧渲染通道确有 5% 的收益，但**整体与原版后端基本持平**。LavaFlow 的意义不是更快，而是让**不支持 dynamic rendering 的 1.1 设备**也能跑起来。

压测局一帧只有 `binds=11.6 records=10.6 barriers=9.6 indirect=469`，却要 29 ms —— CPU 侧已经薄到可忽略，瓶颈是纯填充。

### 32 区块的性能悬崖

| | 8 区块 | 32 区块 |
| --- | --- | --- |
| `binds` / 帧 | 11.6 | 78.1 |
| `records` / 帧 | 10.6 | 38.9 |
| 原生 indirect | 469 | 1521 |
| `p50` | 29.07 ms | **73.65 ms** |

命令数涨 6.7 倍，帧时间涨 2.5 倍。也就是说，从 8 区块往上加，**先撞上的是几何与过度绘制**，不是命令提交。这也解释了为什么"再往上堆区块"很快就不适合玩了。


### 32 区块的性能悬崖

| | 8 区块 | 32 区块 |
| --- | --- | --- |
| `binds` / 帧 | 11.6 | 78.1 |
| `records` / 帧 | 10.6 | 38.9 |
| 原生 indirect | 469 | 1521 |
| `p50` | 29.07 ms | **73.65 ms** |

命令数涨 6.7 倍，帧时间涨 2.5 倍。也就是说，从 8 区块往上加，**先撞上的是几何与过度绘制**，不是命令提交。这也解释了为什么"再往上堆区块"很快就不适合玩了。


## 每 draw 的固定开销（0.1.8）

26.4 的绘制路径上，每笔 draw 原本有两处固定成本：

1. `flushPendingBarriersIn` 外面套着 `MemoryStack.stackPush()`，而它自己第一行就是同样的判空。
   空队列时这笔压栈纯属白花，几千笔 draw 就是几千次。改成先用 `hasPendingBarriersIn()`（只读两个
   字段）判一下，空了连栈都不碰。
2. `pushDescriptors()` 每笔都要遍历当前管线的**全部** uniform 槽、逐个 `instanceof`，只为凑出
   "哪些纹理正被采样"这张表。这张表只在绑定变化时才变，而缓冲切片偏移每笔都换却不影响它。
   改成代计数器：绑定变化才重建。

真机读数（26.4 正式版，未锁帧）：

| | `p50` | `gpu` | fps |
| --- | --- | --- | --- |
| 改前 | 高于 `gpu` | 6.9～7.4ms | ~130 |
| 改后 | **7.46～7.52ms** | **7.28～7.43ms** | ~134 |

CPU 已经压到 GPU 之下。这意味着**继续削 CPU 不会再涨帧**——瓶颈翻到显卡侧了，而显卡侧是地形着色
（`Main` 通道）与后期链（`blur×5`），那是 Minecraft 自己的决定，不是后端能改的。


## 状态

LavaFlow 是实验性软件。渲染正确性与性能已在有限的桌面与 ARM64 设备上测试，但 Vulkan 驱动差异可能暴露设备特定问题。测试新构建时请保留一个已知可用的 JAR。

### 已实测环境

以下环境已完整运行（主菜单、资源重载、进入世界、Sodium 地形渲染）：

| 项 | 值 |
| --- | --- |
| 设备 | vivo PD1962（Exynos 980） |
| GPU | ARM Mali-G76，Vulkan 1.1.108，驱动 19.0.0 |
| 设备扩展 | 仅 `VK_KHR_swapchain` |
| 全部可选能力 | 均为 false（dynamic rendering / push descriptors / multi-draw indirect / 非 solid fill / 顶点属性除数） |
| 环境 | FCL 1.3.3.2，Java 25，Android 10（SDK 29） |
| 模组 | Fabric Loader 0.19.5，Sodium 0.9.2+mc26.3 |

第二台设备走的是**没有 Sodium** 的路径（`0.1.3-alpha (964c9f0)`），覆盖到的是原版云的绘制与 vanilla 的透明度阶段：

| 项 | 值 |
| --- | --- |
| 设备 | vivo PD2284（天玑 8100 / MT6896Z） |
| GPU | ARM Mali-G610 MC6，Vulkan 1.1.177，驱动 32.1.0 |
| 环境 | FCL 1.3.3.7，Java 25，Android 15（SDK 35） |
| 模组 | Fabric Loader 0.19.5，**无 Sodium**（只有 LavaFlow 一个模组） |
| 结果 | 0.1.3-alpha 上进入世界约 1 秒后崩溃（已定位并修复，见下）；关闭云渲染即可进入世界 |

第三组数据来自**外挂驱动**（同一台 Exynos 980，换成 Panfrost / PanVK），它同时是"能用上现代特性"的对照：

| 项 | 值 |
| --- | --- |
| 驱动 | Mesa 27.0.0-devel（PanVK），`device 1.3.368`，167 个扩展 |
| 关键能力 | `multiDrawIndirect=true`、`maxDrawIndirectCount=65535`、`pushDescriptors`、`fillModeNonSolid`、`vertexAttributeDivisor`，含 `VK_KHR_synchronization2` 与 `VK_KHR_dynamic_rendering` |
| 缺的能力 | 队列不报时间戳（`gpu=-`）；**没有 `VK_EXT_multi_draw`** |
| 结果 | 动态渲染 34.4 fps / 29.1 ms；旧版通道 32.7 fps / 30.6 ms；与原版后端持平 |

这套驱动上 Sodium 会把地形从"交错直接多绘制"降级成 indirect（缺 `VK_EXT_multi_draw`），因此每帧能看到 469（8 区块）到 1521（32 区块）条 indirect 记录——`packMultiDraw` 打包的正是这批降级记录。

它是目前**唯一**走到"原版云渲染 + 空顶点缓冲"那条路径的设备，也因此抓到了下面那个崩溃。

该设备会走 LavaFlow 的**全部回退路径**（旧版渲染通道、descriptor-set 而非 push descriptor、逐条 `vkCmdDrawIndexed` 而非 multi-draw），因此这些路径已有真机覆盖。尚未覆盖的是桌面驱动，以及具备上述可选能力的设备。 资源重载（连续三轮）在该设备上跑通，管线关闭→描述符集失效的路径每轮都会走到。

同一个 JAR（`0.1.0-alpha (64e8b68)`）后来在这台设备上又跑过一轮，JVM 参数带 `-Dlavaflow.validation=true`：
结果证实移动端无法启用验证层（日志里只有那两条 WARNING），其余表现一致——启动、建世界、渲染、退出码 0，无崩溃。

### 一次驱动崩溃的成因（Mali-G76，已修）

现象：进入世界后首次 lightmap 绘制时，驱动在 `vkUpdateDescriptorSets` 内原生崩溃；当时构建里有“复用 descriptor 写入结构体”的改动（`4c308d5`），一度被撤销（`20485cb`），撤销后同一设备 12 次进出世界 / 20,888 帧压力测试干净——但那个分析只比较了每条写了哪些字段，漏了“告诉驱动要读几条”。

成因：`WriteScratch.writes(count)` 只按 `capacity` 决定是否重建、从不调整 `limit`；LWJGL 把 `remaining()` 当作 `descriptorWriteCount`。于是某次推入的条数少于历史高水位时，驱动会被告知读取高水位条——多余槽位里是已销毁对象的陈旧句柄。特征（概率性、只在进世界时、崩在驱动读取写入结构体的瞬间）全部吻合。`WriteScratchTest.theDriverIsToldTheCurrentEntryCount` 在未修复版上直接失败（先推 8 条再推 3 条，驱动被告知读 8 条）。

现状：该改动已重加并把 `writes(count)` 改为让 `remaining()` 等于本次条数，`WriteScratchTest` 补两条用例钉住“计数”与“陈旧槽位仍在、只被计数挡住”。重加后复测：19 次进出世界、约 21,100 帧均正常退出。

### 云渲染的空顶点缓冲与 Mali-G610 的 SIGSEGV（0.1.3-alpha 崩溃，已定位并修复）

**现象**：vivo PD2284（天玑 8100，Mali-G610 MC6，驱动 32.1.0，Android 15，FCL 1.3.3.7）在
`0.1.3-alpha (964c9f0)` 上，进入世界约 1 秒后进程死亡，Java 层无异常。hs_err 的 `Problematic frame` 是
`libGLES_mali.so+0x1664004`，`siginfo` 为 `SIGSEGV / SEGV_MAPERR`，`si_addr=0x20`，寄存器 `R1=0`。

Java 栈把位置指得很准：

```text
GameRenderer.render
→ LevelRenderer.executeClassicTransparency
→ CloudRenderer.render
→ FrontendRenderPass.drawIndexed → LavaFlowRenderPass.drawIndexed
→ pushDescriptors → ensureBegun → vkCmdBindVertexBuffers
```

**成因不是"绑了已销毁的 buffer"，而是"绑了一个空句柄"。** `CloudRenderer.render` 的字节码里那一步是

```text
iconst_0            // slot = 0
aconst_null         // buffer = null
invokeinterface RenderPass.setVertexBuffer
```

云的几何走 `CloudFaces` / `CloudInfo` 两个 storage buffer，顶点槽位它从来不用，于是直接传 `null`。前端这个
`null` 的语义是**"别碰这个 binding"**，不是"绑一个空句柄"：Minecraft 自带的 Vulkan 后端在 `setVertexBuffer`
开头就 `if (buffer == null) return;`（字节码里 `ifnonnull` 之后紧跟 `return`），GL 后端同样跳过不绑。LavaFlow
却把它转成了 `VK_NULL_HANDLE` 交给驱动。

传 null 句柄本身**合法**——`VUID-vkCmdBindVertexBuffers-pBuffers-parameter` 的措辞就是 "valid or
VK_NULL_HANDLE"，`nullDescriptor` 特性只决定着色器能否读到零值——但 Mali 在**录制**这条命令时就解引用了它，
这与"崩在 `vkCmdBindVertexBuffers` 内部、根本还没走到 draw"完全吻合。

**为什么只有这一台崩**：Sodium 会替换云的绘制路径。另一台已实测的 Mali-G76 设备装了 Sodium 0.9.2，从未走到
这里；这台只装 LavaFlow，第一帧画云就撞上了。这也解释了"两台 Mali 设备只有一台崩"。

**修复**：`LavaFlowRenderPass.setVertexBuffer` 遇到 null 直接返回——不往待绑定表里放句柄，也不录命令，与
Minecraft 自带后端的语义一致（0.1.4-alpha 起）。同时新增 report 字段 `vertex_binds_per_frame`（真正录进命令
缓冲的 `vkCmdBindVertexBuffers` 条数），它让"前端要绑、后端没录"这件事在设备日志里可见。

### 顶点绑定的去重（0.1.7-alpha）

设备实测的 92.8 条/帧 `vkCmdBindVertexBuffers` 对应 92.8 次 draw：前端每画一次就把同样的槽位再绑一次。顶点
绑定是**命令缓冲的状态**——通道边界不影响它，我们也不解绑——所以"已经是它了"的请求可以直接丢掉。这跟
`setPipeline`/`setUniform` 是同一个问题，只是答案要问编码器而不是通道：绑定活过了录制它的那一趟，问通道就会
在下一趟白录一次。

计数器照老规矩分两侧：`vertex_bind_calls_per_frame` 记前端的每一次请求（一次不漏），`vertex_rebind_ratio` 是
其中重复的比例，`vertex_binds_per_frame` 才是真录进命令缓冲的条数——只有最后一个允许变小。**注意**：这个去重
对 GPU 受限的场景不产生帧率收益（设备实测 GPU 占帧 98.5%），它清掉的是 CPU 侧"万一哪天是 CPU 顶住"的那部分。

**测试**：`LavaFlowVertexBindElisionTest`（需要设备；断言分两侧，所以既不能多省也不能少省）：

· 对照 A（把去重关掉）：红在 `vertex_rebind_ratio` 的分子——重复请求数从 2 变 0。
· 对照 B（把绑定状态退回"每通道一份"，等价于把状态挂在通道而不是编码器上）：同样红——那正是这个测试存在的
  理由。两次对照都先撞上 repeats 那条断言（它排在最前），录制数的那条只是没走到。

**测试**：`LavaFlowNullVertexBufferTest` 直接驱动真实渲染通道——null slice 之后不得录任何顶点绑定，随后绑一个
真 buffer 必须录一条。第二条是负面对照，否则"没录"对一个从不计数的计数器同样成立。把修复反转回旧行为后，
该用例红在：

```text
null slice 的语义是别碰这个 binding，不是绑一个空句柄 ==> expected: <0> but was: <1>
```

**设备侧绕开**：关闭云渲染即可正常进入世界（已在该设备上确认，与"崩溃点在云的绘制里"一致）。

### 采样纹理的布局：默认只读，`-Dlavaflow.sampledReadOnlyLayout=false` 退回

0.1.7-alpha 里这是个默认关的实验；**0.1.8-alpha 起它成了默认行为**，因为真机验证的结果支持它。

· **默认（`SHADER_READ_ONLY_OPTIMAL`）**：采样纹理停在只读布局。Mali 的建议就是"着色器只读的纹理放这里"
  ——tiler 可以把它保持压缩在显存里；同时 barrier 的作用域从 all-commands 收窄到顶点/片元阶段（编码器里
  `sourceStageForLayout`/`destinationStageForLayout` 的那两个 case）。
· **退回（`-Dlavaflow.sampledReadOnlyLayout=false`）**：回到 `VK_IMAGE_LAYOUT_GENERAL`，即 0.1.6 的行为。
  一个属性、不用重编。该属性**只有显式写 `false` 才生效**，写别的（或根本不写）都是默认的只读布局——这样打错
  字不会悄悄换掉布局。

**凭什么翻默认**：一次真机 Mali-G76 会话开着验证层跑下来，**0 条验证层报错、画面无异常**，而且
`pass_splits_per_frame=0.00`、`barriers_per_frame≈17.4`（与旧日志的 18 相当）——**这个改动预期会坏的那个形态
（纹理在同一帧里既被渲染又被采样，于是多出往返转换）没有出现**。CI 里两条布局也都过一遍冒烟，所以退回那条路
不会变成没人走过的小路。

**还没量到的**：同场景下两个布局的 `gpu_ms` 对照。0.1.7 那次的数字来自另一个世界、另一个分辨率，和 0.1.5 的
基线不能相减。所以要定案就按这个来：**同一个场景、同一个位置各跑一次**（一次默认、一次加 `=false`），比
`gpu_ms`——帧率被上限锁住时不要用 fps 判断。那个退回开关同时也是这个对照的控制组。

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


### 已实测环境

以下环境已完整运行（主菜单、资源重载、进入世界、Sodium 地形渲染）：

| 项 | 值 |
| --- | --- |
| 设备 | vivo PD1962（Exynos 980） |
| GPU | ARM Mali-G76，Vulkan 1.1.108，驱动 19.0.0 |
| 设备扩展 | 仅 `VK_KHR_swapchain` |
| 全部可选能力 | 均为 false（dynamic rendering / push descriptors / multi-draw indirect / 非 solid fill / 顶点属性除数） |
| 环境 | FCL 1.3.3.2，Java 25，Android 10（SDK 29） |
| 模组 | Fabric Loader 0.19.5，Sodium 0.9.2+mc26.3 |

第二台设备走的是**没有 Sodium** 的路径（`0.1.3-alpha (964c9f0)`），覆盖到的是原版云的绘制与 vanilla 的透明度阶段：

| 项 | 值 |
| --- | --- |
| 设备 | vivo PD2284（天玑 8100 / MT6896Z） |
| GPU | ARM Mali-G610 MC6，Vulkan 1.1.177，驱动 32.1.0 |
| 环境 | FCL 1.3.3.7，Java 25，Android 15（SDK 35） |
| 模组 | Fabric Loader 0.19.5，**无 Sodium**（只有 LavaFlow 一个模组） |
| 结果 | 0.1.3-alpha 上进入世界约 1 秒后崩溃（已定位并修复，见下）；关闭云渲染即可进入世界 |

第三组数据来自**外挂驱动**（同一台 Exynos 980，换成 Panfrost / PanVK），它同时是"能用上现代特性"的对照：

| 项 | 值 |
| --- | --- |
| 驱动 | Mesa 27.0.0-devel（PanVK），`device 1.3.368`，167 个扩展 |
| 关键能力 | `multiDrawIndirect=true`、`maxDrawIndirectCount=65535`、`pushDescriptors`、`fillModeNonSolid`、`vertexAttributeDivisor`，含 `VK_KHR_synchronization2` 与 `VK_KHR_dynamic_rendering` |
| 缺的能力 | 队列不报时间戳（`gpu=-`）；**没有 `VK_EXT_multi_draw`** |
| 结果 | 动态渲染 34.4 fps / 29.1 ms；旧版通道 32.7 fps / 30.6 ms；与原版后端持平 |

这套驱动上 Sodium 会把地形从"交错直接多绘制"降级成 indirect（缺 `VK_EXT_multi_draw`），因此每帧能看到 469（8 区块）到 1521（32 区块）条 indirect 记录——`packMultiDraw` 打包的正是这批降级记录。

它是目前**唯一**走到"原版云渲染 + 空顶点缓冲"那条路径的设备，也因此抓到了下面那个崩溃。

该设备会走 LavaFlow 的**全部回退路径**（旧版渲染通道、descriptor-set 而非 push descriptor、逐条 `vkCmdDrawIndexed` 而非 multi-draw），因此这些路径已有真机覆盖。尚未覆盖的是桌面驱动，以及具备上述可选能力的设备。 资源重载（连续三轮）在该设备上跑通，管线关闭→描述符集失效的路径每轮都会走到。

同一个 JAR（`0.1.0-alpha (64e8b68)`）后来在这台设备上又跑过一轮，JVM 参数带 `-Dlavaflow.validation=true`：
结果证实移动端无法启用验证层（日志里只有那两条 WARNING），其余表现一致——启动、建世界、渲染、退出码 0，无崩溃。


### 一次驱动崩溃的成因（Mali-G76，已修）

现象：进入世界后首次 lightmap 绘制时，驱动在 `vkUpdateDescriptorSets` 内原生崩溃；当时构建里有“复用 descriptor 写入结构体”的改动（`4c308d5`），一度被撤销（`20485cb`），撤销后同一设备 12 次进出世界 / 20,888 帧压力测试干净——但那个分析只比较了每条写了哪些字段，漏了“告诉驱动要读几条”。

成因：`WriteScratch.writes(count)` 只按 `capacity` 决定是否重建、从不调整 `limit`；LWJGL 把 `remaining()` 当作 `descriptorWriteCount`。于是某次推入的条数少于历史高水位时，驱动会被告知读取高水位条——多余槽位里是已销毁对象的陈旧句柄。特征（概率性、只在进世界时、崩在驱动读取写入结构体的瞬间）全部吻合。`WriteScratchTest.theDriverIsToldTheCurrentEntryCount` 在未修复版上直接失败（先推 8 条再推 3 条，驱动被告知读 8 条）。

现状：该改动已重加并把 `writes(count)` 改为让 `remaining()` 等于本次条数，`WriteScratchTest` 补两条用例钉住“计数”与“陈旧槽位仍在、只被计数挡住”。重加后复测：19 次进出世界、约 21,100 帧均正常退出。


### 一次未解释的驱动崩溃（Mali-G76）

**现象**：渲染线程在**刚进入世界后的 lightmap 绘制**里，于驱动的 `vkUpdateDescriptorSets` 内部触发
`libGLES_mali.so` 原生崩溃（Java 层无异常，进程直接死）。当时构建里含一处"复用 descriptor 写入结构体"
的改动（`4c308d5`：把 `calloc` 出的 `VkWriteDescriptorSet` 与 info 结构体换成跨帧复用的堆缓冲）。

**当时的处置与它的漏洞**：`20485cb` 把它撤掉了（26.2 对齐于 `dc20fed`）。撤销后同一设备连续多轮运行干净，
其中包括一轮**反复进出世界 12 次、20888 帧**的压力测试——而"进出世界"正是崩溃发生的那个时刻。当时复读代码
得出的结论是"该改动与崩溃没有可解释的因果"：两版交给驱动的**字段**完全一致，每次 push 都重设
`sType / dstSet / dstBinding / dstArrayElement / descriptorCount / descriptorType`，未被该 entry 类型使用
的联合成员两版都是 NULL。

**那份分析有个盲点：它只比较了每个 entry 写了哪些字段，没有比较"告诉驱动要读几条"。**

**成因（2026-10-02 找到，已在本层证明）**：`WriteScratch.writes(count)` 只按 `capacity` 决定是否重建，
**从不调整 limit**；而 LWJGL 把 buffer 的 `remaining()` 当作 `descriptorWriteCount`
（`vkUpdateDescriptorSets` 的字节码里就是 `invokestatic Checks.remainingSafe(CustomBuffer)`），调用点又是把
整个 buffer 直接交给它。于是**一旦某次推入的条数少于此前的高水位，驱动被告知要读的条数就是那个高水位**——
多出来的槽位里是上一次 push 留下的 `dstSet` 与 buffer/image 句柄，可能指向早已销毁的对象。这解释了崩溃的
全部特征：概率性（取决于各次 push 条数的先后序列）、发生在刚进入世界时（各 pass 的条数在此变化）、崩在
驱动读取写入结构体的那一刻。

**证实方式**：在未修复的那版上，`WriteScratchTest.theDriverIsToldTheCurrentEntryCount` 直接失败：

```text
a push of 3 entries must tell the driver to read 3 ==> expected: <3> but was: <8>
```

先推 8 条、再推 3 条，驱动会去读 8 条。原来的用例断言的是 `capacity()`（"装得下"）——这在计数对不对的
情况下都成立，所以抓不到它。

**现状**：该改动**已重加**（反向应用 `20485cb`），并把 `writes(count)` 改成让 `remaining()` 等于本次的 entry
数；`WriteScratchTest` 补了两条用例，分别钉住"驱动被告知读几条"与"收缩后陈旧槽位仍在、只有计数把它挡在
外面"（正是这道题的两半）。修复后 5 条用例全过。

**重加后的复测（2026-10-02，构建 `9d02f08`，同一台设备）**：两轮各反复进出世界——第一轮 7 次、18,681
帧，第二轮 12 次、2,424 帧，**合计 19 次进出世界、约 21,100 帧，均正常退出（exit 0），无崩溃**。而"进出世界"
正是当年崩溃发生的时刻，19 次也已经超过当初判 B 有罪时那轮 12 次 / 20,888 帧的压力测试。

这仍然只是**未再现**，不是"已排除"——当年同一构建就先跑过一整场、之后才崩，所以"跑过没崩"这条证据本身很弱。
它的价值不在于次数够多，而在于修复针对的是一个**被用例钉住的缺陷**：复测结果与"那就是成因"相符，而不是
"把可疑代码拿掉之后碰巧没事"。

**仍未被证明的部分**：这里证明的是一个**本层的缺陷**，并没有在真机上复现出崩溃——所以"它就是那次的成因"
仍是推断，只是现在有了可检验的机制。收益也依然很小（实测每帧只省 8~27 次小 `calloc`，量级见
`pushes_per_frame`），所以若它再现，首选就是把它再撤掉。

处置：

- **若再现**：保留完整日志（尤其是崩溃前那几帧的上下文），并直接 revert 掉这次重加。注意崩溃是概率性的——
  一次干净运行不构成反证（当年同一构建就是先跑过一整场、之后才崩）。
- 剩余可疑方向：Mali 驱动自身的问题；以及别的"已销毁句柄仍被写进 descriptor"的路径。后者正是验证层能抓的，
  但 `buildWrites` 这条路径本地的设备用例**仍未覆盖**（见[验证与诊断](https://github.com/Huangjiang-a11y/Vulkan-LavaFlow/wiki/Diagnostics)）。


### 云渲染的空顶点缓冲与 Mali-G610 的 SIGSEGV（0.1.3-alpha 崩溃，已定位并修复）

**现象**：vivo PD2284（天玑 8100，Mali-G610 MC6，驱动 32.1.0，Android 15，FCL 1.3.3.7）在
`0.1.3-alpha (964c9f0)` 上，进入世界约 1 秒后进程死亡，Java 层无异常。hs_err 的 `Problematic frame` 是
`libGLES_mali.so+0x1664004`，`siginfo` 为 `SIGSEGV / SEGV_MAPERR`，`si_addr=0x20`，寄存器 `R1=0`。

Java 栈把位置指得很准：

```text
GameRenderer.render
→ LevelRenderer.executeClassicTransparency
→ CloudRenderer.render
→ FrontendRenderPass.drawIndexed → LavaFlowRenderPass.drawIndexed
→ pushDescriptors → ensureBegun → vkCmdBindVertexBuffers
```

**成因不是"绑了已销毁的 buffer"，而是"绑了一个空句柄"。** `CloudRenderer.render` 的字节码里那一步是

```text
iconst_0            // slot = 0
aconst_null         // buffer = null
invokeinterface RenderPass.setVertexBuffer
```

云的几何走 `CloudFaces` / `CloudInfo` 两个 storage buffer，顶点槽位它从来不用，于是直接传 `null`。前端这个
`null` 的语义是**"别碰这个 binding"**，不是"绑一个空句柄"：Minecraft 自带的 Vulkan 后端在 `setVertexBuffer`
开头就 `if (buffer == null) return;`（字节码里 `ifnonnull` 之后紧跟 `return`），GL 后端同样跳过不绑。LavaFlow
却把它转成了 `VK_NULL_HANDLE` 交给驱动。

传 null 句柄本身**合法**——`VUID-vkCmdBindVertexBuffers-pBuffers-parameter` 的措辞就是 "valid or
VK_NULL_HANDLE"，`nullDescriptor` 特性只决定着色器能否读到零值——但 Mali 在**录制**这条命令时就解引用了它，
这与"崩在 `vkCmdBindVertexBuffers` 内部、根本还没走到 draw"完全吻合。

**为什么只有这一台崩**：Sodium 会替换云的绘制路径。另一台已实测的 Mali-G76 设备装了 Sodium 0.9.2，从未走到
这里；这台只装 LavaFlow，第一帧画云就撞上了。这也解释了"两台 Mali 设备只有一台崩"。

**修复**：`LavaFlowRenderPass.setVertexBuffer` 遇到 null 直接返回——不往待绑定表里放句柄，也不录命令，与
Minecraft 自带后端的语义一致（0.1.4-alpha 起）。同时新增 report 字段 `vertex_binds_per_frame`（真正录进命令
缓冲的 `vkCmdBindVertexBuffers` 条数），它让"前端要绑、后端没录"这件事在设备日志里可见。


### 顶点绑定的去重（0.1.7-alpha）

设备实测的 92.8 条/帧 `vkCmdBindVertexBuffers` 对应 92.8 次 draw：前端每画一次就把同样的槽位再绑一次。顶点
绑定是**命令缓冲的状态**——通道边界不影响它，我们也不解绑——所以"已经是它了"的请求可以直接丢掉。这跟
`setPipeline`/`setUniform` 是同一个问题，只是答案要问编码器而不是通道：绑定活过了录制它的那一趟，问通道就会
在下一趟白录一次。

计数器照老规矩分两侧：`vertex_bind_calls_per_frame` 记前端的每一次请求（一次不漏），`vertex_rebind_ratio` 是
其中重复的比例，`vertex_binds_per_frame` 才是真录进命令缓冲的条数——只有最后一个允许变小。**注意**：这个去重
对 GPU 受限的场景不产生帧率收益（设备实测 GPU 占帧 98.5%），它清掉的是 CPU 侧"万一哪天是 CPU 顶住"的那部分。

**测试**：`LavaFlowVertexBindElisionTest`（需要设备；断言分两侧，所以既不能多省也不能少省）：

· 对照 A（把去重关掉）：红在 `vertex_rebind_ratio` 的分子——重复请求数从 2 变 0。
· 对照 B（把绑定状态退回"每通道一份"，等价于把状态挂在通道而不是编码器上）：同样红——那正是这个测试存在的
  理由。两次对照都先撞上 repeats 那条断言（它排在最前），录制数的那条只是没走到。

**测试**：`LavaFlowNullVertexBufferTest` 直接驱动真实渲染通道——null slice 之后不得录任何顶点绑定，随后绑一个
真 buffer 必须录一条。第二条是负面对照，否则"没录"对一个从不计数的计数器同样成立。把修复反转回旧行为后，
该用例红在：

```text
null slice 的语义是别碰这个 binding，不是绑一个空句柄 ==> expected: <0> but was: <1>
```

**设备侧绕开**：关闭云渲染即可正常进入世界（已在该设备上确认，与"崩溃点在云的绘制里"一致）。


### 采样纹理的布局：默认只读，`-Dlavaflow.sampledReadOnlyLayout=false` 退回

0.1.7-alpha 里这是个默认关的实验；**0.1.8-alpha 起它成了默认行为**，因为真机验证的结果支持它。

· **默认（`SHADER_READ_ONLY_OPTIMAL`）**：采样纹理停在只读布局。Mali 的建议就是"着色器只读的纹理放这里"
  ——tiler 可以把它保持压缩在显存里；同时 barrier 的作用域从 all-commands 收窄到顶点/片元阶段（编码器里
  `sourceStageForLayout`/`destinationStageForLayout` 的那两个 case）。
· **退回（`-Dlavaflow.sampledReadOnlyLayout=false`）**：回到 `VK_IMAGE_LAYOUT_GENERAL`，即 0.1.6 的行为。
  一个属性、不用重编。该属性**只有显式写 `false` 才生效**，写别的（或根本不写）都是默认的只读布局——这样打错
  字不会悄悄换掉布局。

**凭什么翻默认**：一次真机 Mali-G76 会话开着验证层跑下来，**0 条验证层报错、画面无异常**，而且
`pass_splits_per_frame=0.00`、`barriers_per_frame≈17.4`（与旧日志的 18 相当）——**这个改动预期会坏的那个形态
（纹理在同一帧里既被渲染又被采样，于是多出往返转换）没有出现**。CI 里两条布局也都过一遍冒烟，所以退回那条路
不会变成没人走过的小路。

**还没量到的**：同场景下两个布局的 `gpu_ms` 对照。0.1.7 那次的数字来自另一个世界、另一个分辨率，和 0.1.5 的
基线不能相减。所以要定案就按这个来：**同一个场景、同一个位置各跑一次**（一次默认、一次加 `=false`），比
`gpu_ms`——帧率被上限锁住时不要用 fps 判断。那个退回开关同时也是这个对照的控制组。


### descriptor 写入结构体的高水位计数缺陷（已修）

26.2 与 26.3 同步：`WriteScratch` 的跨帧复用曾被两地一起撤掉（26.2 `dc20fed` / 26.3 `20485cb`），
现在随修复一起重加（26.3 侧 `9d02f08`）。

缺陷：`writes(count)` 只按 `capacity` 决定是否重建、从不调 `limit`，而 LWJGL 把 buffer 的 `remaining()`
当作 `descriptorWriteCount`——某次推入条数少于此前高水位时，驱动会被告知读那个高水位，多出来的槽位里是
上一次推入留下的 `dstSet` 与 buffer/image 句柄（可能已销毁）。这是 26.3 在 Mali-G76 上那次
`vkUpdateDescriptorSets` 原生崩溃的来源（见本页「一次未解释的驱动崩溃（Mali-G76）」）。现在 `writes(count)` 把
`remaining()` 钉到本次条数，`WriteScratchTest` 有 5 条用例，其中一条直接断言"驱动被告知读几条"。



### 云渲染的空顶点缓冲（已修）

26.3 侧在 vivo PD2284（Mali-G610 MC6，驱动 32.1.0）上抓到一次原生崩溃：进入世界约 1 秒后 SIGSEGV 死在
`libGLES_mali.so` 里，崩点正是 `vkCmdBindVertexBuffers` 内部。成因是原版云渲染（`CloudRenderer.render`）对
顶点槽位传 `null`——它的几何走 storage buffer——而 LavaFlow 把这个 `null` 转成了 `VK_NULL_HANDLE` 交给驱动。
传 null 句柄本身合法（`VUID-vkCmdBindVertexBuffers-pBuffers-parameter` 允许 null 元素），但 Mali 在**录制**
这条命令时就解引用了它。

修复与 26.3 同步：`setVertexBuffer` 遇到 null 直接返回，不录任何命令，与 Minecraft 自带后端的语义一致（它自己
的 Vulkan 后端 `if (buffer == null) return;`，GL 后端同样跳过）。两个分支各有一条
`LavaFlowNullVertexBufferTest` 钉住这个行为：null slice 之后不得录顶点绑定，随后绑一个真 buffer 必须录一条
（负面对照：把修复反转回旧行为后红在 `expected: <0> but was: <1>`）。完整栈与真机记录见本页「一次未解释的驱动崩溃（Mali-G76）」。
