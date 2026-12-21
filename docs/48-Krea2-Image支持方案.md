# 48 · Krea 2 Image 支持方案（新会话用）

> 记录：2026-12-19。状态：**已实现（2026-12-20，T2I + 参考图生成；见 §0 进展）**。
> 关联：`docs/37-0.0.3-Qwen与Krea2调研.md`（PR #223 调研）、`docs/44-MOSS-Image支持计划.md`（接入范例）、`docs/33-tela版本与支持清单.md`。
> §1 以下保留原方案；实际落地与验收见 §0（2026-12-20 已改代码、下载模型、构建并部署到 kevin）。

## 0. 进展（2026-12-20）

- **引擎（tela fork，分支 `feature/krea2-image`）**：移植 PR #223（`9e7c319e`）Krea 2 family（config/dit/kernels/layout/options/pipeline/prompt_format/schedule/vae/weights + 测试与 fixtures）；共享模块 `common/{cast,kv_cache,lora_fold,stage}` 从本地 Qwen-Image 版本（含 int8 改动）提升，新增 `common/rope.h`；`engine::Options` 增加 `canvas/mask/denoise` 并由 H3/Ideogram 改为读取通用字段（Qwen/MOSS 显式拒绝）；新增 `resolve_loras(span)`；`qwen3vl::encode_taps` 扩展为支持视觉参考（TapBatch 加 pictures/grids/vision_spans，tap-major 层输出语义），Krea 2 在 pipeline 内做 hidden-state 索引 −1 与 token-major 转置。
- **INT8/低显存**：Krea 2 main blocks 支持 Comfy-Org `int8_convrot`（I8 + `weight_scale` F32 + `comfy_quant` convrot 256）；`Krea2 config` 接受 int8 权重并校验 convrot；新增 Krea2 专属 host block cache + pinned/spill + ring double-buffer + fold LoRA；pipeline 在 TE 编码前 park、workspace 分配后按可用显存 rebudget、解码前 park。`stage::stacked` 支持 int8 合并 gate/up；`dit::project_into` 支持 int8 QKV 投影；`dit::make_mod` 改读 `Weights::mods` 以支持流式块。
- **文本编码器/VAE**：Qwen3-VL 4B INT8（36 层，hidden 2560）走现有 qwen3vl loader；Krea2 参考图路径调用 `load_vision=true` 与扩展后的 `encode_taps`；VAE 用 PR 自带 `krea2/vae.cpp`（Wan 2.1 结构、16 通道），读取 `qwen_image_vae.safetensors` 通过（key 同名同形）。
- **Raw 与 CFG（2026-12-20 追加）**：引擎补 CFG 负向分支（标准 CFG，cfg>1 启用，默认负向空字符串，`--prompt-neg` 可覆盖；CFG 模式下禁用 `ref-kv-cache`，参考图同时进 cond/uncond）；新增 Raw 52 步文生图预设（`--distilled off`、euler、CFG 3.5、1024px）；模型 `krea2_raw_int8_convrot.safetensors` 已从 ModelScope 镜像下载并核对 SHA256。
- **TelaCanvas**：capabilities `krea2` 家族 + Turbo/Raw 底模 + `qwen3vl-4b-int8` + `krea2-vae` + `krea2-style-reference-lora`；modeldownload 登记 turbo/te/vae/style LoRA 与 Raw 独立可选组件并补 SHA256；preset_options 按文件名把 Krea 走 `vae=` 并输出 `distilled=on/off`；新增 2 个内置预设（`krea2-turbo-t2i.json`、`krea2-turbo-edit.json`，编辑预设 1–3 图 + Style Reference LoRA 1.0）；新增 `krea2-t2i`/`krea2-edit` 提示词模板（SchemaVersion 28，promptRefStyle=ordinal）；模型下载页与 NOTICE/licenses 增加 Krea 2 Community License 提示。
- **模型（kevin `F:\TelaCanvas\models`，SHA256 已核对）**：`diffusion_models/krea2_turbo_int8_convrot.safetensors` 13,492,686,496 B `8e4eeda7…`；`text_encoders/qwen3vl_4b_int8_convrot.safetensors` 4,858,559,240 B `32de113c…`；`vae/qwen_image_vae.safetensors` 253,806,246 B `a70580f0…`；`loras/krea2_style_reference.safetensors` 457,111,760 B `f50df5a9…`；`diffusion_models/krea2_raw_int8_convrot.safetensors` 13,492,686,496 B `5585a4a3…`（2026-12-20 补，ModelScope 镜像下载后本地/kevin 两端 SHA256 均核对）。
- **实测（RTX 4060 Laptop 8GB，CUDA 12.8，ABI v5，版本串仍 0.5.25）**：992×992 / 8 步 T2I 22.5s（encode 1.44s / sample 11.58s / decode 0.98s；workspace ~645MB；resident 7 + ring 2）；992×992 参考图生成（1 张 apple 参考图）43.0s（workspace ~2.6GB；resident 2 + ring 2；输出为参考驱动的新图，不是局部像素编辑）；Style Reference LoRA `:1.0` fold 加载和出图（0.25mp/2 步 12.6s）；Raw 1024²/52 步 CFG 3.5（`--distilled off`，空负向）164.3s（encode 2.17s / sample 152.1s / decode 0.91s；workspace 648MB；resident 7 + ring 2），成图正常；sidecar C ABI 256×256 / 2 步任务 `done`（部署后的 `E:\TelaCanvas\runtime\bin\tela.dll` 也验证过）；H3 / Qwen-Image 2.1 / MOSS-Image CLI 回归 smoke 通过。`engine_options` / `krea2_*` CPU 测试通过（`krea2_config/layout/lora/options/prompt/schedule`、`engine_options`），其中 CPU GPU 链接测试需带 CUDA PATH。
- **部署**：kevin `E:\TelaCanvas`（gateway/web/assets/runtime/bin；备份 `backup-before-krea2-20261220_102757`），部署时无 gateway/sidecar 进程，未启动服务；用户已完成 TelaCanvas 界面冒烟：Krea 2 正常生图（2026-12-21 确认）。
- **未做/限制**：`--canvas/--mask/--denoise` 引擎支持但 TelaCanvas 画布/sidecar JSON 仍无真 mask 链路；2K 与 ComfyUI 同 seed 数值对照未做；参考图编辑为参考条件生成（不是 in-place 改图）；未验证多套 3 张参考图；KV cache 与 CFG 同时开启时自动退回非缓存路径；没有提交到 tela-canvas 远端，也未发版。上游 PR #223 仍 open（未合并）。

