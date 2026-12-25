# 构建、安装与 smoke 渲染器

## 构建

前置条件：JDK 25、Vulkan 1.0+ loader 与驱动、Gradle 9.8.0+（26.4 分支的 Loom 1.19.7 硬性要求；26.3/26.2 仍可用 9.7.1）。构建并完整测试：

```sh
gradle --no-daemon clean check jar
```

两个测试源集由 `check` 一起跑：`src/test`（纯逻辑，无需 Minecraft 类）与 `src/minecraft-test`（需 Blaze3D 类，挂在 `check` 上，`gradle test` 不跑它）。任何靠验证层输出下结论的流程都要带 `--no-build-cache --rerun-tasks`：命中增量/缓存时构建照样成功、用例一个不跑，结论会被静默污染。测试输出在 `build/test-results/minecraftTest/*.xml`，不在控制台。

为什么 26.4 要用 Loom 1.19.7、Gradle 9.8：26.4 正式版及其 RC 把 78 个依赖改成了 `3.4.3-mojang` 这类 Mojang fork 后缀，Loom 1.18 把版本号按 `.` 切段转 int 就会抛 `NumberFormatException`，构建在配置阶段直接挂。Cargo 插件 id 因此用 `resolutionStrategy` 映射到 `net.fabricmc:fabric-loom`，wrapper 与 CI 的 `gradle-version` 一起升到 9.8.2。

产物输出至 `build/libs/lavaflow-26.4.1-1.0.0-alpha.jar`；版本号与提交由 `lavaflow-version.txt` 打进 JAR（启动时 `[lavaflow:config] build ...` 一行可见）。

GitHub Actions 对推送/PR/手动触发执行 `gradle --no-daemon clean check jar installDist`，并在 lavapipe 上开着验证层真跑一次渲染器 600 帧：断言“验证层确实应答”，不是退出码为 0（见 smoke 一节）。


## smoke 渲染器

运行独立的 Vulkan smoke 渲染器：

```sh
gradle run
```

有限帧的自动化运行：

```sh
gradle run --args='--frames=120'
```

窗口应通过 Vulkan 持续清屏，并在标题中显示所选 GPU 与帧数。关闭窗口时会演练有序的资源回收。

注意：smoke 成功时**不向 stdout/stderr 输出任何内容**，所选设备与帧数只出现在窗口标题里。因此"退出码为 0"
对一个根本没起来的渲染器同样成立——要把一次运行当真，就开着验证层跑，并确认那条 INFO 出现：

```sh
gradle installDist
JAVA_OPTS=-Dlavaflow.validation=true build/install/lavaflow/bin/lavaflow --frames=600
```


## 在 Fabric 上安装

1. 将 `build/libs/lavaflow-26.4.1-1.0.0-alpha.jar` 复制到 Minecraft 26.4 实例的 `mods` 目录。
2. 选择 Vulkan 作为实例的图形后端。
3. 使用 Java 25 启动 Minecraft。

Sodium 为可选依赖，装上可启用 LavaFlow 上的 Vulkan 地形渲染路径。

对于 Android 上的 FCL，典型的模组路径为：

```text
/storage/emulated/0/FCL/.minecraft/versions/26.4-Fabric/mods/
```

具体实例目录可能因启动器配置而异。
