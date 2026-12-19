# MOSS CFG 灰雾排查与验证记录

- 状态：**MOSS T2I 灰雾与 Edit 参考图编码 BN 均已修复并验证；诊断开关已清理；已随 tela 0.5.25 部署到 kevin 线上（2026-12-19），用户冒烟待做**
- 最后更新：2026-12-19
- 相关实现：`native/src/models/mossimage/`；参考：官方 ComfyUI 0.49 原生 MOSS
- 本文件记录已经做过的图片级/数值级验证，避免重复。**根因已定位并修复：Tela MOSS 的 VAE 解码/Edit 参考编码漏了官方 Flux2 VAE 的 latent BatchNorm（decode 用 `*scale+mean`，encode 用 `(z-mean)/scale`）。**

## 1. 基线

- 机器：kevin（RTX 4060 Laptop 8GB）
- 模型：`moss_image_sft_int8_convrot.safetensors`、`qwen3.5_9b_int8_convrot.safetensors`、`flux2-vae.safetensors`
- 官方基线：ComfyUI 0.49 原生 MOSS 节点，同 prompt、seed 42、1536×864、50 步、CFG 3、euler / sgm_uniform；带 skip 22 与不带 skip 都输出清晰鲜明。
- Tela 基线：同一模型/VAE，T2I 预设 25 步、CFG 3；同一 prompt 输出整体发灰。

## 2. 图片级验证矩阵

| # | 实验 | 配置变化 | 结果 | 证据 |
|---|---|---|---|---|
| 1 | 官方 ComfyUI | 同 prompt，50 步，CFG3，skip 22 | 明亮 | `tmp/official_moss_graph.png`；kevin `F:\TelaCanvas\ComfyUI\output\official-moss-compare_00001_.png` |
| 2 | 官方 ComfyUI | 同上，skip 空 | 明亮 | `tmp/official_moss_noskip.png`；kevin `official-moss-noskip_00001_.png` |
| 3 | Tela 用户四视图 | 1536×864，25/50 步，skip/无 skip | 全部灰雾 | `tmp/moss25skip_user.png`、`tmp/moss50noskip_user.png`、`tmp/moss50skip_user.png` |
| 4 | Tela apple | 1024×1024，25/50 步，CFG3 | 清晰 | `tmp/moss25noskip_apple.png`、`tmp/moss50noskip_apple.png` |
| 5 | Tela apple | 1536×864，25 步，CFG3 | 清晰（内容有异常但不灰） | `tmp/apple1536fix.png` |
| 6 | Tela 白狗 | 1536×864，25 步，CFG3，无 skip | 灰雾 | `tmp/whitedog1536.png`、`tmp/whitedog_noskip_verify` 对应输出 |
| 7 | Tela 白狗 | 加 skip 22 | 仍灰 | `tmp/whitedog_skip.png` |
| 8 | Tela 白狗 | CFG=1 | 明亮 | `tmp/whitedog_cfg1b.png` |
| 9 | Tela 白狗 | CFG=2 / CFG=3 | 灰雾 | `tmp/whitedog_cfg2.png`、`tmp/whitedog1536.png` |
| 10 | Tela 白狗 | CFG3，负向=正向 | 明亮，但不等同于 CFG1（受 skip 分支差异影响） | `tmp/whitedog_neg_same.png` |
| 11 | Tela 白狗 | CFG3，负向空/`a`/默认负面词/491 字长提示词 | 全部灰雾 | `tmp/whitedog_neg_a.png`、`tmp/whitedog_neg_default.png`、`tmp/whitedog_neg_long.png` |
| 12 | Tela 短正向 `a` | CFG=1 | 明亮 | `tmp/prompt_a_cfg1.png` |
| 13 | Tela 白狗 | CFG3，实验性共享图像 RoPE `text_len` 偏移 | 仍灰 | `tmp/whitedog_rope.png` |
| 14 | Tela 白狗 | 实验性把 DiT block 从 int8 反量化到 bf16 后 CFG3 | 仍灰；该反量化路径是否与官方 ConvRot 完全等价未验证，不能据此排除量化 | `tmp/whitedog_bf16.png` |
| 15 | Tela 用户四视图 | VAE 修复：decode 前释放 DiT、8GB 解码预算 | 仍灰 | `tmp/moss25_user_fix.png`、`tmp/moss50_user_fix.png` |

## 3. 数值验证

### 3.1 文本编码（TE）

- Tela 正向 context 与 ComfyUI 正向 context 逐 token cosine ≥ 0.998。
- Tela 空负向 context 与 ComfyUI 空负向 context 逐 token cosine ≥ 0.9978。
- 参考：`tmp/te_white.bin`、`tmp/comfy_te_white.f32`、`tmp/comfy_te_empty.f32`。
- 结论：白狗/空负向这两个具体 context 的 TE 不是主要差异；不能推出所有负向 context 的 TE 都没问题。

### 3.2 VAE

- 同一 latent 下 Tela `flux2_vae` vs ComfyUI `VAE.decode`：cosine=0.9988517、max_abs=0.067983、mean_abs=0.034715。
- 参考：`_refer/moss-poc-20261217/vae_ref/README.md`。
- 结论：VAE 参考对齐；CFG1 也是亮的，VAE 不是“CFG3 才发灰”的直接解释。

### 3.3 DiT

- 同一 latent/context/timestep 下 Tela `MOSSImageModel.forward` vs ComfyUI `MOSSImage.forward`：cosine=0.996312、max_abs=0.205078、mean_abs=0.0459998；参考 `_refer/moss-poc-20261217/dit_ref_t2i/README.md`。
- 该参考只覆盖 H=2/W=2/text=4 的合成输入，**尚未覆盖负向空 context（text_len=10）**。
- 因此目前不能确定 `0.996312` 的 DiT 差异是否放大成 CFG 灰雾。

### 3.4 负向 DiT 同输入数值对比（2026-12-19）

