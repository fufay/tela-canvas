# 64 · tela v0.6.2 升级与 cu134 切换

> 后续：v0.6.3 已于 2026-12-30 正式 Release 并合入，见 [docs/65](65-tela-0.6.3升级与seppia-tokenizer.md)；本文保留 v0.6.2 的处理与回归记录。
>
> 记录：2026-12-30。状态：tela fork 已合并上游 v0.6.2，并在 Windows（kevin）用 CUDA 13.4.3 构建通过，CPU / GPU 烟测 / 旧 sidecar 协议 / 网关 E2E 全部通过；Linux 构建随后由 v0.6.3 合并/验证覆盖，并随 TelaCanvas 0.0.9 发布。
> 上游：v0.6.2（2026-12-29）。当时 v0.6.3 只有 tag（`2fad9cd`）；其已于 2026-12-30 正式 Release 并合入，见 [docs/65](65-tela-0.6.3升级与seppia-tokenizer.md)。
> 分支：`feature/upstream-062`（工作树 `_build/tela-upgrade-062`）；合并提交 `54f8439`，后续修复 `c34b1e6`、`92ce9cb`、`acfe425`、`074bcb8`。
> 证据：`_build/tela-062-eval/`（上游 release notes、merge-tree、kevin 构建/验证日志）。

## 1. 结论

- **值得升级**：与 TelaCanvas 相关的主要收益集中在 H3 窗口/step-cache 规划、实时显存 VAE 解码预算、多参考 ref ledger 修复、链式超分 SpillFrameSink 修复、多 GPU Ring 加固和 Grant teardown 稳定性。
- C ABI 仍是 v5（`native/include/tela/engine.h` 只改版本串），Go 网关/sidecar 接口不需要改，升级后重编 tela 运行时并重跑协议/端到端回归。
- Serve v2 等大块改动我们不用（Go 网关不调用 `tela serve`）。
- 合并面不大：以 `feature/kandinsky-flash2b` 的 `5dfb3b8` 为基线，`git merge-tree` 只报 4 个文本冲突文件、14 个冲突块；其余是类型拆分后的编译迁移，已在构建阶段逐个解决。

## 2. 上游 v0.6.2 变化（与本项目相关的部分）

范围：`v0.6.1 → v0.6.2`，25 个提交、314 个文件、+33,040/−30,609；主要体积在 Serve v2、纯 host 拆分、测试与 CI，`native/src/models` 仅 54 个文件变化。

- H3 step-cache 窗口规划与 live-VRAM VAE 解码预算统一（#597，取代并回退 #589）。
- H3 参考 ledger gate、多 guide 死锁修复、prompt 命中时延迟 encode_evict（#595）。
- 链式超分 SpillFrameSink 帧数修复（#579）：Stage 2 拿不到 spill ranges 导致输出为空/报错的路径。
- 多 GPU Ring / SpillFrameSink / sliced-pin DMA 加固（#594）。
- H3 动态 `adaln_t_table` rank（EverWorld-Omni，#596）；不新增模型家族。
- 参考视频解码降采样与 VFR 时序（#598）；自动降采样目前在 CLI/serve 的 `spec/render_spec` 路径，sidecar（Go 预解码 + C ABI）不会自动走该路径。
- Grant teardown 零分配回调修复（#612）。
- 纯 host 拆分（#599）：头文件拆分为 `pipeline_types.h`、`lora/types.h`、`conv/types.h`、`gpu/profile_types.h` 等；`HttpPolicy → HttpMode`；`ProgressBandTracker → ProgressBands`；bf16 读入重载移到 `core/safetensors_cuda.h`；`TELA_CHECK` 移到 `core/scope_guard.h`；CMake target 结构大改。
- Serve v2（#600–#604、#606）；TelaCanvas 未接入。

## 3. 合并与迁移记录

基线：`feature/kandinsky-flash2b`（`5dfb3b8`，含 0.6.1 fork 自定义家族 + Kandinsky SR）。合入 `v0.6.2` 后提交 `54f8439`。