## 1. 先看结论

- 当前 tela fork（`feature/mossimage-int8`，本地 HEAD `638463c`，含 v0.5.25、Qwen-Image 2.1、MOSS-Image）**没有 Krea 2 family**；TelaCanvas `capabilities` 目前只有 `h3`、`ideogram`、`qwen-image`、`mossimage` 四个家族。
- 上游原生 Krea 2 的已知实现是 **PR #223**（调研时 head `9e7c319`），它叠在 Qwen PR #209 上；开工时先复核 PR 是否已合并、是否已 rebase/增加量化路径。不要直接把旧 PR 当成当前上游。
- PR #223 的现状（来自 `docs/37`）：
  - 文生图、参考图编辑、LoRA；还带 `--canvas`/`--mask`/`--denoise`、`--ref-boost`/`--ref-place`、`--ref-kv-cache`、`--distilled`。
  - **只有 BF16**：12.9B DiT 单权重大约 26GB，文本编码器 Qwen3-VL 4B（约 8GB），Wan 2.1 VAE；验证卡是 L20 46GB，没有量化/流式路径。
  - kevin 的 RTX 4060 8GB **不能跑 BF16 Krea 2**。要么只支持 24/32/48GB 卡，要么额外做量化/低显存路径；这是开工前必须让用户选的第一件事。
  - 权重是 **Krea 2 Community License**（有营收门槛、内容过滤等条款），不是 Apache 2.0；接入和模型下载页必须单独展示许可说明，不要默认混入可商用的直觉。

