# 58 · ACE Music V1 Flash 文生纯音乐原生支持计划

> 2026-12-25 计划。状态：**阶段0调研完成，引擎与 TelaCanvas 代码完成并通过真实全链验证；已部署 kevin 生产目录（0.0.8），用户 240 秒纯音乐冒烟满意；发布文档/许可署名已同步生产**。目标是把 ACE Music V1 Flash 的「文生纯音乐」按 YuE2 的阶段方式做进 tela 引擎和 TelaCanvas；不改现有 YuE2 带唱能力。
> 关联：`DECISIONS.md` D-028；用户工作流 `毛孩子的世界/assets/vae_and_more/肥猫_音乐/ACE+Music+Flash_纯伴奏.json`；`docs/57-YuE2-带唱BGM支持决议.md`。

## 1. 结论

原生支持 ACE Music V1 Flash，只做一种模式：**文生纯音乐**（风格描述 + 时长 + 种子，歌词留空）。引擎在 tela fork 新增 ACE 家族，不把外部 ACE 服务、ComfyUI 或 Python 用作运行时依赖。

首版不做：ACE 带唱、ACE 翻唱、参考音频、ABC 输入/编辑、retake/replace、流式输出、DSpark 草稿加速、LoRA、外部参考。现有 YuE2 带唱音乐卡继续保留；画布上新增纯音乐入口，并在音乐卡内提供「带唱 / 纯音乐」切换。

## 2. 产品口径

| 项 | 决定 |
|---|---|
| 模式 | 只做文生纯音乐（无歌词） |
| 模型 | `ace_music_v1_flash_int8_convrot.safetensors`，约 6.92 GB；用户按官方源自行下载，不打包权重 |
| 风格 | 英文为主，中文允许；用户可用自然语言需求让 AI 只写风格（不写歌词） |
| 时长 | 第一版 1–600 秒整数，默认 240 秒；旧 YuE2 带唱仍为 1–240 秒 |
| 输出格式 | mp3（沿用 sidecar/ffmpeg 320 kbps） |
| 采样参数 | 固定默认，不开放高级项；阶段0对齐参考后确定（工作流当前为 15 步、CFG 1、`ab3`、`simple`） |
| 种子 | 用户可填；留空时系统选定并回写节点，之后可复现；阶段2处理现有随机种子未回写的问题 |
| 权重分发 | 不打包权重；下载页/许可说明链接到官方许可 |
| 许可 | 代码 Apache-2.0；权重 ACE Music v1 Flash Community License，商用门槛与对外服务限制需展示 |
| 界面 | 复用现有音乐卡加模式切换；创建菜单增加「纯音乐」入口，默认纯音乐模式并走 ACE |
| 首版不做 | ACE 带唱、翻唱、参考音频、ABC 输入、retake/replace、流式、DSpark、LoRA |

## 3. 技术事实与依据（2026-12-25 初步核实）