文本冲突（4 个文件）：

| 文件 | 解决方式 |
|---|---|
| `native/CMakeLists.txt` | 保留 fork 的 `75;86;89;120` 默认架构和缺失架构告警；接入上游新 target 结构；自定义家族仍挂在 `tela_engine_deps`；`dial.cpp` 按上游移到 `tela_options_host`。 |
| `native/src/kernels/conv/conv.h` | 上游把 `Path/Format/Shape/Pad` 移到 `conv/types.h`；fork 的 `Edge`/`Pad.edge` 迁到 `conv/types.h`。 |
| `native/src/lora/lora.h` | 上游把 lora 类型移到 `lora/types.h`；fork 的 `Linear/Alias::rope_head_dim` 迁到 `types.h`。 |
| `native/src/lora/stack.cpp` | 保留 fork 的 `RowOrder`/`rope_head_dim`/`up_order`/`apply_row_order`，与上游的 `std::uint16_t`/`core/bf16.h` 重构合并；`RawFactorSlot` 发射流程和 `emit_view` 改为使用 `RowOrder`。 |

后续编译迁移（提交）：

- `c34b1e6`：`kandinsky_sr/flux_vae.cpp`、`dit_weights.cpp` 使用 bf16 `read_into`，补 `core/safetensors_cuda.h`。
- `92ce9cb`：上游删除了 `SpillRange::copy()`，qwenimage/krea2 改为按 `SpillRange` 字段直接构造 `Copy`。
- `acfe425`：fork 在通用 `engine/options.cpp` 里保留 `mask` 解析，但 `inpaint::parse_mask_spec` 定义原在 `engine_util`（host 测试链接不到）；把该纯解析函数移到 `engine/options.cpp`（`tela_options_host`），从 `inpaint.cpp` 删除定义。
- `074bcb8`：SeedVR2 的 `--upscaler` 用 `overlap=`/`tile=` 等通用参数；fork 的 Kandinsky 改动曾把这两个键当专用字段解析并限制 `overlap < 0.5`，导致 SeedVR2 两个 CPU 测试失败。恢复上游 `UpscalerSpec` 结构，这些键继续进 `params`，改为在 Kandinsky 的 `parse_sr` 里读取 `creativity`/`tile`/`tile-size`/`overlap`。
- 5 个自定义家族 `options.cpp`（qwenimage / mossimage / krea2 / yue2 / ace_music）以及 Kandinsky `options.cpp` 的 `HttpPolicy` 全部改为 `HttpMode`。

## 4. cu134 构建（Windows / kevin）

- 主机：RTX 4060 Laptop 8GB，驱动 `621.01`；已装 CUDA 12.3 / 12.8，2026-12-30 另安装 **CUDA 13.4.3**（`C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.4`，nvcc `13.4.92`，`bin\x64` 下有 `cudart64_13.dll`、`cublas64_13.dll`、`cublasLt64_13.dll`）。
- 构建：CMake 3.28.0-msvc1 + Ninja + MSVC 19.39.33523.0；`-DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES="75;86;89;120" -DTELA_TESTS=ON`，CUDA 编译器指向 v13.4 的 `nvcc.exe`。
- 源码/构建目录：`E:\tela-upgrade-062`、`E:\tela-upgrade-062\build`。
- 产物：
  - `tela.dll` 201,209,344 B，sha256 `0e6b7a8e0ba8864d259d3865fdf10d502a0c9084f74f94613b712fd54408d293`
  - `tela.exe` 202,543,616 B，sha256 `552690664221c0b82a36520d3a8f86e39803d3f8487c693a5de824f1c1bf2bcd`
  - `tela.exe --version` → `sfumato tela 0.6.2 (abi v5)`
  - `tela.exe doctor --json --models F:\TelaCanvas\models`：`ok=true`、`kernel_image_ok=true`、`cuda_architectures=75,86,89,120`、`cuda_toolkit=13.4`、`l2_hints=true`
  - `dumpbin /dependents tela.dll`：CUDA 运行期依赖 `cublasLt64_13.dll`；TelaCanvas 仍按既有布局随包 `cudart64_13.dll`、`cublas64_13.dll`、`cublasLt64_13.dll`（Linux 为 `libcudart.so.13`、`libcublasLt.so.13`）。