按用户要求做了同一输入对比：H=2、W=2、text_len=10 的负向 context（ComfyUI 空负向 TE 原始 f32）、同一份合成 latent、timestep=0.5，Tela `MossImageModel.forward` 与 ComfyUI `m.model.diffusion_model(...)` 输出逐元素比较。

- 负向 DiT：**cosine=0.9988416，max_abs=0.140625，mean_abs=0.0353731**。
- 对照正向 DiT（白狗 TE、text_len=17、同 latent、同 timestep）：cosine=0.9962179，max_abs=0.350586，mean_abs=0.0600462。
- 对照：把 Tela DiT block 临时反量化到 bf16 后，正向 DiT cosine=0.9965049（仍未显著改善）。

结论：**负向 DiT 输出本身不是主要差异源；它比正向 DiT 更接近 ComfyUI。** CFG 灰雾不能归因于负向 DiT 算错，下一步应查正向 DiT 误差是否被 CFG 放大，或 CFG/采样管线中的实现差异。

证据：`tmp/tela_dit_neg_10.f32`、`tmp/comfy_dit_neg_10.f32`、`tmp/tela_dit_pos_17.f32`、`tmp/comfy_dit_pos_17.f32`、`tmp/tela_dit_pos_17_bf16.f32`；脚本 `tmp/comfy_moss_dit_neg2.py`、`tmp/comfy_moss_dit_pos17.py`。

### 3.5 正向 DiT 逐层对比（2026-12-19）

固定白狗正向 context（text_len=17）、合成 latent、timestep=0.5，逐层对比 Tela `MossImageModel` 与 ComfyUI `MOSSImage.layers` 输出（42 层，hook 抓每层输出）。

- Text embedder（17 tokens）：Tela vs ComfyUI cosine=0.9999963，max_abs=2.0，mean_abs=0.02263；text embedder 不是主要差异。
- 第 0 层输出：cosine=0.9999759；第 10 层 0.999993；第 30 层 0.9993316；第 42 层 0.9977749。
- 临时把 block 反量化到 bf16 后：第 42 层 cosine=0.998349（比 int8 略好，但仍未对齐）。
- 误差从第 0 层就以小量出现，随后逐层累积；没有某一层突然崩坏。因此不是单个坏层，更像 block 内部某个子算子有系统性差异，且 CFG 会放大。

文件：`tmp/tela_dit_pos_17_layers.f32`、`tmp/comfy_dit_pos_17_layers.f32`、`tmp/tela_dit_pos_17_layers_bf16.f32`、`tmp/tela_text_pos_17.f32`、`tmp/comfy_text_pos_17.f32`。

下一步：对 block 0 的 qkv / q_norm+k_norm / RoPE / attention / FFN / 调制分别取中间结果，定位第一个出现差异的子算子。

### 3.6 正向 DiT block 0 子算子对比（2026-12-19）

固定白狗正向 context 17 tokens、同 latent、t=0.5，取 block0 的中间结果与 ComfyUI `MOSSImage.layers[0]` 对齐：

| 子算子 | Tela vs ComfyUI cosine | max_abs | mean_abs |
|---|---|---|---|
| qkv 输入（调制后 norm1） | 0.9999826 | 0.125 | 0.0042 |
| q | 0.9999699 | 0.25 | 0.01746 |
| k | 0.9999740 | 0.25 | 0.01559 |
| v | 0.9999736 | 0.125 | 0.01112 |
| attention 输出 | 0.9999584 | 0.25 | 0.01099 |
| o 输出 | 0.9999588 | 1.0 | 0.03826 |
| FFN 输入（调制后 norm2） | 0.9999745 | 0.0625 | 0.00087 |
| FFN up_gate 输出 | **0.9999083** | 0.125 | 0.0056 |
| block 输出 | 0.9999759 | 256.0 | 0.10227 |

临时把 block 权重反量化到 bf16 后：FFN up_gate 输出 cosine=0.9999267，block 输出 cosine=0.99997655。

结论：差异不是来自某一个单点崩坏；**当前最大的内部差异在 FFN up_gate 输出**，且从 qkv 输入开始就有小量偏差；bf16 反量化只带来小幅改善。下一步应单独对比 FFN up_gate 的 weight/activation 量化路径（以及 Tela 的 int8 线性与 ComfyUI 的 int8/mixed-precision 实现），再查 block 内其余子算子。

证据：`tmp/tela_block0.f32`、`tmp/tela_block0_bf16.f32`、`tmp/comfy_block0_*.f32`、`tmp/comfy_moss_block0.py`。

### 3.7 FFN up_gate 同输入、同权重对比（2026-12-19）

目的：把“输入 `y_ffn` 已有误差”和“FFN 线性算子本身误差”彻底分离。使用官方 block0 的 `y_ffn`（21×3072，f32 转 bf16）和 `layers.0.proj.ffn_up_gate` 的同一份 int8 权重 / `weight_scale`，分别跑 Tela 与官方路径。

官方路径核实（ComfyUI 0.49，权重 `int8_tensorwise` + `convrot=true` + `convrot_groupsize=256`，`quantize_input=false`）：

- `MixedPrecisionOps.Linear.forward` 中的 `weight.to(dtype=input.dtype)` **不会**把 `QuantizedTensor` 反量化成普通 bf16；它只是改 `orig_dtype`，随后 `F.linear` 分派到 `comfy_kitchen.int8_linear`，也就是 **int8 ConvRot GEMM**。
- 用官方模型里的 `w.to(dtype=torch.bfloat16)` 重算，结果与 hook 保存的 `ffn_up_gate` 输出逐元素完全一致；用 `w.dequantize()`（真正的 bf16 全精度反量化）重算则不一致。因此官方 up_gate 不是“反量化到 bf16 后再做 bf16 GEMM”；之前的 `TELA_MOSS_BF16` 实验并不等价于官方路径。
- 官方激活量化调用 `quantize_int8_rowwise_convrot64`（CUDA 融合内核，sm_89 且 rows>8、3072 列走 fast path）。

同输入实测（Tela 新增诊断测试 `tests/l0/mossimage_ffn_up_gate.cpp`，直接从 safetensors 取该层权重，避免整模型 qkv/o 误差干扰）：

