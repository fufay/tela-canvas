# 57 · YuE2 带唱 BGM 支持范围与决议

> 2026-12-24 评估讨论定稿。状态：**阶段1–4实现与自动化验收完成，纳入 TelaCanvas 0.0.8；用户界面视觉冒烟由用户自测**。
> 关联：`DECISIONS.md` D-027；原工作流 `毛孩子的世界/assets/vae_and_more/肥猫_音乐/YuE2-音乐创作.json`；tela fork 基线 0.5.26。
> 2026-12-25 补充：文生纯音乐已由独立的 ACE Music V1 Flash 家族提供，见 `docs/58-ACE-Music-Flash-文生纯音乐支持计划.md`；YuE2 仍只做文生带唱，本文范围不变。

## 1. 结论

在 TelaCanvas 新增「带唱歌的音乐 BGM」能力，只做一种模式：**文生带唱歌曲**（风格 + 歌词 → 自动 ABC 规划 → 语义 token → 声学采样 → 音频）。纯音乐 BGM 不在 YuE2 范围，由 ACE Music V1 Flash 单独提供（见 `docs/58`）。

- 引擎侧：tela fork 新增 `yue2` 家族，**模型家族代码全新开发**；tela 公共层（分块加载、量化内核、注意力、媒体输出、进度/取消，以及 TelaCanvas 的模型下载/预设/任务/资产框架）照常参考现有图片家族实现并补齐。
- TelaCanvas 侧：音频 preset（Kind/Workflow）、capabilities、模型下载（`diffusion_models/` 落点）、`kind=audio` 任务执行、sidecar 音频结果、本地 `generateAudio` 适配器。
- 前端：**单独做「音乐」卡片**（不写进现有音频卡片）；安排在 **YuE2 fork 完成之后**。
- 不做：纯音乐（由 ACE 单独提供）、翻唱、ABC 输入/编辑、外部参考音频、两遍去人声精修、SheetSage2、MelBandRoformer、高级参数面板。

## 2. 已确认的产品口径

| 项 | 决定 |
|---|---|
| 模式 | 只做文生带唱 BGM |
| 歌词 | 中文、英文都支持（不做语言开关；模型按歌词/风格自行判断） |
| 风格描述 | 建议英文（与官方/肥猫一致），中文也允许 |
| 时长 | BGM 4 分钟以内；UI 默认 240 秒、上限 240 秒、范围 1–240 秒。`max_duration` 是上限，模型写到结束 token 会提前停，成品 ≤4 分钟 |
| 输出格式 | mp3（建议 320kbps；肥猫工作流是 V0 VBR） |
| 采样参数 | 固定为官方默认，不开放高级项（见 §3） |
| 种子 | 用户可填；默认随机，需要复现时固定 |
| 模型 | `yue2_3b_int8_convrot.safetensors`，约 3.69GB；含 AR 文本模型、声学模型、VAE、tokenizer |
| 权重分发 | **不打包权重**；用户从官方源自行下载 |
| 许可 | CC-BY-NC-4.0（非商用）；在下载页/许可说明写明即可 |
| 界面 | 单独的音乐卡片，排在 YuE2 fork 之后 |
| 不上线的项 | 纯音乐、翻唱、ABC 输入、外部参考音频、高级参数 |

## 3. 固定采样参数（不开放）

| 阶段 | 参数 | 固定值 |
|---|---|---|
| ABC 规划（full） | `max_abc_tokens` / `temperature` / `top_p` / `top_k` | 8192 / 0.7 / 0.9 / 30 |
| | `repetition_penalty` / `penalty_window` | 1.005 / 100 |
| 语义 token（full） | `temperature` / `top_p` / `top_k` | 1.0 / 0.95 / 100 |
| | `repetition_penalty` / `penalty_window` / `cfg_scale` | 1.2 / 50 / 1.0 |
| 声学采样（KSampler） | steps / cfg / sampler / scheduler / denoise | 32 / 1.0 / `dpm_2` / `sgm_uniform` / 1.0 |
| 模式 | `mode`（ABC 与 music） | 固定 `full` |

界面只暴露：风格（音乐描述）、歌词、时长、种子。

## 4. 技术事实与依据（2026-12-24 核实）

- **tela / tela-canvas 现状**
  - tela fork 0.5.26 家族：`h3` / `seedvr2` / `relayvsr` / `ideogram4` / `qwenimage` / `mossimage` / `krea2`；没有音频生成家族。上游 tela 无 YuE2 实现（issue 搜索 0 条）。
  - TelaCanvas：`jobs.KindAudio` 已定义，但 sidecar runner 只跑 image/video；预设 Kind 只允许 image/video；本地 tela 适配器 `generateAudio` 直接报「tela 暂不支持独立音频生成」；模型下载的 `checkpoint` 类映射到 `diffusion_models/`，没有 `checkpoints/` 落点。已有画布音频节点/素材/播放、MiniMax 云端 TTS（与音乐模型无关）。
  - **8GB 不是前置门槛**：tela 分块加载，图片/视频模型和套件更大，已在 4060 8GB 上跑过。