## 2. 当前代码/构建位置

- 引擎源码（最新本地副本）：`Common/tela-canvas/_build/tela-fork-local`
  - 分支 `feature/mossimage-int8`，HEAD `638463c`。
  - Qwen：`native/src/models/qwenimage/`；MOSS：`native/src/models/mossimage/`（内含 MOSS 的 Qwen3.5 文本编码器）。
  - 这是独立 git checkout，**不在 tela-canvas 主仓库内**；remote 指向本机 `_build/tela-upstream-0522`，不是公共远端。
- kevin：
  - `E:\tela-fork-0524` 有 `qwenimage`/`mossimage` 源码，是 v0.5.25 构建快照，但**没有 `.git`**。
  - `E:\tela-fork` 是 git 仓库，同分支但 HEAD 仍是 `4fa4868`（v0.5.23），比本地旧。
  - 已部署引擎：`E:\TelaCanvas\runtime\bin\tela.dll`、`tela.exe`。
- TelaCanvas 接入层源码只在本地主仓：
  - `internal/capabilities/capabilities.go`、`internal/capabilities/capabilities_test.go`
  - `internal/modeldownload/registry.go`、`registry_test.go`
  - `internal/jobs/preset_options.go`
  - `internal/presets/builtin/` 下的 JSON 预设
  - 需要时再补前端家族名/许可提示（先找现有 family 展示位置，不要先改 UI）。

## 3. 开工步骤（给新会话）

### 第 0 步：先确认，不写代码

1. 用代理查上游最新 `main` 和 Krea PR/后续替代实现；记录仓库、PR、commit、是否已合并、是否需要量化。若上游已经合并了更完整的 Krea 2，优先按上游方案，不要移植旧 PR。
2. 向用户确认：
   - 目标显卡/验收机器（kevin 8GB 只能做网关/UI，不能验收 BF16 Krea 2）；
   - 范围：只做 T2I/编辑/LoRA，还是也要 `canvas/mask/denoise`、`ref-boost/ref-place/ref-kv-cache`、`distilled`；
   - 是否必须低显存/量化（如果必须，项目会从“移植 PR”升级为“补量化/流式”的大工程）；
   - 接受 Krea 2 Community License 并在界面/下载页展示；
   - 是否允许下载权重（约 DiT 26GB + 文本编码器 + VAE，先别擅自下载）。
3. 确认可用的干净 git 工作区：建议从 `feature/mossimage-int8`/最新上游新开 `feature/krea2-image`，不要在 `E:\tela-fork-0524` 的 no-.git 快照或旧 HEAD 的 `E:\tela-fork` 上直接开发。

### 第 1 步：引擎接入（tela fork）

- 以本地 `_build/tela-fork-local` 或重新拉取的上游为基线；Qwen/MOSS 已经在当前 fork，不要整包 cherry-pick PR #223 里旧的 Qwen 提交，优先只取 Krea 相关提交或按当前结构移植。
- 预期改动面（以 PR 实际文件为准）：
  - 新增 Krea2 模型目录（`native/src/models/...`）、DiT/文本编码器/VAE 调用、family 注册和 CMake 目标。
  - 引擎 C ABI/选项：checkpoint、text-encoder、vae、tokenizer、quant、lora、sampler/steps/cfg，以及 Krea 专有选项（`distilled`、ref 参数、`canvas/mask/denoise` 等，按已确认范围）。
  - 若提升上游 PR：处理性能审计（ROOFLINE_WARLORD/BIG_CHIEF_UNSLOP）与冲突；不要保留硬编码显存/工作区。
  - sidecar 若只是复用通用 C ABI，通常无需改；只有新增选项/字段时才改并更新 ABI 文档。