| 路径 | cosine vs 官方 | max_abs | mean_abs | 说明 |
|---|---:|---:|---:|---|
| Tela int8（真实 `linear::int8::quantize` + `multiply`） | **0.9999625938** | 0.125 | 0.0033446 | 同输入、同权重下唯一的 FFN up_gate 算子差异 |
| Tela int8，但改用官方量化好的激活 q/scale | **1.0** | 0.0 | 0.0 | 与官方输出逐元素完全一致 |
| Tela bf16 反量化实验路径 | 0.9999494734 | 0.125 | 0.0038558 | 比 int8 更差；不是官方路径 |

进一步分解：

- 权重与 scale 相同，且“官方激活 q/scale + Tela int8 GEMM”结果 bit-exact，说明权重读取、`weight_scale`、int8 GEMM、epilogue、输出 bf16 舍入均不是差异源；**唯一差异是激活量化**。
- 官方与 Tela 的激活 scale 21 行完全相等（max_abs=0）；int8 code 有 91.9999% 相同，差异全部是 ±1 LSB（5161/63691 个非零元素；最大差 1）。官方 q 的范围是 -128..127，Tela 是 -127..127；官方有 2 个 -128。
- 差异来自两边 ConvRot 激活量化的**浮点运算顺序与舍入位置不同**：
  - 官方 fast kernel：256 元素分 4 级 radix-4 FHT（stride 1、4、16、64），每级都按 `0.5f * (((a+b)+c)+d)` 归一并保持该加法顺序；然后每个旋转值先舍入到 bf16，scale 先舍入到 bf16 再用 `rcp.approx` 求倒数，乘积再舍入到 bf16，最后舍入到 int 并 lower clamp 到 -128。
  - Tela：`rotate_group16` 用 16×16 二维 H16 形式（H4 先按 stride 4 再按连续 4 分组，且用 `s - 2*a3` 形式），没有每级 0.5；旋转结果保持 FP32，用精确 `127/peak` 而不是 bf16-rounded scale + rcp.approx，并 clamp 到 ±127。
  - 用 Python 精确模拟官方上述 FHT + bf16 舍入/倒数量化后，对同一 21×3072 输入复现了官方激活 q：**100% 一致、maxdiff=0**；证明差异源已定位到最后这几处浮点舍入。
- Tela 的 BF16 反量化权重与官方 BF16 反量化权重本身只差 1 个 BF16 ULP（cos=0.9999986，max_abs=0.00118），不是主要问题；且官方根本不用该路径。

对之前结论的修正：

- `FFN up_gate` 仍是从 block0 看最大的单算子差，但其中相当一部分是它继承了 `y_ffn` 的输入差（输入自身 cosine=0.9999745）；同输入下线性算子差为 0.9999626。
- 之前“FFN up_gate 是最大内部差异、且 bf16 反量化仍灰，所以不像量化问题”的判断不成立：官方用 int8 ConvRot GEMM，BF16 实验不是官方的混合精度路径，不能用来排除激活量化。
- 目前同输入下 Tela 的 FFN 算子误差来源明确为**激活量化算术**；不是权重反量化，也不是 int8 GEMM 算子本身。

证据与脚本：

- 诊断测试：`_build/tela-fork-local/native/tests/l0/mossimage_ffn_up_gate.cpp`（kevin `E:\tela-fork-0524\native\tests\l0\mossimage_ffn_up_gate.cpp`）；CMake 目标 `test_mossimage_ffn_up_gate`。
- kevin 输入/参考：`E:\tela-fork\comfy_block0_y_ffn.f32`、`comfy_block0_ffn_out.f32`、`comfy_ffn_act_q.i8`、`comfy_ffn_act_scale.f32`。
- Tela 同输入输出：`E:\tela-fork\tela_ffn_up_int8.f32`、`tela_ffn_up_officialq.f32`、`tela_ffn_up_bf16.f32`、`tela_ffn_act_q.i8`、`tela_ffn_act_scale.f32`。
- 官方脚本：`tmp/official_ffn_compare.py`、`tmp/official_ffn_decompose.py`、`tmp/official_actq_compare.py`、`tmp/emulate_official_convrot.py`；比较：`tmp/analyze_ffn_actual.py`。
- 官方 ConvRot kernel 源码（`comfy_kitchen` v0.2.44）：`comfy_kitchen/backends/cuda/ops/int8_linear.cu` 中的 `quantize_int8_rowwise_convrot_kernel`、`quantize_convrot_runtime` / `convrot_rotate_quantize_row`、`convrot_h4_stage`。

### 3.8 对齐激活量化之后：FFN bit-exact，但灰雾仍在（2026-12-19）

按 §7 的下一步，在 MOSS 路径实现并接入官方等价的 ConvRot 激活量化：

- `moss_dit_ops.{h,cu}` 新增 `moss_quantize_convrot_int8`：4 级 radix-4 H4 FHT（stride 1/4/16/64）、每级 `0.5 * (((a+b)+c)+d)`、bf16 旋转值/scale、`rcp.approx`、-128 lower clamp、+127 饱和。只用于 MOSS 的 int8 `linear_forward`，不改其他模型。
- `moss_dit_block.cpp` 的 int8 路径改为调用该量化器；`test_mossimage_ffn_up_gate` 也改为走该路径。
- kevin 上重建了 `test_mossimage_ffn_up_gate.exe`、`test_mossimage_moss_dit_model.exe` 和 `E:\tela-fork-0524\build\tela.dll`；线上 `E:\TelaCanvas` 未部署。

FFN up_gate 同输入、同权重结果：

- Tela 新激活 q 与官方 `comfy_ffn_act_q.i8` **逐元素相同**（diff=0）；scale 也完全相同。
- Tela 新 int8 输出 vs 官方 `comfy_block0_ffn_out.f32`：cosine=1.0、max_abs=0.0、mean_abs=0.0，`array_equal=True`，**达到 bit-exact**。
- `test_mossimage_ffn_up_gate` 现在支持 `TELA_MOSS_FFN_EXPECT=<官方输出 f32>`，内部逐元素断言并输出 `ffn up_gate bit-exact vs official`；上述结果是该断言通过。