- **用户工作流**：`ACE+Music+Flash_纯伴奏.json` 加载单个 INT8 checkpoint；`TextEncodeAceMusicFlash` 生成音乐条件，歌词为空；最长 600 秒；KSampler 15 步、CFG 1、`ab3`、`simple`；只用了 ComfyUI 内置 ACE Music 节点，不含肥猫自定义节点。
- **ACE Music V1 Flash**：官方为 Qwen3.5 2B 改成的循环 Transformer（24 层按 8 prelude + 8 个循环 twice + 8 coda 使用），配合 2B DiT 与卷积音频解码器；语言模型输出计划、可选 ABC、25 个音乐 token/秒；48 kHz 立体声，最长 10 分钟，歌词为空即纯音乐。
- **硬件**：官方说明 8 GB 显卡需要 `--staged`（同一时间只驻留一个 worker，约 4.2 GB）；已确认 kevin 为 RTX 4060 Laptop 8GB，CUDA 12.3/12.8 与 VS2022 可用；阶段0/1 必须验证 tela 侧分阶段驻留。
- **tela 现状**：上游 [sfumato-ai/tela](https://github.com/sfumato-ai/tela) 当前没有 ACE Music 家族；本地 fork `feature/yue2` 只有 YuE2 音频家族。ACE 需要新增完整模型家族，不是加 preset。
- **参考实现**：ComfyUI 完整 0.49.0（kevin，HEAD `d54bc8c`，PR #18379 起）已含 ACE；本地 `_refer/comfyui-yue2-0.49.0` 只是不完整副本，不能据此判断版本。ACE 官方 v0.4.1（commit `abb4b7d`）有 Rust/Python 参考，也有支持 `GGML_CUDA` 的 C++ 后端，但后者走 GGUF/llama.cpp，不能直接读 Comfy 的单文件 INT8 权重，只作算法与性能参考。ComfyUI 是 GPL-3.0，只读其行为和参数，不复制代码；算法从 ACE 官方 Apache/MIT 来源移植。
- **模型打包（已读 header）**：`ace_music_v1_flash_int8_convrot.safetensors` 共 6,916,029,163 B（sha256 `488199cc…`）、2604 个 tensor、6.916GB：`text_encoders.lm` 2636.7MB、`prompt_encoder` 1009.4MB、`lyrics_encoder` 1009.4MB、`model.diffusion_model` 1497.0MB、`vae` 724.3MB、两份内嵌 tokenizer 38.9MB。LM/DiT/prompt_encoder/lyrics_encoder 都是 24 层混合结构（18 个 `linear_attn` + 6 个 `self_attn`，自注意力层为 3/7/11/15/19/23）；LM 额外含循环 Transformer 的 `initial_state`/`projection`/`decay`/`scale`。VAE 是 7 级 48k 音频解码器。LM tokenizer 有 32768 个音乐 token（ID 248077–280844），与 LM 嵌入 280845 对齐。阶段0完整记录见 `_build/ace-music/stage0-model.md`。
- **参考实现位置**：kevin 的 `F:\TelaCanvas\ComfyUI` 已包含新版 ACE 源码（`comfy/text_encoders/ace_music_flash.py`、`comfy_extras/nodes_ace.py` 等）；本机未找到 ACE 权重，也尚未安装 `acemusic` 独立服务。
- **tela 可复用组件**：fork 的 MOSS 家族已有 Qwen3.5 编码器与 Gated Delta/线性注意力 CUDA 实现（`native/src/models/mossimage/qwen35_*` 与 `kernels/gated_delta.cu`、`linear_attn.cu`、`qwen35_attention.cu`），当前硬编码 hidden 4096 / 32 层 / 16 heads。ACE 的 LM、prompt/lyrics encoder、DiT 都是同一类 24 层混合注意力，可泛化复用；仍需新写循环 LM 的 loop 布局、DiT refiner 与 ACE 卷积音频解码器。
- **许可**：代码 Apache-2.0；权重为 [ACE Music v1 Flash Community License](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE)，公开口径为年收入超过 50 万美元需告知、对外提供音乐生成服务需单独许可；接入前按官方文本复核。

## 4. 固定参数（阶段0已锁定）

| 项 | 计划 |
|---|---|
| 时长 | 1–600 秒整数，默认 240；按最大值处理，实际以模型 stop 后的音乐 token 数/25 秒为准 |
| 链路 | **必须生成 plan**；跳过 ABC（`use_abc=false`）；plan ≤1024 token，music ≤floor(duration×25)（25 token/s）；歌词侧固定 `[Instrumental]` / DiT `zxx` |
| LM plan 采样 | top_k 30 / top_p 0.9 / temperature 1.0 / repetition 1.0 / window 0；按官方屏蔽音乐 token |
| LM music 采样 | top_k 100 / top_p 0.95 / temperature 1.0 / repetition 1.2 / window 50；输出头只含 stop + 32768 音乐 token |
| DiT 采样 | 15 步 / CFG 1 / `ab3` / `simple` / shift 1 |
| DiT 窗口 | 实际 ≤768 帧（30.72s）用 full-context；>768 帧用官方 768 帧窗口、256 context、512 hop、16 redo；600 秒必须窗口化 |
| 循环深度 | 固定 2 |
| 草稿模型 | 首版不使用 DSpark，先跑通正确性 |
| 歌词编码器 | prompt_encoder + lyrics_encoder 都跑；首版每任务顺序加载，不预计算/不持久缓存 |
| 响度 | 沿用 Comfy/tela YuE2 的 `max(1, 5*std)`；首版不导出 −16 LUFS |
| 模型与参考 | 固定 Comfy-Org INT8 单文件（内含 tokenizer 与 `initial_state`，文件 sha256 `488199cc…`）、ComfyUI 0.49.0 `d54bc8c`、ACE v0.4.1；跨引擎同 seed 不保证逐位一致 |
| 输出 | 48 kHz 立体声；ffmpeg 输出 mp3 |

### 阶段0结论（2026-12-25）

详细报告：`_build/ace-music/s0-ref-report.md`（参考实现版本、纯音乐最小链路、层/窗口/解码器常量、tela 可复用与缺口、阶段1验收切片）。

- 纯音乐最小链路是 `plan → music token → prompt/lyrics 文本塔 → DiT → 解码器`；ABC 可以跳过，但 plan 和两个文本塔不能跳过。
- DiT 是双向 full-attention，部分 GDN 层整段反序扫描，18–23 层带 refiner bank；解码器需要 2D 转置卷积 + ISTFT，tela 当前没有这两类实现。
- 参考口径不统一：ComfyUI 工作流是 full-context/15 步 `ab3`/`simple`，官方默认是窗口化/midpoint 16；噪声 RNG 和 `initial_state` 也不同。阶段1按上述锁定口径实现，只做阶段级对拍，不承诺跨引擎同 seed 逐位一致。
- 使用 Comfy 单文件权重以避免官方 HF 缺 `initial_state` 的差异；ComfyUI 源码只读、不复制进 tela，算法按 ACE 官方 Apache/MIT 来源移植并保留许可声明。
- 权重已落位：`F:\TelaCanvas\models\diffusion_models\ace_music_v1_flash_int8_convrot.safetensors`（6,916,029,163 B，sha256 `488199cc…a7fa71f`，Comfy-Org INT8 单文件），本地 `_build/ace-music/` 也保留一份用于核对。

## 5. 实施顺序

### 阶段0 · 模型与参考勘察

- 读 `ace_music_v1_flash_int8_convrot.safetensors` header：组件 key 分组、dtype/量化、tokenizer、时长/采样元数据、许可字段。
- 确认纯音乐最少链路：能否不生成 ABC；必须生成哪些 plan/music token；LM→DiT→decoder 的上下文长度、token/秒、窗口和停止条件。
- 梳理官方 Python 实现、ComfyUI 新节点和 C++ 后端可参考的算法；确认 tela 公共层可复用的部分与必须新写的层（Qwen3.5 循环、gated delta 等）。
- 确认 kevin 8 GB 的权重下载/构建/参考对齐环境，输出阶段1的明确接口与风险。
- 退出条件：形成可实现的引擎最小范围、组件清单、参考对拍方法和 8 GB 验证路径。

### 阶段1 · tela 引擎 ACE 家族

- 单文件恢复 LM、prompt/lyrics 两个 Qwen3.5 0.8B 文本塔、DiT、音频解码器权重和两组 tokenizer，接入 tela INT8-ConvRot/分块装载公共层。
- LM：Qwen3.5 2B 循环（8 prelude + 8 recurrent ×2 + 8 coda）、GDN/full-attn 缓存、plan/music 采样、阶段词表屏蔽；纯音乐不生成 ABC。
- DiT：24 层双向/GDN 反序 + refiner 18–23 层；≤768 帧 full-context，更长用官方窗口化；解码器补 2D 转置卷积 + ISTFT + 分块；8 GB 顺序/分阶段驻留。
- 新 CLI 纯音乐参数（风格、1–600 秒、种子）与 audio-only 输出；先做 1 秒 MVP 的 tokenizer/LM 贪心/DiT 固定 token+噪声/解码器逐级 golden，再做 30 秒与 600 秒窗口化。
- 保留现有 YuE2、H3、Qwen/Krea/MOSS 等家族不回归。

### 阶段2 · TelaCanvas 后端

- 新 audio preset（ACE 纯音乐）、capabilities、模型下载（checkpoint 落点、6.92 GB 大小与许可）。
- `kind=audio` 支持无歌词的纯音乐请求；sidecar/ffmpeg mp3 输出；任务取消/恢复/进度。
- 选预设按音乐模式自动选择 ACE/YuE2；随机种子写入节点并复用。
- 相关 Go/engine/sidecar 测试与产物核验。

### 阶段3 · 前端

- 音乐卡增加「带唱 / 纯音乐」切换；创建菜单加纯音乐入口，默认 ACE 纯音乐。
- 纯音乐隐藏歌词字段，保留风格、时长（1–600）、种子；AI 写歌改为只写风格并可即时保存。
- 保持当前即时保存、紧凑高度、取消/恢复/错误展示；不破坏 YuE2 带唱卡片。
- 状态机与节点 metadata 扩展（模式字段、种子回写）；构建验证。

### 阶段4 · 构建、验证、文档与部署

- 引擎/Go/sidecar 测试；真实纯音乐回归；与参考工作流同种子对拍；8 GB 实测。
- 更新 docs 30/33/57 关联、README/FEATURES/CHANGELOG/0.0.8 updates、许可与安装说明。
- Web/网关构建，kevin 部署，用户界面冒烟；制作发行准备项。

## 6. 风险

- **引擎量级**：ACE 是完整的三模型家族，工作量明显大于 YuE2 的接入；MOSS 已有 Qwen3.5 混合注意力/GDN 的基础，但循环 LM 布局、DiT refiner、卷积音频解码器和分阶段驻留仍需新实现；阶段0必须先核实可复用实现与层边界。
- **8 GB 显存**：需要 staged/分阶段驻留，若 tela 公共层无法只驻留一个 worker，需要额外运行时设计。
- **参考与许可**：固定 ComfyUI 0.49.0 (`d54bc8c`)、ACE v0.4.1 和 Comfy-Org 权重；ComfyUI GPL 只读参考；ACE 代码 Apache-2.0 / 权重社区许可；不承诺跨引擎同 seed 逐位一致。
- **权重许可与体积**：6.92 GB 下载、社区许可展示、不能与 MIT 主项目混为一谈；kevin 上还没有这份权重。
- **参考口径分裂**：ComfyUI 工作流是 full-context，官方默认是窗口化/midpoint 16，噪声与初始表也不同；产品已锁定 §4 的口径，长曲窗口化，短曲对拍的验收范围要逐项记录。
- **README/文档现状**：上游 tela 无 ACE，不能等待上游；后续可能带来上游合并冲突。

## 7. 当前状态

- 2026-12-25：**阶段0调研完成；阶段1 tokenizer/prompt 基线完成**。tela fork 新分支 `feature/ace-music` 提交 `583aaa6`：新增 ACE `config/tokens/prompt_format/weights` 骨架与 `ace_music_prompt` / `ace_music_tokens` CPU 测试；kevin MSVC+CUDA 环境已构建两项测试，真实 LM/DiT tokenizer 测试和 prompt 测试均通过。ACE 6.92 GB 权重已下载并核对 sha256，落在 kevin `F:\TelaCanvas\models\diffusion_models\ace_music_v1_flash_int8_convrot.safetensors`。新增提交 `473e4b3`：用真实 6.92GB 权重校验 4×24 层形状、DiT refiner 和 600 个 INT8-ConvRot 标记通过（`test_ace_music_checkpoint`）。仍缺：LM/DiT/decoder 完整权重/ConvRot 装载、引擎家族与 CLI、TelaCanvas 后端/前端；未部署。
- 2026-12-25：**阶段1文本塔完成**。把 MOSS 的 Qwen3.5 层内核算子提升为共享 `models/qwen35/`（MOSS 保留兼容 shim），新增 ACE `Qwen35TextEncoder`（prompt/lyrics 两个 0.8B 文本塔，hidden 1024、24 层、逐层 32MiB arena、BF16 嵌入、完整 hidden 输出，提交 `781bc80`）；同时在 `models/ace_music` 增加 LM plan/music 采样模块。kevin 构建通过；ACE 六项测试（prompt/tokens/checkpoint/sampling/text_encoder/qwen35_layers）与八项 MOSS Qwen3.5 回归全部通过；尚无官方数值 golden。下一步实现 LM loop 与 DiT。
- 2026-12-25：**阶段1 LM 完成（提交 `47d9ebc`）**。新增 `Qwen35Lm`（24 物理层、depth 2、orthoinj、8 个 full-attn KV cache、24 个 stateful GDN 与 conv history、2.64GB LM 权重全驻留、context 24576）与 `lm_generate`（plan 阶段最多 1024 token、plan 屏蔽音乐 token、music 只算 2 个 stop + 32768 音乐行、最多 floor(duration*25)）。kevin 通过：loop injection max_abs=0、decode vs prefill logits 最大差 0.109375（hidden 19.125，约 1 个 BF16 ULP）、plan/music stage smoke；ACE 九项测试与 MOSS 八项 Qwen3.5 回归全部通过。尚无官方数值 golden；长序列 decode 性能未基准；完整 YAML 校验、给定 bpm/keyscale 等字段、ABC、重复 token guard 未实现。下一步 DiT。
- 2026-12-25：**阶段1 DiT 完成（提交 `ee329a9`）**。新增 `Qwen35Dit`（24 层双向 Qwen3.5、GDN 反序层 1/5/9/13/17/21、refiner 18–23、条件嵌入与 flow head、1.5GB 权重驻留）和 flow 采样（15 步 ab3；≤768 帧 Comfy simple 网格、>768 帧官方 768/256/512/16 流式窗口及官方 linear 网格；支持固定噪声注入）。kevin 上 12 项 ACE 测试全部通过（含 DiT 调度、内核、真实权重 smoke 与 769 帧窗口 smoke）。尚无外部数值 golden；未做 15 步 768 帧/600 秒基准与峰值 VRAM 测量；长曲自动用官方 linear 而非 Comfy simple。下一步音频解码器。
- 2026-12-25：**阶段1 音频解码器完成（提交 `864465f`）**。新增 `AudioDecoder`（`vae.*` 76 个 F32 权重，724,334,088 B；F32 2D Conv/TransposeConv、folded Snake、bottleneck/pre_split、4096/480 centered ISTFT、chunk 128/overlap 32/step 96、末块对齐、cancel/progress），输出 48k stereo interleaved 原始 PCM，归一化留给 pipeline。kevin：内核测试全过；4/32/160 帧与 ComfyUI CPU F32 golden 对拍 max_abs≤9.02e-7、rel_l2≤4.11e-6；128 帧 chunk 约 1.08s，解码器峰值占用约 3.45GB/8.19GB。备注：Comfy GPU torch.istft 相对 F64 有约 2% rel L2 误差，tela 与 CPU F32 golden 对齐；600s 全量未跑。下一步 pipeline/CLI。
- 2026-12-25：**TelaCanvas 后端 ACE 接入完成（提交 `5a7c45d`）**。新增能力清单 `ace_music` 家族与 `ace-music-v1-flash-int8` 模型、`ab3` 采样器条目；模型下载登记（6.92GB、Comfy-Org/ACE-Music-V1-Flash、sha256 已登记）；内置纯音乐预设 `ace-music-t2m`（默认 240s、1–600s、无歌词、ab3/15/CFG1）；网关与 API 的任务参数按家族区分：ACE 不要歌词、1–600 秒，YuE2 保持歌词与 1–240 秒。Go 相关包测试通过；仓库既有 4 项 ffmpeg 编码测试因本机缺 libx265 失败，与本改动无关。前端与引擎 pipeline 进行中。
- 2026-12-25：**TelaCanvas 前端 ACE 纯音乐模式完成（提交 `5fe5b75`）**。音乐卡新增「带唱 · YuE2 / 纯音乐 · ACE」切换；创作菜单新增「纯音乐」入口；纯音乐隐藏歌词、保留风格/时长 1–600/种子，AI 只写风格并即时保存；按模式自动匹配 ACE/YuE2 音频预设；种子留空时生成并回写节点；节点 metadata 增加 `musicMode`。YuE2 带唱行为保持不变。`sh tools/02-build-web-ohos.sh` 构建成功（vite 6821 modules），仓库既有 typecheck 错误无新增；未做交互 UI 冒烟与部署。
- 2026-12-25：**阶段1 pipeline/CLI 完成（提交 `ed6e5ab`）**。引擎注册 `ace_music` 家族；options 支持 base prompt、`duration` 1–600（默认 240）、固定 `ab3`/15/CFG1，拒绝 lyrics/负面/LoRA 等；pipeline 分阶段驻留：LM → 释放 → prompt/lyrics 文本塔 → 释放 → DiT → 释放 → decoder → 原始 48k stereo PCM，并应用无偏 `max(1,5*std)` 归一化；LM/DiT/decoder 支持取消轮询。CLI 复用 `tela render --prompt --duration --seed`，无需 apps/tela 改动。kevin 真实权重 E2E（25 帧/1 秒）通过：encode 约 16.6s、sample 2.8s、decode 4.5s、总计约 24s、峰值约 4.12GiB；生成 mp3 48k stereo 约 1.03s。ACE 测试套件通过。下一步最终构建、TelaCanvas sidecar/网关联动验证与发布文档。
- 2026-12-25：**真实 TelaCanvas 全链验证完成**。用新构建的网关（0.0.8 后端/前端）+ 新 `tela.dll`/`tela.exe` + 生产 sidecar，在临时目录 `E:\tela-fork-0524\ace-e2e` 启动独立网关（127.0.0.1:7421，未触碰生产服务与数据），提交 ACE 音频预设 1 秒任务并完成：任务 completed，输出 42,285 B mp3；ffprobe 显示 mp3、48 kHz、双声道、1.032 s。临时进程已清理；随后已部署，见下一条。
- 2026-12-25 21:42：**ACE 版已部署 kevin 生产目录**。备份 `E:\TelaCanvas\backup-before-ace-20261225_214241`；替换 `gateway.exe`（sha256 `30BDC866…`）、`runtime\bin\tela.dll`（`0D0F4E95…`）、`tela.exe`（`FCF19B75…`）及 `web`/`assets`（均含 ACE 预设与能力）。部署时 gateway/sidecar/tela 未运行，未启动服务。生产验证：`tela.exe --version` = `sfumato tela 0.5.26 (abi v5)`；`doctor --json` 显示 `cuda_architectures=75,86,89,120`、`kernel_image_ok=true`、RTX 4060 Laptop 8 GB。用户从面板启动冒烟。
- 2026-12-25：**ACE 许可署名收尾**。按 ACE Music v1 Flash Community License，在音乐卡、播放卡和模型下载页显示可点击的「ACE Music」→ https://acemusic.ai（提交 `7babd10`），Web 已热更新生产；tela CLI `--version`/`--help` 加署名（fork `98a342c`、`5c5dd97`），生产 `tela.exe` 已替换且未重启服务。没有 about/credits 页。用户实测生成 240 秒纯音乐并满意；600 秒未实测。README/NOTICE 等由 ace-docs 收尾。
- 2026-12-25：**ACE 发布文档与许可已同步生产**（提交 `af4cd96`）。README/NOTICE/CHANGELOG/FEATURES/INSTALL/MODELS.md/MODELS.json 与 ACE 两份许可证文件已复制到 `E:\TelaCanvas`，备份 `backup-before-ace-docs-20261225_220809`。已知缺口：无官方 LM/DiT 数值 golden、600 秒未实测、5 个 H3 INT4 权重 HF 上游 sha 漂移（registry 未改）、0.0.8 正式发行包未制作。
- 现有 YuE2 带唱已部署，保持不动。

## 8. 参考链接

- [ACE Music V1 Flash 仓库](https://github.com/ACE-Music/ACE-Music-V1-Flash)
- [ACE Music in ComfyUI 官方教程](https://docs.comfy.org/tutorials/audio/ace-music/ace-music-v1-flash)
- [ACE API 文档](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/docs/API.md)
- [ACE 安装与模型说明](https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/docs/INSTALL.md)
- [ACE 权重许可](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE)
- [tela 上游](https://github.com/sfumato-ai/tela)
- `_build/ace-music/s0-ref-report.md`（参考实现调研与阶段1验收切片）
- `_build/ace-music/stage0-model.md`（权重 header/tokenizer 勘察）
