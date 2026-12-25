# 兼容性与设备支持

## 兼容性

| 组件 | 目标 |
| --- | --- |
| Minecraft | 26.4.1（`26.4` 分支）；26.3（`26.3` 分支）；26.2（`26.2` 分支） |
| 模组加载器 | Fabric Loader 0.19.5 或更高（26.2 分支为 0.19.3 或更高） |
| Minecraft 运行时 | Java 25 |
| 图形 API | Vulkan 1.0+ |
| Sodium（可选） | 0.9.4 及以上（只影响 Sodium 地形路径，见[功能与架构](https://github.com/Huangjiang-a11y/Vulkan-LavaFlow/wiki/Architecture)的 Sodium 兼容说明） |
| Vitrail Shaders | 不兼容：`breaks` 声明，装了它加载器直接拒绝启动（见"已知限制"） |
| Iris Shaders | 不兼容（1.12.4 起含 Vulkan 路径的版本同样如此）：`breaks` 声明（见"已知限制"） |
| 桌面 smoke 渲染器 | Java 21 字节码 |

后端为不具备以下能力的 Vulkan 1.0 / 1.1+ 设备提供兼容路径：dynamic rendering、synchronization2、push descriptors、multi-draw indirect、非 solid fill mode、顶点属性除数。桌面端与 ARM64 Android 设备均在范围内。实际驱动行为与性能因 GPU 而异。

Vulkan 1.0 路径：实例版本下限为 1.0（`-Dlavaflow.forceVulkanVersion` 接受 `1.0`～`1.4`）；1.0 实例按 loader 是否提供启用 `VK_KHR_get_physical_device_properties2`，经 KHR 入口查询 features2 / properties2，没有时只查核心特性并关闭依赖能力；dynamic rendering 在 1.0 上还要求 `VK_KHR_create_renderpass2`、`VK_KHR_depth_stencil_resolve`、`VK_KHR_multiview`、`VK_KHR_maintenance2`。1.0 设备只接受 SPIR-V 1.0（26.2 着色器编译目标选 `vulkan_1_0` / `spirv_1_0`，26.3/26.4 模块头降到 SPIR-V 1.0）。`maxMemoryAllocationSize` 无法经维护3查询时回退到最大 device-local 堆。

### 为什么在 Vulkan 1.1 设备上需要 LavaFlow

Minecraft 26.3 自带的 Vulkan 后端在创建管线时**只走 dynamic rendering**：图形管线永远通过 `VkPipelineRenderingCreateInfo`（`VK_KHR_dynamic_rendering`）描述附件，从不设置 `renderPass`。因此在不支持该扩展的设备上，原版 Vulkan 后端无法工作。

LavaFlow 为此提供**旧版渲染通道（legacy render pass）路径**：按颜色/深度附件格式缓存 `VkRenderPass` 与 `VkFramebuffer`，并把管线创建为绑定该 render pass 的传统管线。这条路径是本分支自有的实现，Minecraft 官方后端没有对应物可供参照。

### SPIR-V 版本降级

26.3 把着色器编译从后端移到了前端（`GlslCompiler`），而该前端**硬编码**按 Vulkan 1.2 目标编译：

```java
shaderc_compile_options_set_target_env(options, shaderc_target_env_vulkan,
                                       shaderc_env_version_vulkan_1_2);
```

它既不覆盖 SPIR-V 版本，也不感知实际设备，因此 shaderc 按 target env 决定版本，产出 **SPIR-V 1.5** 模块。

设备可接受的 SPIR-V 上限由自身 Vulkan 版本决定：Vulkan 1.1 设备除非启用 `VK_KHR_spirv_1_4`，上限为 **SPIR-V 1.3**（1.2 及以上才是 1.5）。二者冲突时的现象很不直观：`vkCreateShaderModule` 会**成功**接受模块，直到首次 `vkCreateGraphicsPipelines` 才以 `VK_ERROR_INITIALIZATION_FAILED`（`VkResult -3`）失败。

26.2 不会遇到这个问题，因为当时由后端自己编译着色器并固定目标版本（见 `LavaFlowShaderc`：`shaderc_env_version_vulkan_1_1` + `shaderc_spirv_version_1_3`）。26.3 把编译移交前端后，后端不再能设置 shaderc 选项，**模块头部成了唯一可纠正的位置**。

`LavaFlowSpirv` 因此读取模块头部的版本字，并在设备无法接受时**复制**模块、只把该版本字降到设备上限：

- 其余字节（指令、调试信息，以及描述符集布局与管线状态所依赖的 binding / location 修饰）逐字节保留；
- 设备本就能接受时**原样透传**，能力足够的设备因此完全不受影响；
- 上限由 `LavaFlowVulkanContext.maxSpirvVersion()` 按有效设备版本（实例与设备的较低者）推导（1.0 → 1.0，1.1 → 1.3，1.2 → 1.5，1.3 → 1.6，1.1 且启用 `VK_KHR_spirv_1_4` → 1.4）。

前提是着色器没有使用高于目标版本的指令——版本字反映的是编译目标环境，而非着色器实际需要的指令；对前端产出的这批 GLSL 成立。若怀疑降级本身有问题，可用 `-Dlavaflow.noSpirvDowngrade=true` 关闭降级做 A/B 对照。

### SDL 与 Vulkan 库的加载前提（26.3 特有）

SDL 的 Vulkan 入口只有在 SDL 自己加载过 Vulkan 库之后才有意义，`SDL_Vulkan_GetPresentationSupport` 亦然。
26.3 的 `createDevice` 按设计跑在窗口之前，此时没有任何东西能隐式加载它，因此 `createInstance()` 开头显式调用
`SDL_Vulkan_LoadLibrary`（该调用幂等：重复调用、以及窗口已存在后再调，实测均返回 true 且不报错）。

桌面端漏掉它会得到一个**指向错误方向的报错**：库未加载时呈现查询对每个队列族都返回 false，于是每个设备都被拒，
最终抛 `No Vulkan 1.1 device with a graphics queue family and a presentable queue family found`——真因在那句
`SDL_Vulkan_LoadLibrary`，与设备本身是否有可呈现的队列族无关。

**Android 上这一步不起作用**（既不会因此修好，也不会因此变坏）：SDL 的 Android 后端没有实现呈现查询钩子
（`SDL_androidvideo.c` 只挂了 LoadLibrary / UnloadLibrary / GetInstanceExtensions / CreateSurface /
DestroySurface 五个），平台无法回答时的默认是**返回 true**；且带 `SDL_WINDOW_VULKAN` 的窗口创建会隐式加载库。
所以这条修复只对桌面端有意义。

**26.2 走 GLFW，没有这个前提，不要搬运过来。**

`LavaFlowVulkanContextTest` 覆盖了这个前提：把上面那次 `SDL_Vulkan_LoadLibrary` 去掉，它就会以
`No Vulkan 1.1 device with a graphics queue family and a presentable queue family found` 失败。该用例因此把
**窗口刻意排在上下文之后**创建——带 `SDL_WINDOW_VULKAN` 的窗口会隐式加载 Vulkan 库，顺序颠倒就会把这个前提盖掉。

### 与 26.2 的差异：surface 建立时机，以及由此决定的呈现判断

26.2 先建 surface、再选设备，因此能用 `vkGetPhysicalDeviceSurfaceSupportKHR` 逐族问"这个族能否呈现到**这个
surface**"——这是权威答案。**26.3 做不到，原因不在实现而在调用顺序**：Minecraft 的 `GpuBackend.createDevice` 跑在
`createWindow` 之前，设备必须在窗口存在之前建成，而该查询的第一个参数就是 surface。所以 26.3 只能问 SDL 的
`SDL_Vulkan_GetPresentationSupport`，它回答的是"这个族在**该显示**上能否呈现"，粒度是显示而非某个 surface。这是
能问到的最近似问题，不等价于权威答案：理论上存在 SDL 答"可以"、而窗口的 surface 实际不支持的情形；26.2 不受此影响。

队列族分离与上者无关，已与 26.2 对齐：两者现在都允许图形族与呈现族**不是同一个族**——`findFamilies` 分别取两者，
`createDevice` 相应建 1 或 2 条队列，交换链在两者不同时以 concurrent 模式创建，并呈现到 `presentQueue`。此前 26.3
只接受"图形+呈现合一"的族，会把这类设备整个拒掉，那正是"26.2 能用而 26.3 不能用"的那批设备。

*这一处没有自动化用例能覆盖分离路径：lavapipe 只暴露一个"图形+呈现合一"的族，走不到两族不同的分支。*



分支差异备忘：26.2 没有 SPIR-V 版本降级与 SDL Vulkan 库加载前提这两节（26.2 走 GLFW，不受影响）；26.2 / 26.3 没有 26.4 的版本协商入口选择，`synchronization2` 的细节见下文。

### 为什么在 Vulkan 1.1 设备上需要 LavaFlow

Minecraft 26.3 自带的 Vulkan 后端在创建管线时**只走 dynamic rendering**：图形管线永远通过 `VkPipelineRenderingCreateInfo`（`VK_KHR_dynamic_rendering`）描述附件，从不设置 `renderPass`。因此在不支持该扩展的设备上，原版 Vulkan 后端无法工作。

LavaFlow 为此提供**旧版渲染通道（legacy render pass）路径**：按颜色/深度附件格式缓存 `VkRenderPass` 与 `VkFramebuffer`，并把管线创建为绑定该 render pass 的传统管线。这条路径是本分支自有的实现，Minecraft 官方后端没有对应物可供参照。


### SPIR-V 版本降级

26.3 把着色器编译从后端移到了前端（`GlslCompiler`），而该前端**硬编码**按 Vulkan 1.2 目标编译：

```java
shaderc_compile_options_set_target_env(options, shaderc_target_env_vulkan,
                                       shaderc_env_version_vulkan_1_2);
```

它既不覆盖 SPIR-V 版本，也不感知实际设备，因此 shaderc 按 target env 决定版本，产出 **SPIR-V 1.5** 模块。

设备可接受的 SPIR-V 上限由自身 Vulkan 版本决定：Vulkan 1.1 设备除非启用 `VK_KHR_spirv_1_4`，上限为 **SPIR-V 1.3**（1.2 及以上才是 1.5）。二者冲突时的现象很不直观：`vkCreateShaderModule` 会**成功**接受模块，直到首次 `vkCreateGraphicsPipelines` 才以 `VK_ERROR_INITIALIZATION_FAILED`（`VkResult -3`）失败。

26.2 不会遇到这个问题，因为当时由后端自己编译着色器并固定目标版本（见 `LavaFlowShaderc`：`shaderc_env_version_vulkan_1_1` + `shaderc_spirv_version_1_3`）。26.3 把编译移交前端后，后端不再能设置 shaderc 选项，**模块头部成了唯一可纠正的位置**。

`LavaFlowSpirv` 因此读取模块头部的版本字，并在设备无法接受时**复制**模块、只把该版本字降到设备上限：

- 其余字节（指令、调试信息，以及描述符集布局与管线状态所依赖的 binding / location 修饰）逐字节保留；
- 设备本就能接受时**原样透传**，能力足够的设备因此完全不受影响；
- 上限由 `LavaFlowVulkanContext.maxSpirvVersion()` 按有效设备版本（实例与设备的较低者）推导（1.0 → 1.0，1.1 → 1.3，1.2 → 1.5，1.3 → 1.6，1.1 且启用 `VK_KHR_spirv_1_4` → 1.4）。

前提是着色器没有使用高于目标版本的指令——版本字反映的是编译目标环境，而非着色器实际需要的指令；对前端产出的这批 GLSL 成立。若怀疑降级本身有问题，可用 `-Dlavaflow.noSpirvDowngrade=true` 关闭降级做 A/B 对照。


### SDL 与 Vulkan 库的加载前提（26.3 特有）

SDL 的 Vulkan 入口只有在 SDL 自己加载过 Vulkan 库之后才有意义，`SDL_Vulkan_GetPresentationSupport` 亦然。
26.3 的 `createDevice` 按设计跑在窗口之前，此时没有任何东西能隐式加载它，因此 `createInstance()` 开头显式调用
`SDL_Vulkan_LoadLibrary`（该调用幂等：重复调用、以及窗口已存在后再调，实测均返回 true 且不报错）。

桌面端漏掉它会得到一个**指向错误方向的报错**：库未加载时呈现查询对每个队列族都返回 false，于是每个设备都被拒，
最终抛 `No Vulkan 1.1 device with a graphics queue family and a presentable queue family found`——真因在那句
`SDL_Vulkan_LoadLibrary`，与设备本身是否有可呈现的队列族无关。

**Android 上这一步不起作用**（既不会因此修好，也不会因此变坏）：SDL 的 Android 后端没有实现呈现查询钩子
（`SDL_androidvideo.c` 只挂了 LoadLibrary / UnloadLibrary / GetInstanceExtensions / CreateSurface /
DestroySurface 五个），平台无法回答时的默认是**返回 true**；且带 `SDL_WINDOW_VULKAN` 的窗口创建会隐式加载库。
所以这条修复只对桌面端有意义。

**26.2 走 GLFW，没有这个前提，不要搬运过来。**

`LavaFlowVulkanContextTest` 覆盖了这个前提：把上面那次 `SDL_Vulkan_LoadLibrary` 去掉，它就会以
`No Vulkan 1.1 device with a graphics queue family and a presentable queue family found` 失败。该用例因此把
**窗口刻意排在上下文之后**创建——带 `SDL_WINDOW_VULKAN` 的窗口会隐式加载 Vulkan 库，顺序颠倒就会把这个前提盖掉。


### 与 26.2 的差异：surface 建立时机，以及由此决定的呈现判断

26.2 先建 surface、再选设备，因此能用 `vkGetPhysicalDeviceSurfaceSupportKHR` 逐族问"这个族能否呈现到**这个
surface**"——这是权威答案。**26.3 做不到，原因不在实现而在调用顺序**：Minecraft 的 `GpuBackend.createDevice` 跑在
`createWindow` 之前，设备必须在窗口存在之前建成，而该查询的第一个参数就是 surface。所以 26.3 只能问 SDL 的
`SDL_Vulkan_GetPresentationSupport`，它回答的是"这个族在**该显示**上能否呈现"，粒度是显示而非某个 surface。这是
能问到的最近似问题，不等价于权威答案：理论上存在 SDL 答"可以"、而窗口的 surface 实际不支持的情形；26.2 不受此影响。

队列族分离与上者无关，已与 26.2 对齐：两者现在都允许图形族与呈现族**不是同一个族**——`findFamilies` 分别取两者，
`createDevice` 相应建 1 或 2 条队列，交换链在两者不同时以 concurrent 模式创建，并呈现到 `presentQueue`。此前 26.3
只接受"图形+呈现合一"的族，会把这类设备整个拒掉，那正是"26.2 能用而 26.3 不能用"的那批设备。

*这一处没有自动化用例能覆盖分离路径：lavapipe 只暴露一个"图形+呈现合一"的族，走不到两族不同的分支。*



## 版本协商：设备报多少，就用多少

本分支（26.4）不再把实例锁死在 1.1当上限，而是**先问设备，再决定用哪套入口**：

```text
probedApiVersion = min(vkEnumerateInstanceVersion, 设备 apiVersion)
featureLevel     = clamp(probedApiVersion, 1.1, 1.4)
```

规则就一条：**设备报多少，就用多少版本的后端；地板 1.1，天花板 1.4。**

| `featureLevel` | 动态渲染 | synchronization2 | 入口选择 |
| --- | --- | --- | --- |
| 1.1 | `VK_KHR_dynamic_rendering` 扩展 | `VK_KHR_synchronization2` 扩展 | 只走 `vkCmd*KHR` |
| 1.2 | 同上 | 同上 | 同上 |
| 1.3 | 核心（写进 `VkPhysicalDeviceVulkan13Features`） | 核心（同一份 1.3 特性结构） | 走核心入口名 |
| 1.4 | 同上 | 同上 | 同上 |

两个必须知道的现实：

- **Android 的 loader 只回答 `1.1.0`**（`vkEnumerateInstanceVersion`），实例因此只能声明 1.1；此时核心 1.3 的入口名**不会被导出**，调过去就是空指针。所以"设备报 1.3"不等于"能调 `vkCmdPipelineBarrier2`"，这也是 `featureLevel` 取 `min` 的原因。
- **同一份 `VkPhysicalDeviceVulkan13Features` 只能挂一次**：核心路径下动态渲染与 sync2 必须写进同一个结构体，挂两个同 `sType` 的结构是非法链。

26.3 / 26.2 分支没有这一层，sync2 与动态渲染都只走扩展路径；设备若是只把 sync2 当核心能力（不列扩展名），这两条分支不会启用它。`-Dlavaflow.sync2=false` 可单独关掉做 A/B。


## synchronization2

`vkCmdPipelineBarrier` 到 `vkCmdPipelineBarrier2` 是**结构体 1:1 转换**：阶段位与访问位在 1.1 与 sync2 之间取值相同，只搬运，不改语义。默认启用（设备支持时），失败自动退回老入口并打一次 stderr。

四个踩过的坑，按踩到的顺序：

1. **LWJGL 没导出 `VK_KHR_SYNCHRONIZATION2_EXTENSION_NAME`**：只能用字符串字面量 `"VK_KHR_synchronization2"`。
2. **核心入口名可能不存在**（见上节），所以入口按"核心还是扩展"选，不按版本号猜。
3. **一次转换 5742 条图片屏障会把线程栈撑爆**。`VkImageMemoryBarrier2KHR` 每条 96 字节，5742 条约 538 KiB；真机栈是 `-Dorg.lwjgl.system.stackSize=320`（320 KiB），直接 `OutOfMemoryError: Out of stack space`。这是 `Error` 而不是 `Exception`，从 `createRenderPass` 里逃出去，游戏侧 `isInRenderPass` 就永远停在 true，表象变成 `Close the existing render pass before creating a new one`——**报错位置和真正的原因差了三层**。修法：转换所需字节超过 24 KiB 就改在后端堆上分配（`nmemCalloc`），`finally` 释放；`VkDependencyInfoKHR` 本身常驻栈上。
4. **`System.Logger` 在这个环境会丢行**：`Vulkan capabilities:` 与"结束通道失败"两条都没落盘过。所以 sync2 的关键诊断全部改走 `System.err` + `printStackTrace()`。

### 精确掩码：已实现，两种负载下都没有收益

`-Dlavaflow.narrowCopyBarrier=true` 会把拷贝屏障从"两侧全刷"（`ALL_COMMANDS` + `MEMORY_READ|MEMORY_WRITE`）换成精确掩码（写侧 `TRANSFER|ALL_GRAPHICS|COMPUTE`，读侧 `VERTEX_INPUT|DRAW_INDIRECT|各着色器|TRANSFER`）。实测：

| 负载 | 老掩码 `p50` | 精确掩码 `p50` | 结论 |
| --- | --- | --- | --- |
| 8 区块（填充瓶颈） | 29.07 ms | 29.01～29.17 ms | 无差 |
| 32 区块（命令数 ×7） | 73.65 ms | 75.1～75.9 ms | 无差，方向甚至偏慢 |

**默认保持老掩码。** 精确掩码留作开关，原因是收益被填充/几何掩盖，不是掩码写错了。


### 26.2 / 26.3 的 synchronization2 差异

26.2 / 26.3 没有 26.4 的版本协商入口选择，细节以各自分支 README 历史版本为准，要点：

- `synchronization2` 仍默认在设备支持时启用，`-Dlavaflow.sync2=false` 可关；1.1/1.2 走 `VK_KHR_synchronization2` 扩展，1.3/1.4 走核心（Android loader 只报 1.1.0，真机落在扩展路径）。
- 设备创建失败时先关 sync2 重试一次；转换所需字节超过 24 KiB 改在后端堆分配。
- `packMultiDraw` 按能力默认开（`multiDrawIndirect` 且 `maxDrawIndirectCount > 1`），超过上限按 `limits.maxDrawIndirectCount` 夹取切成多条，`-Dlavaflow.packMultiDraw=false` 可关。
- 精确掩码未移植；通道合并机制保留但默认白名单为空。
