# 44 · MOSS-Image T2I 支持计划（0.0.5）

> 2026-12-17 立项。MOSS-Image 主体能力是**文生图（T2I）+ Layout JSON**；Comfy-Org 的模型包另有 `moss_image_edit_lora_rank_64_bf16.safetensors`（MOSS-Image-Edit LoRA，来源 `chinoll/Moss-Image-Edit`），在 SFT 上加载 LoRA 后用源图 + 编辑指令做图片编辑。**2026-12-17 用户确认：T2I 和 Edit LoRA 一起做。**
> 目标：把 MOSS-Image SFT 做成 tela 的新图片家族，并接进 TelaCanvas 的模型下载、能力检查、图片预设和画布图片卡片。

## 1. 已知事实

- 上游 tela 0.5.23 没有 `mossimage` 家族，也没有可直接 cherry-pick 的 MOSS PR；本项目 fork 已合并到 0.5.23（`feature/qwenimage-int8`，`4fa4868`）。
- MOSS-Image 是 **5B 单流 DiT**（42 层，hidden 3072，24 头 × 128，FFN 8192），**Qwen3.5-9B 文本编码器**（32 层，16 Q / 4 KV，head_dim 256，3 linear + 1 full attention 的混合结构，MRoPE，4096 维输出，再经投影 + 2 层纯文本 Transformer 到 3072），**FLUX.2 VAE**。
- 默认采样：Euler flow matching，50 步，CFG 3，shift 5；CFG 负分支在 layer 22 跳过。支持 Layout JSON，但第一阶段只把 prompt 原样传入，不做可视化编辑器。
- 可用文件（Comfy-Org/官方）：`moss_image_sft_int8_convrot.safetensors`（约 5.41GB）、`qwen3.5_9b_int8_convrot.safetensors`（约 9.75GB）或 `qwen3.5_9b_w4a8_gptq.safetensors`（约 7.34GB）、`flux2-vae.safetensors`（约 0.34GB）/small（约 0.25GB）。
- 当前 kevin 的 `E:\TelaCanvas\models` 没有 MOSS 权重；`F:\TelaCanvas\models\vae\flux2-vae.safetensors` 有现成 FLUX.2 VAE，可先用于 POC。模型许可以 Apache-2.0 为主，打包前再核对模型卡。
- 现有 Qwen-Image 2.1 路径已经验证了 tela fork、capabilities、模型下载、预设、提示词模板和图片卡入口的接入方式；MOSS 复用这些外围，但**文本编码器和 DiT 都是新的**。

## 1.1 进展（2026-12-18 00:15）