整条 DiT（H=2、W=2、text_len=17、ComfyUI TE 白狗 context、t=0.5、同 latent）：

- 修复前 Tela vs 官方：cosine=0.9962179，max_abs=0.350586，mean_abs=0.0600462。
- 修复后 Tela vs 官方：cosine=0.9976447，max_abs=0.28125，mean_abs=0.0486372。
- 有改善，但仍未对齐；说明 MOSS 正向 DiT 的其他算子/采样路径仍有较大差异。诊断文件：`E:\tela-fork\tela_dit_pos_17_new.f32`。

图片级验证（`tela-sidecar.exe` + 新 `tela.dll`，1536×864、seed 42、CFG3、25 步、euler、无 skip）：

| 测试 | 亮度范围 Y | 平均亮度 YAVG | 平均饱和度 SATAVG | 结论 |
|---|---:|---:|---:|---|
| 白狗，修复前 `tmp/whitedog1536.png` | 70..202 | 173.867 | 3.8997 | 灰雾 |
| 白狗，修复后 `tmp/whitedog_quantfix.png` | 71..201 | 173.321 | 3.7596 | 仍灰雾 |
| 用户四视图，修复前 `tmp/moss25_user_fix.png` | 58..184 | 140.222 | 8.2231 | 灰雾 |
| 用户四视图，修复后 `tmp/moss25_user_quantfix.png` | 59..186 | 141.254 | 8.2195 | 仍灰雾 |
| 官方四视图参考（50 步、无 skip）`tmp/official_moss_noskip.png` | 16..233 | 165.579 | 16.1927 | 鲜明 |

结论：

- 激活量化对齐是一次正确的数值修复：FFN up_gate 已 bit-exact，整条 DiT 略有改善；**但它不是灰雾的主因**，图片在 CFG3 下仍明显发灰、低饱和。
- 之前的“int8 激活量化差异导致 CFG 灰雾”假设可以否定：修到 FFN bit-exact 后图片的饱和度/对比度指标基本不变（白狗 SATAVG 3.8997→3.7596；四视图 8.2231→8.2195）。四视图新旧画面本身有可见变化（PSNR 32.93 dB），但灰雾特征（官方 SATAVG 16.19 vs Tela 8.22）没有改变。
- 现在剩下的候选应转向采样/CFG 路径本身，而不是继续在 DiT 单个投影层里找。官方 `comfy/model_base.py` 的 `_apply_model` 只把模型输入 `xc` 转成 bf16，返回 `calculate_denoised(sigma, model_output.float(), x)`；`x` 原样保留。`comfy/samplers.py` 的 CFG/Euler 也直接在这个 `x` 上运算。ComfyUI 的 latent/CFG/Euler 轨迹是 **float32**，而 Tela 的 `dlat`、`dvel`、`moss_cfg_combine`、`moss_euler_update` 全是 **bf16**。这是当时的下一个高优先级怀疑点；已在 §3.9 验证不是灰雾主因。
- 额外发现（未验证，但属于对照混淆项）：Tela 的 shift=5 sigma 序列（t=1-i/steps）与官方 `simple` 调度器完全一致，而官方基线脚本用的是 `sgm_uniform`。25 步最大 sigma 差 0.017477、均值 0.003094；50 步最大差 0.020550、均值 0.003373。后续图片对照必须统一调度器；`sgm_uniform` 与 `simple` 的差异本身尚未被证明是灰雾原因。
- 官方 `comfy/model_base.py` 的 MOSS `extra_conds` 注释明确写“cond and uncond of different lengths run separately”，即官方正负分支各用自己的真实 text_len；当前 Tela 实验代码把负向图像 RoPE 也按 max(17,10)=17 处理。该实验此前未修灰雾，但不应留在最终修复中。

### 3.9 FP32 采样轨迹试验（2026-12-19 12:1x）

实现：

- `pipeline.cpp` 的 MOSS 采样循环改为 latent、velocity、CFG 组合、Euler 更新都使用 float32；每步只在送入 DiT 前把 latent 转为 bf16，DiT 输出从 bf16 转回 float32。
- 新增 `moss_bf16_to_f32`、`moss_cfg_combine_f32`、`moss_euler_update_f32`（`moss_dit_ops.{h,cu}`）；CFG/Euler 用显式 `__fsub_rn`/`__fmul_rn`/`__fadd_rn` 保持一次一舍入。模型输入/输出仍是 bf16。
- 初始噪声改为 float32 存储；preview 与最终 VAE 改用新增的 float32 unpatchify（`moss_unpatchify_to_vae_f32`），不再在 VAE 前转 bf16。改完后再跑同一组图，与前一版（VAE 前转 bf16）逐像素相同（PSNR=inf），说明这一处转换本来就不是瓶颈。最终版图片：`tmp/moss25_user_fp32b.png`、`tmp/whitedog_fp32b.png`。
- kevin 上重建 `E:\tela-fork-0524\build\tela.dll`，侧车重跑 1536×864、seed 42、CFG3、25 步、euler、无 skip。线上未部署。

结果：

| 图片 | 平均亮度 YAVG | 平均饱和度 SATAVG | 对比上一版（量化修复后）PSNR |
|---|---:|---:|---:|
| 白狗，bf16 采样（量化修复后） | 173.321 | 3.7596 | — |
| 白狗，float32 采样 | 173.601 | 3.7474 | 49.32 dB |
| 用户四视图，bf16 采样（量化修复后） | 141.254 | 8.2195 | — |
| 用户四视图，float32 采样 | 141.141 | 8.2984 | 38.24 dB |
| 官方四视图参考 | 165.579 | 16.1927 | — |

