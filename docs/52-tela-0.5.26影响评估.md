# 52 · tela 0.5.26 对 TelaCanvas 的影响评估

> 记录：2026-12-21。状态：**已合并并部署（2026-12-21）；执行结果见 §6**。
> 上游：<https://github.com/sfumato-ai/tela/releases/tag/v0.5.26>；提交范围 `v0.5.25 (864dd15) → v0.5.26 (653beed)`，18 个提交、171 个文件（+20674/−3941）。
> 本地基线：fork `feature/krea2-image`（HEAD 含 Krea 2 / MOSS Spectrum / Qwen-Image / arch guard / 路径脱敏，最新提交 `36ceb0e` 等）。

## 1. 上游 0.5.26 要点

- 版本 `0.5.26`；ABI 仍 **v5**（`engine.h` 只加一个导出 `tela_get_progress_pass`，`tela_inputs` 等结构不变）。旧 sidecar 仍可加载新 `tela.dll`。
- Release 资产分 **cu134（推荐，驱动 R580+/CUDA 13.0+，L2 cache hint 开启）** 与 **cu128（fallback）**；安装器自动选。TelaCanvas 当前 fork 用 CUDA 12.8 构建，对应 cu128 路径，不是阻断项。
- 新功能：`tela pull <recipe>`（SHA256 门禁 + 可选 `--gpu` 架构包）、serve 多段进度/无等待实时预览/多 shot `/v1/videos`/`--start-free`/`--idle-unload-seconds`、`--stop-preview`、`--save-request`、`--latent-upscaler` 同尺寸 refine 与 `:sampler=` 覆盖。
- 修复：RelayVSR O(1) RAM 流式视频 I/O（长视频峰值 RAM 约 112GiB→2.2GiB）、H3 spectral LCM 振铃（#468）、NVMe spill/residency、Windows CUDA 13.4 可移植性、`has_cuda_driver` 守卫。
- 性能：H3 端到端无损加速（4090 INT8 Spark ON −23.6%、3090 −18.0%、5090/PRO 6000 约 −4~−6%）；Blackwell sm_120a TMA/FP4/FP8 内核；Ada/Ampere 的 paired `ldsm4`、2-CTA `exact_dense_fp8`、融合 INT8 `quant_norm`/`dual_swiglu_quant`、1–4 共享 LoRA-down 路径。
- 模型/家族：上游仍只有 `h3 / ideogram4 / qwen3vl / relayvsr / seedvr2 / wan_vae`，**没有**我们的 `qwenimage / mossimage / krea2`。

## 2. 合并冲突预判（`git merge-tree --write-tree HEAD v0.5.26`）

纯文本冲突只有 2 个文件：

1. `docs/cli.md`：上游大幅重写（1306→796 行）+ 新 `pull` 文档；我们新增了 Qwen/MOSS/Krea CLI 说明，需要合并后补回自定义部分。
2. `native/src/models/h3/pack.cpp`：上游新增 audio_state resume / audio window 判定 / H3 CFG 前置校验；我们把噪声函数挪到了 `models/common/noise`。需要手工合并，保留上游逻辑 + 我们的 `common/noise` 调用。

其余重叠文件可自动合并，但合并后必须编译/回归：

- `native/CMakeLists.txt`：上游新增 `media/{png,stream}.cpp`、`apps/tela/{pull,shots}.cpp`、`serve/preview.cpp` 与一批新测试；我们的 Krea 2 / common 模块迁移 / 测试 / arch guard 需核对。
- `native/src/engine/{engine.cpp,options.h,options.cpp}`：上游新增 `render_stream`/进度带/`find_data_file`/AudioStateView，移除 CWD preset 搜索；与我们的 canvas/mask/denoise 通用选项、`resolve_loras(span)` 共存。
- `native/src/lora/lora.h`：上游改了 `branch_slices` 签名并新增 `branch_down_packed`/`branch_up_slices`；我们的 `rope_head_dim` 字段保留；H3 `qkv.h` 上游已改调用方，Qwen/MOSS/Krea 不走 branch（需编译确认）。
- `native/src/models/h3/{options.h,options.cpp,codecs.cpp}`：上游新增 `save-request`/`stop-preview`/latent-upscaler 新语法；我们已把 canvas/mask/denoise 提升到 `engine::Options`，合并时不能让 H3 重新声明它们。
- `native/tests/cpu/{engine_options,engine_serve}.cpp`：上游/我们的断言都要保留。