- 参考：官方仓库已拉到 `_refer/github-openmoss-moss-image-20261217/`（commit `a8b4ca1`）；ComfyUI 参考文件在 `_refer/github-comfyui-moss-20261217/`（master `d54bc8c`）。已确认 ComfyUI 的 `TextEncodeMOSSImageEdit`：`Moss-Image-Edit` 格式使用 `index_timestep_zero_text_start`，`vision=False`，源图先经 VAE 变成 reference latent；工作流先把源图缩放到 1.0MP、按 16px 对齐，输出保持源图宽高比。
- ComfyUI 参考参数：T2I 50 步 / CFG 3 / `euler` + `sgm_uniform` / shift 5 / Skip Layer 22；Edit LoRA 30 步 / CFG 4 / `euler` + `normal` / Skip Layer 22，源图 1.0MP、16px 对齐，`images` 可接最多 4 张参考（POC 先单图）。Edit 节点的 `edit_format` 必须与 LoRA 匹配（当前 LoRA = `Moss-Image-Edit`）。
- **重要：不要用 `ModelSamplingSD3` 调 MOSS 的 shift**。T2I 模板注记明确说 SD3 是完全不同的 scale；MOSS 原生模型默认 shift=5。实测加 `ModelSamplingSD3(shift=5)` 会出纯噪点，去掉后 25/50 步都正常出图。
- 权重已下载到 `F:\TelaCanvas\models\`，SHA256 已核对：
  - `diffusion_models/moss_image_sft_int8_convrot.safetensors` 5,413,698,958 B，`b4d1475b…`
  - `text_encoders/qwen3.5_9b_w4a8_gptq.safetensors` 7,343,591,088 B，`4cc6a154…`
  - `loras/moss_image_edit_lora_rank_64_bf16.safetensors` 297,382,216 B，`17a48b8c…`
  - `vae/flux2-vae.safetensors` 已有，336,211,292 B，`868fe7b3…`（与 Comfy-Org 清单一致）
  - 另下载了 `vae/flux2-vae_small.safetensors` 249,521,340 B（POC 使用 small）。
- tela fork 已建分支 `feature/mossimage-int8`（当前工作树在 `feature/qwenimage-int8`，未切换；tracked 修改 0，另有 92 个未跟踪构建/测试文件）。
- **ComfyUI 已装到 `F:\TelaCanvas\ComfyUI`**（0.49.0；venv Python 3.12.8；torch 2.14.1+cu130；`comfyui-workflow-templates` 未安装，UI 模板缺失，API 正常）。启动脚本 `F:\TelaCanvas\ComfyUI\run-moss-poc.ps1`，监听 8188；POC 后已停止服务，需要时再启动。
- **8GB POC 通过**（RTX 4060 Laptop 8GB，ComfyUI NORMAL_VRAM，无 OOM）：
  - T2I 1024²，25 步快速参数（er_sde/simple，CFG 2.5）：35.5s；成图 `_refer/moss-poc-20261217/moss_t2i_1024_25fast.png`。
  - T2I 1024²，官方 50 步（euler/sgm_uniform，CFG 3，Skip Layer 22）：78.2s（模型已缓存）；峰值显存 6853 MiB；成图 `_refer/moss-poc-20261217/moss_t2i_1024_50official.png`。
  - Edit LoRA 1024²，官方样图 two-women，30 步（euler/normal，CFG 4，Skip Layer 22）：79.8s；峰值显存 7149 MiB；粉花上衣成功改为黑色大衣；成图 `_refer/moss-poc-20261217/moss_edit_lora_sample_1024_30.png`。
  - 注：Edit LoRA 在 OOD 的狐狸图上没跟随“改毛色”指令，输出与源图几乎一致（`moss_edit_lora_fox_1024_30_not_followed.png`）；官方样图正常。后续 Edit 预设/文档不要承诺任意图片都稳定。
  - 结论：8GB 可以跑 T2I + Edit LoRA，无需强制 12GB+；需继续看 2K 和长时间稳定性。
- **M1.1 已落地**：tela 分支 `feature/mossimage-int8`；Qwen3.5 tokenizer assets 放进 `native/assets/qwen35-tokenizer/`；`models/mossimage/prompt_format` 拼 MOSS prompt 并截断 4096；kevin 的 CPU 测试 `mossimage_prompt` 通过（短 prompt token ID 与 Python Qwen2Tokenizer 一致）。TE 权重/前向尚未实现。
- **M1.2 权重探查**：`qwen3.5_9b_w4a8_gptq.safetensors` 共 1579 个 tensor，前缀 `model.language_model.`；32 层，每 4 层一块（24 个 `linear_attn` = GatedDeltaNet，8 个 full attention = GatedAttention；实际 full 在 3/7/11/15/19/23/27/31）。`linear_attn`/MLP 为 W4A8 打包权重（I8 `[out,in/2]` + `comfy_quant`/`weight_s_channel`/`weight_s_rel`/`weight_codebook`），`embed_tokens`/`lm_head` 为 int8 + scale；`lm_head` 推理不需要。tela 现有 `qwen3vl` 没有 GatedDeltaNet/GatedAttention，所以不能直接套用。
- **M1.2 内核进展**：Qwen3.5 GatedDeltaNet 的 sequential delta-rule 递推已与 ComfyUI `torch_chunk_gated_delta_rule` 验证一致；新增 `models/mossimage/kernels/gated_delta.{h,cu}`，实现 128×128 卷积外状态、q/k L2 归一化、q 缩放、decay/beta 更新；L0 `mossimage_gated_delta` 通过（`max_abs=6.092e-05`）。tela 的 `quantize.cpp` 不支持 `asym_w4a8_int8`，所以 TE 改用 `qwen3.5_9b_int8_convrot.safetensors`（9,748,121,532 B，SHA256 `32e37874…`，已下载并核对）。仍缺 GatedAttention、TE 32 层整合、MOSS text embedder。**GPU 测试要在 vcvars64 + CUDA PATH 下运行**。
- **M1.2 预处理算子**：新增 `linear_attn.{h,cu}`，包含 causal depthwise conv1d+SiLU、beta/g、gated RMSNorm；L0 `mossimage_linear_attn_ops` 通过（conv 9.595e-04 / gates 2.384e-07 / norm 3.705e-03）。GatedDeltaNet 的一层剩余依赖是投影线性层和 32 层 TE 外壳。
- **M1.2 TE 端到端**：GatedAttention / GatedDeltaNet / MLP / add=1 RMSNorm / 残差 / SiLU 乘均有 L0；`qwen35_encoder.{h,cpp}` 已实现 32 层实际 INT8 权重装载、embedding convrot 反量化、逐层上传和 final norm。`a red apple`（13 token）与 ComfyUI 同一 token 序列对比：cosine=0.99948、rel_l2=3.22%、max_abs=0.746；ComfyUI 参考把 INT8 权重反量化为 BF16（19.3GB 参数），tela 当前走 INT8 线性，差异主要来自量化。参考 hidden 存于 `_refer/moss-poc-20261217/te_ref_a_red_apple/`。下一缺口：MOSS text embedder、可选 BF16 反量化对齐、8GB 显存/耗时实测。详见 `docs/45-MOSS-native-TE实现备忘.md`。
- **M1.3 text embedder L0**：新增 `moss_text_ops.{h,cu}` + `moss_text_embedder.{h,cpp}`，实现 4096→3072 + 2 层 TextBlock（标准 RMSNorm、q/k RMSNorm、24 头 full attention、4-axis text RoPE、带 bias BF16 线性、situ FFN）。`mossimage_moss_text_embedder` 合成 BF16 权重测试通过，max_abs=7.587e-02；实际 DiT 文件权重装载/ComfyUI 对齐待做。
- **M1.3 text embedder 实际权重对齐**：`MossTextEmbedderModel` 已装载 DiT 文件实际 `text_embedder.*` BF16 权重/偏置；4-token 上下文与 ComfyUI `TextEmbedder` 对比 cosine=0.999985、max_abs=0.1875、mean_abs=0.0265。下一步进入 MOSS DiT 42 层。
- **M2 起始**：新增 `moss_dit_ops.{h,cu}`（4-axis RoPE 表、调制 RMSNorm、gate 残差加），L0 通过（≤3.91e-03）；MOSS DiT 的 42 层 block、时间调制、参考 token 和 Edit LoRA 仍待实现。
- **M2 block L0**：新增 `moss_dit_block.{h,cpp}`，完成单 block 的时间调制、attention、FFN、situ 和 gate residual；BF16 权重测试通过，max_abs=4.519e-02。实际 DiT 权重/时间 embedding/42 层模型和 Edit LoRA 待做。
- **M2 T2I 模型跑通**：新增 `moss_dit_model.{h,cpp}`，装载实际 42 层 INT8 DiT、时间 embedding/调制、video/text embedder 和 final head；kevin 8GB 上用 H=2/W=2、text=4 跑出有限输出。尚未和 ComfyUI DiT 对齐；Edit/VAE/CLI/UI 待做。
- **M2 DiT 对齐**：同输入下 tela vs ComfyUI raw latent：cosine=0.996312、max_abs=0.205078、mean_abs=0.0459998；参考存 `_refer/moss-poc-20261217/dit_ref_t2i/`。下一步接 VAE/采样器跑原生 T2I，再做 Edit 参考 token/LoRA。
- **M2 VAE 接入**：128→32 通道 unpatchify + `flux2-vae.safetensors` 解码；tela vs ComfyUI 输出 cosine=0.9988517、max_abs=0.067983、mean_abs=0.034715；参考存 `_refer/moss-poc-20261217/vae_ref/`。
- **M2 原生 T2I 首图**：`mossimage_moss_t2i` 在 256²、4 步、CFG=1 下用 ComfyUI 的 `a red apple` TE context 生成红苹果（采样 8.3s）；输出 `_refer/moss-poc-20261217/native_t2i/moss_t2i_256.png`。tela TE、CFG 和正式 schedule/分辨率待接。
- **M2 tela TE + CFG**：接入 Qwen3.5 tokenizer/TE + prompt_format + cond/uncond CFG；`a red apple` TE vs ComfyUI cosine=0.999480；CFG=3、256²、4 步采样 9.7s，输出 `_refer/moss-poc-20261217/native_t2i/moss_t2i_te_256.png`。
- **M2 512/1024 实测**：512²/8 步采样 14.6s；1024²/25 步采样 93.4s（总 94.5s），`a red apple`、CFG=3，8GB 无 OOM；输出 `moss_t2i_te_512.png` 与 `moss_t2i_te_1024_25.png`。
- **M3 CLI/ABI**：注册 `mossimage` engine family（`models/mossimage/options.cpp` + `pipeline.cpp`）；`tela render` 256²/4 步/CFG=3 成功（总约 26.3s），输出 `moss_cli_256.png`。C ABI/`tela serve` 已共用该注册。
- **M5 TelaCanvas 后端**：capabilities 增 `mossimage`/底模/TE；modeldownload 增 MOSS DiT、Qwen3.5-9B、Edit LoRA；新增 `moss-image-t2i` 内置预设；preset 参数映射补 `vae=` 和 `qwen35-tokenizer`；定向 Go 测试通过。后补 `moss-image-edit` 预设/Edit adapter 和 MOSS 预设映射测试；sidecar C ABI 临时实测（T2I 256²、Edit 512²）通过。未部署线上/未跑网关 UI/未正式打包。
- **M4 Edit LoRA**：`MossImageModel` 增加 LoRA 低秩增量与参考 latent；按 ComfyUI `ref_kv` 缓存语义实现每层 t=0 参考 K/V + prefix-KV；`MossPipeline` 增加 VAE encode 参考图/patchify 和默认负提示词。512²/8 步（26.8s）与 1024²/8 步（96.9s）官方 two-women 编辑成功；输出 `_refer/moss-poc-20261217/native_edit/`。T2I 1024²/50 步 192.6s 通过；Edit 1024²/30 步 293.3s 通过。TelaCanvas 增 `moss-image-edit` 预设/Edit adapter、MOSS 预设映射测试、qwen35-tokenizer 打包检查，sidecar C ABI 临时实测通过；2026-12-18 上游 tela v0.5.24 已合入 MOSS 分支并与 Qwen-Image 2.1 同编通过（`E:\tela-fork-0524`，abi v5）；TelaCanvas 加 TaoMate、LiteCa/Spectral 预设字段、NVENC 选项；真 MASK 暂缓。发布文件已更新到 `E:\tela-fork\moss-release\`；仍待用户授权部署、真实网关/UI 验收和正式发布。

## 2. 范围

第一阶段：

- MOSS-Image SFT，T2I，INT8 ConvRot DiT；
- Qwen3.5-9B 文本编码器（先 INT8，再验证 W4A8 GPTQ）；
- FLUX.2 VAE（先沿用现有，核对 MOSS 的 latent 规范/缩放）；
- 默认 50 步、CFG 3、shift 5；先用 1024² 验证，再看 2K；
- TelaCanvas：capabilities、模型下载、SFT 预设、提示词模板、许可说明、通用图片卡入口。
- Edit LoRA：SFT + `moss_image_edit_lora_rank_64_bf16`，源图作为参考输入，按 ComfyUI workflow 落实源图缩放/16px 对齐、输出保持源图宽高比和编辑指令编码。

暂不做（后续单列）：

- MOSS-Image Base、Color & Depth Control 等其他 LoRA；
- Layout JSON 可视化编辑器（第一阶段允许 prompt 里直接写 JSON）；
- MOSS LoRA、社区 8-step DMD、多 LoRA 适配；
- 8GB 以上的性能优化结论（先由 POC 定）。

## 3. 工作 todos

### M0 · 参考实现、权重与 8GB POC

- [x] M0.1 拉取官方 MOSS-Image 实现、模型卡和 ComfyUI MOSS PR（#17095）作参考，核对 tokenizer、Qwen3.5-9B 结构、文本投影和 2 层文本 Transformer。（参考/结构入口已取；逐层移植核对放 M1。）
- [x] M0.2 在 kevin 下载 SFT INT8 DiT、Qwen3.5-9B W4A8、MOSS-Image-Edit LoRA、flux2 VAE；核对大小、SHA256、许可和模型目录。
- [x] M0.3 用官方/ComfyUI/临时脚本在 RTX 4060 Laptop 8GB 上跑 1024² T2I（50 步）与 Edit LoRA（30 步）POC，记录峰值显存、耗时、成图；决定“8GB 可支持”还是“12GB+ 支持，8GB 实验性”。（8GB 通过；峰值 6853/7149 MiB。）
- [x] M0.4 在 tela fork 上切出 MOSS 分支并保留 0.5.23 基线；确认 Windows 构建链。（分支 `feature/mossimage-int8` 已建，未切换。）

### M1 · Qwen3.5-9B 文本编码器

- [ ] M1.1 tokenizer、prompt 格式、最大 4096 token 截断/填充；确认最后一层取哪个状态。（tokenizer/prompt/4096 已通过单测；last-layer 状态待 M1.2 确认。）
- [ ] M1.2 32 层权重加载：16 Q / 4 KV、head_dim 256、MRoPE、3 linear + 1 full 的混合注意力；INT8 ConvRot 与 W4A8 GPTQ 两条路径。
- [ ] M1.3 4096→3072 投影 + 2 层纯文本 Transformer 的权重和数值对齐。
- [ ] M1.4 与参考实现做同一 prompt 的 hidden 输出对比；确认文本编码器显存/流式/失败模式。

### M2 · `mossimage` DiT 家族

- [ ] M2.1 读入 42 层单流 DiT，核对权重映射、attention/RoPE、文本/图像 token 拼接。
- [ ] M2.2 实现 Euler flow matching、T2I 默认 50 步/CFG 3/shift 5/`sgm_uniform`、CFG 负分支跳过 layer 22；Edit 默认 30 步/CFG 4/`normal`。
- [ ] M2.3 INT8 ConvRot 权重、stage/workspace、低显存流式路径（复用 Qwen-Image 的显存规划经验）。
- [ ] M2.4 与参考实现做同一 seed/prompt 的数值/像素对比，记录 1K/2K、耗时和峰值显存。
- [ ] M2.5 Edit LoRA 路径：核对源图如何进入模型（参考 latent/token、缩放、16px 对齐、输出保持源图比例），实现 LoRA 加载和逐图条件；先做单图 + 单指令，不做多图/遮罩。

### M3 · VAE

- [ ] M3.1 核对 MOSS 的 FLUX.2 VAE 版本、32-channel latent、8× 下采样、latent 缩放/归一化；确认 small VAE 是否可用。
- [ ] M3.2 接入现有 flux2 VAE 解码器，校验颜色、尺寸、边界和 2K 内存。

### M4 · tela CLI / C ABI 与 sidecar

- [ ] M4.1 新增 `mossimage` 家族探测与参数：`--steps`、`--cfg`、`--shift`、量化、文本编码器路径/预算。
- [ ] M4.2 需要新 C ABI 字段时补 `tela_open`/`tela_set` 透传，保持 ABI v5 兼容；确认 sidecar 窗口/预览无关路径不回归。
- [ ] M4.3 验证 `--vram-budget` / `--ram-budget` / `--spill-dir`、8GB 与更大显存的差异。

### M5 · TelaCanvas 接入

- [ ] M5.1 `capabilities` 新增 `moss-image` family、SFT 底模、Qwen3.5-9B 文本编码器、FLUX.2 VAE、授权/格式说明。
- [ ] M5.2 `modeldownload` 注册 MOSS 文件（URL、大小、SHA256、目录、手动项）；`docs/30` 同步。
- [ ] M5.3 新增 MOSS-Image SFT 50 步 T2I 预设与 MOSS-Image Edit LoRA 30 步/CFG 4 预设/提示词模板；图片卡片沿用通用预设选择器，Edit 预设接源图和输出跟随源图比例。
- [ ] M5.4 许可/首次使用说明（Apache-2.0；上游模型卡核对），文档和 UI 不宣传参考图编辑。
- [ ] M5.5 更新 `docs/33`、`docs/0.0.5-updates`、README/FEATURES；图片卡选择器验证。

### M6 · 验收

- [ ] M6.1 RTX 4060 8GB：1024²、SFT INT8、50 步，以及 Edit LoRA 30 步/CFG 4（单图 + 指令）；记录显存/耗时/成图。
- [ ] M6.2 Qwen3.5-9B INT8 与 W4A8 两条路径对比；2K 可行性与内存。
- [ ] M6.3 同 seed 对比官方/ComfyUI 参考输出；确认无参考图编辑/无 Layout 编辑器口径。
- [ ] M6.4 Windows 网关 + sidecar + 画布端到端；模型下载、缺件、取消、显存释放、错误提示。

### M7 · 收尾

- [ ] M7.1 文档与更新记录；已知限制/许可；升级 tela 支持清单。
- [ ] M7.2 如果进入发行，按 0.0.5 打包和发版；不在 POC 阶段提前发布。

## 4. 待确认 / 默认方案

- 8GB 是否必须支持：由 M0.3 实测决定；若只能 12GB+，在 UI/文档明确标注 8GB 不支持或实验性。
- 50 步 SFT 先做；8-step DMD LoRA 放第二阶段。
- Layout JSON 第一阶段原样透传 prompt，不做编辑器；重复检查。
- 当前先不把 MOSS 写成 TelaCanvas 预设或公开宣传，等 POC + 端到端验收通过再进更新记录。

## 5. 参考

- [MOSS-Image 官方仓库](https://github.com/OpenMOSS/MOSS-Image)
- [MOSS-Image 用户指南](https://github.com/OpenMOSS/MOSS-Image/blob/main/USERGUIDE.md)
- [ComfyUI MOSS-Image PR #17095](https://github.com/Comfy-Org/ComfyUI/pull/17095)
- [Comfy-Org/MOSS-Image 权重](https://huggingface.co/Comfy-Org/MOSS-Image)
- [Qwen3.5-9B config](https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/config.json)
- 现有调研：[docs/38-服务面板与MOSS调研.md](38-服务面板与MOSS调研.md)
