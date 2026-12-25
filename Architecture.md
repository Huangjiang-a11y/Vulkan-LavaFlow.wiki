# 功能与架构

## 当前功能

- LavaFlow 自有的 Vulkan 实例、呈现设备、队列与交换链
- Blaze3D 纹理、缓冲、采样器、管线、渲染通道与命令编码
- 动态渲染与旧版渲染通道路径
- push-descriptor 与 descriptor-set 路径
- 显式资源生命周期与队列同步
- Vulkan 原生纹理传输、blit、清除与呈现
- 缩放与交换链重建处理
- 最终呈现 blit 时反转目标 Y 坐标
- **SPIR-V 版本降级**，使 Vulkan 1.0/1.1 设备可执行前端编译出的 SPIR-V 1.5 模块
- Sodium 0.9.2 兼容：Sodium 的 Vulkan 地形路径在 LavaFlow 上运行（`ext_multidraw` / indirect），而非回退到 OpenGL
- 描述符集与所属布局绑定生命周期：重载着色器后不会命中为已释放布局建成的条目

LavaFlow 使用顺时针前面，且不启用 shaderc 的 invert-Y 选项。这些约定是为了匹配 Minecraft 官方 Vulkan 后端的行为。


## 架构

```text
Minecraft Blaze3D API
        |
LavaFlow Fabric 适配器（dev.lavaflow.minecraft）
        |
LavaFlow Vulkan 后端（dev.lavaflow.vulkan）
        |
Vulkan 1.0+
```

面向 Minecraft 的适配器位于 `dev.lavaflow.minecraft`。`dev.lavaflow.vulkan` 下的独立 Vulkan 渲染器不包含任何 Minecraft 类，从而将 Vulkan 资源所有权与批处理策略与 Minecraft 解耦。

### 源码结构

```text
src/
├── main/java/dev/lavaflow/
│   ├── vulkan/                    # 独立 Vulkan 核心，无 Minecraft 类
│   │   ├── LavaFlowRenderer.java         # 渲染器主循环
│   │   ├── FrameResources.java           # 帧资源管理
│   │   ├── QueueFamilies.java            # 队列族查询
│   │   ├── SwapchainState.java           # 交换链状态
│   │   ├── SwapchainSupport.java         # 交换链能力查询
│   │   └── VulkanException.java          # 异常封装
│   └── smoke/
│       └── LavaFlowSmoke.java            # 独立 GLFW + Vulkan 清屏验证
│
├── minecraft/java/dev/lavaflow/minecraft/
│   ├── LavaFlowBackend.java              # 实现 Blaze3D GpuBackend
│   ├── LavaFlowDevices.java              # 判定当前设备是否为 LavaFlow 后端
│   ├── AsyncParticlesCompat.java         # AsyncParticles 兼容（可选模组的反射桥接）
│   ├── MixinPluginUtil.java
│   ├── vulkan/                           # Blaze3D Vulkan 实现
│   │   ├── LavaFlowVulkanContext.java         # 实例/设备/队列/交换链与扩展协商
│   │   ├── LavaFlowDevice.java                # 实现 GpuDeviceBackend
│   │   ├── LavaFlowCommandEncoder.java
│   │   ├── LavaFlowRenderPass.java            # 动态渲染 + 旧版渲染通道路径
│   │   ├── LavaFlowRenderPipeline.java        # 管线布局与图形管线创建
│   │   ├── LavaFlowSpirv.java                 # SPIR-V 版本降级
│   │   ├── LavaFlowShaderc.java               # shaderc 动态库定位（编译已移交前端）
│   │   ├── LavaFlowGpuTexture.java / LavaFlowGpuTextureView.java
│   │   ├── LavaFlowGpuSampler.java / LavaFlowGpuBuffer.java / LavaFlowGpuSurface.java
│   │   ├── LavaFlowDescriptorCache.java / LavaFlowTransientMemory.java
│   │   ├── LavaFlowQueryPool.java / LavaFlowFence.java / LavaFlowFrameStats.java
│   │   ├── LavaFlowVk.java                    # GpuFormat / 枚举到 Vk 常量的映射
│   │   └── LavaFlowVersion.java               # 构建标识（版本 + 提交）
│   ├── mixin/                            # 核心 mixin（始终应用）
│   │   ├── PreferredGraphicsApiMixin.java        # 选中 LavaFlow 为后端
│   │   ├── GpuDeviceBackendAccessor.java         # 读取具体类 FrontendGpuDevice 上的 backend 字段
│   │   ├── FramerateLimitMixin.java              # 帧率限制插桩（系统属性门控）
│   │   ├── FrameStatsMixin.java                  # 帧统计插桩（系统属性门控）
│   │   ├── TextureAtlasMaxSizeFallbackMixin.java # 图集尺寸异常时的兜底（见"已知限制"）
│   │   └── AsyncParticlesVulkanBackendMixin.java # AsyncParticles 兼容（可选模组）
│   └── sodium/                           # Sodium 兼容
│       ├── LavaFlowSodium.java                # 绘制路径选择
│       ├── LavaFlowSodiumMixinPlugin.java     # 未安装 Sodium 时跳过
│       └── mixin/
│           └── DrawBackendMixin.java          # 路由 Sodium 至其 Vulkan 路径
│
├── minecraft/resources/                  # 模组资源
│   ├── fabric.mod.json
│   ├── lavaflow.mixins.json              # 核心 mixin 配置
│   └── lavaflow-sodium.mixins.json       # Sodium mixin 配置（插件门控）
│
├── sodiumStub/java/net/caffeinemc/       # Sodium 编译期签名 stub（不打包）
│   └── .../device/backend/DrawBackend.java
│
├── minecraft-test/java/                  # 需要 MC / Blaze3D 类的单元测试
│   ├── LavaFlowVkTest.java
│   └── LavaFlowSpirvTest.java
│
└── test/java/                            # 纯逻辑单元测试
    └── QueueFamiliesTest.java
```

