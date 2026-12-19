# 45 · MOSS native Qwen3.5 TE 实现备忘

> 2026-12-18。记录已经落地的组件和当前最大的实现缺口，避免后续重复试错。

## 已完成

- M0：8GB POC（T2I 50 步 78.2s / 峰值 6853 MiB；Edit 30 步 79.8s / 峰值 7149 MiB）。
- M1.1：Qwen3.5 tokenizer 资源、MOSS prompt 拼接、4096 token 截断；L0/CPU 测试通过。
- M1.2：
  - `models/mossimage/kernels/gated_delta.{h,cu}`：GatedDeltaNet sequential delta-rule，128×128；与 ComfyUI `torch_chunk_gated_delta_rule` 对齐；L0 `max_abs=6.092e-05`。
  - `models/mossimage/kernels/linear_attn.{h,cu}`：causal depthwise conv1d+SiLU、beta/g、gated RMSNorm；L0 通过（conv 9.595e-04 / gates 2.384e-07 / norm 3.705e-03）。
  - **d256 causal attention**：给 `models/ideogram4/kernels/attn_d256` 增加 `attn_d256_causal`（同 kernel 模板化 causal mask，non-causal 路径不变）；`ideogram4_attn_d256` 测试通过：L=17/64/129 时 cosine=0.999999，max_abs≈0.0044–0.0046。该 kernel 是 MHA，Qwen3.5 需要把 K/V 从 4 头展开到 16 头。
  - **GatedAttention core**：新增 `models/mossimage/kernels/qwen35_attention.{h,cu}`。`qwen35_pack_gated_qkv` 读取 per-head `[q,gate]` 布局的 qg，做 add=1 RMSNorm（原始权重 +1）、64 维 partial RoPE（配对 (k,k+32)，频率分母 64，theta 1e7）、Q 的 log2 缩放和 K/V 到 16 头的展开；`qwen35_attention_gate` 做 `attn * sigmoid(gate)`。L0 `mossimage_qwen35_attention_ops` 通过：pack max_abs=9.766e-04、gate max_abs=1.953e-03。
  - `mossimage_qwen35_gated_attention_core` 通过：pack → `ideogram4::attn_d256_causal` → gate 与 CPU oracle 对齐，max_abs=3.262e-03。该测试显示 pack 输出可直接交给 d256 causal kernel，GQA 展开和 q 缩放语义一致。
  - **GatedAttention 投影层**：新增 `models/mossimage/qwen35_attention_layer.{h,cpp}`，`qwen35_gated_attention` 负责 q/k/v 投影、q+gate 拆分、norm/rope、attention、gate 和 o_proj；`Qwen35AttentionWeights.format` 支持 `linear::Format::bf16` 与 `int8`。kevin L0 `mossimage_qwen35_attention_layer` 用 BF16 权重（tokens=2）通过，max_abs=6.759e-03。内部用局部 `Arena` 分配临时激活；实际 INT8 权重的装填和流式尚未接入。
  - **GatedDeltaNet 层**：新增 `qwen35_deltanet_layer.{h,cpp}` 和 `kernels/qwen35_deltanet.{h,cu}`。host 做 in_proj_qkv/z/a/b、causal conv1d+SiLU、q/k 从 16 头展开到 32（split kernel）、gates、delta rule、gated RMSNorm 和 out_proj；投影支持 bf16/int8 格式，a/b 为 bf16 格式。kevin L0 `mossimage_qwen35_deltanet_layer` 用 BF16 权重通过，max_abs=6.672e-04。
  - **RMSNorm / 残差 / MLP**：新增 `kernels/qwen35_ops.{h,cu}`（add=1 RMSNorm、残差加、SiLU 乘）和 `qwen35_mlp_layer.{h,cpp}`（gate/up/down，bf16/int8 格式）。L0 `mossimage_qwen35_ops` 通过：rms_norm_add 7.81e-03 / residual_add 3.91e-03 / silu_mul 1.93e-03；`mossimage_qwen35_mlp_layer` 通过，max_abs=9.668e-03。
  - 参考确认（ComfyUI `comfy/text_encoders/qwen35.py` / `llama.py`，已补到 `_refer/`）：q_proj 输出按 head 交错为 `[q, gate]`；`RMSNorm(add=True)` 的 scale 是 `weight+1`；partial RoPE 只作用于前 64 维；MOSS 文本位置是 1D 连续位置。
  - TE 权重选择：`qwen3.5_9b_int8_convrot.safetensors`（9,748,121,532 B，SHA256 `32e37874…`）。tela 的 `quantize.cpp` 不支持 Comfy-Org 的 `asym_w4a8_int8`；INT8 是 `int8_tensorwise + convrot_256`，与现有 Qwen3VL 的 convrot 支持一致。
  - **32 层 TE 端到端**：新增 `models/mossimage/qwen35_encoder.{h,cpp}`。从 safetensors 直接读取 INT8 convrot 线性权重、BF16 权重，逐层上传到 GPU；embedding 按 convrot 反量化到 BF16；每 4 层自动识别 full attention，其余为 GatedDeltaNet；执行 32 层 + final norm。kevin 上 `mossimage_qwen35_encoder`（`TELA_MOSS_TE` 指向 9.75GB 权重）跑通，prompt `a red apple` 的 13 个 token 输出 [13,4096] BF16。
  - **与 ComfyUI 参考对比**：ComfyUI 加载同一文件时会先把 INT8 权重反量化为 **BF16**（模型参数总量 19.3GB），而 tela 当前走 INT8 线性。对同一 token ID 序列，tela hidden 对 ComfyUI hidden：cosine=0.99948，rel_l2=3.22%，max_abs=0.746（参考范围 [-49.72,34.74]）。参考输出和 token IDs 已存到 `_refer/moss-poc-20261217/te_ref_a_red_apple/`。差异主要来自 INT8 线性权重/激活与 BF16 参考；若要和 ComfyUI BF16 更严格对齐，需要加 BF16 反量化模式。
  - 注：实际权重里 full attention 在 **3/7/11/15/19/23/27/31**（每 4 层一次，从第 4 层开始），不是 7/15/23/31。encoder 按权重存在性自动识别。
  - **MOSS text embedder**：新增 `kernels/moss_text_ops.{h,cu}`（4-axis text RoPE、situ）和 `moss_text_embedder.{h,cpp}`（4096→3072 投影 + 2 个 TextBlock）。TextBlock 使用标准 RMSNorm（无 add）、per-head q/k RMSNorm、完整 non-causal 24 头 attention、4-axis RoPE（文本只用 axis 1，旋转 pair 16..31）、带 bias 的 BF16 线性、`situ` 门控 FFN。L0 `mossimage_moss_text_embedder` 通过，max_abs=7.587e-02（合成 BF16 权重、tokens=2）。
  - **text embedder 实际权重对齐**：新增 `MossTextEmbedderModel`，从 DiT 文件装载实际 `text_embedder.*` BF16 权重（含 bias），已用 4 token 上下文与 ComfyUI 的 `TextEmbedder`（实际权重、相同输入）对比：cosine=0.999985，max_abs=0.1875，mean_abs=0.0265。上下文/参考输出存在 `_refer/moss-poc-20261217/text_embedder_ref/`。`mossimage_moss_text_embedder_model` 通过。
  - **MOSS DiT 预处理算子**：新增 `kernels/moss_dit_ops.{h,cu}`：通用 4-axis RoPE 表（pair p ↔ p+64）、`RMSNorm(x)*(1+scale)+shift` 调制、按通道 gate 残差加。L0 `mossimage_moss_dit_ops` 通过：rope 3.89e-03 / modulate 3.90e-03 / gate_add 3.91e-03。
  - **MOSS DiT block**：新增 `moss_dit_block.{h,cpp}`：6 路时间调制、qkv→q/k RMSNorm→4-axis RoPE→24 头 full attention→o→gate residual，以及 norm2→ffn_up_gate→situ→ffn_down→gate residual。支持 bf16/int8 权重；`ffn_up_gate` 的前半为 hidden/up、后半为 gate。kevin L0 `mossimage_moss_dit_block` 用 BF16 权重通过，max_abs=4.519e-02。尚未接入实际 DiT 层权重/42 层模型和时间 embedding。
  - **MOSS DiT T2I 模型**：新增 `moss_dit_model.{h,cpp}`。从 DiT 文件装载 42 层 INT8 block 权重、text embedder、video embedder、time embedding、6 路调制、head 调制和 final head；构造 latent→token、4-axis RoPE 表（text 在前/后位置按 ComfyUI 的 MOSS `rope` 规则生成），执行 42 层 + 最终 norm/linear。kevin 上 `mossimage_moss_dit_model`（实际权重，H=2/W=2、text=4、timestep=0.5）在 8GB 卡上跑出有限输出（范围约 [-1.32,1.70]）。尚未与 ComfyUI DiT 输出对齐，也未接 VAE/Edit 参考 token。
  - **DiT 与 ComfyUI 对齐**：对同一 latent/context/timestep 调 ComfyUI `MOSSImage.forward`（`comfy.sd.load_diffusion_model`，权重为 QuantizedTensor），tela vs ComfyUI raw latent：max_abs=0.205078、mean_abs=0.0459998、cosine=0.996312。输入/参考输出存于 `_refer/moss-poc-20261217/dit_ref_t2i/`。差异仍在 INT8/量化路径；未接 VAE/Edit。
  - **VAE 接入**：`moss_dit_ops` 增加 `moss_unpatchify_to_vae`（128 通道 [H,W] 按 32×2×2 解包到 Flux2 VAE 的 32 通道 [2H,2W]）。`mossimage_moss_vae` 用 `flux2-vae.safetensors`（z_channels=32）解码，tela vs ComfyUI `VAE.decode` 同一 latent：cosine=0.9988517、max_abs=0.067983、mean_abs=0.034715。参考存 `_refer/moss-poc-20261217/vae_ref/`。尚未接采样器/文本编码。
  - **原生 T2I 首图**：新增 `mossimage_moss_t2i`：flow Euler（shift=5，简单均匀 t 步进，CFG 暂为 1）、DiT 42 层、VAE 解码。用 ComfyUI 的 `a red apple` TE context（13 token）在 256²（H=W=16）、4 步下跑通，采样 8.3s、总 8.7s；输出 `_refer/moss-poc-20261217/native_t2i/moss_t2i_256.png`，图是一只红苹果。**尚未使用 tela Qwen3.5 TE，也未接 CFG（cond/uncond）**。
  - **tela TE + CFG 原生 T2I**：`mossimage_moss_t2i` 现在支持 `TELA_MOSS_TE` + Qwen3.5 tokenizer + MOSS prompt_format，并支持 cond/uncond CFG。`a red apple`：tela TE 13 cond token + 10 neg token（空提示）；TE 26.1s；TE 与 ComfyUI 参考 cosine=0.999480、max_abs=0.75。CFG=3、256²、4 步采样 9.7s，输出 `_refer/moss-poc-20261217/native_t2i/moss_t2i_te_256.png`（红苹果、带叶子）。尚未跑 512/1024 与 25/50 步，也未做 Edit。
  - **分辨率实测**：`a red apple`、CFG=3、tela TE（cond+neg 约 16.5s）：
    - 512² / 8 步：采样 14.6s，总 15.1s，输出 `moss_t2i_te_512.png`；
    - 1024² / 25 步：采样 93.4s，总 94.5s，输出 `moss_t2i_te_1024_25.png`（1024×1024，红苹果）。
    - 均为 8GB 卡上实际权重运行，未 OOM；50 步尚未测。下一步 CLI/ABI、Edit。
  - **CLI/ABI 接入**：新增 `models/mossimage/options.{h,cpp}`、`pipeline.{h,cpp}`，向 engine 注册 `mossimage` family（probe 识别 MOSS DiT；`vae`/`shift` 选项；`render` 走 TE→DiT→flow Euler→VAE）。`tela render --checkpoint ... --vae ... --text-encoder ... --tokenizer ... --prompt "a red apple" --steps 4 --cfg 3 --width 256 --height 256 --seed 42 --sampler euler -o ...` 通过；encode 15.8s、sample 2.36s、decode 0.53s、总 26.3s；输出 `_refer/moss-poc-20261217/native_t2i/moss_cli_256.png`。C ABI/`tela serve` 共用同一 engine 注册。
  - **TelaCanvas 后端**：capabilities 新增 `mossimage` 家族、`moss-image-sft-int8` 底模（t2i + image-reference）、`qwen3.5-9b-int8` 文本编码器、MOSS Edit LoRA adapter；模型下载注册表加入 MOSS DiT、Qwen3.5-9B 和 Edit LoRA（`Comfy-Org/MOSS-Image`）；新增内置预设 `moss-image-t2i.json` 与 `moss-image-edit.json`（Edit 30 步、CFG 4、shift 5，1 张参考图）；`presetEngineOptions` 映射 `vae=` 并解析 `qwen35-tokenizer`。`go test ./internal/capabilities ./internal/presets ./internal/jobs ./internal/modeldownload` 通过。**未部署、未跑 Windows sidecar 实机；qwen35-tokenizer 需随 runtime/assets 打包。**
  - **部署暂存**：`E:\tela-fork\moss-release\` 含新 `tela.dll`/`tela.exe`、带 MOSS 预设/UI 文案的 `tela-canvas.exe`、`runtime/assets/qwen35-tokenizer/` 和 `README-DEPLOY.txt`；未修改线上 `E:\TelaCanvas`，等待用户授权部署与真实网关/UI 验收。
  - **Edit LoRA 原生链路**：`MossImageModel` 支持 LoRA（q/k/v/o/ffn_up_gate/ffn_down 低秩增量）和参考 latent；按 ComfyUI `Moss-Image-Edit` 的 `ref-kv` 缓存语义，在每层先以 t=0 单独跑参考 token 计算 K/V，再用 prefix-KV 跑主图/文本序列。`MossPipeline` 用 VAE encoder 编码源图→patchify→参考 latent，默认负提示词，通过 CLI `--lora --ref --prompt-neg` 跑通 512²/1024² 编辑：512² 8 步（CFG 4、LoRA 1.0）总 26.8s；1024² 8 步总 96.9s（sample 73.0s），8GB 无 OOM；左图粉花外套改为深色大衣，脸/姿势/背景保持。输出 `_refer/moss-poc-20261217/native_edit/moss_edit_512_00031.png` 与 `moss_edit_1024_8.png`。

## 当前状态：TE + text embedder 已跑通，DiT 开始

- Qwen3.5-9B 的 full-attention 层：32 层里 8 层（3/7/11/15/19/23/27/31），q_heads=16、kv_heads=4、head_dim=256、partial RoPE 64 维、q/k RMSNorm（add=1）、q_proj 带 gate、causal。
- tela 现有 `kernels/flash` 只支持 head_dim 64/72/128；D=256 没有实现。
- 尝试直接把 D=256 加进 flash：能编译，但 L0 测试输出与 FP32 oracle 偏差 1.879；共享内存/MMA 布局显然有额外假设，已回滚，不把该路径留在主干。
- `models/ideogram4/kernels/attn_d256` 的 causal 版本已可用（见上），仍是 MHA；K/V 展开由 `qwen35_pack_gated_qkv` 完成。add=1 qk norm 和 partial RoPE 已在 `qwen35_attention` 中实现并通过 core 测试；ideogram4 的 fused qk_norm_rope 仍然不能直接用于 Qwen3.5。
- `qwen3vl` 的 q/k norm/partial rope 框架可参考：flash 支持 `Norm::rms_weight` 与 `rope_pairs`，rope 只作用于前 `2*rope_pairs` 维；GQA 的 KV 映射为 `h / (q_heads/kv_heads)`。d256 kernel 需要保持这些语义。

## 尚未完成

- TE 可选 BF16 反量化模式，以更严格对齐 ComfyUI 的 BF16 参考；以及 8GB 显存/耗时实测。
- 512/1024 分辨率与 25/50 步；Edit 参考 token/LoRA、CLI/ABI、UI 和验收。

## 测试环境注记

- GPU L0 测试必须在 `vcvars64.bat` + CUDA `bin` PATH 下运行；直接 PowerShell 启动会以 `0xC00004BC` 退出，CPU 测试正常。
- 构建：`cmake --build E:\\tela-fork\\build --target <test>`；当前 `TELA_TESTS=ON`。