## 5. 验证

- CPU 测试：CTest `-L cpu` 146 项，**144 通过 / 2 跳过 / 0 失败**；跳过的是 `ace_music_tokens`（`TELA_ACE_TOKENIZER_DIR` 未设）与 `ace_music_checkpoint`（`TELA_ACE_CHECKPOINT` 未设）。其余自定义家族、H3、ABI、serve 等测试全部通过。
- GPU 烟测（RTX 4060 Laptop 8GB，PATH 含 CUDA 13.4 `bin`/`bin\x64`）：Qwen-Image 512²、MOSS-Image 256²、Krea 2 512²、YuE2 5s、ACE 1s、H3-Image 256²、H3 视频 49 帧、H3 `--extend` 124 帧、H3 3D split 二采 22 帧、Kandinsky SR ×2 全部 exit 0；产物在 kevin `E:\tela-upgrade-062\smoke`，本地证据副本在 `_build/tela-062-eval/`。
- sidecar 协议冒烟：`E:\tela-upgrade-061\sidecar-test\tela-sidecar.exe`（旧 ABI v5 二进制）+ 新 `tela.dll`：Qwen normal render、cancel 链路通过（ready / progress / cancel_requested / cancelled / bye），`SIDECAR_SMOKE_RC=0`。
- 临时网关 E2E：旧 0.0.8 gateway（`E:\tela-upgrade-061\e2e\gateway.exe`）+ 新 `tela.dll`/`tela.exe` + 旧 sidecar，Qwen-Image 512² 任务完成，产出 PNG 326,764 B；`E2E_RC=0`。该 gateway 二进制内嵌 `TelaVersion` 仍是 0.6.1，重建 gateway 后才会显示 0.6.2。

## 6. TelaCanvas 侧同步

- 已改：`tools/06-package-release.sh`（Linux 必需库改 `.so.13`、Windows 注释）、`docs/27-分发与部署策略.md`（cu134/R580+ 与新库名）、`sidecar/README.md`。
- 已改：`internal/capabilities/capabilities.go`（`TelaVersion=0.6.2`、`UpdatedAt=2026-12-30`）、`docs/33-tela版本与支持清单.md` 当前版本/构建记录、`docs/0.0.9-updates.md`、`HANDOFF.md`。
- 2026-12-30 追加：TelaCanvas `VERSION` 与 `vendor/basketikun-infinite-canvas/VERSION` 从 0.0.8 升到 **0.0.9**；`sh tools/04-build-go.sh --with-web --all` 重编通过；Windows gateway `_build/release/tela-canvas-windows-amd64.exe` 15,636,992 B、sha256 `4270ec62433f7a51729abdd7fdcda74d3d2d89861c28247e464694f0a34f76de`（0.0.9 @ 1b16f81，capabilities TelaVersion=0.6.2）；未部署。
- 用户可见的 `README.md` / `docs/INSTALL.md` / `FEATURES.md` / `CHANGELOG.md` 仍对应已发布的 0.0.8（0.6.1/cu128），等下一次发布或热升级时一起改；`docs/30`、`internal/modeldownload/registry.go` 本轮无新增模型。

## 7. 待办 / 未完成

- AutoDL Linux 构建（cu134；需确认该实例驱动 R580+、安装/确认 CUDA 13.4 工具链）；之后按需重编 Linux sidecar、发布包与文档。
- 部署、发布包重打与 0.0.9 发布：等用户明确许可；0.6.3 正式 Release 出现后再合并。
- 多 GPU（多卡 Ring 调度）本轮在 kevin 单卡上无法覆盖。
