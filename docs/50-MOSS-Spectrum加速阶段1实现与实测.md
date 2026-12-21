# 50 · MOSS-Image Spectrum 加速（阶段 1）实现与实测

> 记录：2026-12-20。状态：**阶段 1 实现完成并在 kevin 实机验证（CLI）**；阶段 1 改动已随阶段 2/3 完成 kevin 发布对齐（2026-12-20 15:3x，gateway/assets/web 已部署，备份 `backup-before-moss-spectrum-20261220_1536`；tela 运行时已含 Krea2 最新 + MOSS）；用户已完成 TelaCanvas 界面冒烟：MOSS Spectrum 正常生图（2026-12-21 确认）。后续阶段 2/3（ER-SDE、adaptive、小 VAE、Edit 路径）见 [docs/51-MOSS-Spectrum阶段2-3实现与实测.md](51-MOSS-Spectrum阶段2-3实现与实测.md)。
> 关联：`docs/0.0.6-updates.md`、`HANDOFF.md`、`internal/presets/builtin/moss-image-t2i-spectrum.json`。
> 分工：改的是 tela 的 MOSS 模块（`native/src/models/mossimage/`），不改 H3/Qwen/Ideogram，不改 C ABI。

## 1. 阶段 1 做了什么

- **Spectrum 预测加速（manual 调度）**：缓存 DiT 最后一个 block 输出的视频 token 隐状态 `[H*W, 3072]`；真实步记录锚点，预测步用「Chebyshev 回归（ridge）+ 线性外推」的加权组合出当前步隐状态，只跑输出头（final norm + final linear）就得到速度场，跳过 42 层 DiT block。
- **可选跳层 `skip-layer`**：只在 CFG 的负向（uncond）分支跳过指定 DiT block，对应 ComfyUI `SkipLayerGuidanceDiTSimple` 的 `single_layers`；MOSS 官方/ComfyUI 工作流默认跳过第 22 层。
- **TelaCanvas 预设**：`Performance` 新增 `spectrum`（透传 `--spectrum`）和 `skipLayer`（透传 `--skip-layer`）；新增内置预设 `MOSS-Image · 文生图（Spectrum 加速）`（[moss-image-t2i-spectrum.json](../internal/presets/builtin/moss-image-t2i-spectrum.json)），使用官方 MOSS-Image SFT INT8 + 25 步 Euler/CFG 3/shift 5，预设里写死 `spectrum=on:warmup=7:tail=1:window=2:flex=0.5:max-consecutive=2:history=8:degree=4:lambda=0.1:blend=0.5`、`skipLayer=22`。

## 2. tela 选项语法

```text
--spectrum off | on[:warmup=<n>][:tail=<n>][:window=<f>][:flex=<f>]
                 [:max-consecutive=<n>][:history=<n>][:degree=<n>]
                 [:lambda=<f>][:blend=<f>][:debug]
--skip-layer <0..41>      # 只在负向（uncond）分支跳过该 DiT block；默认不跳过
```

- 默认值：`warmup=8`、`tail=1`、`window=2.0`、`flex=0.75`、`max-consecutive=2`、`history=8`、`degree=4`、`lambda=0.1`、`blend=0.5`。
- 调度（manual）：前 `warmup` 步真实前向；之后按 expanding window（每 `interval=floor(window)` 步至少一次真实前向，窗口达到时真实前向并 `window += flex`）；连续预测不超过 `max-consecutive`；最后 `tail` 步恢复真实前向。CFG 的正/负分支共用同一真实/预测调度，但各自维护隐状态历史。
- 预测器：历史锚点存宿主内存（BF16，默认最多 8 个/分支）；权重在 CPU 上用双精度小矩阵求解；预测步用新加的 `moss_spectrum_accumulate` CUDA kernel 在设备上做锚点加权组合。
- 限制：MOSS 当前仍只支持 `sampler=euler` 和 `scheduler=simple|sgm_uniform`；**没有**实现自适应误差控制器（插件里的 Adaptive 逻辑）、**没有** er_sde；阶段 1 是 Spectrum 的核心预测 + manual 调度。

## 3. 实测（kevin，RTX 4060 Laptop 8GB）

命令（`E:\tela-fork-0524\build\tela.exe`，模型 `E:\TelaCanvas` 当前生效模型根 `F:\TelaCanvas\models`）：

