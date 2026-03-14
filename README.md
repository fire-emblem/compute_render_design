# shader_compiler

基于 CUDA 的 Vulkan Render/Display 分层图形软件栈设计仓库。

当前仓库阶段以方案和计划为主，目标是在无传统图形渲染单元的 GPU 上，评估并规划一套面向具身智能、仿真和合成数据场景的图形能力软件栈。首期方向收敛为：

- 以 `Vulkan` 作为唯一图形前端
- 只考虑 `VS/FS/CS` 最小集合
- 将系统分成 `render` 和 `display` 两层
- 优先支持 `headless/offscreen`，显示能力按 `native`、`hybrid`、`remote` 三类路径扩展

## 仓库内容

- [设计方案](docs/plans/2026-03-14-cuda-vulkan-render-display-design.md)
- [实施计划](docs/plans/2026-03-14-cuda-vulkan-render-display-implementation-plan.md)

## 当前结论

- `render` 层在技术上成立，可基于 `CUDA + Vulkan-compatible runtime + software raster pipeline` 实现。
- `display` 层也成立，但是否支持本卡直连显示器取决于目标 GPU 是否具备显示控制器与 scanout 能力。
- 对具身智能和仿真场景，该路线的目标应定义为“可用型图形运行时”，而不是“通用桌面显卡替代”。

## 后续工作

- 细化 Vulkan 最小功能矩阵
- 完善模块划分、对象模型和数据流设计
- 按阶段推进 `render` 优先、`display` 后接的实现路线