`src/sodiumStub` 是**编译期签名 stub**，运行时由真实的 Sodium 提供实现，产物不会被打包。它必须与真实 jar 的形态完全一致：约定了真实类中不存在的成员时，编译依旧通过，直到运行时在 mixin 内部才失败——正因如此，一个 Sodium 早已移除的 `VkCommandBuffer` 字段曾长期未被发现。修改 stub 前请先用 `javap` 核对真实 jar。

### Sodium 兼容说明

Sodium 通过检测 Minecraft 自有的 `VulkanDevice` 来选择绘制路径，因此一个外部的 Vulkan 后端原本会被当作 OpenGL，Sodium 会发起 OpenGL 调用。`DrawBackendMixin` 注入 `DrawBackend.chooseBackend`，在识别出 LavaFlow 设备时直接给出 Vulkan 路径。

**这一节只对装了 Sodium 的人有意义**：`fabric.mod.json` 里没有声明对 Sodium 的依赖或建议，所以没装 Sodium 时启动器不会提示任何东西，LavaFlow 照常工作。兼容层按类存在与否自行接线：检测到 `net.caffeinemc.mods.sodium.client.gpu.device.backend.DrawBackend`（Sodium 0.9.4 起的包名）就应用 mixin，检测不到就整份配置跳过。

因此 **Sodium 需要 0.9.4 及以上**：0.9.3 及更早版本的 `DrawBackend` 不在这个包名下，兼容 mixin 不会应用，Sodium 会把 LavaFlow 当成 OpenGL 设备并走它的 OpenGL 路径——而面向 Vulkan-only 设备的机器上根本没有 OpenGL，地形会画不出来。旧版本降级兼容没有做，因为那个包名对应的正是"无需交出命令缓冲/管线布局/描述符集"的新接口。

Sodium 0.9.4+ 通过 Blaze3D 渲染通道 API 发起地形绘制（`RenderPass.multiDrawIndexed` / `RenderPass.drawIndexedIndirect`），并自行在管线上声明 push-constant 大小（`RenderPipeline.Builder.withPushConstantSize`）。**LavaFlow 只需让 Sodium 认出自己是 Vulkan 设备**，无需向它交出命令缓冲、管线布局或描述符集——更早的 Sodium 版本需要这些，0.9.2 已不再需要，相关桥接代码随之移除。

设备识别由 `GpuDeviceBackendAccessor` 读取 `backend` 字段完成，该 mixin 声明在**核心**配置中而非 Sodium 配置中，因为需要这个答案的不止 Sodium（见下文 AsyncParticles）。字段位于**具体类** `FrontendGpuDevice` 上（26.3 的 `GpuDevice` 是纯接口，没有字段），因此 mixin 必须指向具体类：指向接口会导致访问器方法根本不被生成，直到有人询问设备类型时才以 `AbstractMethodError` 崩溃。