```text
--checkpoint moss_image_sft_int8_convrot.safetensors --quant dit=int8 --quant text=int8
--vae flux2-vae.safetensors --text-encoder qwen3.5_9b_int8_convrot.safetensors
--tokenizer E:\TelaCanvas\runtime\assets\qwen35-tokenizer
--sampler euler --steps 25 --cfg 3 --shift 5 --scheduler simple --size 1024x1024 --seed 42
--prompt "A red apple on a light gray background, soft studio lighting, product photography"
```

| 方案 | actual / forecast | encode | sample | decode | 总耗时 | 采样加速 |
|---|---:|---:|---:|---:|---:|---:|
| baseline（无 Spectrum） | 25 / 0 | 15.76s | 95.91s | 4.04s | 124.49s | 1.00× |
| Spectrum（warmup=7/tail=1/window=2/flex=0.5/max-consecutive=2） | 14 / 11 | 17.38s | 56.26s | 3.58s | 85.97s | **1.70×**（端到端 1.45×） |
| Spectrum + `skip-layer 22` | 14 / 11 | 14.95s | 47.64s | 3.57s | 74.38s | **2.01×**（端到端 1.67×） |

- Spectrum 日志：`moss_spectrum steps=25 actual=14 forecast=11 transformer_speedup=1.79x`。
- 画质：Spectrum vs baseline 在 1024² 苹果图上的采样 PSNR ≈ 39.97 dB（RGB，按每 16 像素抽样），肉眼和 1:1 的果柄/果皮裁切基本一致，未见明显缺陷；加 `skip-layer 22` 后画面会变化（PSNR≈28.98 dB，属负向分支跳层导致的正常差异），1:1 裁切未见明显缺陷。
- 说明：单次测量有波动；MOSS 的 TE 编码与 VAE 解码不被 Spectrum 加速，所以端到端加速低于采样加速。

## 4. 改动文件

- tela（本地 `_build/tela-fork-local`，kevin `E:\tela-fork-0524`）：
  - `native/src/models/mossimage/options.{h,cpp}`：`spectrum` / `skip-layer` 解析与校验；
  - `native/src/models/mossimage/moss_dit_model.{h,cpp}`：`forward_edit` 支持 `skip_layer` + 输出逐 block 后隐状态捕获，新增 `head_from_hidden`；
  - `native/src/models/mossimage/kernels/moss_dit_ops.{h,cu}`：`moss_spectrum_accumulate`；
  - 新增 `native/src/models/mossimage/moss_spectrum.{h,cpp}`：权重求解、历史缓存、manual 调度、预测组合；
  - `native/src/models/mossimage/pipeline.cpp`：采样循环接入 Spectrum 与 skip-layer；
  - `native/CMakeLists.txt`：加入 `moss_spectrum.cpp`。
- TelaCanvas：
  - `internal/presets/preset.go`：`Performance.Spectrum` / `Performance.SkipLayer` 字段与校验（仅 MOSS-Image 图片预设）；
  - `internal/jobs/preset_options.go`：MOSS 预设透传 `spectrum` / `skip-layer`；
  - 新增 `internal/presets/builtin/moss-image-t2i-spectrum.json`；
  - `internal/presets/spectrum_test.go` + `internal/jobs/preset_options_test.go` 补测试；
  - `vendor/.../services/api/presets.ts`：类型补 `spectrum` / `skipLayer`。
- 验证：`go test ./internal/...`、`go build ./cmd/... ./internal/...` 通过；kevin 上 tela 编译通过（`build-krea2.cmd`）。

## 5. 没做/下一步（阶段 2/3）

- 部署（后续）：阶段 1 引擎已随阶段 2/3 完成部署；TelaCanvas gateway/assets/web 已在 2026-12-20 15:3x 更新，tela 运行时保持 Krea2 最新 + MOSS 合体，sidecar 未改；用户已完成 TelaCanvas 界面冒烟：正常生图（2026-12-21 确认）。
- 未接：自适应误差控制器（Adaptive）、`er_sde` solver bridge（tela MOSS 当前只支持 Euler）、`flux2-vae_small`、社区 25 步/Turbo 权重。
- 未验：MOSS 图片编辑（`forward_edit` + Edit LoRA）路径下的 Spectrum 效果；后续单独验证并决定是否出 Spectrum 编辑预设。
- 许可：参考方法论文/官方实现为 MIT（arXiv:2603.01623），本实现未拷贝 GPL-3.0 的 ComfyUI-Spectrum-MOSS 代码。
