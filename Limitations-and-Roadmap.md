# 已知限制与后续计划

## 已知限制

- **移动端无法运行验证层**：Android 的 FCL 环境里没有验证层，也没有 `VK_EXT_debug_utils`，因此 `lavaflow.validation` 在手机上只能打印两条 WARNING（见"验证与诊断"）。Mali 专属问题目前只能靠真机日志与桌面上的 `lavaflow.baselineDevice` 夹逼。
- **wireframe 管线会被跳过**：设备不支持非 solid fill mode 时，需要线框填充的管线（如 `minecraft:pipeline/wireframe`）无法创建；LavaFlow 会记录错误并跳过它们，游戏其余部分继续运行。这属于设计内行为，不是缺陷。
- **AsyncParticles 需靠 mixin 兜底**：AsyncParticles 会因自身名字判断而把 LavaFlow 的设备强转成 Mojang 的 `VulkanDevice`，该转换必然失败且发生在静态初始化器里（会拖垮整个游戏）。`AsyncParticlesVulkanBackendMixin` 拦截 `getVkCaps` 并返回其 `VkCommands.Unsupported`，AsyncParticles 随之走 CPU 粒子路径，永远走不到那句强转。
- **GPU 粒子加速不可用的原因是结构性的，与版本或扩展能力无关**：AsyncParticles 的 Vulkan 渲染器要的不是裸 `VkDevice`，而是一个 Mojang `VulkanDevice` 包装对象（`vkDevice()`、`createCommandEncoder()`，其内部类还继承 `VulkanGpuBuffer`）。LavaFlow 的后端是另一套实现，只实现 `GpuDeviceBackend`，拿不出这个对象。因此即使设备支持 Vulkan 1.4 与全部可选扩展，该路径同样走不通。（曾按 Mali-G76 的 Vulkan 1.1 归因于能力不足，那是不对的：在 `device 1.4.x` 的设备上 AsyncParticles 会按 `apiVersion >= 1.3` 直接置 `pushDescriptor`/`synchronization2` 为真，反而会尝试启用。）
- **Vitrail Shaders 声明为不兼容（`breaks`）**：Vitrail 是把 OptiFine 格式的包跑在游戏自己的 Vulkan 后端上的光影引擎，它的引擎写的是那个后端的**类**，不是设备门面：`VulkanBackendMixin` 包住 `VulkanBackend.createDevice(...)` 申请包需要的设备特性（`vertexPipelineStoresAndAtomics`、`shaderStorageImageExtendedFormats`、`independentBlend`、`geometryShader`、16/8 位算术），其余从 `VulkanRenderPass`、`VulkanDevice`、`VulkanCommandEncoder`、`VulkanGpuTextureView` 取裸句柄。LavaFlow 注册的是自己的 `GpuDeviceBackend`，这些对象一个都不存在，所以 Vitrail 在这条后端上只有两种结局：半开着画（翻译后的着色器带着它自己的 `OfGlobals` uniform 块，填它的那段代码在永不执行的原生路径上，第一次绘制就在空槽上抛 `Missing uniform OfGlobals`，`pushDescriptors` ← Sodium 的 `VKIndirectDrawBatch.draw`）或者干脆不画。`fabric.mod.json` 用 `breaks` 声明了这个组合——**硬失败**：装了 Vitrail 再启动会被加载器直接拒绝并给出原因，而不是进游戏后才看到半幅画面或一次崩溃。不用 `conflicts`（只警告）是因为它的结果恰好是能玩、但画面是错的。结构分析依据 vitrail v0.13.0-beta。
- **Iris Shaders 声明为不兼容（`breaks`）**：Iris 1.12.4 起带了 Vulkan 路径，但它写的是 Mojang 后端的具体类：`Iris.initializeRenderBackend` 第一件事就是把 `RenderSystem` 的设备投射成 `com.mojang.renderpearl.backend.vulkan.VulkanDevice`。LavaFlow 提供的是 `dev.lavaflow.minecraft.vulkan.LavaFlowDevice`，投射当场 `ClassCastException`，游戏在初始化阶段直接退出（实测 2026-12-12，iris 1.12.4+mc26.4，`ClassCastException: class dev.lavaflow.minecraft.vulkan.LavaFlowDevice cannot be cast to class com.mojang.renderpearl.backend.vulkan.VulkanDevice` @ `Iris.java:680`）。这与 Vitrail 是同一类问题：光影引擎要的是后端内部对象，不是 `GpuDeviceBackend` 门面。Iris 1.11.x 及更早只支持 OpenGL，同样跑不到这条后端上，所以 `breaks` 声明为 `*` 覆盖全部版本。要修复只能由 Iris 侧把硬投射换成接口判断——在我们这侧无法兼容。着色器请走 Vitrail（在游戏自己的 Vulkan 后端上，与 LavaFlow 互斥）或等待 Iris 提供后端抽象。
- **部分 mixin 属于诊断代码**：`FramerateLimitMixin` 与 `FrameStatsMixin` 由系统属性门控；`TextureAtlasMaxSizeFallbackMixin` 仅在图集尺寸上报为非正值时介入并记一条 WARN，实测该分支未触发。
- **OIT 在 PanVK 上会崩（驱动侧）**：开启顺序无关透明后，驱动在 `vkCmdNextSubpass` 内部段错误（`libvulkan_panfrost.so` 的 `end_subpass`）。OIT 必然要多子通道渲染通道，这是 PanVK 的多子通道缺陷。**原版 Vulkan 后端同样崩**，非 LavaFlow 引入；在驱动修好前 OIT 必须保持关闭。
- **`LavaFlowShaderc.compile()` 已无调用者**：着色器编译归前端后，该类只剩定位 shaderc 动态库的作用。

