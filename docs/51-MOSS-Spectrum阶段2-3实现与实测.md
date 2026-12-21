# 51 · MOSS-Image Spectrum 加速（阶段 2/3）实现与实测

> 记录：2026-12-20。状态：**阶段 2/3 代码完成、提交并在 kevin 实机 CLI 验证**；2026-12-20 15:3x 已重建并部署 TelaCanvas gateway/assets/web（备份 `backup-before-moss-spectrum-20261220_1536`）；tela 运行时保持 Krea2 最新 + MOSS 合体，sidecar 未改；用户已完成 TelaCanvas 界面冒烟：MOSS Spectrum 正常生图（2026-12-21 确认）。
> 关联：阶段 1 见 [docs/50-MOSS-Spectrum加速阶段1实现与实测.md](50-MOSS-Spectrum加速阶段1实现与实测.md)。

## 1. 阶段 2/3 做了什么

### 1.1 MOSS 支持 ER-SDE 采样器

- `mossimage/options.cpp` 放开 MOSS 只允许 Euler 的限制：现在 `--sampler euler` 和 `--sampler er_sde` 都可用；其他采样器仍拒绝。
- `mossimage/pipeline.cpp` 新增 ER-SDE 路径：用 `tela::model::step_coeffs(Sampler::er_sde, ...)` 和 `tela::model::steps::linear(...)` 更新 f32 latent；每步把速度场转成 x0（`x - sigma*v`，新增 kernel `moss_denoise_from_velocity_f32`），维护前两步 denoised 历史，按系数注入步噪声（独立随机流，seed 可复现）。
- 这条路径可以和 Spectrum 的预测步直接组合：预测步仍只跑输出头得到速度场，再转 x0 走 ER-SDE 步。
- **限制**：没有移植 ComfyUI-Spectrum-MOSS 的 ER-SDE solver-space bridge（GPL 代码，且依赖 ComfyUI patcher 内部状态）；当前是「隐状态预测 → 速度场 → ER-SDE」的直接组合。kevin 单图实测稳定，但不等同于插件在任意提示词/步数下的桥接行为。

### 1.2 Spectrum 自适应调度（`mode=adaptive`）

- 选项新增：`mode=manual|adaptive`、`guard=<n>`（detail guard 步数）、`cap=<n>`（post-guard 最大预测 horizon）、`tol=<f>`（误差容差）。
- 自适应调度：warmup 步和 detail guard 段强制真实前向（guard 段最多 1 个预测步）；之后预测步上限取 `min(adaptive_horizon, cap)`，由误差控制器调整；尾部仍强制真实前向。
- 误差控制器（自实现）：每次预测段结束后，在真实步用「预测权重 × 旧锚点」与真实隐状态在 384 个采样 token 上比较 L2 相对误差，取 p95/p99；与基线（指数滑动平均）比值超过容差阈值时降低 horizon、进入修复/冷却（最多再留 1 个局部修复真实步）；连续安全刷新后逐步升回 cap。CFG 只统计条件分支，调度由两分支共享。
- **限制**：这是按插件 Adaptive 节点参数语义写的独立实现，不是逐行移植；参数和状态机细节（baseline 资格、EMA、cooldown）与 ComfyUI 插件不完全相同。

### 1.3 小 VAE（`flux2-vae_small.safetensors`）支持

- 小 VAE 的编码器是 128 通道、解码器是 96 通道（`ch_mult=[1,2,4,4]`）；原 `flux2_vae::AutoEncoder` 假设 encoder/decoder 同宽，解码时报 `decoder.conv_in.bias: got 1536 bytes, expected 2048`。
- `models/ideogram4/vae.{h,cpp}`（MOSS 与 Ideogram 4 共用的 Flux.2 VAE）新增 `Config.dec_ch`：`probe` 从 `decoder.up.0.block.0.conv1.weight` 推导解码器宽度；packer 和解码路径使用 dec_ch；原 flux2-vae（解码宽度 128）的 `dec_ch` 推导为 128，行为不变（`dec_ch=0` 时回退到 `ch` 兼容旧路径）。
- TelaCanvas：capabilities 新增 `flux2-vae-small`，modeldownload registry 新增下载条目与 SHA256（249,521,340 B，sha256 `d8d52ba0…013b`）。

### 1.4 阶段 3：Edit 路径 + 预设

- 现有 `forward_edit` 已经能在有参考图的路径里捕获/预测隐状态；pipeline 的 Spectrum 循环对 `ref` 分支和 T2I 分支同一套逻辑。新增内置预设 `MOSS-Image · 图片编辑（Edit LoRA + Spectrum 加速）`（[moss-image-edit-spectrum.json](../internal/presets/builtin/moss-image-edit-spectrum.json)）：Edit LoRA 1.0、30 步 Euler、CFG 4、shift 5、Spectrum manual（warmup=8、tail=1、window=2、flex=0.75、max-consecutive=2）。
- T2I 的 Spectrum 内置预设改为阶段 2 对齐工作流：`er_sde`、25 步、CFG 2.5、shift 5、`flux2-vae_small.safetensors`、`spectrum=on:mode=adaptive:warmup=7:tail=1:guard=1:cap=2:tol=1.0:window=2:flex=0.5:history=8:degree=4:lambda=0.1:blend=0.5`、`skipLayer=22`。

## 2. 实测（kevin，RTX 4060 Laptop 8GB，1024²，25/30 步，seed 42）

