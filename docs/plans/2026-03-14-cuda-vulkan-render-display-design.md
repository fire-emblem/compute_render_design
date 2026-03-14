# 基于 CUDA 的 Vulkan Render/Display 分层方案设计

## 1. 目标定义

本文档讨论一种面向纯计算 GPU 或弱图形 GPU 的图形软件栈方案，其核心目标是：

- 以 `Vulkan` 作为唯一图形前端接口。
- 基于 `CUDA` 构建软件化图形执行后端。
- 将系统明确分成 `render` 和 `display` 两个层级。
- 优先服务具身智能、仿真、合成数据、机器人视觉等场景。
- 首期只支持 `VS/FS/CS` 最小集合，不追求完整 Vulkan 兼容，也不追求接近传统图形卡的性能。

本方案的关键结论是：

- `render` 层在技术上成立，可独立构建并优先落地。
- `display` 层也成立，但不一定由目标 GPU 独立闭环，需要根据硬件能力选择本卡直出、异构显示或远程显示。

## 2. 范围与非目标

### 范围

- 支持 `Vulkan-compatible` 的最小离屏渲染能力。
- 支持 `vertex shader`、`fragment shader`、`compute shader`。
- 支持 `offscreen framebuffer`、`depth buffer`、`basic blend`、`texture/buffer`。
- 支持渲染结果驻留 GPU 内存，供后续 AI 推理或编码链路使用。
- 允许后续通过显示适配层接入屏幕输出。

### 非目标

- 不以替代通用桌面显卡为目标。
- 不追求 `swapchain/present` 的完整跨平台兼容。
- 不支持 `geometry shader`、`tessellation shader`、`ray tracing`、`mesh shader`。
- 不保证所有 Vulkan 扩展或所有像素格式。
- 不追求 AAA 游戏、桌面 UI 或高复杂透明场景的性能。

## 3. 可行性结论

### Render 层可行性

`Vulkan` 是图形抽象接口，本身不要求底层必须存在传统固定功能图形单元。只要软件栈能够提供等价的资源、命令提交、shader 执行、光栅化与 framebuffer 语义，即可在 `CUDA` 上构建受限的 Vulkan 运行时。

对本项目目标而言，`render` 层的核心可行性来源于：

- `CS` 可自然映射到 CUDA kernel。
- `VS` 具备良好的数据并行特征，适合 CUDA 执行。
- `FS` 和光栅化虽不如固定功能单元高效，但可通过软件管线实现。
- 场景目标偏向离屏渲染和 AI 输入生成，对性能和兼容性的要求明显低于通用图形卡。

### Display 层可行性

`display` 能力不是单靠 CUDA 就能完整闭环的，它需要额外的呈现通道。按硬件条件，存在三种成立路径：

1. `Native display`
   目标 GPU 自带显示控制器和 scanout，渲染结果可直接进入 swapchain/present 流程。
2. `Hybrid display`
   目标 GPU 负责渲染，结果传输到另一块带显示能力的 GPU 或核显进行显示。
3. `Remote display`
   目标 GPU 负责渲染，结果经编码或图像传输由远端设备显示。

因此，完整结论不是“CUDA 直接变成通用显卡”，而是“CUDA 完成 render，display 通过系统层适配实现”。

## 4. 总体架构

建议采用如下分层架构：

### 4.1 API Frontend 层

职责：

- 提供受限的 `Vulkan ICD`。
- 暴露最小必要的实例、设备、资源、命令缓冲和 pipeline 接口。
- 对上兼容 Vulkan 应用，对下转化为内部命令表示。

首期支持重点：

- `VkInstance` / `VkDevice` / `VkQueue`
- `VkBuffer` / `VkImage` / `VkSampler`
- `VkDescriptorSet` / `VkPipelineLayout`
- `VkCommandBuffer`
- `VkGraphicsPipeline` / `VkComputePipeline`
- `VkFence` / `VkSemaphore`
- `VkRenderPass` + `VkFramebuffer` 或受限 `dynamic rendering`

### 4.2 Runtime Core 层

职责：

- 管理对象生命周期。
- 维护 pipeline state、descriptor 绑定、图像布局和资源状态。
- 将 Vulkan 命令转换为内部执行图或 command stream。
- 负责同步模型和调度。

这一层是整个软件栈的控制面，不参与实际 shader 算法计算，但决定系统是否能稳定模拟 Vulkan 行为。

### 4.3 Shader Compiler 层

职责：

- 输入 `SPIR-V`。
- 解析 `VS/FS/CS` shader。
- 转换到统一的内部中间表示。
- 输出 `PTX` 或 CUDA 可加载模块。

设计要求：

- 统一描述 `descriptor`、`push constant`、`UBO/SSBO`、`sampled image` 访问语义。
- 为图形与计算 shader 复用尽量多的编译基础设施。
- 提供 shader cache 和 pipeline cache。

### 4.4 CUDA Render Backend 层

职责：

- 执行 `compute dispatch`。
- 实现软件化图形管线。

建议子模块：

- `vertex execution`
- `primitive assembly`
- `clipping/culling`
- `binning/tiling`
- `rasterization`
- `fragment shading`
- `depth/stencil`
- `blending`
- `texture sampling`

建议优先采用 `tile-based software rasterization`，原因如下：

- 更容易控制显存访问局部性。
- 更有利于 depth/color 的块状处理。
- 在 compute-only GPU 上较易获得可接受的性能。

### 4.5 Display Adapter 层

职责：

- 将 render 层输出转换为可显示结果。
- 根据部署环境接入不同呈现通路。

建议抽象为三个 backend：

- `native_scanout_backend`
- `hybrid_present_backend`
- `remote_present_backend`

该层和 render 层解耦，避免将显示链路要求反向污染渲染实现。