- 两张图仍明显灰雾；白狗/四视图的饱和度基本不变。采样轨迹从 bf16 改成 float32 没有修复灰雾，**采样精度不是灰雾主因**。
- 画面本身有变化（四视图 PSNR 38.24 dB），说明该改动确实生效，只是没有改变灰雾特征。FFN up_gate 的 bit-exact 修复仍然保留。
- 剩余明显对照混淆：**Tela sigma 序列 = ComfyUI `simple`，官方基线 = `sgm_uniform`**；其次还有共享 `rope_text_len` 负向偏差、CFG 对 velocity 而非 denoised 的代数等价但非逐位路径、以及真实分辨率下的剩余 DiT 算子差异。

### 3.10 调度器对照试验：sgm_uniform 也不修复灰雾（2026-12-19）

实现与验证：

- MOSS 引擎新增 `scheduler` 选项，值 `simple`（默认，保持现有行为）或 `sgm_uniform`。`sgm_uniform` 按 ComfyUI `normal_scheduler(..., sgm=True)` 复现：`sigma_min = time_snr_shift(shift, 1/1000)`，`ts = linspace(1, sigma_min, steps+1)[:-1]`，`sigma_i = time_snr_shift(shift, ts_i)`，末尾 0。
- 用同一模型采样器核对 sigma：与 ComfyUI `calculate_sigmas(ms, "sgm_uniform", steps)` 相比，25 步 max_abs=1.19e-7，50 步 max_abs=2.09e-7，实质一致。
- 测试时通过侧车 `open` 选项传 `scheduler=sgm_uniform`，其余仍为当前修复版（官方等价量化 + FP32 采样，DLL 已重建）。默认值仍是 `simple`，TelaCanvas 网关/预设尚未暴露该选项。

结果（1536×864、seed 42、CFG3、euler、用户四视图、无 skip）：

| 配置 | 平均饱和度 SATAVG | 说明 |
|---|---:|---|
| 25 步 simple（上一版） | 8.2984 | 灰雾 |
| 25 步 sgm_uniform | 8.3104 | 仍灰雾 |
| 50 步 sgm_uniform | 7.8398 | 仍灰雾 |
| 官方 50 步 sgm_uniform 参考 | 16.1927 | 鲜明 |

- 25 步 simple 与 sgm_uniform 画面有变化（PSNR 37.05 dB），但饱和度基本一致；50 步 sgm_uniform 甚至略低。**调度器不是灰雾主因**。
- 证据图片：`tmp/moss25_user_sgm25.png`、`tmp/moss25_user_sgm50.png`；官方参考 `tmp/official_moss_noskip.png`。
- 剩余最大、且能解释“负向=正向时明亮、不同负向均灰”的结构性差异：Tela 当前 `pipeline.cpp` 仍用 `rope_text_len = max(cond_len, neg_len)` 跑两个分支；官方 `model_base.py` 明确让 cond/uncond 各自使用真实 text_len。用户四视图正向 prompt 很长、空负向仅约 10 token，负向分支的图像 RoPE 会被错误地整体前移到很长的位置；负向=正向时两边长度相等，恰好避开这个错误，和现象吻合。此前 H1 白狗实验（17 vs 10）仍灰，不能排除长 prompt 下这个偏差的影响；下一步应在当前修复版上移除该共享实验后重测。

### 3.11 移除共享 rope_text_len 后仍灰（2026-12-19）

- 代码：删除 `pipeline.cpp` 中 `rope_text_len = max(cond_len, neg_len)`，T2I 正向和负向 `MossImageModel::forward` 都不再传共享长度（默认 `-1`，各自使用自己的 `text_len`）。模型里的 `rope_text_len` 参数保留用于实验。
- 重建 `tela.dll` 后重跑用户四视图：1536×864、seed 42、CFG3、25 步、euler、no skip、默认 `simple` 调度。
- 结果：SATAVG 8.2984→8.2925，YAVG 141.14→140.81；与上一版画面有变化（PSNR 35.40 dB），但灰雾不变。**共享 rope_text_len 也不是灰雾主因**；该偏差已从产品路径移除。
- 侧证：旧的 Tela 四视图 CFG1 1024 图 `tmp/moss25cfg1_user1024.png` 本身也呈低饱和灰雾（SATAVG 7.93）。所以“CFG1 完全正常、只有 CFG3 才灰”这个前提需要重新审视；目前至少不能把问题继续局限在 CFG 分支组合上。官方没有同尺寸 CFG1 参考，因此这只是一个观察，尚不能据此下结论。
- 下一步首要分离“latent/模型”与“VAE 解码”：给 Tela 的最终 FP32 latent 增加一个诊断 dump，用 ComfyUI 的 VAE 和 Tela 的 VAE 分别解码同一个 latent，比较图像饱和度和亮度。若 ComfyUI VAE 解出来仍然灰，问题在模型/采样 latent；若 ComfyUI VAE 鲜艳，则问题在 Tela VAE 解码。

### 3.12 根因定位：Tela Flux2 VAE 解码（2026-12-19）

诊断：

- `pipeline.cpp` 新增 `TELA_MOSS_LATENT_DUMP`，在采样完成、VAE 解码前把最终 float32 latent（128×54×96，2,654,208 字节）原样落盘。侧车用 env 复跑同一四视图（25 步、CFG3、simple、无 skip、当前所有修复）；Tela 输出与上一轮逐像素相同（PSNR=inf），确认只增加 dump 没改数值。
- 用 ComfyUI 的 Flux2 VAE 直接解码这份 Tela latent。官方 VAE 实际 dtype=float16（`vae_dtype=torch.float16`），输出 864×1536×3。
- 再用同一个 ComfyUI VAE 强制 `dtype=torch.bfloat16` 解码，排除精度因素。

| 解码器 | Y 范围 | YAVG | SATAVG |
|---|---|---:|---:|
| Tela VAE（最终产品路径） | 58..184 | 140.805 | **8.2925** |
| ComfyUI VAE，float16 | 20..231 | 155.623 | **14.7116** |
| ComfyUI VAE，bfloat16 | 20..231 | 155.587 | **14.6830** |
| 官方参考图（另一条 latent，50 步） | 16..233 | 165.579 | 16.1927 |

