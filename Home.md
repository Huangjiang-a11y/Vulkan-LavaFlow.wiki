# LavaFlow Wiki

LavaFlow 是 Minecraft Blaze3D API 的实验性 **Vulkan 1.0+ 图形后端**：用自有的 LWJGL Vulkan 实现替换 Blaze3D 实际渲染路径，从不调用 OpenGL；为不支持 dynamic rendering、synchronization2、push descriptors、multi-draw indirect 等特性的 Vulkan 1.0 / 1.1+ 设备提供兼容路径，并兼容 Sodium 0.9.4+ 的 Vulkan 地形路径。

> **100% AI 生成的项目**：源代码与文档 100% 由 AI 在人类指导下生成，属于实验性实现。依赖前请先审计代码并在自己的硬件上测试，并保留一个已知可用的旧 JAR。

本仓库是 LavaFlow 的 **a11y 分支**（fork 自 [EternityQwQ/LavaFlow-Fabric](https://github.com/EternityQwQ/LavaFlow-Fabric)，后者基于原始项目 [BZLZHH/LavaFlow](https://github.com/BZLZHH/LavaFlow)），聚焦早期移动端 GPU 与第三方模组的兼容性修复。

## 分支与版本

| 分支 | Minecraft | 当前版本 | 定位 |
| --- | --- | --- | --- |
| `26.4` | 26.4.1 | 1.0.0-alpha | 主开发分支，新特性先落这里 |
| `26.3` | 26.3 | 1.0.0-alpha | 跟随 26.3 稳定版 |
| `26.2` | 26.2 | 1.0.0-alpha | 跟随 26.2 稳定版 |

构建产物：`lavaflow-<Minecraft 版本>-1.0.0-alpha.jar`，发布在 [Releases](https://github.com/Huangjiang-a11y/Vulkan-LavaFlow/releases) 页面或 CI 产物里。

## 快速开始

1. 取对应分支的构建产物。
2. 放进该实例的 `mods` 目录。
3. 把实例图形 API 选为 Vulkan，用 Java 25 启动。
4. 出问题先看 `logs/latest.log` 中以 `[LavaFlow` 开头的行；诊断开关见[验证与诊断](Diagnostics)。

## 兼容性速览

| 组件 | 目标 |
| --- | --- |
| Minecraft | 26.4.1 / 26.3 / 26.2（对应分支） |
| 模组加载器 | Fabric Loader 0.19.5+（26.2 分支 0.19.3+） |
| 运行时 | Java 25 |
| 图形 API | Vulkan 1.0+ |
| Sodium（可选） | 0.9.4 及以上 |
| Vitrail Shaders / Iris Shaders | 不兼容（`breaks`） |

完整兼容性表与各版本差异见[兼容性与设备支持](Compatibility)。

## 文档目录

Wiki 内容以 `26.4` 分支为基准，26.2 / 26.3 的差异在相关页面标注，或见各分支的简洁 README。

- [兼容性与设备支持](Compatibility)：为什么 Vulkan 1.1 设备需要 LavaFlow、SPIR-V 降级、SDL 加载前提、surface 时机差异、版本协商、synchronization2。
- [功能与架构](Architecture)：当前功能、分层架构、源码结构、Sodium 兼容。
- [构建、安装与 smoke 渲染器](Build-and-Install)：构建命令、CI 流程、smoke 渲染器、Fabric 安装。
- [验证与诊断](Diagnostics)：验证层、移动端画像 `baselineDevice`、`frameStats`、F3 GPU 时间、日志说明。
- [已知限制与后续计划](Limitations-and-Roadmap)：已知限制、后续可做、AsyncParticles / Vitrail 兼容性、三条分支同步边界。
- [实测数据、状态与历史问题](Measurements-and-History)：Exynos 980 + PanVK 实测、性能悬崖、驱动崩溃分析、顶点绑定去重、采样布局等。
- [致谢与许可证](Credits-and-License)。

## 参考链接

- 仓库：[Huangjiang-a11y/Vulkan-LavaFlow](https://github.com/Huangjiang-a11y/Vulkan-LavaFlow)
- 原始项目：[BZLZHH/LavaFlow](https://github.com/BZLZHH/LavaFlow)
- Fabric 移植：[EternityQwQ/LavaFlow-Fabric](https://github.com/EternityQwQ/LavaFlow-Fabric)