判定逻辑集中在 `LavaFlowDevices` 里，其中 **`null` 表示"读不到"，不是"不是 LavaFlow"** —— 这两者需要不同的回退，混淆它们正是 AsyncParticles 守卫曾经失效的原因。

绘制路径优先选择 `VK_MULTIDRAW`（`ext_multidraw`，把绘制打包进普通 CPU 数组）；设备不支持 `multiDrawDirectInterleaved` 时退回 `VK_INDIRECT`。

关于 `multiDrawIndexed`：核心 Vulkan 1.1 没有 `VK_EXT_multi_draw`，所以 LavaFlow 从直接内存读取交错命令数组，逐条发出 `vkCmdDrawIndexed`。命令数与 multi-draw 相同，只是没有单条调用。


### 源码结构

```text
src/
├── main/java/dev/lavaflow/
│   ├── vulkan/                    # 独立 Vulkan 核心，无 Minecraft 类
│   │   ├── LavaFlowRenderer.java         # 渲染器主循环
│   │   ├── FrameResources.java           # 帧资源管理
│   │   ├── QueueFamilies.java            # 队列族查询
│   │   ├── SwapchainState.java           # 交换链状态
│   │   ├── SwapchainSupport.java         # 交换链能力查询
│   │   └── VulkanException.java          # 异常封装
│   └── smoke/
│       └── LavaFlowSmoke.java            # 独立 GLFW + Vulkan 清屏验证
│
├── minecraft/java/dev/lavaflow/minecraft/
│   ├── LavaFlowBackend.java              # 实现 Blaze3D GpuBackend
│   ├── LavaFlowDevices.java              # 判定当前设备是否为 LavaFlow 后端
│   ├── AsyncParticlesCompat.java         # AsyncParticles 兼容（可选模组的反射桥接）
│   ├── MixinPluginUtil.java
│   ├── vulkan/                           # Blaze3D Vulkan 实现
│   │   ├── LavaFlowVulkanContext.java         # 实例/设备/队列/交换链与扩展协商
│   │   ├── LavaFlowDevice.java                # 实现 GpuDeviceBackend
│   │   ├── LavaFlowCommandEncoder.java
│   │   ├── LavaFlowRenderPass.java            # 动态渲染 + 旧版渲染通道路径
│   │   ├── LavaFlowRenderPipeline.java        # 管线布局与图形管线创建
│   │   ├── LavaFlowSpirv.java                 # SPIR-V 版本降级
│   │   ├── LavaFlowShaderc.java               # shaderc 动态库定位（编译已移交前端）
│   │   ├── LavaFlowGpuTexture.java / LavaFlowGpuTextureView.java
│   │   ├── LavaFlowGpuSampler.java / LavaFlowGpuBuffer.java / LavaFlowGpuSurface.java
│   │   ├── LavaFlowDescriptorCache.java / LavaFlowTransientMemory.java
│   │   ├── LavaFlowQueryPool.java / LavaFlowFence.java / LavaFlowFrameStats.java
│   │   ├── LavaFlowVk.java                    # GpuFormat / 枚举到 Vk 常量的映射
│   │   └── LavaFlowVersion.java               # 构建标识（版本 + 提交）
│   ├── mixin/                            # 核心 mixin（始终应用）
│   │   ├── PreferredGraphicsApiMixin.java        # 选中 LavaFlow 为后端
│   │   ├── GpuDeviceBackendAccessor.java         # 读取具体类 FrontendGpuDevice 上的 backend 字段
│   │   ├── FramerateLimitMixin.java              # 帧率限制插桩（系统属性门控）
│   │   ├── FrameStatsMixin.java                  # 帧统计插桩（系统属性门控）
│   │   ├── TextureAtlasMaxSizeFallbackMixin.java # 图集尺寸异常时的兜底（见"已知限制"）
│   │   └── AsyncParticlesVulkanBackendMixin.java # AsyncParticles 兼容（可选模组）
│   └── sodium/                           # Sodium 兼容
│       ├── LavaFlowSodium.java                # 绘制路径选择
│       ├── LavaFlowSodiumMixinPlugin.java     # 未安装 Sodium 时跳过
│       └── mixin/
│           └── DrawBackendMixin.java          # 路由 Sodium 至其 Vulkan 路径
│
├── minecraft/resources/                  # 模组资源
│   ├── fabric.mod.json
│   ├── lavaflow.mixins.json              # 核心 mixin 配置
│   └── lavaflow-sodium.mixins.json       # Sodium mixin 配置（插件门控）
│
├── sodiumStub/java/net/caffeinemc/       # Sodium 编译期签名 stub（不打包）
│   └── .../device/backend/DrawBackend.java
│
├── minecraft-test/java/                  # 需要 MC / Blaze3D 类的单元测试
│   ├── LavaFlowVkTest.java
│   └── LavaFlowSpirvTest.java
│
└── test/java/                            # 纯逻辑单元测试
    └── QueueFamiliesTest.java
```