- **Mali-G76 上出现过一次驱动侧原生崩溃**：渲染线程在驱动的 `vkUpdateDescriptorSets` 里 SIGSEGV，
  进程直接死。缺陷已定位并修复，重加后真机两轮复测未见崩溃；机制、证据与仍未证明的部分，见[实测数据、状态与历史问题](https://github.com/Huangjiang-a11y/Vulkan-LavaFlow/wiki/Measurements-and-History)中的 Mali-G76 驱动崩溃章节。


## 后续可做

### 让 AsyncParticles 在 LavaFlow 上启用 GPU 粒子

**结论：可行，但不是 mixin 能解决的，需要自己实现一个渲染器。**

**为什么 patch AsyncParticles 自身的 Vulkan 路径走不通**（三处都是结构性的，不是命名或版本问题）：

1. **`checkcast` 不可能通过。** `com.mojang.renderpearl.backend.vulkan.VulkanDevice` 是 `public class`（且 `implements GpuDeviceBackend`），不是接口；而 `LavaFlowDevice` 的父类已是 `Object`。mixin 能追加接口，不能改父类，所以 `((VulkanDevice) device.backend)` 永远会抛。
2. **即便通过，需要的也不只是 `VkDevice`。** AsyncParticles 绑定的是 Mojang 后端对象上的一整套：`vulkanDevice.createCommandEncoder()` 返回 Mojang 的 `VulkanCommandEncoder`，还要读它的 `currentSubmitIndex` 字段；其 `SubmitSlot$1` 更是直接 `extends VulkanGpuBuffer`。
3. **造一个 `VulkanDevice` 需要 Mojang 整套后端初始化。** 构造器要 `VulkanInstance`、`VulkanPhysicalDevice`、`FeatureSet`、`CheckpointExtension`——正是 LavaFlow 立项时绕开的那部分。在 LavaFlow 上重建它，等于放弃 LavaFlow 的前提。

（另有一处不匹配：Mojang 后端用 VMA 分配器，LavaFlow 用 `vkAllocateMemory` 自行管理，而 AsyncParticles 是按 Mojang 侧约定写的。）

**真口子**：`GpuParticleBehavior.createRenderer()` 是 public，返回公开接口 `IParticleRenderer`（13 个方法）。拦它返回一个 LavaFlow 原生实现，比碰 AsyncParticles 的 Vulkan 内部可靠得多——不依赖任何反射，也不受其内部改名影响。

| 需要的东西 | 现状 |
| --- | --- |
| `VkDevice` / 队列 | LavaFlow 已有 |
| 内存分配 | 已有（`findMemoryType` + `vkAllocateMemory`） |
| 命令缓冲录制 | 已有（`LavaFlowCommandEncoder`） |
| compute 管线、描述符集、SPIR-V 加载 | 需新写；AsyncParticles 的 `VkCompParticleRenderer` 可直接作蓝本（一个主类 + 两个 slot 嵌套类） |
| 与 LavaFlow 帧的同步 | 需新设计 |

最难的是最后一行：`awaitCompute()` 交出的是 device-local 缓冲区，要能被 LavaFlow 的渲染管线**直接消费**——即 LavaFlow 需要接受外部创建的顶点缓冲。AsyncParticles 原实现是把结果交给 MC 自己的渲染器去画，换到 LavaFlow 上等于新设计一条路。

**工作量**：数天到一周量级。

**注意**：无论是否实现上述渲染器，`AsyncParticlesVulkanBackendMixin` 的守卫都必须保留——它拦的 `Backends.getVkCaps` 在静态初始化器里，与用哪个粒子渲染器无关。

*以上依据 AsyncParticles 26.3.2.0-alpha.3+26.3 与 26.3 的 `VulkanDevice` 字节码核对。*

### 原样透传 `VK_EXT_multi_draw`

PanVK 上 Sodium 走的是 indirect 降级路径。若驱动将来给出 `VK_EXT_multi_draw`，`multiDrawIndexed` 收到的记录可以**原样透传**成一条 `vkCmdDrawMultiIndexedEXT`，打包层也就可以退休。现在这台设备的 167 个扩展里没有它，所以这条路只能挂着。

### `LavaFlowTransientMemory` 的 16 MiB 块只增不减

块按需增长后不再释放，长期游玩的内存曲线是单调的。32 区块那局看得到上传量很小（`upKB=0～36`），但块本身仍占着；要不要加空闲回收，取决于下一步有没有真机上更长时间的观测。

### 让 Vitrail 在 LavaFlow 上绘制

不只是"删掉 `breaks` 声明"。Vitrail 的引擎要的是原生后端的对象，而不是设备门面：申请设备特性靠包住 `VulkanBackend.createDevice(...)`，取命令缓冲靠 `VulkanCommandEncoder`，写描述符靠手写 `VkWriteDescriptorSet`（`PackCompute.pushDescriptors`），读纹理靠 `VulkanGpuTextureView`。这些都在 LavaFlow 只实现 `GpuDeviceBackend` 的边界之外，与 AsyncParticles 的 GPU 粒子一样是结构性的，不是版本或扩展能力问题。要让包真在这里绘制，等于把这套内部对象重新提供出来——那是另一个项目，不是一条兼容声明。

### 通道合并（Main 与手持物品）：不可行

**结论：不可行，而且不是参数或判据的问题。** 2026-12-07 在 Mali-G76 上实测三次，全部失败，失败原因是规范级的。

**想省的是什么**：手持物品通道每帧 1.0～1.1ms，里面几乎没有绘制（一笔），成本全在 1080p 颜色的 load + store（8.3MB 读 + 8.3MB 写）和深度的重新载入。合进前一份 Main 通道，这份搬运就整个消失。

**为什么合不了**：合并要求两份通道之间不存在任何"只能录在渲染通道之外"的命令。而这段间隔里每帧必然路过其中至少一条：

| 命令 | 为什么在这段里 | 规范限制 |
| --- | --- | --- |
| `vkCmdCopyBuffer` | 手持物品的顶点/间接参数本帧拷进目标缓冲 | `VUID-vkCmdCopyBuffer-renderpass` |
| `vkCmdBlitImage` | 画面合到交换链 | `VUID-vkCmdBlitImage-renderpass` |
| `vkCmdResetQueryPool` | MC 自己的分段计时 | 重置查询池只许在通道外 |

三份日志的证据完全一致：`[copy]` 走 CPU 直写 0 次（说明不是拷贝的问题，因为那条路径根本没命中）、`合成一个通道` 0 次、每次都是 `(no pending)->Item in hand`——上游 Main 的结束确实被推迟了，但撑不到手持物品。

**强行推迟的代价**：把上面这些命令录进还开着的通道。真机不开验证层，驱动不报错，表现为**整帧花屏加 `p99` 从 15ms 跳到 427ms**。所以这条路不能靠"再加一条保护"补救——堵掉一类只会露出下一类。

**存档**：整条实验在 `archive/merge-main-hand-attempt`（`c51e438`），未进任何主线。主线的通道合并机制（`closePassForMerge` / `resumeIntoPass`）保留但白名单为空，等于关闭。

### 进世界头 40 秒的卡顿：Minecraft 自己的，不是后端

**结论：不是后端问题，四条可能都已量过并排除。** 2026-12-07/08 在 Mali-G76（Exynos 980）上反复实测。

**症状**：进存档后 20～30 秒只有 12～20 fps，期间出现过 3498ms、2779ms 的单帧。

**量法**：`-Dlavaflow.frameStats=true` 的五秒汇总，加上三条一次性诊断行 `[lavaflow:hot]` / `[lavaflow:pipe]` / `[lavaflow:map]`，以及一次临时加过的上传记账（`write` / `copyToBuffer` / `copyBufferToTexture` 各计次数、字节、主机耗时）。

**读数与归属**：

| 观察 | 数值 | 说明 |
| --- | --- | --- |
| 慢帧期间 `gpu` | 16～31ms | 显卡没在等，主机在等 |
| 同一窗口 `p50` | 52～80ms | 与 `gpu` 差 45～50ms，全是主机侧 |
| `[lavaflow:pipe]` | 0 条 | 没有任何管线编译超过 50ms（含缓存已载入的启动） |
| `[lavaflow:map]` | 15.8 次/帧 | 峰值 16.6，稳定态同值；不是几千次 |
| 上传记账 | 0 次 | `write` / `copyToBuffer` / `copyBufferToTexture` 在进世界期间一次都没被调用 |
| MC 自己的日志 | `Resizing Chunk Sections Command Buffer` 2→16→64→128→256 | 一帧内要画的区块段数量在暴涨 |

上传记账为 0 这件事本身就是结论：区块网格**不经过**后端的写入 API，MC 建好缓冲后自己往里写。所以每帧 `map` 只有十几次、Java 侧（16 次 map + 几千笔 draw 的记账）合计 2～3ms，剩下 45ms 是 MC 的区块网格构建。

**排除掉的四类原因**：

1. **管线编译**——见下节。缓存载入后仍复现 3498ms，且没有一条管线超过 50ms。
2. **后端上传路径**——记账为 0，根本没有走。
3. **每 draw 的 Java 开销**——几千笔 × 约 1µs，2～3ms，与 45ms 差一个数量级。
4. **布局转换 / 屏障**——进世界时 `passes` 8～10、`splits` ≈ 0，与稳定态同量级（稳定态 15.9 次屏障/帧跑 212fps）。

**顺手修掉的一个真 bug**（与卡顿无关，但同期发现）：布局转换在入队之后、屏障发出之前，纹理可能已被关闭（切画质、关世界、单测回收阶段都是这个形状），于是 `vkCmdPipelineBarrier` 引用失效的 `VkImage`，验证层报 `Invalid VkImage Object`。26.2 的 CI 从 2026-11-29 起就红在这两条单测上。三个分支都已补判断（入口一处、两条队列的 flush 各一处）。

**关于磁盘持久化的 `VkPipelineCache`**：已实现并默认开启（`-Dlavaflow.pipelineCache=false` 关闭，文件 `lavaflow-pipeline-cache.bin`，相对游戏目录）。本机实测**没有可测收益**——载入缓存后的启动里没有任何一条管线编译超过 50ms，进世界的卡顿分毫未减。保留的理由是代价只有一个约 160KB 的文件，而对"把编译推迟到首次绘制"的驱动有意义。它同样**不会缩短启动到主菜单的时间**：那 24 秒里 16 秒是模组加载、1 秒是后端建设备、6 秒是字体/图集/声音。

**给后来者的一条坑**：`[lavaflow:map]` / `[lavaflow:pipe]` 这类"窗口增量"必须在 `updateReportBaselines()` **之前**取差值。那一调用会把所有基准推平，之后再比永远是 0——这两条诊断第一版就是这么静默失效的。



### 让 AsyncParticles 在 LavaFlow 上启用 GPU 粒子

**结论：可行，但不是 mixin 能解决的，需要自己实现一个渲染器。**

**为什么 patch AsyncParticles 自身的 Vulkan 路径走不通**（三处都是结构性的，不是命名或版本问题）：

1. **`checkcast` 不可能通过。** `com.mojang.renderpearl.backend.vulkan.VulkanDevice` 是 `public class`（且 `implements GpuDeviceBackend`），不是接口；而 `LavaFlowDevice` 的父类已是 `Object`。mixin 能追加接口，不能改父类，所以 `((VulkanDevice) device.backend)` 永远会抛。
2. **即便通过，需要的也不只是 `VkDevice`。** AsyncParticles 绑定的是 Mojang 后端对象上的一整套：`vulkanDevice.createCommandEncoder()` 返回 Mojang 的 `VulkanCommandEncoder`，还要读它的 `currentSubmitIndex` 字段；其 `SubmitSlot$1` 更是直接 `extends VulkanGpuBuffer`。
3. **造一个 `VulkanDevice` 需要 Mojang 整套后端初始化。** 构造器要 `VulkanInstance`、`VulkanPhysicalDevice`、`FeatureSet`、`CheckpointExtension`——正是 LavaFlow 立项时绕开的那部分。在 LavaFlow 上重建它，等于放弃 LavaFlow 的前提。

（另有一处不匹配：Mojang 后端用 VMA 分配器，LavaFlow 用 `vkAllocateMemory` 自行管理，而 AsyncParticles 是按 Mojang 侧约定写的。）

**真口子**：`GpuParticleBehavior.createRenderer()` 是 public，返回公开接口 `IParticleRenderer`（13 个方法）。拦它返回一个 LavaFlow 原生实现，比碰 AsyncParticles 的 Vulkan 内部可靠得多——不依赖任何反射，也不受其内部改名影响。

| 需要的东西 | 现状 |
| --- | --- |
| `VkDevice` / 队列 | LavaFlow 已有 |
| 内存分配 | 已有（`findMemoryType` + `vkAllocateMemory`） |
| 命令缓冲录制 | 已有（`LavaFlowCommandEncoder`） |
| compute 管线、描述符集、SPIR-V 加载 | 需新写；AsyncParticles 的 `VkCompParticleRenderer` 可直接作蓝本（一个主类 + 两个 slot 嵌套类） |
| 与 LavaFlow 帧的同步 | 需新设计 |

最难的是最后一行：`awaitCompute()` 交出的是 device-local 缓冲区，要能被 LavaFlow 的渲染管线**直接消费**——即 LavaFlow 需要接受外部创建的顶点缓冲。AsyncParticles 原实现是把结果交给 MC 自己的渲染器去画，换到 LavaFlow 上等于新设计一条路。

**工作量**：数天到一周量级。

**注意**：无论是否实现上述渲染器，`AsyncParticlesVulkanBackendMixin` 的守卫都必须保留——它拦的 `Backends.getVkCaps` 在静态初始化器里，与用哪个粒子渲染器无关。

*以上依据 AsyncParticles 26.3.2.0-alpha.3+26.3 与 26.3 的 `VulkanDevice` 字节码核对。*


### 原样透传 `VK_EXT_multi_draw`

PanVK 上 Sodium 走的是 indirect 降级路径。若驱动将来给出 `VK_EXT_multi_draw`，`multiDrawIndexed` 收到的记录可以**原样透传**成一条 `vkCmdDrawMultiIndexedEXT`，打包层也就可以退休。现在这台设备的 167 个扩展里没有它，所以这条路只能挂着。


### `LavaFlowTransientMemory` 的 16 MiB 块只增不减

块按需增长后不再释放，长期游玩的内存曲线是单调的。32 区块那局看得到上传量很小（`upKB=0～36`），但块本身仍占着；要不要加空闲回收，取决于下一步有没有真机上更长时间的观测。


### 让 Vitrail 在 LavaFlow 上绘制

不只是"删掉 `breaks` 声明"。Vitrail 的引擎要的是原生后端的对象，而不是设备门面：申请设备特性靠包住 `VulkanBackend.createDevice(...)`，取命令缓冲靠 `VulkanCommandEncoder`，写描述符靠手写 `VkWriteDescriptorSet`（`PackCompute.pushDescriptors`），读纹理靠 `VulkanGpuTextureView`。这些都在 LavaFlow 只实现 `GpuDeviceBackend` 的边界之外，与 AsyncParticles 的 GPU 粒子一样是结构性的，不是版本或扩展能力问题。要让包真在这里绘制，等于把这套内部对象重新提供出来——那是另一个项目，不是一条兼容声明。


### 通道合并（Main 与手持物品）：不可行

**结论：不可行，而且不是参数或判据的问题。** 2026-12-07 在 Mali-G76 上实测三次，全部失败，失败原因是规范级的。

**想省的是什么**：手持物品通道每帧 1.0～1.1ms，里面几乎没有绘制（一笔），成本全在 1080p 颜色的 load + store（8.3MB 读 + 8.3MB 写）和深度的重新载入。合进前一份 Main 通道，这份搬运就整个消失。

**为什么合不了**：合并要求两份通道之间不存在任何"只能录在渲染通道之外"的命令。而这段间隔里每帧必然路过其中至少一条：

| 命令 | 为什么在这段里 | 规范限制 |
| --- | --- | --- |
| `vkCmdCopyBuffer` | 手持物品的顶点/间接参数本帧拷进目标缓冲 | `VUID-vkCmdCopyBuffer-renderpass` |
| `vkCmdBlitImage` | 画面合到交换链 | `VUID-vkCmdBlitImage-renderpass` |
| `vkCmdResetQueryPool` | MC 自己的分段计时 | 重置查询池只许在通道外 |

三份日志的证据完全一致：`[copy]` 走 CPU 直写 0 次（说明不是拷贝的问题，因为那条路径根本没命中）、`合成一个通道` 0 次、每次都是 `(no pending)->Item in hand`——上游 Main 的结束确实被推迟了，但撑不到手持物品。

**强行推迟的代价**：把上面这些命令录进还开着的通道。真机不开验证层，驱动不报错，表现为**整帧花屏加 `p99` 从 15ms 跳到 427ms**。所以这条路不能靠"再加一条保护"补救——堵掉一类只会露出下一类。

**存档**：整条实验在 `archive/merge-main-hand-attempt`（`c51e438`），未进任何主线。主线的通道合并机制（`closePassForMerge` / `resumeIntoPass`）保留但白名单为空，等于关闭。


### 进世界头 40 秒的卡顿：Minecraft 自己的，不是后端

**结论：不是后端问题，四条可能都已量过并排除。** 2026-12-07/08 在 Mali-G76（Exynos 980）上反复实测。

**症状**：进存档后 20～30 秒只有 12～20 fps，期间出现过 3498ms、2779ms 的单帧。

**量法**：`-Dlavaflow.frameStats=true` 的五秒汇总，加上三条一次性诊断行 `[lavaflow:hot]` / `[lavaflow:pipe]` / `[lavaflow:map]`，以及一次临时加过的上传记账（`write` / `copyToBuffer` / `copyBufferToTexture` 各计次数、字节、主机耗时）。

**读数与归属**：

| 观察 | 数值 | 说明 |
| --- | --- | --- |
| 慢帧期间 `gpu` | 16～31ms | 显卡没在等，主机在等 |
| 同一窗口 `p50` | 52～80ms | 与 `gpu` 差 45～50ms，全是主机侧 |
| `[lavaflow:pipe]` | 0 条 | 没有任何管线编译超过 50ms（含缓存已载入的启动） |
| `[lavaflow:map]` | 15.8 次/帧 | 峰值 16.6，稳定态同值；不是几千次 |
| 上传记账 | 0 次 | `write` / `copyToBuffer` / `copyBufferToTexture` 在进世界期间一次都没被调用 |
| MC 自己的日志 | `Resizing Chunk Sections Command Buffer` 2→16→64→128→256 | 一帧内要画的区块段数量在暴涨 |

上传记账为 0 这件事本身就是结论：区块网格**不经过**后端的写入 API，MC 建好缓冲后自己往里写。所以每帧 `map` 只有十几次、Java 侧（16 次 map + 几千笔 draw 的记账）合计 2～3ms，剩下 45ms 是 MC 的区块网格构建。

**排除掉的四类原因**：

1. **管线编译**——见下节。缓存载入后仍复现 3498ms，且没有一条管线超过 50ms。
2. **后端上传路径**——记账为 0，根本没有走。
3. **每 draw 的 Java 开销**——几千笔 × 约 1µs，2～3ms，与 45ms 差一个数量级。
4. **布局转换 / 屏障**——进世界时 `passes` 8～10、`splits` ≈ 0，与稳定态同量级（稳定态 15.9 次屏障/帧跑 212fps）。

**顺手修掉的一个真 bug**（与卡顿无关，但同期发现）：布局转换在入队之后、屏障发出之前，纹理可能已被关闭（切画质、关世界、单测回收阶段都是这个形状），于是 `vkCmdPipelineBarrier` 引用失效的 `VkImage`，验证层报 `Invalid VkImage Object`。26.2 的 CI 从 2026-11-29 起就红在这两条单测上。三个分支都已补判断（入口一处、两条队列的 flush 各一处）。

**关于磁盘持久化的 `VkPipelineCache`**：已实现并默认开启（`-Dlavaflow.pipelineCache=false` 关闭，文件 `lavaflow-pipeline-cache.bin`，相对游戏目录）。本机实测**没有可测收益**——载入缓存后的启动里没有任何一条管线编译超过 50ms，进世界的卡顿分毫未减。保留的理由是代价只有一个约 160KB 的文件，而对"把编译推迟到首次绘制"的驱动有意义。它同样**不会缩短启动到主菜单的时间**：那 24 秒里 16 秒是模组加载、1 秒是后端建设备、6 秒是字体/图集/声音。

**给后来者的一条坑**：`[lavaflow:map]` / `[lavaflow:pipe]` 这类"窗口增量"必须在 `updateReportBaselines()` **之前**取差值。那一调用会把所有基准推平，之后再比永远是 0——这两条诊断第一版就是这么静默失效的。



## 三条分支的同步边界

三条分支适配三个不同的 Minecraft 版本，**没有共同祖先**，代码差异来自游戏接口的不同，不是谁落后于谁。

| 能力 | `26.4` | `26.3` | `26.2` | 说明 |
| --- | --- | --- | --- | --- |
| 磁盘持久化的 `VkPipelineCache` | 有 | 有 | 有 | 默认开，`-Dlavaflow.pipelineCache=false` 关 |
| `map()` 零分配 | 有 | 有 | 有 | 去掉每次 map 的 `AtomicBoolean`/lambda/`duplicate()` |
| 屏障跳过已销毁的纹理 | 有 | 有 | 有 | 修的是切画质、关世界时引用失效 `VkImage` |
| 采样纹理集合缓存 | 有 | 有 | 无此结构 | 26.2 用绑定表 + 通道边界转布局，不做每笔扫描 |
| 通道内屏障快判 | 有 | 无此队列 | 无此队列 | 26.3/26.2 的接口在通道外就把转换发掉 |
| `[lavaflow:map]` 计数 | 有 | 有 | 有 | 26.4 另有 `[lavaflow:pipe]` 聚合行 |

后两项移不过去不是取舍问题：**26.3/26.2 里没有那段代码**。26.4 之所以多出这两套机制，是因为它要满足
OIT 的正确性——同一条通道里会中途换管线，后换上的管线可能把某张纹理当采样输入读，只扫当前管线声明的
采样槽会漏掉它；而"在通道进行中登记布局转换"也是 26.4 的接口才允许的用法。


## AsyncParticles 兼容性

AsyncParticles 在 `Backends` 的静态初始化器里按后端名分支：名字含 "vulkan" 时调用 `getVkCaps(device)`，而该方法的第一个语句是 `((VulkanDevice) device.backend).vkDevice()`。LavaFlow 把后端名报为 "Vulkan"（好让按名字分支的模组继续工作），但注册进去的后端对象是自己的 `GpuDeviceBackend` 实现，不是 Mojang 的 `VulkanDevice`。这句强转必然抛 `ClassCastException`；又因为它发生在类初始化器里，挂掉的是整个游戏而不只是一个功能。

`AsyncParticlesVulkanBackendMixin` 拦下 `getVkCaps`：当后端不是 Mojang 的 `VulkanDevice` 时，直接返回 AsyncParticles 自己的 `VkCommands.Unsupported`（用反射在它自己的类加载器里构造，以保证类型完全一致）。AsyncParticles 随后报告无 Vulkan GPU 加速并走 CPU 粒子路径，永远走不到那句强转。

判定与构造都在 `AsyncParticlesCompat` 里，mixin 类只留注入器——普通 mixin 成员会被合并进第三方模组的目标类，而且放在外面才够得到测试。`isMojangVulkanDevice` 走 `LavaFlowDevices.backendOf`（两条守卫共用一处；读不到记 WARNING，而不是静默站到一边），`unsupportedVkCaps` 按名字反射构造那个类型，造不出来就返回 `null` 并记 ERROR——那种情况下放行原方法、让它自己报错，比用一个它的代码处理不了的值取消掉好。守卫生效时记一条 INFO：没有它，"生效了"和"AsyncParticles 根本没问过"在日志里长得一模一样。名字核对于 AsyncParticles **26.2.2.9+26.2**：`Backends.getVkCaps(GpuDevice)` 是私有静态方法、第一步是 `((VulkanDevice) device.backend).vkDevice()`；`VkCommands` 是 public abstract class，`Unsupported` 是它的 public 嵌套类、带 public 无参构造。

**本分支与 26.3 在此处的实现必须不同，不要互相搬运。** 差异源自 Mojang 在 26.3 把 `GpuDevice` 从类改成了接口：

| | 本分支（26.2） | 26.3 |
| --- | --- | --- |
| `GpuDevice` | `com.mojang.blaze3d.systems.GpuDevice`，**类**，含 `private final GpuDeviceBackend backend` | `com.mojang.renderpearl.api.device.GpuDevice`，**接口**，无任何字段 |
| 取后端 | 反射，集中在 `LavaFlowDevices.backendOf`（两条守卫共用） | 同样的反射必抛 `NoSuchFieldException`（该分支的守卫曾因此成为空操作），那边走 accessor mixin |
| `VulkanDevice` | `com.mojang.blaze3d.vulkan.VulkanDevice` | `com.mojang.renderpearl.backend.vulkan.VulkanDevice` |


## Vitrail 兼容性

**结论：不兼容，用 `fabric.mod.json` 的 `breaks` 声明。** 装了 Vitrail 再启动，加载器直接拒绝，并给出原因。

原因是结构性的，不是版本或扩展能力问题。Vitrail 靠**名字**打开引擎：`dev.vitrail.HostReport.otherBackend()` 是 `!UNKNOWN.equals(backend) && !VULKAN.equals(backend)`，而 LavaFlow 上报的正是 `"Vulkan"`，于是引擎被打开了。可它打开之后要的是**原生后端的对象**，不是设备门面：申请设备特性靠包住 `VulkanBackend.createDevice(...)`，取命令缓冲靠 `VulkanCommandEncoder`，写描述符靠手写 `VkWriteDescriptorSet`，读纹理靠 `VulkanGpuTextureView`。LavaFlow 注册的是自己的 `GpuDeviceBackend`，这些对象一个都不存在。

早先的版本用 `VitrailBackendMixin` 把那一句问话强答成"另一个后端"，代价是依赖第三方内部的方法名：对方改名后 `@Pseudo` mixin 找不到目标不会报错，守卫会静默失效。现在换成硬失败。

不用 `conflicts`（只警告）是因为它的结果是能玩、但画面是错的——翻译后的着色器带着 Vitrail 自己的 `OfGlobals` uniform 块，填它的那段代码在永不执行的原生路径上，第一次绘制就在空槽上抛 `Missing uniform OfGlobals`。

结构分析依据 vitrail v0.13.0-beta。