- **YuE2 结构（读权重 header 核实）**
  - 单文件包含：`text_encoders.model.*`（AR 28 层，Qwen3 风格，hidden 2048、16 Q / 8 KV、head_dim 128、vocab 184704、context 24576）、`model.diffusion_model.*`（声学 28 层，同规模，含 `vae2llm` / `llm2vae` / `time_embedder` / `latent_pos_embed`）、`vae.*`（Oobleck 音频 VAE，fp16）、`text_encoders.yue2_tokenizer_json`（内嵌 tokenizer）。元数据：`quantization=convrot_int8`、`vae_dtype=fp16`、`license=CC-BY-NC-4.0`。
  - AR 与声学两份 28 层权重相互独立，不是共享权重。
  - 生成链：风格 + 歌词 → ABC（可选）→ AR 生成语义 token（25 token/秒，32K codec 词表）→ 声学流匹配 → 64 通道 latent @25fps → VAE 解码 48kHz 立体声（1920 样本/帧）。
  - AR 每层 KV 作为声学模型的 cross-attention 前缀，需要按 chunk 切分。
  - 官方口径：推荐 24GB GPU；4090 BF16 一首 3.6 分钟歌生成约 71s，峰值 11.18GiB、最大上下文峰值 14.08GiB。本项目的显存按 tela 分块加载处理，不单列为风险。
- **参考实现**
  - ComfyUI 官方节点 `YuE2GenerateABC` / `YuE2GenerateMusic` / `KSampler` / `VAEDecodeAudio`；模板 `audio_yue2_text2music.json` 的默认值即 §3。
  - 肥猫工作流 `YuE2-音乐创作.json` 的「文生音乐」就是同一条链（`mode=full`、`max_abc_tokens=8192`、`cfg_scale=1.0`、32 步 `dpm_2` + `sgm_uniform`）。
  - 肥猫节点的「纯音乐」是两遍流程（草稿 → MelBandRoformer 去人声 → SheetSage2 听写 → `melody` 重渲染 → 再去一次人声）；不在本范围，相关 custom_nodes 仅作参考。
  - 备注：本地 `肥猫_音乐/custom_nodes/feimao_tools/nodes_yue2.py` 比工作流 JSON 旧（没有「听写模型」输入、控件顺序不同）；如果仍用 ComfyUI 做对照，先对齐上游 main。此项不影响 tela 侧。

## 5. 实施顺序

1. **tela fork**：新增 `yue2` 家族（模型家族代码全新；公共层照常参考/实现）：
   - 单文件三部分权重装载 + 内嵌 tokenizer；
   - AR 生成：ABC 段与语义 token 段，采样/停止/上下文预算，KV cache；
   - 声学流匹配：AR 每层 KV 前缀、chunk、32 步采样；
   - 音频 VAE 解码（48k 立体声）；
   - 新 CLI/C ABI 参数与音频输出；对齐/回归测试（用 ComfyUI 同 seed 对照）。
2. **tela-canvas 后端**：presets 扩到 audio（如 `t2m`）、capabilities、modeldownload（`diffusion_models/` 落点 + 许可说明）、`kind=audio` 执行、sidecar/ffmpeg 输出 mp3、本地 `generateAudio`。
3. **前端**：单独「音乐」卡片（风格、歌词、时长、种子）；排在 1、2 之后。
4. **文档/验收**：docs 33/30、README/FEATURES/更新记录；Go/引擎/sidecar 测试；中英歌词与 ≤4 分钟实测。

## 6. 当前状态

2026-12-24：

- **阶段1（tela fork 引擎）完成**：`yue2` 家族、AR/语义/声学/dpm_2/Oobleck VAE、CLI audio-only；5s 英文、5s 中文、240s 请求均出 mp3，AR/VAE 与 ComfyUI 0.49.0 对拍。
- **阶段2（TelaCanvas 后端）完成**：audio preset（`t2m`）、capabilities、模型下载、`kind=audio` 任务、sidecar audio 协议与 ffmpeg mp3、前端 Tela `generateAudio` 适配。阶段2时的测试产物只在 `E:\tela-fork-0524`；后续按用户要求部署见阶段4。
- **阶段3（前端音乐卡片）代码完成 + Web 构建通过**：独立 `music` 卡片，不修改现有音频/TTS 卡片；面板只暴露风格、歌词、时长、种子；含取消、重试、进度、刷新恢复。新版 Web 已嵌入本地 Linux/Windows 网关构建（`6662b56` + 后续文档提交），**未制作正式发行包；已按用户要求部署 kevin 生产目录（见阶段4记录），未做界面视觉验收**。
- **阶段4 交付**：Web embed + Go 构建已完成；2026-12-24 14:40 按用户要求部署到 kevin 生产目录（备份 `backup-before-yue2-20261224_144017`，gateway、sidecar、runtime tela.dll/tela.exe、web、assets 已替换；部署时服务未运行、未启动）。最终网关临时实例 E2E：新版 UI 静态资源可访问（含「空音乐卡片」），音频预设 ready，1 秒中文歌词任务约 24 秒完成并产出 42,285 B `audio/mpeg`；测试进程/GPU 已清理。引擎测量（5s 英文、5s 中文、请求 240s）已完成；**用户已指示版本升级到 0.0.8；界面视觉冒烟由用户自行执行，尚未回报；0.0.8 版本号构建已于 2026-12-24 15:14 重新构建并部署到 kevin（备份 `backup-before-0.0.8-20261224_151428`），正式 0.0.8 发行包/发布待后续**。

## 7. 参考链接

- YuE2 官方模型卡：<https://huggingface.co/m-a-p/YuE2-3B>
- ComfyUI YuE2 教程：<https://docs.comfy.org/zh/tutorials/audio/yue2/yue2>
- ComfyUI 支持 PR：#16250（`nodes_yue2.py`、`comfy/text_encoders/yue2.py`、`comfy/ldm/yue2/model.py`）
- 肥猫节点：<https://github.com/taofuli8/feimao-tools>
- MelBandRoformer（本范围不用）：<https://github.com/kijai/ComfyUI-MelBandRoformer>