`src/sodiumStub` 是**编译期签名 stub**，运行时由真实的 Sodium 提供实现，产物不会被打包。它必须与真实 jar 的形态完全一致：约定了真实类中不存在的成员时，编译依旧通过，直到运行时在 mixin 内部才失败——正因如此，一个 Sodium 早已移除的 `VkCommandBuffer` 字段曾长期未被发现。修改 stub 前请先用 `javap` 核对真实 jar。


### Sodium 兼容说明

Sodium 通过检测 Minecraft 自有的 `VulkanDevice` 来选择绘制路径，因此一个外部的 Vulkan 后端原本会被当作 OpenGL，Sodium 会发起 OpenGL 调用。`DrawBackendMixin` 注入 `DrawBackend.chooseBackend`，在识别出 LavaFlow 设备时直接给出 Vulkan 路径。

**这一节只对装了 Sodium 的人有意义**：`fabric.mod.json` 里没有声明对 Sodium 的依赖或建议，所以没装 Sodium 时启动器不会提示任何东西，LavaFlow 照常工作。兼容层按类存在与否自行接线：检测到 `net.caffeinemc.mods.sodium.client.gpu.device.backend.DrawBackend`（Sodium 0.9.4 起的包名）就应用 mixin，检测不到就整份配置跳过。

因此 **Sodium 需要 0.9.4 及以上**：0.9.3 及更早版本的 `DrawBackend` 不在这个包名下，兼容 mixin 不会应用，Sodium 会把 LavaFlow 当成 OpenGL 设备并走它的 OpenGL 路径——而面向 Vulkan-only 设备的机器上根本没有 OpenGL，地形会画不出来。旧版本降级兼容没有做，因为那个包名对应的正是"无需交出命令缓冲/管线布局/描述符集"的新接口。

Sodium 0.9.4+ 通过 Blaze3D 渲染通道 API 发起地形绘制（`RenderPass.multiDrawIndexed` / `RenderPass.drawIndexedIndirect`），并自行在管线上声明 push-constant 大小（`RenderPipeline.Builder.withPushConstantSize`）。**LavaFlow 只需让 Sodium 认出自己是 Vulkan 设备**，无需向它交出命令缓冲、管线布局或描述符集——更早的 Sodium 版本需要这些，0.9.2 已不再需要，相关桥接代码随之移除。

设备识别由 `GpuDeviceBackendAccessor` 读取 `backend` 字段完成，该 mixin 声明在**核心**配置中而非 Sodium 配置中，因为需要这个答案的不止 Sodium（见下文 AsyncParticles）。字段位于**具体类** `FrontendGpuDevice` 上（26.3 的 `GpuDevice` 是纯接口，没有字段），因此 mixin 必须指向具体类：指向接口会导致访问器方法根本不被生成，直到有人询问设备类型时才以 `AbstractMethodError` 崩溃。

判定逻辑集中在 `LavaFlowDevices` 里，其中 **`null` 表示"读不到"，不是"不是 LavaFlow"** —— 这两者需要不同的回退，混淆它们正是 AsyncParticles 守卫曾经失效的原因。

绘制路径优先选择 `VK_MULTIDRAW`（`ext_multidraw`，把绘制打包进普通 CPU 数组）；设备不支持 `multiDrawDirectInterleaved` 时退回 `VK_INDIRECT`。

关于 `multiDrawIndexed`：核心 Vulkan 1.1 没有 `VK_EXT_multi_draw`，所以 LavaFlow 从直接内存读取交错命令数组，逐条发出 `vkCmdDrawIndexed`。命令数与 multi-draw 相同，只是没有单条调用。