## 5. 推荐路线

推荐路线是：

`Vulkan-only frontend + CUDA software render backend + pluggable display adapters`

推荐理由：

- `Vulkan` 显式资源和同步模型更适合软件实现。
- 具身智能场景更关心离屏渲染和 GPU 内结果消费，不依赖桌面窗口系统。
- 将 `display` 设计为可插拔适配层，可以避免硬件显示能力的不确定性拖慢 render 主线。

不推荐直接以“完整 Vulkan 图形驱动”作为目标，因为那会显著扩大兼容面和状态复杂度，且与当前目标不匹配。

## 6. 最小功能集定义

首期 MVP 建议限制为以下范围：

### Shader stages

- `vertex`
- `fragment`
- `compute`

### Primitive

- `triangle list`

### Resource types

- `buffer`
- `2D image`
- `sampler`
- `uniform buffer`
- `storage buffer`
- `sampled image`
- `storage image`

### Render features

- viewport / scissor
- color attachment
- depth test / depth write
- 基本 alpha blend
- 单采样
- 单 subpass 或受限 dynamic rendering

### Display features

- render 层阶段仅保证 `offscreen image`
- display 层根据 backend 支持 `present`

### 明确排除

- `swapchain` 作为首期 render 必需能力
- `MSAA`
- 多 subpass 复杂依赖
- 稀有格式和压缩纹理的全面支持
- 高级同步扩展

## 7. 性能预期

该方案的性能判断应基于“能用”和“可扩展”，而非“接近传统图形卡”。

### 相对有利的场景

- 离屏渲染
- 多相机批处理
- RGB/depth/segmentation/normal 等 AI 输入生成
- 渲染结果直接在 GPU 上继续参与推理
- compute 与 graphics 混合 workload

### 相对不利的场景

- 高频率小三角密集绘制
- 重 overdraw
- 大量透明混合
- 高级抗锯齿
- 桌面 UI 和游戏型负载

### 结论

对于具身智能和仿真，性能上是“有实际价值的可接受”；对于通用图形卡替代，不成立。

## 8. Display 路径分析

### 方案 A：Native display

前提：

- 目标 GPU 具备显示控制器、scanout 和输出接口。

优点：

- 路径最直接。
- 额外拷贝最少。
- 对实时显示最有利。

缺点：

- 依赖硬件条件。
- 需要补齐平台相关显示集成，如 Linux 下 `DRM/KMS`。

结论：

如果硬件具备显示能力，这是最佳 display 形态，但不应作为唯一依赖路径。

### 方案 B：Hybrid display

前提：

- 系统内存在另一块可显示 GPU 或核显。

优点：

- 不要求计算卡本身有显示硬件。
- 适合服务器或工作站混合部署。
- 工程风险显著低于强行把纯计算卡做成本卡直出。

缺点：

- 多一次跨设备传输。
- 需要处理跨设备同步和共享内存或拷贝策略。

结论：

这是 display 层最务实的优先方案。

### 方案 C：Remote display

前提：

- 可接受客户端远端显示。

优点：

- 对硬件依赖最低。
- 与服务器部署形态天然匹配。
- 可与具身智能远程操控、可视化平台结合。

缺点：

- 编码和网络引入延迟。
- 不适合极低延迟本地交互。

结论：

这是最稳的兜底方案，也适合作为首个可演示 display backend。

## 9. 分阶段里程碑

### 阶段 1：Headless Render MVP

目标：

- 建立最小 `Vulkan ICD`。
- 打通 `CS`。
- 打通 `VS/FS` 的离屏渲染链路。
- 输出 `RGB/depth/segmentation`。

交付标准：

- 可运行基础 triangle 场景。
- 可生成离屏图像。
- 可在 GPU 内存保留结果。

### 阶段 2：Render 稳定化

目标：

- 补 descriptor、同步、格式、pipeline cache。
- 引入 tile-based raster 优化。
- 提升多 camera 和批量渲染能力。

交付标准：

- 可稳定运行具身智能代表性场景。
- 具备基本性能 profiling 和回归机制。

### 阶段 3：Display Adapter

目标：

- 优先实现 `hybrid` 或 `remote` backend。
- 在具备显示硬件时补 `native` backend。

交付标准：

- 可将 render 输出稳定送到显示链路。
- `render` 与 `display` 保持模块边界清晰。

## 10. 主要风险与边界

### 风险 1：Vulkan 语义模拟复杂度

即使只做最小集合，资源状态、同步和 pipeline 行为也有较高复杂度。解决策略是严格限制首期 feature surface，并明确 profile。

### 风险 2：FS/光栅化性能波动

软件化光栅后端天然弱于固定功能图形硬件。解决策略是围绕 tile、批处理、显存局部性和场景约束来设计。

### 风险 3：Display 能力依赖硬件和 OS

`display` 不能假设目标卡一定具备 scanout。解决策略是从架构上把 display 设计成独立适配层，并优先支持 `hybrid/remote`。

### 风险 4：兼容性预期失控

若外部把目标理解为“完整 Vulkan 显卡驱动”，项目范围会迅速失控。解决策略是在产品定义中明确：

- 这是 `Vulkan-compatible runtime`
- 面向 `headless/offscreen + optional display adapters`
- 面向具身智能/仿真，而非通用桌面图形

## 11. 最终建议

建议正式立项定义为：

`基于 CUDA 的 Vulkan-compatible software rendering runtime，并通过可插拔 display adapter 提供本地或远程显示能力。`

执行上应坚持以下原则：

- `render` 先于 `display`
- `Vulkan profile` 先于“全兼容”
- `hybrid/remote display` 先于“纯计算卡本卡直出”
- 以具身智能代表性 workload 验证可用性，而不是以图形基准分数作为首要目标
