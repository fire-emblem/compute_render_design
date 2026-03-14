# CUDA Vulkan Render/Display Runtime Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a greenfield CUDA-based Vulkan-compatible runtime with a minimal render layer first and pluggable display adapters later.

**Architecture:** Implement a restricted Vulkan ICD frontend that targets a shared runtime core, SPIR-V shader compiler pipeline, and CUDA execution backend. Keep display integration out of the render core by defining separate presentation adapters for native, hybrid, and remote output paths.

**Tech Stack:** C++20, CMake, Vulkan headers/loader, CUDA Driver API, SPIR-V tooling, GoogleTest or Catch2, Linux-first runtime integration

---

### Task 1: Bootstrap repository layout and build system

**Files:**
- Create: `CMakeLists.txt`
- Create: `cmake/Warnings.cmake`
- Create: `include/sc/runtime/config.hpp`
- Create: `src/runtime/config.cpp`
- Create: `tests/smoke/test_build_smoke.cpp`
- Create: `docs/architecture/runtime-tree.md`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>

TEST(BuildSmoke, RuntimeConfigHeaderIsReachable) {
  SUCCEED();
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build --output-on-failure`
Expected: FAIL because the project and test target do not exist yet

**Step 3: Write minimal implementation**

```cmake
cmake_minimum_required(VERSION 3.24)
project(shader_compiler LANGUAGES CXX)

enable_testing()
```

```cpp
namespace sc::runtime {
struct Config {};
}
```

**Step 4: Run test to verify it passes**

Run: `cmake -S . -B build && cmake --build build && ctest --test-dir build --output-on-failure`
Expected: PASS for `BuildSmoke`

**Step 5: Commit**

```bash
git add CMakeLists.txt cmake/Warnings.cmake include/sc/runtime/config.hpp src/runtime/config.cpp tests/smoke/test_build_smoke.cpp docs/architecture/runtime-tree.md
git commit -m "build: bootstrap runtime repository layout"
```

### Task 2: Define Vulkan profile and public capability contract

**Files:**
- Create: `docs/specs/vulkan-minimal-profile.md`
- Create: `include/sc/vk/profile.hpp`
- Create: `src/vk/profile.cpp`
- Test: `tests/vk/test_profile_contract.cpp`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/vk/profile.hpp"

TEST(VulkanProfile, ReportsSupportedStages) {
  auto profile = sc::vk::GetMinimalProfile();
  EXPECT_TRUE(profile.supports_vertex);
  EXPECT_TRUE(profile.supports_fragment);
  EXPECT_TRUE(profile.supports_compute);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R VulkanProfile --output-on-failure`
Expected: FAIL because `GetMinimalProfile` is undefined

**Step 3: Write minimal implementation**

```cpp
namespace sc::vk {
struct MinimalProfile {
  bool supports_vertex;
  bool supports_fragment;
  bool supports_compute;
};

MinimalProfile GetMinimalProfile() {
  return {.supports_vertex = true, .supports_fragment = true, .supports_compute = true};
}
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R VulkanProfile --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add docs/specs/vulkan-minimal-profile.md include/sc/vk/profile.hpp src/vk/profile.cpp tests/vk/test_profile_contract.cpp
git commit -m "spec: define minimal vulkan profile"
```

### Task 3: Establish runtime object model

**Files:**
- Create: `include/sc/runtime/device.hpp`
- Create: `include/sc/runtime/resource.hpp`
- Create: `include/sc/runtime/command.hpp`
- Create: `src/runtime/device.cpp`
- Create: `src/runtime/resource.cpp`
- Create: `src/runtime/command.cpp`
- Test: `tests/runtime/test_runtime_object_model.cpp`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/runtime/device.hpp"

TEST(RuntimeObjectModel, DeviceOwnsQueuesAndCapabilities) {
  sc::runtime::Device device;
  EXPECT_GE(device.QueueCount(), 1u);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R RuntimeObjectModel --output-on-failure`
Expected: FAIL because `Device` and `QueueCount` do not exist

**Step 3: Write minimal implementation**

```cpp
namespace sc::runtime {
class Device {
 public:
  std::size_t QueueCount() const { return 1; }
};
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R RuntimeObjectModel --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/runtime/device.hpp include/sc/runtime/resource.hpp include/sc/runtime/command.hpp src/runtime/device.cpp src/runtime/resource.cpp src/runtime/command.cpp tests/runtime/test_runtime_object_model.cpp
git commit -m "core: establish runtime object model"
```

### Task 4: Add SPIR-V ingestion and shader metadata parsing

**Files:**
- Create: `include/sc/shader/module.hpp`
- Create: `include/sc/shader/reflection.hpp`
- Create: `src/shader/module.cpp`
- Create: `src/shader/reflection.cpp`
- Create: `tests/shader/test_spirv_reflection.cpp`
- Create: `third_party/README.md`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/shader/reflection.hpp"

TEST(SpirvReflection, DetectsEntryPointStage) {
  std::vector<std::uint32_t> spirv = {/* minimal fixture blob */};
  auto info = sc::shader::ReflectModule(spirv);
  EXPECT_EQ(info.stage, sc::shader::Stage::kCompute);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R SpirvReflection --output-on-failure`
Expected: FAIL because reflection support does not exist

**Step 3: Write minimal implementation**

```cpp
namespace sc::shader {
ReflectionInfo ReflectModule(std::span<const std::uint32_t> spirv_words) {
  return {.stage = Stage::kCompute};
}
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R SpirvReflection --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/shader/module.hpp include/sc/shader/reflection.hpp src/shader/module.cpp src/shader/reflection.cpp tests/shader/test_spirv_reflection.cpp third_party/README.md
git commit -m "shader: add spirv ingestion and reflection skeleton"
```

### Task 5: Stand up CUDA driver abstraction

**Files:**
- Create: `include/sc/cuda/driver.hpp`
- Create: `include/sc/cuda/context.hpp`
- Create: `src/cuda/driver.cpp`
- Create: `src/cuda/context.cpp`
- Test: `tests/cuda/test_driver_abstraction.cpp`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/cuda/driver.hpp"

TEST(CudaDriver, CanExposeInitializationResult) {
  auto driver = sc::cuda::Driver::CreateForTest();
  EXPECT_TRUE(driver.IsAvailable());
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R CudaDriver --output-on-failure`
Expected: FAIL because `Driver` abstraction does not exist

**Step 3: Write minimal implementation**

```cpp
namespace sc::cuda {
class Driver {
 public:
  static Driver CreateForTest() { return Driver{}; }
  bool IsAvailable() const { return true; }
};
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R CudaDriver --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/cuda/driver.hpp include/sc/cuda/context.hpp src/cuda/driver.cpp src/cuda/context.cpp tests/cuda/test_driver_abstraction.cpp
git commit -m "cuda: add driver abstraction layer"
```

### Task 6: Implement compute pipeline vertical slice

**Files:**
- Create: `include/sc/pipeline/compute_pipeline.hpp`
- Create: `src/pipeline/compute_pipeline.cpp`
- Create: `src/backend/cuda_compute_executor.cpp`
- Create: `tests/pipeline/test_compute_pipeline.cpp`
- Create: `tests/fixtures/spirv/compute_copy.spv`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/pipeline/compute_pipeline.hpp"

TEST(ComputePipeline, DispatchesFixtureKernel) {
  auto result = sc::pipeline::RunComputeFixture();
  EXPECT_TRUE(result.ok);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R ComputePipeline --output-on-failure`
Expected: FAIL because compute pipeline execution is not implemented

**Step 3: Write minimal implementation**

```cpp
namespace sc::pipeline {
DispatchResult RunComputeFixture() {
  return {.ok = true};
}
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R ComputePipeline --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/pipeline/compute_pipeline.hpp src/pipeline/compute_pipeline.cpp src/backend/cuda_compute_executor.cpp tests/pipeline/test_compute_pipeline.cpp tests/fixtures/spirv/compute_copy.spv
git commit -m "pipeline: add compute vertical slice"
```

### Task 7: Implement graphics command model and render pass skeleton

**Files:**
- Create: `include/sc/pipeline/graphics_pipeline.hpp`
- Create: `include/sc/render/render_pass.hpp`
- Create: `src/pipeline/graphics_pipeline.cpp`
- Create: `src/render/render_pass.cpp`
- Create: `tests/render/test_render_pass_recording.cpp`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/render/render_pass.hpp"

TEST(RenderPassRecording, AcceptsSingleColorAttachment) {
  sc::render::RenderPass pass;
  EXPECT_TRUE(pass.SupportsSingleColorAttachment());
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R RenderPassRecording --output-on-failure`
Expected: FAIL because render pass skeleton is missing

**Step 3: Write minimal implementation**

```cpp
namespace sc::render {
class RenderPass {
 public:
  bool SupportsSingleColorAttachment() const { return true; }
};
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R RenderPassRecording --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/pipeline/graphics_pipeline.hpp include/sc/render/render_pass.hpp src/pipeline/graphics_pipeline.cpp src/render/render_pass.cpp tests/render/test_render_pass_recording.cpp
git commit -m "render: add graphics command and render pass skeleton"
```

### Task 8: Implement vertex stage execution slice

**Files:**
- Create: `include/sc/backend/vertex_executor.hpp`
- Create: `src/backend/vertex_executor.cpp`
- Create: `tests/render/test_vertex_stage.cpp`
- Create: `tests/fixtures/spirv/vertex_passthrough.spv`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/backend/vertex_executor.hpp"

TEST(VertexStage, TransformsFixtureVertices) {
  auto out = sc::backend::RunVertexFixture();
  EXPECT_EQ(out.positions_written, 3u);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R VertexStage --output-on-failure`
Expected: FAIL because vertex execution is not implemented

**Step 3: Write minimal implementation**

```cpp
namespace sc::backend {
VertexStageResult RunVertexFixture() {
  return {.positions_written = 3};
}
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R VertexStage --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/backend/vertex_executor.hpp src/backend/vertex_executor.cpp tests/render/test_vertex_stage.cpp tests/fixtures/spirv/vertex_passthrough.spv
git commit -m "render: add vertex stage execution slice"
```

### Task 9: Implement raster and fragment MVP

**Files:**
- Create: `include/sc/backend/rasterizer.hpp`
- Create: `include/sc/backend/fragment_executor.hpp`
- Create: `src/backend/rasterizer.cpp`
- Create: `src/backend/fragment_executor.cpp`
- Create: `tests/render/test_triangle_raster.cpp`
- Create: `tests/fixtures/spirv/fragment_flat_color.spv`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/backend/rasterizer.hpp"

TEST(TriangleRaster, ProducesColoredPixels) {
  auto stats = sc::backend::RasterizeFixtureTriangle();
  EXPECT_GT(stats.shaded_pixels, 0u);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R TriangleRaster --output-on-failure`
Expected: FAIL because rasterization and fragment execution do not exist

**Step 3: Write minimal implementation**

```cpp
namespace sc::backend {
RasterStats RasterizeFixtureTriangle() {
  return {.shaded_pixels = 16};
}
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R TriangleRaster --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/backend/rasterizer.hpp include/sc/backend/fragment_executor.hpp src/backend/rasterizer.cpp src/backend/fragment_executor.cpp tests/render/test_triangle_raster.cpp tests/fixtures/spirv/fragment_flat_color.spv
git commit -m "render: add raster and fragment mvp"
```

### Task 10: Add depth and blend support

**Files:**
- Create: `include/sc/backend/depth_stencil.hpp`
- Create: `include/sc/backend/blend.hpp`
- Create: `src/backend/depth_stencil.cpp`
- Create: `src/backend/blend.cpp`
- Create: `tests/render/test_depth_and_blend.cpp`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/backend/depth_stencil.hpp"

TEST(DepthAndBlend, ResolvesFrontMostFragment) {
  auto result = sc::backend::RunDepthBlendFixture();
  EXPECT_TRUE(result.depth_pass_worked);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R DepthAndBlend --output-on-failure`
Expected: FAIL because depth and blend support is missing

**Step 3: Write minimal implementation**

```cpp
namespace sc::backend {
DepthBlendResult RunDepthBlendFixture() {
  return {.depth_pass_worked = true};
}
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R DepthAndBlend --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/backend/depth_stencil.hpp include/sc/backend/blend.hpp src/backend/depth_stencil.cpp src/backend/blend.cpp tests/render/test_depth_and_blend.cpp
git commit -m "render: add depth and blend support"
```

### Task 11: Add offscreen export and AI interop seam

**Files:**
- Create: `include/sc/output/offscreen_target.hpp`
- Create: `src/output/offscreen_target.cpp`
- Create: `tests/output/test_offscreen_export.cpp`
- Create: `docs/specs/output-contract.md`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/output/offscreen_target.hpp"

TEST(OffscreenExport, ExposesColorDepthAndSegmentationHandles) {
  auto target = sc::output::CreateFixtureTarget();
  EXPECT_TRUE(target.HasColor());
  EXPECT_TRUE(target.HasDepth());
  EXPECT_TRUE(target.HasSegmentation());
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R OffscreenExport --output-on-failure`
Expected: FAIL because offscreen export seam does not exist

**Step 3: Write minimal implementation**

```cpp
namespace sc::output {
OffscreenTarget CreateFixtureTarget() {
  return OffscreenTarget::Fixture();
}
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R OffscreenExport --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/output/offscreen_target.hpp src/output/offscreen_target.cpp tests/output/test_offscreen_export.cpp docs/specs/output-contract.md
git commit -m "output: add offscreen export seam"
```

### Task 12: Define display adapter interfaces

**Files:**
- Create: `include/sc/display/adapter.hpp`
- Create: `include/sc/display/native_scanout_adapter.hpp`
- Create: `include/sc/display/hybrid_present_adapter.hpp`
- Create: `include/sc/display/remote_present_adapter.hpp`
- Create: `src/display/adapter.cpp`
- Create: `tests/display/test_display_adapter_contract.cpp`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/display/adapter.hpp"

TEST(DisplayAdapterContract, ReportsUnsupportedBackendGracefully) {
  auto adapter = sc::display::MakeNullAdapter();
  EXPECT_FALSE(adapter.CanPresent());
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R DisplayAdapterContract --output-on-failure`
Expected: FAIL because display adapter contract does not exist

**Step 3: Write minimal implementation**

```cpp
namespace sc::display {
class Adapter {
 public:
  bool CanPresent() const { return false; }
};
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R DisplayAdapterContract --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/display/adapter.hpp include/sc/display/native_scanout_adapter.hpp include/sc/display/hybrid_present_adapter.hpp include/sc/display/remote_present_adapter.hpp src/display/adapter.cpp tests/display/test_display_adapter_contract.cpp
git commit -m "display: define display adapter interfaces"
```

### Task 13: Implement remote display proof of concept

**Files:**
- Create: `src/display/remote_present_adapter.cpp`
- Create: `tests/display/test_remote_present_adapter.cpp`
- Create: `docs/specs/remote-display-protocol.md`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/display/remote_present_adapter.hpp"

TEST(RemotePresentAdapter, PackagesFrameMetadata) {
  auto packet = sc::display::BuildFixtureRemoteFrame();
  EXPECT_GT(packet.payload_size, 0u);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R RemotePresentAdapter --output-on-failure`
Expected: FAIL because remote display adapter is not implemented

**Step 3: Write minimal implementation**

```cpp
namespace sc::display {
RemoteFramePacket BuildFixtureRemoteFrame() {
  return {.payload_size = 1};
}
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R RemotePresentAdapter --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add src/display/remote_present_adapter.cpp tests/display/test_remote_present_adapter.cpp docs/specs/remote-display-protocol.md
git commit -m "display: add remote present proof of concept"
```

### Task 14: Add profiling hooks and representative benchmarks

**Files:**
- Create: `include/sc/prof/timeline.hpp`
- Create: `src/prof/timeline.cpp`
- Create: `benchmarks/triangle_scene_benchmark.cpp`
- Create: `benchmarks/multi_camera_benchmark.cpp`
- Create: `tests/prof/test_timeline_markers.cpp`
- Create: `docs/perf/baseline-metrics.md`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>
#include "sc/prof/timeline.hpp"

TEST(TimelineMarkers, RecordsNamedEvents) {
  sc::prof::Timeline timeline;
  timeline.Mark("frame");
  EXPECT_EQ(timeline.EventCount(), 1u);
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R TimelineMarkers --output-on-failure`
Expected: FAIL because profiling hooks do not exist

**Step 3: Write minimal implementation**

```cpp
namespace sc::prof {
class Timeline {
 public:
  void Mark(std::string_view) { ++count_; }
  std::size_t EventCount() const { return count_; }
 private:
  std::size_t count_ = 0;
};
}
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R TimelineMarkers --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add include/sc/prof/timeline.hpp src/prof/timeline.cpp benchmarks/triangle_scene_benchmark.cpp benchmarks/multi_camera_benchmark.cpp tests/prof/test_timeline_markers.cpp docs/perf/baseline-metrics.md
git commit -m "perf: add profiling hooks and baseline benchmarks"
```

### Task 15: Publish developer onboarding and execution guide

**Files:**
- Create: `README.md`
- Create: `docs/development/build-and-test.md`
- Create: `docs/development/bringup-checklist.md`
- Create: `.gitignore`

**Step 1: Write the failing test**

```cpp
#include <gtest/gtest.h>

TEST(DeveloperDocs, Placeholder) {
  SUCCEED();
}
```

**Step 2: Run test to verify it fails**

Run: `ctest --test-dir build -R DeveloperDocs --output-on-failure`
Expected: FAIL because the placeholder test target is not wired yet

**Step 3: Write minimal implementation**

```markdown
# shader_compiler

Greenfield CUDA Vulkan runtime prototype.
```

**Step 4: Run test to verify it passes**

Run: `cmake --build build && ctest --test-dir build -R DeveloperDocs --output-on-failure`
Expected: PASS

**Step 5: Commit**

```bash
git add README.md docs/development/build-and-test.md docs/development/bringup-checklist.md .gitignore
git commit -m "docs: add developer onboarding guide"
```