- 若选择量化/低显存路径：这是独立的设计工作，需覆盖权重加载、LoRA、文本编码器预算、offload/spill、峰值显存；**不能只把 BF16 权重的文件名写进预设就宣称支持 8GB**。

### 第 2 步：模型下载与能力清单

- 在 `internal/modeldownload/registry.go` 登记 Krea 的 DiT、文本编码器、VAE（以及 LoRA 如果内置）；写清来源、大小、SHA256、许可。
- 在 `internal/capabilities/capabilities.go` 新增 Krea family、底模、组件、量化和 tokenizer/VAE 约束；同步 `capabilities_test.go` 的家族数量和顺序。
- 许可文案必须是 Krea 2 Community License；不要把权重打进默认包。

### 第 3 步：预设与任务参数

- 在 `internal/presets/builtin/` 增加 Krea 预设（至少 T2I、编辑；`mask` 等按确认范围）。
- 在 `internal/jobs/preset_options.go` 增加 Krea 判断和参数映射：参考现有 `isQwenImageCheckpoint`/`isMossImageCheckpoint` 的结构；`vae=`、tokenizer、quant、LoRA 及 Krea 专有 flag 都要有测试。
- 固定 sigma/CFG/步数如果 PR 或模型卡有明确要求，预设要原样写出并记录依据；不要凭经验填。
- Krea 的 `canvas/mask` 如果纳入范围，注意 TelaCanvas 自己的真 mask/遮罩导出仍是待办（0.0.5/0.0.6 待办中的 I 项）；引擎能力先通，不等于画布 UI 可用。

### 第 4 步：验收

- 先在足够显存的机器/外部卡上跑通引擎：`tela.dll`/`tela.exe` 构建、sidecar open/ready、C ABI 任务。
- 最小回归：T2I、参考图编辑、LoRA；按确认范围再测 canvas/mask、ref placement、distilled。
- PR #223 的参考数据只在 L20 46GB 上验证过；记录实际显卡、分辨率、步数、CFG、峰值显存、耗时。kevin 的 8GB 不能作为 BF16 验收机。
- TelaCanvas 侧跑 `go test ./internal/...`，前端构建，真实画布提交一次；模型下载页/首次使用必须显示许可提示；不要未经验证就写 README/FEATURES 的“已支持”。

### 第 5 步：部署与文档（需用户另行授权）

- 引擎/网关/前端改动分开可审阅提交；部署沿用项目既有流程（kevin `E:\TelaCanvas`，先备份，不启动服务或以用户要求为准）。
- 只有用户明确批准后才更新 `docs/0.0.6-updates.md`/版本号/README/FEATURES/CHANGELOG；Krea 本身是否进 0.0.6 要先确认，不要因为写方案就默认立项。
- 文档写“支持范围、显卡要求、许可、已知限制”四件事；非 BF16 量化路径未完成时，明确写“仅高显存 BF16”。

## 4. 需要先得到答案的决策

- [ ] 用户是否要现在支持 Krea 2，还是只保留方案？
- [ ] 显卡/验收集：24GB、32GB、48GB，还是必须尝试 8GB/16GB？
- [ ] 功能范围：T2I/编辑/LoRA 是否足够；mask/canvas/ref/distilled 哪些要？
- [ ] BF16-only，还是必须做量化/低显存？
- [ ] Krea 2 Community License 是否接受，界面如何提示？
- [ ] 等上游合并 Krea 2，还是现在移植 PR #223？

## 5. 参考

- [docs/37 · Qwen-Image 2.1 / Krea 2 调研](37-0.0.3-Qwen与Krea2调研.md)
- [docs/44 · MOSS-Image 支持计划](44-MOSS-Image支持计划.md)
- 上游 PR：#223（Krea 2），#209（Qwen-Image 2.1）；模型资料：<https://huggingface.co/vantagewithai/Krea-2>
- 许可：<https://raw.githubusercontent.com/krea-ai/krea-2/main/docs/KREA-2-COMMUNITY-LICENSE>