- 同一个 latent：Tela VAE 灰雾（SATAVG 8.29），ComfyUI VAE 鲜明（14.71）。说明 **MOSS DiT、采样、CFG 得到的最终 latent 是正常的，根因在 Tela 的 Flux2 VAE 解码实现**。
- ComfyUI VAE 的 float16 与 bfloat16 输出几乎相同（PSNR 56.03 dB），所以不是简单的 bf16 精度问题。
- 确认不是 VAE 分块：`TELA_VAE_DEBUG` 打印最终解码 h=864 w=1536、est=2,306,867,200 B、usable=6,851,479,440 B、`need_tile=0`；实际走整图 untiled 路径。
- 旧 VAE 参考对比只测了 32×32 小图（cosine 0.99885）；大分辨率直到ed 路径存在未覆盖的缺陷，这是之前没有定位到 VAE 的原因。

图片证据：

- Tela VAE 解出的四视图：`tmp/moss25_user_latdump.png`（等同 `tmp/moss25_user_rope.png`）
- ComfyUI VAE 解同一个 Tela latent：`tmp/comfy_decode_tela_latent.png`（float16）、`tmp/comfy_decode_tela_latent_bf16.png`（bfloat16）

下一步范围（尚未定位到 VAE 内部具体子模块）：

> 后续 3.13 已定位：实际缺的是官方 VAE 的 latent BN；下面这些候选不是根因。

- 先确认 `moss_unpatchify_to_vae_f32` 的 128→32 通道 / 2×2 patch 映射与官方 VAE 内部 unpack 完全一致；32×32 参考曾间接验证，但大图路径仍需复核。
- Tela `models/ideogram4/vae.cpp` 的 untiled BF16 解码路径：group norm（大 hw 的统计归约）、mid attention、conv3x3/conv1x1 在 1536×864 规模下的某个实现；
- 将 Tela VAE 与 ComfyUI VAE 的中间张量（post_quant_conv、conv_in、mid、各 up level、最终 norm、conv_out）在相同 latent 上逐级对比，定位第一个差异点；
- 修复后再用同一 latent 重跑，确认 Tela VAE 的 SATAVG 回到 14~16 区间，然后才是端到端 CFG3/预设验收。

### 3.13 根因确认并修复：缺少 VAE latent BatchNorm（2026-12-19）

官方 Flux2 VAE 是 `AutoencoderKL`，其 `bn` 是 `BatchNorm2d(128, eps=1e-4, affine=False, track_running_stats=True)`。官方 `decode()` 在 128→32 通道/2×2 unpatchify **之前**先做：

```text
z = z * sqrt(bn.running_var + 1e-4) + bn.running_mean
```

VAE checkpoint 里的统计（128 通道）：

- `running_var` 范围 2.9121..3.4707，均值 3.1248；
- 因此 scale = `sqrt(var+1e-4)` 范围 1.7065..1.8630，均值 **1.7675**；
- `running_mean` 范围 -0.0902..0.0767，均值 -0.00957。

**Tela 的 `moss_unpatchify_to_vae_f32` 直接做 128→32/2×2 映射，完全没有这个 BN。** 等于把 VAE 输入整体缩小了约 1.77 倍并丢掉了每通道 mean。这是整张图统一低对比、低饱和（灰雾）的直接原因，也解释了为什么改 DiT/CFG/采样/调度的效果都不对。

修复：

- `kernels/moss_dit_ops.{h,cu}` 新增 `moss_unpatchify_to_vae_f32_bn`；在 128 通道映射前对每个通道应用 `v * scale[c] + mean[c]`。
- `pipeline.cpp` 在加载 VAE decoder 时从 safetensors 读取 `bn.running_mean` / `bn.running_var`，计算 `scale=sqrt(var+1e-4)` 并上传 GPU；预览解码和最终解码都走带 BN 的 unpatchify。VAE 若没有 `bn.*` 键则退回旧行为。

结果（同一份 Tela 最终 latent，采样轨迹未改）：

| 解码 | Y 范围 | YAVG | SATAVG |
|---|---:|---:|---:|
| 修复前 Tela VAE | 58..184 | 140.805 | 8.2925 |
| 修复后 Tela VAE | 20..232 | 155.649 | **14.7128** |
| ComfyUI VAE（float16，同一 latent） | 20..231 | 155.623 | 14.7116 |

修复后的 Tela 输出与 ComfyUI VAE 解码同一 latent 的 PSNR 为 **57.83 dB**，整图恢复鲜明。证据：

- Tela 四视图（修复后）：`tmp/moss25_user_bnfix.png`
- Tela 白狗 CFG3（修复后）：`tmp/whitedog_bnfix.png`，SATAVG 3.7474→7.3013，Y 71..202→24..235
- ComfyUI VAE 解同一个四视图 latent：`tmp/comfy_decode_tela_latent.png`

因此：**T2I 灰雾根因已修复；此前所有 DiT/量化/采样/调度器/RoPE 排查结论仍成立，但它们不是灰雾主因。** 之前 32×32 VAE 参考测试也没有 BN，因此没有暴露这个问题，需更新/废弃该参考。

后续（已由 §3.14 处理）：

- 官方 VAE 的 `encode()` 用同一组 BN 做归一化；Tela 的 MOSS Edit 参考图编码 BN 已在 §3.14 补齐并验证。
- `tests/l0/mossimage_moss_vae.cpp` 仍走旧的 BF16 unpatchify（无 BN，32×32 参考），是过时测试路径；产品 T2I 已改走带 BN 的 f32 路径。
- MOSS 模型本身的剩余 DiT 数值差异仍在，但已不是本次灰雾的成因。


### 3.14 MOSS Edit 参考图编码 BN（2026-12-19）

- 官方 `AutoencoderKL.encode()` 在 32→128 通道、2×2 patchify 之后，对 128 通道 latent 做 eval 模式 BatchNorm：
  `z = (z - bn.running_mean) / sqrt(bn.running_var + 1e-4)`。注意方向与 decode 的 `z*scale+mean` **相反**。