提示词：`A red apple on a light gray background, soft studio lighting, product photography`；Edit 参考图是阶段 1 的 `moss_base.png`，提示词 `Change the red apple to a green apple, keep the light gray background, lighting and composition unchanged`。

| 测试 | actual / forecast | encode | sample | decode | 总耗时 | 采样加速 | 视觉/PSNR |
|---|---:|---:|---:|---:|---:|---:|---|
| Euler 基线（阶段 1，CFG3） | 25 / 0 | 15.76s | 95.91s | 4.04s | 124.49s | 1.00× | 基线 |
| ER-SDE 基线（CFG2.5，全 VAE） | 25 / 0 | 15.41s | 86.90s | 3.81s | 114.56s | 1.00× | 基线 |
| ER-SDE + Spectrum manual（全 VAE） | 14 / 11 | 15.45s | 50.76s | 3.90s | 78.54s | **1.71×** | PSNR≈37.03 dB vs ER-SDE 基线；完整图无可见异常 |
| ER-SDE + Spectrum adaptive（全 VAE） | 13 / 12 | 11.52s | 47.72s | 3.92s | 68.66s | **1.82×** | PSNR≈32.75 dB vs ER-SDE 基线；完整图无可见异常 |
| ER-SDE + Spectrum manual + 小 VAE | 14 / 11 | 16.62s | 52.14s | 3.52s | 80.87s | **1.67×** | 小 VAE 输出 vs 全 VAE 输出 PSNR≈40.30 dB；无可见异常 |
| T2I 预设完整组合（ER-SDE + adaptive + 小 VAE + skip-layer 22） | 13 / 12 | 15.19s | 46.18s | 3.79s | 73.68s | **1.88× vs ER-SDE 基线** | vs ER-SDE 基线 PSNR≈28.50 dB（skip-layer/小 VAE 差异），完整图与 1:1 果柄/果皮裁切无可见缺陷 |
| Edit Euler 基线（CFG4，30 步） | 30 / 0 | 17.36s | 286.00s | 4.89s | 326.67s | 1.00× | 基线 |
| Edit + Spectrum manual（CFG4，30 步） | 16 / 14 | 15.05s | 154.83s | 4.08s | 183.58s | **1.85×** | PSNR≈43.41 dB；编辑结果与基线几乎一致，无可见异常 |

- 日志示例：`moss_spectrum mode=adaptive steps=25 actual=13 forecast=12 transformer_speedup=1.92x`。
- 测试图（kevin `E:\tela-fork-0524\`）：`moss_ersde_base.png`、`moss_ersde_spec.png`、`moss_ersde_adaptive.png`、`moss_ersde_spec_smallvae.png`、`moss_preset_combo.png`、`moss_edit_base.png`、`moss_edit_spec.png`；本地副本在 `Common/tela-canvas/tmp/`。

## 3. 没做/未验证

- **社区 25 步微调模型和 Turbo 权重未接**：`Moss-PaxSinica_V3_int8_convrot`、`Moss_Turbo-winpic_v1_int8-8步` 不在 kevin `F:\TelaCanvas\models`，也没有确认过的官方/HF 下载地址和许可说明；本轮没有猜测下载源、没有新增这两个预设或 registry 条目。TelaCanvas 的 `checkpoint` 字段本身已可指向任意 MOSS 底模，后续拿到权重后只需加预设/组件条目即可验证。
- ER-SDE 的 Spectrum solver-space bridge 未实现；adaptive 是独立实现，非插件逐行移植。
- 已部署（2026-12-20 15:3x）：gateway/assets/web 已重建并替换到 kevin；tela 运行时保持 12:32 的合体二进制（Krea2 最新 `0f63e4e` + 本次 MOSS），本轮未重编；sidecar 未改。用户已完成 TelaCanvas 界面冒烟：正常生图（2026-12-21 确认）。
- 没有跑完整的 tela `premerge_gate`（GPU 测试/断点）；本轮验证范围为 tela 编译、Go 单测/构建、上述 kevin CLI 实机渲染。

## 4. 改动文件

- tela（本地 `_build/tela-fork-local`，kevin `E:\tela-fork-0524`）：
  - `native/src/models/mossimage/options.{h,cpp}`：Spectrum adaptive 选项、允许 `er_sde`；
  - `native/src/models/mossimage/moss_spectrum.{h,cpp}`：adaptive 控制器、误差统计；
  - `native/src/models/mossimage/pipeline.cpp`：ER-SDE 采样路径；
  - `native/src/models/mossimage/kernels/moss_dit_ops.{h,cu}`：`moss_denoise_from_velocity_f32`；
  - `native/src/models/ideogram4/vae.{h,cpp}`：`Config.dec_ch`、小 VAE decoder 宽度支持。
- TelaCanvas：
  - `internal/capabilities/capabilities.go`：`flux2-vae-small`；
  - `internal/modeldownload/registry.go`：小 VAE 下载条目 + SHA256；
  - `internal/presets/builtin/moss-image-t2i-spectrum.json`：改为 ER-SDE/CFG2.5/adaptive/小 VAE/skip-layer 22；
  - 新增 `internal/presets/builtin/moss-image-edit-spectrum.json`；
  - 测试：`internal/presets/spectrum_test.go`、`internal/jobs/preset_options_test.go`。
- 验证：`go test ./internal/...`、`go build ./cmd/... ./internal/...` 通过；kevin tela `build-krea2.cmd` 编译通过。