## 3. 对我们自定义家族的影响

### 3.1 必须关注的语义变化

- **H3 CFG > 1 现在强制要求非空 `--prompt-neg`**（`h3/pack.cpp` 与 `check_render_compat`）。TelaCanvas 内置 H3 预设全部 CFG=1，不受影响；但用户自定义 H3 预设若 CFG>1 且没有负向提示词会直接失败。TelaCanvas 预设 schema/UI 目前没有负向提示词字段（sidecar client 里有 `PromptNeg` 字段但 jobs 不填）。**需要决策**：要么给预设/任务补 `promptNeg` 透传，要么在预设校验里禁止 CFG>1。
- `--latent-upscaler` 解析扩展（`:steps=<n>`、`:sampler=`、`none:denoise=...`）并对部分组合加了限制。TelaCanvas `secondPass`/二采生成串（`:6+2`、`:denoise=0.3:x1.5`、`:x2`）仍合法；回归现有二采测试即可。
- `native/src/engine/options.cpp` 的 preset 搜索不再从当前工作目录找 preset；TelaCanvas sidecar 一直传显式路径/选项，影响低；如有依赖 CWD 的脚本要改绝对路径。
- H3 audio window / audio_state resume 逻辑变化（#476/#479），TelaCanvas 长视频/续接主要走自己的分段与 ffmpeg，但 H3 CLI 回归需覆盖音频窗口/续接相关预设。
- `native/src/models/h3/pack.cpp` 的 `audio_state` 与 `--resume-step` 新行为；TelaCanvas 是否走 `resume-step` 需核对（目前长视频走 gateway 侧窗口）。

### 3.2 共享内核变化（Qwen / MOSS / Krea 2 都要回归）

- `kernels/linear/int8.cu`（+383/−140）、`blas.cpp`、`linear.{h,cpp}`、`nn/mlp`：新增融合 INT8 `quant_norm`/`swiglu_quant` 与 1–4 共享 LoRA-down、24GB 分块。它们直接位于 Qwen / Krea 2 的 INT8 DiT 路径下方，MOSS 也共享 `nn::Linear` 基础设施；**必须重跑 Qwen / MOSS / Krea 2 的 T2I/编辑/LoRA/CFG 回归并对比画质与耗时**。
- `models/common/sampler.h` 新增 `spectral_tail_policy`（由 `models/common/spectral` 引入）；我们的 MOSS Spectrum 是 `mossimage/moss_spectrum.*` 独立实现，不直接调用 `common/spectral`，但共享 sampler 头，合并后要编译并跑 MOSS Spectrum 预设/测试。
- `models/common/quantize.cpp` 新增嵌套子目录模型查找（`allows_nested_lookup`/`sorted_subdirs`）；对显式路径无影响，对裸文件名解析可能更宽松，需确认不会误选旧模型。
- `core/spill_file`、`models/common/vram.cpp`、`core/os.h`：NVMe spill/has_cuda_driver 改动；Krea/MOSS/Qwen 的 host cache/spill 路径需跑一遍（含 `--ram-budget`/spill 场景）。
- `core/parse.h` 改动（路径/模型根处理）可能影响 `model_search_roots`/相对路径解析，需跑 `test_engine_options` 等 CPU 测试。

### 3.3 新功能对 TelaCanvas 的意义（可选，不合并也能保持现有功能）

- `tela pull` + `--gpu`：可能是未来替代/补充 Go 模型下载器的能力；TelaCanvas 目前用自己的 registry/downloader，模型条目与校验方式不同，建议先不替换。
- `tela_get_progress_pass`：旧 sidecar 不调用也能工作；可后续升级 sidecar 以显示多阶段进度/进度带（需重编 sidecar，ABI 仍 v5）。
- serve 新能力（`/v1/videos` 多 shot、live preview、`--start-free`、`--idle-unload-seconds`）：TelaCanvas 用自己的 Go 网关与 sidecar，不依赖 tela serve；暂不接入。
- `--save-request`、`--stop-preview`、`--latent-upscaler none:denoise`、`:sampler=`：可在后续版本做成预设/调试选项；不是 0.0.6 必需。
- RelayVSR O(1) RAM：TelaCanvas 的长视频/放大链路通过 CLI/ffmpeg 调用，合并后自动受益，建议做一次长视频/RelayVSR 回归。
- H3 性能优化：合并后自动生效（40 系 ~+20-24%，30 系 Spark ON ~+18%），需在 kevin 4060 用 H3 8 步基准验证；cu134 可选（需要 CUDA 13.4 工具链/驱动，当前 12.8 可用）。