- Tela 的 `moss_patchify_from_vae` 原来没有 BN。先按 decode 方向做了一版后，用同一 512×512 源图对比 ComfyUI VAE encode，发现 Tela latent 的 norm 是 ComfyUI 的 3.138 倍（≈1.7675²），从而确认 encode 方向应为归一化。改为 `(v - mean) / scale` 后：
  - cosine 0.999972、mean_abs 0.00571、max_abs 0.0625、rel_l2 0.00772；
  - Tela latent std 1.02995 / ComfyUI 1.02989，norm ratio 1.00005；
  - 512×512、8 步、CFG4、Edit LoRA 侧车运行完成，粉花外套改为深色夹克，输出 `tmp/edit_bn2.png`。
- 实现：`moss_patchify_from_vae_bn` 在映射到 128 通道后按通道归一化；`pipeline.cpp` 的 `load_vae_bn` 在参考图编码前和 VAE decoder 加载时读取同一组 `bn.running_mean` / `bn.running_var`，decode 走 `*scale+mean`，Edit encode 走 `(v-mean)/scale`。同一组 BN 同时覆盖 T2I/预览解码与 Edit 参考编码。

### 3.15 诊断清理与 tela+qwen+moss 引擎打包（2026-12-19）

清理：

- 删除所有诊断 env：`TELA_MOSS_BF16`、`TELA_MOSS_BLOCK_DUMP`、`TELA_MOSS_LAYER_DUMP`、`TELA_MOSS_DUMP_TE`、`TELA_MOSS_LATENT_DUMP`、临时 `TELA_MOSS_REF_DUMP`、`TELA_VAE_DEBUG`；同时删除 layer/block dump 用的 `layer_index`、实验性的 `skip_layer` / `rope_text_len` 参数与无用 include。
- 保留功能改动：官方等价 ConvRot INT8 激活量化、FP32 采样轨迹、VAE decode/encode latent BN、每分支真实 text_len、可选 `scheduler`（默认 simple）、DiT 释放后再解码 VAE。
- 构建：`E:\tela-fork-0524` 的 `tela` + `tela-cli` 目标；`tela.exe --version` = `sfumato tela 0.5.24 (abi v5)`。
- 清理后回归：T2I 四视图输出与清理前逐字节相同（SHA256 `b2386c90f853bb893875d9e6dd40d1bc2a2577b0b6893b2dec4be24ef994ae70`）；MOSS Edit 输出与清理前逐字节相同；Qwen-Image 2.1 1024×1024 8 步完成（3 预览、1024×1024 帧）。
- 打包：`E:\tela-fork\tela-qwen-moss-release\` 与 `E:\tela-fork\tela-qwen-moss-0.5.24-20261219.zip`（SHA256 `e48d40da41a3c3711f045e1d0550b3aae21516d216194442e667e14ef1e58ed6`，47,397,120 B）。内容：`runtime/bin/{tela.dll,tela.exe,avcodec-59.dll,avformat-59.dll,avutil-57.dll}`、`runtime/assets/{qwen2-tokenizer,qwen35-tokenizer}`、`README-DEPLOY.txt`、`SHA256SUMS.txt`。
- 包内 `tela.dll` SHA256 `f05d4ccb6e89b8e372e68ae1490a28aa73b3be4f00848112b1cc35686d98c360`，`tela.exe` `7121dade9589b0e0d351735065d35b5606db217a191fac6d4ef3e15415828377`。MOSS/VAE 生产源中已无上述诊断 env。
- 线上 `E:\TelaCanvas` 未改动；旧 `E:\tela-fork\moss-release` 的 engine 二进制已过期。包依赖现有 `runtime/bin` 的 CUDA 12.8 `cudart64_12.dll` / `cublasLt64_12.dll` / `cublas64_12.dll`，不含模型权重、`gateway.exe`/`tela-canvas.exe`、sidecar。

## 4. 已经排除/不支持的判断

- 已排除：仅由 25 vs 50 步引起；仅由 1536×864 宽高引起；仅由 skip 22 开/关引起；仅由 VAE 分块引起；仅由空负向/短负向/长负向的 token 数引起（不同类型负向都灰）；仅由白狗中文 prompt 引起（英文白狗也灰）。
- 已排除（实验性）：共享图像 RoPE `text_len` 偏移。该改动在 `cfg=3` 白狗上仍灰；在当前修复版上移除该共享逻辑后四视图仍灰（SATAVG 8.2984→8.2925）。
- **根因已确认并修复**：Tela MOSS 的 VAE 解码漏了官方 Flux2 VAE 的 latent BN（`z*sqrt(running_var+1e-4)+running_mean`，128 通道，scale 均值 1.7675）。补上后同一 latent 的 Tela VAE SATAVG 从 8.2925 回到 14.7128，与 ComfyUI VAE 输出 PSNR 57.83 dB。
- **MOSS Edit 参考图编码 BN 已修复**：官方 encode 用 `(z-mean)/sqrt(var+eps)`，Tela 原来缺失；补上后同一 512² 源图的参考 latent 与 ComfyUI VAE encode 的 cosine 0.999972、rel_l2 0.00772，512²/8 步 Edit 侧车通过。
- **已排除（VAE 解码路径内部）**：VAE 分块（`need_tile=0`）、BF16/FP16 精度（官方 BF16 也鲜明）、128→32/2×2 unpatchify 映射本身。未定位时的 group norm/mid attention 猜测已不需要。
- **已定位并修复**：FFN up_gate 的同输入算子差异来自激活 ConvRot 量化算术（FHT 加法顺序 / 每级 0.5 / BF16 舍入 / bf16-rounded scale + rcp.approx / -128 下限），不是权重反量化，也不是 int8 GEMM。对齐后该层已 bit-exact。
- **已排除（作为灰雾主因）**：把 FFN up_gate 的激活量化对齐官方后，整条 DiT cosine 仅从 0.9962179 到 0.9976447，CFG3 白狗与用户四视图仍灰雾；激活量化差异不是灰雾主因。不能排除其他投影层仍有同类或别的差异。
- **已排除（作为灰雾主因）**：采样轨迹 bf16→float32 后，CFG3 白狗/四视图仍灰雾，饱和度几乎不变（白狗 3.7596→3.7474；四视图 8.2195→8.2984）；采样精度不是灰雾主因。
- **已排除（作为灰雾主因）**：Tela 改用官方 sgm_uniform（25/50 步）后四视图仍灰雾，SATAVG 8.3104/7.8398；调度器不是灰雾主因。与官方的调度器对照混淆已消除。
- **已排除（作为灰雾主因）**：移除共享 `rope_text_len`、让两个分支各自使用真实 text_len 后，四视图 SATAVG 8.2984→8.2925，仍灰雾；共享 RoPE 长度不是灰雾主因。
- **根因已经落到具体缺失操作**：VAE latent BN；不是某个 DiT/CFG/调度器函数。

## 5. 当前源码与线上状态

- 2026-12-19：`E:\TelaCanvas` 已部署 tela 0.5.25（含本 MOSS 修复）；MOSS 预设仍 25 步、CFG3；部署时无 gateway/sidecar 进程，未启动服务；`TelaCanvasPanel` 保持运行。备份 `backup-before-0.5.25-20261219_150611`。详见 docs/47/HANDOFF。
- 本地 fork `_build/tela-fork-local` 和 kevin 源 `E:\tela-fork-0524`（branch `feature/mossimage-int8`，merge `ab18235`，随后合并 v0.5.25 的 `638463c`）当前包含：
  - `pipeline.cpp`：MOSS 采样轨迹 float32（DiT 输入输出 BF16）、CFG/Euler float32、每分支真实 text_len、默认无 skip、VAE decoder 加载前先释放 DiT、8GB VAE 预算。
  - `pipeline.cpp`：VAE latent BN 读取/应用（decode、preview、Edit 参考编码共用）；`TELA_MOSS_*` 诊断开关已移除。
  - `kernels/moss_dit_ops.{h,cu}`：官方等价 ConvRot 激活量化、f32 采样辅助、`moss_unpatchify_to_vae_f32_bn`（decode BN）、`moss_patchify_from_vae_bn`（Edit encode BN）。
  - `moss_dit_block.cpp`：FFN/投影激活量化改用 `moss_quantize_convrot_int8`（官方等价，FFN up_gate bit-exact）；实验性 BF16 反量化开关已移除。
  - `options.{h,cpp}`：MOSS `scheduler` 选项（simple 默认、sgm_uniform 可测）；TelaCanvas 网关/预设未接线。
  - `models/ideogram4/vae.cpp`：调试打印已移除。
  - `tests/l0/mossimage_ffn_up_gate.cpp` + CMake 目标：量化对齐回归测试；旧的 `mossimage_moss_vae` 仍是未含 BN 的过时参考 32×32 测试。
  - `qwenimage/pipeline.cpp` 预览改动已随 `555c228` 提交；工作树仅余未跟踪的 `docs/HOUSE/THE_ISSUE_SURGEON.md`、`scripts/build_codec_gazer_win.sh`。
- 旧 0.5.24 引擎包：`E:\tela-fork\tela-qwen-moss-release\` / `E:\tela-fork\tela-qwen-moss-0.5.24-20261219.zip`（历史暂存，已被 0.5.25 线上部署取代）；旧 `E:\tela-fork\moss-release` 的 engine 文件也过期。

## 6. 发布判断

- **MOSS T2I 灰雾根因已修复；MOSS Edit 参考图编码 BN 已修复并验证；诊断开关已清理；已随 tela 0.5.25 部署到 kevin 线上（2026-12-19），用户冒烟待做。**
- 不接受：把 CFG 改成 1 当修复；带灰雾发布；让 TelaCanvas 用户另外部署 ComfyUI 作为 MOSS 后端。
- 0.5.25 引擎已部署；TelaCanvas 侧同步了 `TelaVersion=0.5.25` 与 capabilities/gateway；模型权重不变。当前未启动 gateway/sidecar，等用户冒烟验收 T2I/Edit/Qwen/超分/H3。

## 7. 下一步

1. 用户启动 gateway 做冒烟验收：MOSS T2I 四视图/白狗、MOSS Edit、Qwen 1024，以及 RelayVSR/SeedVR2 超分与 H3 长片段；确认 0.5.25 engine 在线上工作。
2. 更新/废弃旧的 32×32 `mossimage_moss_vae` 测试（仍无 BN）；补一个带 BN 的真实 latent VAE 回归，避免同类问题再漏检。
3. 如需完整 TelaCanvas 分发包，再构建/打包 gateway/tela-canvas、sidecar、web/assets；当前是引擎 + gateway/capabilities 的线上部署。

## 8. 证据索引

- 官方对照：`tmp/official_moss_graph.png`、`tmp/official_moss_noskip.png`、`tmp/run_comfy_moss.py`、`tmp/run_comfy_moss_noskip.py`
- Tela 测试脚本：`tmp/test_whitedog_*.py`、`tmp/test_apple_1536_fix.py`、`tmp/test_sidecar_preview_moss*.py`
- TE 对比：`tmp/comfy_te.py`、`tmp/comfy_te_empty.py`、`tmp/te_white.bin`、`tmp/comfy_te_white.f32`、`tmp/comfy_te_empty.f32`
- 官方 MOSS 参考：`_refer/github-comfyui-moss-20261217/`、`_refer/moss-poc-20261217/`
- VAE 修复与验证：`tmp/moss25_user_bnfix.png`、`tmp/comfy_decode_tela_latent.png`、`tmp/whitedog_bnfix.png`、`tmp/edit_bn2.png`、`tmp/qwen1024_release.png`
- 临时脚本：`tmp/test_userview_bnfix.py`、`tmp/test_whitedog_bnfix.py`、`tmp/comfy_decode_tela_latent.py`、`tmp/comfy_decode_tela_latent_bf16.py`、`tmp/comfy_encode_ref.py`、`tmp/test_sidecar_moss_edit_bn2.py`
- 引擎包：kevin `E:\tela-fork\tela-qwen-moss-release\`、`E:\tela-fork\tela-qwen-moss-0.5.24-20261219.zip`