## 4. 合并/升级建议顺序（待确认后执行）

1. 从当前 fork `feature/krea2-image` 新开 `feature/upstream-0526`，`git merge v0.5.26`；解决 `docs/cli.md` 与 `h3/pack.cpp` 两处文本冲突，核对自动合并处。
2. 保留：`Krea 2 / Qwen-Image / MOSS / MOSS Spectrum / arch guard(75;86;89;120) / check.cpp 路径脱敏`；补齐上游新增的 CMake 源文件和测试目标。
3. 处理 H3 CFG>1 的负向提示词决策（补 `promptNeg` 字段透传或前置校验）。
4. 全架构重编：`-DCMAKE_CUDA_ARCHITECTURES="75;86;89;120"`；`tela doctor --json` 校验 `cuda_architectures=75,86,89,120`；跑 CPU 测试（含上游新增 release_matrix/cli_pull/host_ram_guard/spill/streaming 等）。
5. kevin 回归：H3（Spark/Spectral/二采/续接）、Qwen-Image 2.1（T2I/Edit/LoRA）、MOSS（T2I/Edit/Spectrum）、Krea 2（Turbo T2I/ref、Raw CFG、preview）、RelayVSR 长视频；确认 sidecar 旧二进制兼容（ABI v5）及是否升级 sidecar 使用 `tela_get_progress_pass`。
6. 部署前按 `AGENTS.md` 检查四个 arch；更新 `capabilities.TelaVersion`/docs/30/33/0.0.6-updates/HANDOFF，并更新 release 说明的 `0.5.26` 性能/修复项。

## 5. 结论

- **可以合并，是否升级值得做**：主要收益是 H3 端到端 20% 左右的性能、RelayVSR 长视频内存大幅下降、spill/配置健壮性、以及 ABI 兼容的新进度/CLI 能力；核心 API 仍 ABI v5，sidecar 不强制重编。
- **不是零成本**：2 处文本冲突 + 一批共享内核/选项/CMake 改动；最大的行为风险是 **H3 CFG>1 必须有非空负向提示词**（TelaCanvas 目前没有该字段）以及 Qwen/MOSS/Krea 的 INT8 路径需重新回归。
- 建议先确认“是否合并到 fork”和“H3 CFG 负向提示词怎么处理”，再动手合并；本次未修改工作树。


## 6. 执行结果（2026-12-21）

- 已从 `feature/krea2-image` 切出 `feature/upstream-0526` 并合并 `v0.5.26`（合并提交 `593aac4`）；文本冲突 2 处（`docs/cli.md`、`native/src/models/h3/pack.cpp`）已手工解决，其余自动合并；保留 Krea 2 / Qwen-Image / MOSS / MOSS Spectrum / 全架构（75;86;89;120）/ 路径脱敏。
- 修复合并后的过期测试断言（`qwenimage_config` 的 INT8 无 ConvRot 元数据期望改为 `comfy_quant`，`f8e58ac`）。
- 已按用户要求新增 H3 CFG>1 负面提示词：普通图片/视频卡与长视频卡折叠输入框；`metadata.negativePrompt` → `/api/jobs` `params.negativePrompt` → sidecar `prompt_neg`；缺失时错误补中文引导。
- 已按用户要求接入 `tela_get_progress_pass`：sidecar 上报 `pass/passes/bandStart/bandEnd` 并按多段进度带映射；旧 DLL 自动回退。ABI 仍 v5。
- 验证与部署：`tela.dll` 241,384,960 B `70543937…`、`tela.exe` 242,796,544 B `11189d3e…`（sm_75/86/89/120，doctor 通过）；gateway Windows `820b6a39…`（0.0.6 版本）；sidecar `0fb30fa1…`；assets `22161de1…` 等；部署备份 `backup-before-0526-20261221_104010`，未启动服务；随后 UI 版本号升至 0.0.6 并热更新 web（备份 `backup-before-version006-20261221_104900`）；详见 `docs/0.0.6-updates.md` 与 `HANDOFF.md`。
