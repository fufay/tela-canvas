# 30 · 系统需要哪些模型（下载清单）

> 这份清单是给**用户**和**代下载的 Agent**（DSH / Codex / WorkBuddy 等）看的：每个文件在哪下、多大、放到哪个目录、sha256 是多少。
> 对应 tela **0.6.3（TelaCanvas 0.0.9）**。tela 升级后可能要重下部分组件，届时以应用内「设置 → 模型」页面提示为准。
> 机器可读清单 `tools/models-manifest.json` 由 `tools/07-gen-model-list.py` 维护；§2.x、§3.3b 与 §8.3 为手工补充说明。改了注册表/预设后重跑生成器（见 §8.3）；§3 表格可能滞后，以下载页与 `MODELS.json` 为准。

三种装法，任选一种：

| 途径 | 适合 | 速度 |
|---|---|---|
| 应用内下载（设置 → 模型） | 图省事、能挂着等 | 走 hf-mirror，实测约 1.8 MB/s（20 GB ≈ 3 小时） |
| **让 Agent 帮你下**（§4） | 应用内太慢 | Agent 可走 ModelScope（实测 21 MB/s，20 GB ≈ 16 分钟）或带代理走 HF 原链 |
| **夸克网盘**（§6） | 开了会员、想一次拖完 | 会员提速；含公开渠道下不到的社区权重 |

**空间预算**：只跑文生视频最小集 **42.3 GB**；7 个内置视频预设全要 **90.6 GB**；本文列的全部文件 **281.2 GB**（按需下，别全下）。YuE2 带唱模型（0.0.8 新增）另需 **3.96 GB**（见 §2.3），ACE 纯音乐模型（0.0.8 新增）另需 **6.92 GB**（见 §2.4），Kandinsky ImageSR 图片超分（0.0.9 新增）另需约 **2.24 GB**（见 §2.5），均未计入本行预算。

---

## 1. 最小可用集：先跑通一次出片

四个文件，合计 **42.3 GB**，装完就能开「H3 FL2VA · 文生视频」：

| 放到 | 文件 | 大小 | 加速源 | 下载 |
|---|---|---:|:---:|---|
| `models/diffusion_models/` | `minimax-h3-fl2va-int4.safetensors` | 11.78 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-fl2va-int4.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-fl2va-int4.safetensors) |
| `models/text_encoders/` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` | 27.14 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) |
| `models/vae/` | `minimax_h3_video_vae_int8_convrot.safetensors` | 2.81 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_video_vae_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) |
| `models/vae/` | `minimax_h3_audio_vae_fp32.safetensors` | 0.61 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_audio_vae_fp32.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) |

> `qwen2-tokenizer` 不用下，随发行包在 `runtime/assets/` 里。

## 2. 七个内置预设各自要什么

| 预设 | 底模 | 共用组件 |
|---|---|---|
| H3 FL2VA · 首尾帧 | `minimax-h3-fl2va-int4.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors、minimax_h3_video_vae_int8_convrot.safetensors、minimax_h3_audio_vae_fp32.safetensors` |
| H3 FL2VA · 文生视频 | `minimax-h3-fl2va-int4.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors、minimax_h3_video_vae_int8_convrot.safetensors、minimax_h3_audio_vae_fp32.safetensors` |
| H3-Image · 图片参考 / 改图 | `minimax-h3-image-int4.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors、minimax_h3_video_vae_int8_convrot.safetensors、minimax_h3_audio_vae_fp32.safetensors、minimax_h3_image_vae_fp16.safetensors` |
| H3-Image · 文生图 | `minimax-h3-image-int4.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors、minimax_h3_video_vae_int8_convrot.safetensors、minimax_h3_audio_vae_fp32.safetensors、minimax_h3_image_vae_fp16.safetensors` |
| H3 Ref2VA · 全能参考 | `minimax-h3-ref2va-int4.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors、minimax_h3_video_vae_int8_convrot.safetensors、minimax_h3_audio_vae_fp32.safetensors` |
| Viggle Remake · 视频编辑 | `viggle-remake-edit-int4.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors、minimax_h3_video_vae_int8_convrot.safetensors、minimax_h3_audio_vae_fp32.safetensors` |
| Viggle Remake · 角色物品替换 | `viggle-remake-swap-int4.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors、minimax_h3_video_vae_int8_convrot.safetensors、minimax_h3_audio_vae_fp32.safetensors` |

去重后 = 9 个文件：

```
 27.14 GB  models/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors
 11.79 GB  models/diffusion_models/minimax-h3-image-int4.safetensors
 11.78 GB  models/diffusion_models/viggle-remake-edit-int4.safetensors
 11.78 GB  models/diffusion_models/viggle-remake-swap-int4.safetensors
 11.78 GB  models/diffusion_models/minimax-h3-fl2va-int4.safetensors
 11.77 GB  models/diffusion_models/minimax-h3-ref2va-int4.safetensors
  2.81 GB  models/vae/minimax_h3_video_vae_int8_convrot.safetensors
  1.17 GB  models/vae/minimax_h3_image_vae_fp16.safetensors
  0.61 GB  models/vae/minimax_h3_audio_vae_fp32.safetensors
 --------
90.6 GB    合计 9 个文件
```

## 2.1 Qwen-Image 2.1（0.0.3 新增）

Qwen-Image 2.1 的 4 个内置预设（文生图 8/9 步、图片编辑 8/9 步）都需要以下文件；在应用内「设置 → 模型下载」补件即可：

| 放到 | 文件 | 大小 | 下载 |
|---|---|---:|---|
| `models/diffusion_models/` | `qwen_image_2.1_turbo_int8_convrot.safetensors` | 7.26 GB | [HF镜像](https://hf-mirror.com/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors) |
| `models/text_encoders/` | `qwen3vl_8b_int8_convrot.safetensors` | 9.35 GB | 见 §3.2（与 Ideogram 4.6 共用） |
| `models/vae/` | `texture_fix_vae_for_qwen_image_2.1_bf16.safetensors` | 0.68 GB | [HF镜像](https://hf-mirror.com/madebyollin/texture-fix-vae-for-qwen-image-2.1/resolve/main/texture_fix_vae_for_qwen_image_2.1_bf16.safetensors) · [HF原链](https://huggingface.co/madebyollin/texture-fix-vae-for-qwen-image-2.1/resolve/main/texture_fix_vae_for_qwen_image_2.1_bf16.safetensors) |
| `models/vae/`（可选） | `qwen_image_2.1_vae_bf16.safetensors` | 0.68 GB | [HF镜像](https://hf-mirror.com/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors) |

- 4 个预设默认使用 `texture_fix_vae_for_qwen_image_2.1_bf16`；官方 VAE 也已登记为可选。
- Qwen-Image 2.1 权重适用 **Qwen Research License**，商用需另行确认授权。
- LoRA 走 `:fold`（不建议 `:branch`）。参考图编辑预设用 `<imageN>` 引用第 N 张图。

## 2.2 Krea 2（0.0.6 新增）

Krea 2 的 2 个内置预设（文生图 / 参考图生成，Turbo 8 步）需要以下文件；在应用内「设置 → 模型下载」补件即可：

| 放到 | 文件 | 大小 | 下载 |
|---|---|---:|---|
| `models/diffusion_models/` | `krea2_turbo_int8_convrot.safetensors` | 13.49 GB | [HF镜像](https://hf-mirror.com/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_int8_convrot.safetensors) |
| `models/text_encoders/` | `qwen3vl_4b_int8_convrot.safetensors` | 4.86 GB | [HF镜像](https://hf-mirror.com/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_int8_convrot.safetensors) |
| `models/vae/` | `qwen_image_vae.safetensors` | 0.25 GB | [HF镜像](https://hf-mirror.com/Comfy-Org/Krea-2/resolve/main/vae/qwen_image_vae.safetensors) |
| `models/loras/` | `krea2_style_reference.safetensors`（参考图生成预设使用） | 0.46 GB | [HF镜像](https://hf-mirror.com/Comfy-Org/Krea-2/resolve/main/loras/krea2_style_reference.safetensors) |
| `models/diffusion_models/` | `krea2_raw_int8_convrot.safetensors`（非蒸馏基模，Raw 52 步预设使用） | 13.49 GB | [HF镜像](https://hf-mirror.com/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_raw_int8_convrot.safetensors) |

- 工作流原版文本编码器是 `qwen3vl_4b_fp8_scaled`，tela 不读 FP8，请使用 `qwen3vl_4b_int8_convrot`。
- 底模/文本编码器均按 `dit=int8` / `text=int8`（INT8 ConvRot）加载；Turbo 使用 `--distilled on`，Raw 用 `--distilled off`（TelaCanvas 按文件名自动传）。Raw 预设为 52 步、CFG 3.5（空负向），官方建议最高 1024px（1MP）。
- **许可**：Krea 2 权重适用 **Krea 2 Community License**（非 Apache-2.0，有营收门槛、内容过滤、AI 披露及分发展示许可副本等条款），全文见 `licenses/krea2-community-license.txt`；下载前请先阅读。

## 2.3 YuE2 文生带唱（0.0.8 新增）

YuE2 的 `t2m` 音频预设只需要一个权重文件（内置 tokenizer、AR 语义模型、声学模型与 VAE 都在同一个 safetensors 里）；在应用内「设置 → 模型下载」或按下面的来源下载：

| 放到 | 文件 | 大小 | 下载 / 许可 |
|---|---|---:|---|
| `models/diffusion_models/` | `yue2_3b_int8_convrot.safetensors` | 3.96 GB（3,960,938,800 B） | 应用内模型下载，或 [HF镜像](https://hf-mirror.com/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors)；**CC-BY-NC-4.0，非商用** |

- sha256：`96fe199377309001ed8cd26a944baeee8cc31a20ba7c36d1d3c0a7e1f4149db6`。
- 画布新建独立的「音乐」卡片，填风格、歌词、1–240 秒时长和可选种子；中英歌词都能唱，输出 mp3（48 kHz 立体声）。固定官方采样默认，不开放高级参数，也不支持纯音乐（由 §2.4 的 ACE 提供）/翻唱/ABC/参考音频；细节见 [docs/57-YuE2-带唱BGM支持决议.md](57-YuE2-带唱BGM支持决议.md)。
- 模型不随安装包分发；`CC-BY-NC-4.0` 仅用于非商用，下载/使用前请确认自己的场景。

## 2.4 ACE Music 文生纯音乐（0.0.8 新增）

ACE Music 的 `t2m` 音频预设只需要一个权重文件（LM、prompt/lyrics 两个文本塔、DiT、音频解码器与 tokenizer 都在同一个 safetensors 里）；在应用内「设置 → 模型下载」或按下面的来源下载：

| 放到 | 文件 | 大小 | 下载 / 许可 |
|---|---|---:|---|
| `models/diffusion_models/` | `ace_music_v1_flash_int8_convrot.safetensors` | 6.92 GB（6,916,029,163 B） | 应用内模型下载，或 [ModelScope](https://modelscope.cn/models/Comfy-Org/ACE-Music-V1-Flash/resolve/master/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors)；**ACE Music v1 Flash Community License** |

- sha256：`488199ccb20e60b094a89b4f0a1e3a1d490a474e82eafe81ccb7c8baaa7fa71f`。
- 音乐卡切到「纯音乐 · ACE」（或创建菜单「纯音乐」），填风格、1–600 秒时长（默认 240）和可选种子；无歌词，输出 mp3（48 kHz 立体声）。固定 `ab3`、15 步、CFG 1，不开放高级参数；不做带唱/翻唱/参考音频/ABC。600 秒是官方 10 分钟上限。细节见 [docs/58-ACE-Music-Flash-文生纯音乐支持计划.md](58-ACE-Music-Flash-文生纯音乐支持计划.md)。
- 8GB 显卡：官方要求 staged（同一时间只驻留一个 worker）；tela 按 LM → prompt/lyrics 文本塔 → DiT → 解码器分阶段驻留，1 秒全链测试峰值约 4.12 GiB（RTX 4060 Laptop 8GB）；用户 240 秒生成冒烟通过，600 秒长曲尚未实测。
- **许可**：引擎代码来自 ACE Music 官方仓库（Apache-2.0），权重适用 **ACE Music v1 Flash Community License**（非开源；年营收首次超过 50 万美元需在 30 天内书面告知，已有使用可继续 90 天，之后继续使用需单独书面许可；以音乐生成为主要目的的对外服务无论营收多少都需单独书面许可，具体例外见许可全文）。全文见 `licenses/ace-music-v1-flash-community-license.txt`，代码许可见 `licenses/ace-music-code-LICENSE-APACHE-2.0.txt`；下载/使用前请完整阅读。
- **署名**：许可要求产品在音乐创建/播放界面展示可点击的「ACE Music」→ <https://acemusic.ai>，并在 README/项目页展示；本项目已补齐音乐卡/播放卡片与模型下载页的署名，tela CLI `--version`/`--help` 也已加署名（无 about/credits 页）。
- 模型不随安装包分发；下载/使用前请确认自己的场景符合上述社区许可。

## 2.5 Kandinsky ImageSR 2.0 Flash 2B 图片超分（0.0.9 新增）

图片超分弹窗新增「Kandinsky Flash 2B」放大器，支持 ×2 / ×4；只需以下两个文件（也可在应用内「设置 → 模型下载」补件）：

| 放到 | 文件 | 大小 | 下载 |
|---|---|---:|---|
| `models/diffusion_models/` | `Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot.safetensors` | 2.08 GB（2,077,009,336 B） | [HF镜像](https://hf-mirror.com/kandinskylab/Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot/resolve/main/Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot.safetensors) · [HF原链](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot/resolve/main/Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot.safetensors) |
| `models/vae/` | `kandinsky_flash_vae.safetensors` | 167.7 MB（167,666,902 B，FLUX VAE / BF16） | [HF镜像](https://hf-mirror.com/kandinskylab/Kandinsky-ImageSR-2.0-Flash/resolve/main/vae/diffusion_pytorch_model.safetensors) · [HF原链](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-Flash/resolve/main/vae/diffusion_pytorch_model.safetensors) |

- sha256：主模型 `8f40eb1821cf3391f54a688fa955c701d06cd577b27ac5b191636b6bd85f38d9`；VAE `f5b59a26851551b67ae1fe58d32e70486e1e812def4696a4bea97f16604d40a3`。
- 需要 0.0.9 包内带 Kandinsky SR 家族的 tela fork 运行时；只支持图片超分 ×2 / ×4，视频超分仍只有 RelayVSR / SeedVR2。模型不随包。

### 可选：H3 TAEH3 实时预览模型

| 放到 | 文件 | 大小 | 下载 |
|---|---|---:|---|
| `models/vae_approx/` | `taeh3_decoder_int8.safetensors` | 9.9 MB | [HF镜像](https://hf-mirror.com/sfumato-ai/TAEH3/resolve/main/taeh3_decoder_int8.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/TAEH3/resolve/main/taeh3_decoder_int8.safetensors) |

装了它，H3 视频生成时每步最多显示 8 帧多帧预览；不装则自动回退单帧 PCA，不影响出图/出视频。

---

## 3. 下载清单（应用内下载页登记，按类别；另有 YuE2 / ACE 见 §2.3 / §2.4）

`加速源` 打 ✅ 的表示 ModelScope 上有同一个文件（同仓库同路径），国内直连通常比 hf-mirror 快一个数量级；没有的只能走 hf-mirror（慢）或 HF 原链（需代理）。下载后按 §8.1 的 sha256 校验，ModelScope 和 HF 是同一份文件。

### 3.1 底模（diffusion_models/）

每换一条路线就要换底模，占用最大。合计 374.0 GB。

| 文件 | 大小 | 加速源 | 下载 |
|---|---:|:---:|---|
| `minimax_h3_image_pruned_int8_convrot.safetensors` | 20.98 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3-Image/resolve/master/diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3-Image/resolve/main/diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors) |
| `viggle_remake_swap_pruned_int8_convrot.safetensors` | 20.97 GB | ✅ | [加速](https://modelscope.cn/models/Viggle/Viggle-Remake/resolve/master/int8/viggle_remake_swap_pruned_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Viggle/Viggle-Remake/resolve/main/int8/viggle_remake_swap_pruned_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Viggle/Viggle-Remake/resolve/main/int8/viggle_remake_swap_pruned_int8_convrot.safetensors) |
| `viggle_remake_edit_pruned_int8_convrot.safetensors` | 20.97 GB | ✅ | [加速](https://modelscope.cn/models/Viggle/Viggle-Remake/resolve/master/int8/viggle_remake_edit_pruned_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Viggle/Viggle-Remake/resolve/main/int8/viggle_remake_edit_pruned_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Viggle/Viggle-Remake/resolve/main/int8/viggle_remake_edit_pruned_int8_convrot.safetensors) |
| `minimax_h3_fl2va_pruned_int8_convrot.safetensors` | 20.97 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) |
| `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | 20.97 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) |
| `minimax_h3_fl2va_int8_convrot.safetensors` | 34.04 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors) |
| `minimax_h3_fl2va_bf16.safetensors` | 66.28 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_fl2va_bf16.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_bf16.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_bf16.safetensors) |
| `minimax_h3_ref2va_int8_convrot.safetensors` | 34.04 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors) |
| `minimax_h3_ref2va_bf16.safetensors` | 66.28 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/diffusion_models/minimax_h3_ref2va_bf16.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_bf16.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_bf16.safetensors) |
| `ideogram_4.6_int8_convrot.safetensors`（Ideogram 4.6 必配：`qwen3vl_8b_int8_convrot.safetensors` + `flux2-vae.safetensors`；HF 官方仓库需接受许可，ModelScope 可直接下） | 9.59 GB | ✅ | [加速](https://modelscope.cn/models/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/master/diffusion_models/ideogram_4.6_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors) · [HF原链](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors) |
| `minimax-h3-image-int4.safetensors` | 11.79 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-image-int4.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-image-int4.safetensors) |
| `viggle-remake-swap-int4.safetensors` | 11.78 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/Viggle-Remake-INT4/resolve/main/dit/viggle-remake-swap-int4.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/Viggle-Remake-INT4/resolve/main/dit/viggle-remake-swap-int4.safetensors) |
| `viggle-remake-edit-int4.safetensors` | 11.78 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/Viggle-Remake-INT4/resolve/main/dit/viggle-remake-edit-int4.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/Viggle-Remake-INT4/resolve/main/dit/viggle-remake-edit-int4.safetensors) |
| `minimax-h3-fl2va-int4.safetensors` | 11.78 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-fl2va-int4.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-fl2va-int4.safetensors) |
| `minimax-h3-ref2va-int4.safetensors` | 11.77 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-ref2va-int4.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-ref2va-int4.safetensors) |

> 未剪枝 H3（tela 0.5.21 起直读，白名单已登记 4 个：FL2VA/Ref2VA × int8_convrot / bf16；**不新增预设**）：配套文本编码器 / VAE / tokenizer 与 pruned 相同；int8 文件配 `dit=int8`、bf16 文件配 `dit=bf16`；ControlNet 与 AdaLN 类 LoRA 仍需 pruned 权重或先 `tela quantize`。

### 3.2 文本编码器（text_encoders/）

所有预设共用；27 GB 那个是默认。合计 93.3 GB。

| 文件 | 大小 | 加速源 | 下载 |
|---|---:|:---:|---|
| `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` | 27.14 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) |
| `qwen3vl_32b_minimax_h3_ultra_uncensored_heretic_int8_convrot.safetensors` | 26.36 GB | — | [HF镜像](https://hf-mirror.com/OTMFLY/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot/resolve/main/qwen3vl_32b_minimax_h3_ultra_uncensored_heretic_int8_convrot.safetensors) · [HF原链](https://huggingface.co/OTMFLY/Qwen3-VL-32B-Ultra-Heretic-MiniMax-H3-ComfyUI-INT8-ConvRot/resolve/main/qwen3vl_32b_minimax_h3_ultra_uncensored_heretic_int8_convrot.safetensors) |
| `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | 15.69 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) |
| `qwen3vl_32b_minimax_h3_int4.safetensors` | 14.73 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int4.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/MiniMax-H3-INT4/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int4.safetensors) |
| `qwen3vl_8b_int8_convrot.safetensors` | 9.35 GB | ✅ | [加速](https://modelscope.cn/models/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/master/text_encoders/qwen3vl_8b_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) · [HF原链](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) |

> `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` 应用内下载页没登记（只有 RTX 50 系会自动选它），要用手动按上表链接下。

### 3.3 VAE（vae/）

视频 VAE + 音频 VAE 必装；Image VAE 只有出图用。合计 16.4 GB。

| 文件 | 大小 | 加速源 | 下载 |
|---|---:|:---:|---|
| `minimax_h3_video_vae_fp16.safetensors` | 5.21 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_video_vae_fp16.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_fp16.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_fp16.safetensors) |
| `relayvsr_x2_lightx2v_int8_convrot.safetensors` | 5.16 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/RelayVSR/resolve/master/diffusion_models/relayvsr_x2_lightx2v_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/RelayVSR/resolve/main/diffusion_models/relayvsr_x2_lightx2v_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/RelayVSR/resolve/main/diffusion_models/relayvsr_x2_lightx2v_int8_convrot.safetensors) |
| `minimax_h3_video_vae_int8_convrot.safetensors` | 2.81 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_video_vae_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) |
| `ostris_h3_image_vae_fp16.safetensors` | 1.17 GB | ✅ | [加速](https://modelscope.cn/models/ostris/ostris_h3_image_vae/resolve/master/ostris_h3_image_vae_fp16.safetensors) · [HF镜像](https://hf-mirror.com/ostris/ostris_h3_image_vae/resolve/main/ostris_h3_image_vae_fp16.safetensors) · [HF原链](https://huggingface.co/ostris/ostris_h3_image_vae/resolve/main/ostris_h3_image_vae_fp16.safetensors) |
| `minimax_h3_image_vae_fp16.safetensors` | 1.17 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3-Image/resolve/master/vae/minimax_h3_image_vae_fp16.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3-Image/resolve/main/vae/minimax_h3_image_vae_fp16.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/vae/minimax_h3_image_vae_fp16.safetensors) |
| `flux2-vae.safetensors` | 0.34 GB | ✅ | [加速](https://modelscope.cn/models/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/master/vae/flux2-vae.safetensors) · [HF镜像](https://hf-mirror.com/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/vae/flux2-vae.safetensors) · [HF原链](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/vae/flux2-vae.safetensors) |
| `minimax_h3_audio_vae_fp32.safetensors` | 0.61 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_audio_vae_fp32.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) |

### 3.3b 超分模型（图片/视频放大器）

超分已接入：图片节点「放大」、视频节点工具菜单「视频超分」。以下按需下载（每档放大器都要主模型 + 对应 VAE）：

| 文件 | 目录 | 大小 | 下载 |
|---|---|---:|---|
| `relayvsr_x2_lightx2v_int8_convrot.safetensors` | `diffusion_models/` | 5.16 GB | [ModelScope](https://modelscope.cn/models/Comfy-Org/RelayVSR/resolve/master/diffusion_models/relayvsr_x2_lightx2v_int8_convrot.safetensors) |
| `relayvsr_x4_int8_convrot.safetensors` | `diffusion_models/` | 5.16 GB | [ModelScope](https://modelscope.cn/models/Comfy-Org/RelayVSR/resolve/master/diffusion_models/relayvsr_x4_int8_convrot.safetensors) |
| `relayvsr_flash_vae_x2_fp32.safetensors` | `vae/` | 0.13 GB | [ModelScope](https://modelscope.cn/models/Comfy-Org/RelayVSR/resolve/master/vae/relayvsr_flash_vae_x2_fp32.safetensors) |
| `relayvsr_flash_vae_x4_fp32.safetensors` | `vae/` | 0.13 GB | [ModelScope](https://modelscope.cn/models/Comfy-Org/RelayVSR/resolve/master/vae/relayvsr_flash_vae_x4_fp32.safetensors) |
| `seedvr2_3b_int8_convrot.safetensors` | `diffusion_models/` | 3.46 GB | [ModelScope](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/diffusion_models/seedvr2_3b_int8_convrot.safetensors) |
| `seedvr2_7b_sharp_int8_convrot.safetensors` | `diffusion_models/` | 8.33 GB | [ModelScope](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/diffusion_models/seedvr2_7b_sharp_int8_convrot.safetensors) |
| `seedvr2_ema_vae_fp16.safetensors` | `vae/` | 0.50 GB | [ModelScope](https://modelscope.cn/models/Comfy-Org/SeedVR2/resolve/master/vae/seedvr2_ema_vae_fp16.safetensors) |
| `Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot.safetensors` | `diffusion_models/` | 2.08 GB | 应用内下载，或见 §2.5 |
| `kandinsky_flash_vae.safetensors` | `vae/` | 0.17 GB | 应用内下载，或见 §2.5 |

> RelayVSR 走 ×2/×4 两套主模型 + 对应 Flash VAE；SeedVR2 3B/7B 共用 EMA VAE。8G 显卡实测：RelayVSR ×2 4s、SeedVR2 3B 11s、7B 15.5s。

### 3.4 LoRA / 加速适配器（loras/）

全部可选；只装你要用的那几个。合计 17.4 GB。

| 文件 | 大小 | 加速源 | 下载 |
|---|---:|:---:|---|
| `anyflow2_h3_ref2va_33b_4step_bf16.safetensors` | 2.78 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_ref2va_33b_4step_bf16.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_ref2va_33b_4step_bf16.safetensors) |
| `anyflow2_h3_t2va_33b_4step_bf16.safetensors` | 2.78 GB | — | [HF镜像](https://hf-mirror.com/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_t2va_33b_4step_bf16.safetensors) · [HF原链](https://huggingface.co/sfumato-ai/AnyFlow2-H3-safetensors/resolve/main/anyflow2_h3_t2va_33b_4step_bf16.safetensors) |
| `pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors` | 2.19 GB | ✅ | [加速](https://modelscope.cn/models/Lakonik/pi-H3/resolve/master/pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Lakonik/pi-H3/resolve/main/pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors) |
| `pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors` | 2.19 GB | ✅ | [加速](https://modelscope.cn/models/Lakonik/pi-H3/resolve/master/pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors) · [HF镜像](https://hf-mirror.com/Lakonik/pi-H3/resolve/main/pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors) · [HF原链](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors) |
| `dmad_minimax_h3_8step_full_critic_comfyui.safetensors` | 1.96 GB | — | [HF镜像](https://hf-mirror.com/ZhengmingYu/DMAD/resolve/main/minimax_h3/dmad_minimax_h3_8step_full_critic_comfyui.safetensors) · [HF原链](https://huggingface.co/ZhengmingYu/DMAD/resolve/main/minimax_h3/dmad_minimax_h3_8step_full_critic_comfyui.safetensors) |
| `minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors` | 1.96 GB | ✅ | [加速](https://modelscope.cn/models/lightx2v/Minimax-h3-Turbo/resolve/master/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors) · [HF镜像](https://hf-mirror.com/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors) · [HF原链](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors) |
| `pika_h3_flex_ref2va_v1_bf16.safetensors` | 1.96 GB | ✅ | [加速](https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/loras/pika_h3_flex_ref2va_v1_bf16.safetensors) · [HF镜像](https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/loras/pika_h3_flex_ref2va_v1_bf16.safetensors) · [HF原链](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/loras/pika_h3_flex_ref2va_v1_bf16.safetensors) |
| `pi_h3_1_5_4step_adapter/diffusion_pytorch_model.safetensors` | 0.50 GB | ✅ | [加速](https://modelscope.cn/models/Lakonik/pi-H3/resolve/master/pi_h3_1_5_4step_adapter/diffusion_pytorch_model.safetensors) · [HF镜像](https://hf-mirror.com/Lakonik/pi-H3/resolve/main/pi_h3_1_5_4step_adapter/diffusion_pytorch_model.safetensors) · [HF原链](https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_1_5_4step_adapter/diffusion_pytorch_model.safetensors) |
| `MysticXXX_MMH3-V5.safetensors` | 0.30 GB | — | [HF镜像](https://hf-mirror.com/yufusoft/MysticXXX_MMH3-V5/resolve/main/MysticXXX_MMH3-V5.safetensors) · [HF原链](https://huggingface.co/yufusoft/MysticXXX_MMH3-V5/resolve/main/MysticXXX_MMH3-V5.safetensors) |
| `minimax_h3_flf2v_lora_v1.safetensors` | 0.16 GB | ✅ | [加速](https://modelscope.cn/models/pablodawson/MiniMax-H3-360-Orbit-LoRA/resolve/master/minimax_h3_flf2v_lora_v1.safetensors) · [HF镜像](https://hf-mirror.com/pablodawson/MiniMax-H3-360-Orbit-LoRA/resolve/main/minimax_h3_flf2v_lora_v1.safetensors) · [HF原链](https://huggingface.co/pablodawson/MiniMax-H3-360-Orbit-LoRA/resolve/main/minimax_h3_flf2v_lora_v1.safetensors) |
| `h3_character_swap_pro4500_1000.safetensors` | 0.16 GB | — | [HF镜像](https://hf-mirror.com/RunningHubAI/rh-h3-character-swap-pro4500-lora/resolve/main/h3_character_swap_pro4500_1000.safetensors) · [HF原链](https://huggingface.co/RunningHubAI/rh-h3-character-swap-pro4500-lora/resolve/main/h3_character_swap_pro4500_1000.safetensors) |
| `H3_Combat_V2.safetensors` | 0.16 GB | — | [HF镜像](https://hf-mirror.com/JOKER141/MiniMax-H3-Combat-Base-V2/resolve/main/H3_Combat_V2.safetensors) · [HF原链](https://huggingface.co/JOKER141/MiniMax-H3-Combat-Base-V2/resolve/main/H3_Combat_V2.safetensors) |
| `Motion_Repair_V2.safetensors` | 0.16 GB | — | [HF镜像](https://hf-mirror.com/JOKER141/MiniMax-H3-General-Motion-Continuity-Repair/resolve/main/Motion_Repair_V2.safetensors) · [HF原链](https://huggingface.co/JOKER141/MiniMax-H3-General-Motion-Continuity-Repair/resolve/main/Motion_Repair_V2.safetensors) |
| `camera_motion_h3_lora_v1_3000_pruned.safetensors` | 0.16 GB | — | [HF镜像](https://hf-mirror.com/RunningHubAI/rh-camera-motion-h3-lora-v1-3000-pruned-lora/resolve/main/camera_motion_h3_lora_v1_3000_pruned.safetensors) · [HF原链](https://huggingface.co/RunningHubAI/rh-camera-motion-h3-lora-v1-3000-pruned-lora/resolve/main/camera_motion_h3_lora_v1_3000_pruned.safetensors) |
| `H3_speed_slider_1.1.safetensors` | 0.01 GB | — | [HF镜像](https://hf-mirror.com/RunningHubAI/rh-h3-speed-slider-1.1-lora/resolve/main/H3_speed_slider_1.1.safetensors) · [HF原链](https://huggingface.co/RunningHubAI/rh-h3-speed-slider-1.1-lora/resolve/main/H3_speed_slider_1.1.safetensors) |
| `MMH3-RealismSlider-V1.safetensors` | 0.00 GB | — | [HF镜像](https://hf-mirror.com/animemakerai/loras-oct2126/resolve/main/MMH3-RealismSlider-V1.safetensors) · [HF原链](https://huggingface.co/animemakerai/loras-oct2126/resolve/main/MMH3-RealismSlider-V1.safetensors) |

## 4. 让 Agent 帮你下载（复制这段给它）

把下面整段贴给你的 Agent（DSH / Codex / WorkBuddy / 其他能跑命令的都行），把 `D:\TelaCanvas` 换成你的安装目录：

```text
帮我下载 tela-canvas 需要的模型权重，装到 D:\TelaCanvas\models\ 下对应的子目录。

要下的文件（最小集，共 4 个，约 42 GB）：
- models/diffusion_models/minimax-h3-fl2va-int4.safetensors   11.78 GB
    HF镜像:     https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-fl2va-int4.safetensors
    sha256:     2ac9f51e2aa70aa4e2808fd0c8d3f8d45965a5b5bf2e2242728fb0bccee47153
- models/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors   27.14 GB
    ModelScope: https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors
    HF镜像:     https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors
    sha256:     bc2ced0fbea64757fa9acddccfc0b3f4819d1dcf1da6c124d690d368be283923
- models/vae/minimax_h3_video_vae_int8_convrot.safetensors   2.81 GB
    ModelScope: https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_video_vae_int8_convrot.safetensors
    HF镜像:     https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors
    sha256:     52a2c8c73583c86e4f41cdcce3a6ad0ea562987bc0bf3d60a0cef5f5c8e60c0e
- models/vae/minimax_h3_audio_vae_fp32.safetensors   0.61 GB
    ModelScope: https://modelscope.cn/models/Comfy-Org/MiniMax-H3/resolve/master/vae/minimax_h3_audio_vae_fp32.safetensors
    HF镜像:     https://hf-mirror.com/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors
    sha256:     8e505d95dd1561d47abd43d4238fd40d9bb1ae9e147ed0a4cba778d76ae4db48

下载规则：
1. 每个文件先试 ModelScope 链接；报错/404 再退 HF镜像。HF原链（huggingface.co）只在有代理时用。
2. 单线程下载，不要开并发——hf-mirror 对同 IP 并发会限速到 0.2 MB/s。
3. 必须可断点续传：curl -L -C - -o <文件名> <URL>；断了就重跑同一条命令，别从头下。
4. 下完逐个校验 sha256 与上面一致；不一致就删掉重下。
5. 文件名和目录一律不要改。
6. 每下完一个，报告：文件名 / 实际大小 / sha256 一致与否；全下完再给一句总结。

空间和网速都允许的话，可以再多下这几个（可选）：
- models/diffusion_models/minimax-h3-image-int4.safetensors   11.79 GB   HF镜像: https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-image-int4.safetensors
- models/vae/minimax_h3_image_vae_fp16.safetensors   1.17 GB   HF镜像: https://hf-mirror.com/Comfy-Org/MiniMax-H3-Image/resolve/main/vae/minimax_h3_image_vae_fp16.safetensors   ModelScope: https://modelscope.cn/models/Comfy-Org/MiniMax-H3-Image/resolve/master/vae/minimax_h3_image_vae_fp16.safetensors
- models/diffusion_models/minimax-h3-ref2va-int4.safetensors   11.77 GB   HF镜像: https://hf-mirror.com/sfumato-ai/MiniMax-H3-INT4/resolve/main/dit/minimax-h3-ref2va-int4.safetensors
- models/diffusion_models/viggle-remake-edit-int4.safetensors   11.78 GB   HF镜像: https://hf-mirror.com/sfumato-ai/Viggle-Remake-INT4/resolve/main/dit/viggle-remake-edit-int4.safetensors
- models/diffusion_models/viggle-remake-swap-int4.safetensors   11.78 GB   HF镜像: https://hf-mirror.com/sfumato-ai/Viggle-Remake-INT4/resolve/main/dit/viggle-remake-swap-int4.safetensors
- models/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors   7.26 GB   HF镜像: https://hf-mirror.com/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_turbo_int8_convrot.safetensors
- models/vae/texture_fix_vae_for_qwen_image_2.1_bf16.safetensors   0.68 GB   HF镜像: https://hf-mirror.com/madebyollin/texture-fix-vae-for-qwen-image-2.1/resolve/main/texture_fix_vae_for_qwen_image_2.1_bf16.safetensors
- models/vae_approx/taeh3_decoder_int8.safetensors   9.9 MB   HF镜像: https://hf-mirror.com/sfumato-ai/TAEH3/resolve/main/taeh3_decoder_int8.safetensors
```

Agent 只拿到这份 MD 也能干活；如果它能读文件，让它直接读同目录的 `MODELS.json`（机器可读，字段见 §8.2）更省事。

## 5. 公开渠道下不到的（需手动放置 / 走夸克盘）

下面这些**应用内下载页也下不到**（没有可核实的公开直链），只能靠别人给文件、或从夸克盘拿；使用引用它们的预设（如 H3渐进流·INT8、FastH3 8 步）时才需要。

| 放到 | 文件 | 大小 | 说明 |
|---|---|---:|---|
| `models/diffusion_models/` | `10Eros_Max_h3_TURBO_ref2va_beta2_int8_convrot_skip_edges.safetensors` | 22.51 GB | 社区 TURBO 底模；HF/ModelScope 均未找到同文件 |
| `models/diffusion_models/` | `fastvideo_fasth3_8step_v2_pruned_int8_convrot.safetensors` | 22.13 GB | FastVideo DMD2 8 步蒸馏 |
| `models/diffusion_models/` | `fasth3_omniref_8step_pruned_int8_convrot.safetensors` | 约 21.0 GB | tela 官方支持；未实测 |
| `models/diffusion_models/` | `DasiwaMinimaxH3_dasiwaREF2VAHybridV1_0.safetensors` | 20.97 GB | 社区 hybrid；AutoDL 实测可跑 |
| `models/diffusion_models/` | `Cobijada_H3_Hybrid精炼int8.safetensors` | 20.97 GB | H3渐进流·INT8 预设用；社区转换版，无公开来源，需手动放置 |
| `models/loras/` | `codecopsd_minimax_h3_ref2va.safetensors` | — | 只在 --ref-tokens codec 时用；UI 未接 |
| `models/loras/` | `minimax_h3_dmad_full_dareties_v4_step600_comfy_fro.safetensors` | 0.96 GB | 加速 LoRA |
| `models/loras/` | `minimax_h3_turbo_v4_step600_ema_DasiwaREF2VAHybridV1_0_curveproj1025_compat_v001.safetensors` | 0.79 GB | 加速 LoRA |
| `models/loras/` | `dolly_zoom_minimaxh3_v1.safetensors` | 0.31 GB | 运动 LoRA |
| `models/loras/` | `Crash_Zoom_MinimaxH3_v1.safetensors` | 0.31 GB | 运动 LoRA |
| `models/loras/` | `H3_Dutch_Angle_Slider_v1.safetensors` | 0.31 GB | 运动 LoRA |
| `models/loras/` | `Motion_Repair运动连续性修复.safetensors` | 0.16 GB | 与 Motion_Repair_V2 同权重，仅文件名不同 |
| `models/loras/` | `fpv_headbob_h3_50.safetensors` | 0.08 GB | 手持感 LoRA |
| `models/loras/` | `MMH3-LOCKSTAB-MORE.safetensors` | 0.07 GB | 稳定 LoRA |

## 6. 夸克网盘（会员通道）

用途：一次拖完、不折腾网络；也用来补 §5 里那些没有公开来源的社区权重。

分享目录按安装目录原样摆：

```text
tela-canvas-模型-2026-12/
├─ MODELS.md            ← 本清单（含 sha256 与放置位置）
├─ diffusion_models/    ← 底模
├─ text_encoders/       ← 文本编码器
├─ vae/                 ← 视频/音频/图片 VAE
└─ loras/               ← LoRA、加速适配器
```

- 不要打包成 zip/7z 再传：网盘里保持文件名原样，用户拖到本地就能直接用，也方便只挑需要的下。
- 若网盘对单文件大小有限制，用 `7z a -v4g` 分卷，并在分享说明里写清合并方式（`7z x` 后删掉分卷）。
- 分享说明里写清：**把 4 个目录拷到 `<安装目录>\models\` 下合并**，别整目录替换（会盖掉自己已有的）。
- 下载链接与提取码在发布时补到这里（维护者填写）：

```text
由作者在发布平台（头条 / B 站 / 抖音）的置顶评论里提供；**不写入仓库**，避免模型再分发纠纷。
```

## 7. 校验

Windows：

```bat
certutil -hashfile minimax-h3-fl2va-int4.safetensors SHA256
```

Linux / macOS：

```sh
cd <安装目录>/models/diffusion_models && sha256sum minimax-h3-fl2va-int4.safetensors
```

完整 sha256 见 §8.1，或同目录 `MODELS.json` 的 `files[].sha256`。

## 8. 附录

### 8.1 全部文件 sha256（`sha256sum -c` 格式）

存成 `models.sha256`，在安装目录下执行 `sha256sum -c models.sha256` 可一次校验已下的文件。

```
2ac9f51e2aa70aa4e2808fd0c8d3f8d45965a5b5bf2e2242728fb0bccee47153  models/diffusion_models/minimax-h3-fl2va-int4.safetensors
4dadf4aaef6200671e774066249eaa2faf06aa3184bef11f913f4230930ffa05  models/diffusion_models/minimax-h3-image-int4.safetensors
158ea7d687b3d91a71a99eb6ebbac342b11a651d8c34481331be88ecac69d7ea  models/diffusion_models/minimax-h3-ref2va-int4.safetensors
e889202c41dafb67b10d67b97f0d8541508036a6090af23425a5c2615d03c47a  models/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors
83eb140f1ff95c068f8a6886e6d3f3d0d4ab2e07bb2fe6d2ef992a51146ee622  models/diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors
9255f52b6677845ad238f20dfaafa94727053694127ab7f255c048f0f9365779  models/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors
7ad4c73e6e378b822ffd1629f27f632d3787d95f5e468e3af958f98c58df96a5  models/diffusion_models/minimax_h3_fl2va_int8_convrot.safetensors
907d4add438438ec1544f5240c3b38532ed934fe6be75677a6bbda2a6fdd6182  models/diffusion_models/minimax_h3_fl2va_bf16.safetensors
9eef934046a0671bc8a5daf87100705e1478419c574cfde70c50fbe6885f76a9  models/diffusion_models/minimax_h3_ref2va_int8_convrot.safetensors
e32c54c1a7b4f5f397f195cea267ccb18806303bb665678c4bee60953bdf3026  models/diffusion_models/minimax_h3_ref2va_bf16.safetensors
065b12b2ccd96cf7a79a89d8bb8bd932e7fd756b24ed249c980d1a712042d5af  models/diffusion_models/ideogram_4.6_int8_convrot.safetensors
15ceee74666c223978fe9f60e0e19f78e2118adf914e9d1f96d80f09dbf466ad  models/diffusion_models/viggle-remake-edit-int4.safetensors
419b62125442d76f6e3b6a5dab946bd2edef53908288c26017f1e577bd885988  models/diffusion_models/viggle-remake-swap-int4.safetensors
ff13b0b61d1e0e702e21de6a2bbc284b9e0006a31f3cd047daec303dab6b3155  models/diffusion_models/viggle_remake_edit_pruned_int8_convrot.safetensors
7ba8cf79f8f09944f743f99b69d85300a70a4bc9493156cb1fff3a68a9716a47  models/diffusion_models/viggle_remake_swap_pruned_int8_convrot.safetensors
5b3edb09e9d6029439badf9bc9db4ba4a355ae679b0810888de82c4793c0bac8  models/loras/H3_Combat_V2.safetensors
593b074e8eb17bf9f858c3586fc12f53038dbfdd9634e146fe34a17e2661ca40  models/loras/H3_speed_slider_1.1.safetensors
96a7bed24f7aa1351c6066666495ee64046faf130f53224f4e4a44b3b49b038d  models/loras/MMH3-RealismSlider-V1.safetensors
edfa0e2858caeba7be9108883f61da8525d3c58af998c94ac7a449d9603d7574  models/loras/Motion_Repair_V2.safetensors
4168917daeb6e570a004bc6994f73d091b9f3e887f7e946bd00c0f2f7573e5f3  models/loras/MysticXXX_MMH3-V5.safetensors
edd7064a18d9d491be483fae8474800cd3d9a60ef6295c9b2d46493448251262  models/loras/anyflow2_h3_ref2va_33b_4step_bf16.safetensors
22234786c8abab54e06c4dabfc848ab0815b4b06f298be05184a053f563d5f9e  models/loras/anyflow2_h3_t2va_33b_4step_bf16.safetensors
9d7d98d7377f56efed3aa7d507f767936112d208906f49908ec9a8ae912be88b  models/loras/camera_motion_h3_lora_v1_3000_pruned.safetensors
acb2c015ca171eb175165fca962ba29e2ace8a78f6ce015017561c4b78474933  models/loras/dmad_minimax_h3_8step_full_critic_comfyui.safetensors
4b2a3f420ae804c0aa3422761ff84dbd1bf52eef6900ffab6d2e66df63cb4e79  models/loras/h3_character_swap_pro4500_1000.safetensors
08cfe946033af7d27719b964b6e0a0e50c32138daabbd6ce4137e23df6bf9980  models/loras/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors
14f13e3effaf3e729fdc0c97680344aa63f473be0c55963f963d718b3db2a4d4  models/loras/minimax_h3_flf2v_lora_v1.safetensors
486ec7a69badeafadc12876c6a45321f83dcbfb55775dd4f222e04657a3a9a5c  models/loras/pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors
5cef4a7638cca4d8f0d2c26cc33ae02c3180ff7645d30d4bbb80b077ec4e0e65  models/loras/pi_h3_1_5_4step_adapter/diffusion_pytorch_model.safetensors
107f17aa1b6e4e228f0fdfd7620090546c6b23fdc6a90d515a33dcfff7b7f3a6  models/loras/pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors
de3745ceb7d8d5c20898dd8fa3a05f1c0b00089ccd55297b2a8bab95c766b0e0  models/loras/pika_h3_flex_ref2va_v1_bf16.safetensors
55aa13b2a012ca32f09f1c898e93f66344f3b897559068d11733dabff6ac0a6b  models/text_encoders/qwen3vl_32b_minimax_h3_int4.safetensors
bc2ced0fbea64757fa9acddccfc0b3f4819d1dcf1da6c124d690d368be283923  models/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors
8bfd0f6e12abf2d2d697ecc888e5e90b0d6741d6708f05799f53afa560452e8f  models/text_encoders/qwen3vl_8b_int8_convrot.safetensors
35a88d51044231fe332301d7a62aa81e3f2cba62febeb446e2c1e3e0ef76f2c6  models/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
d84547412144b7c50a6ec77437a889b869d3ace88da77ef1775d3d2a4901c192  models/text_encoders/qwen3vl_32b_minimax_h3_ultra_uncensored_heretic_int8_convrot.safetensors
8e505d95dd1561d47abd43d4238fd40d9bb1ae9e147ed0a4cba778d76ae4db48  models/vae/minimax_h3_audio_vae_fp32.safetensors
868fe7b343cc8f3a19dbcfcafbc3d5f888802be3f89bd81b65b3621a066ce8f3  models/vae/flux2-vae.safetensors
d80e9c2e5cfc9844869961ff5a58c9a9e52182df6bfb30b26018dd7f348721af  models/vae/minimax_h3_image_vae_fp16.safetensors
7c1f131492e7eddacaac9069a61b81bdd39de5cc96561e677c5eab1cdce5e522  models/vae/minimax_h3_video_vae_fp16.safetensors
52a2c8c73583c86e4f41cdcce3a6ad0ea562987bc0bf3d60a0cef5f5c8e60c0e  models/vae/minimax_h3_video_vae_int8_convrot.safetensors
4df6e2d4f36682c1c3c61bb11fcf862467a1ac261033cd520ec9a873d73a029c  models/vae/ostris_h3_image_vae_fp16.safetensors
240e75e0c17cf2845d559b25254a230ff7458f81449d7a8c5e7e3fb8275c7b3c  models/vae/relayvsr_x2_lightx2v_int8_convrot.safetensors
```

### 8.2 机器可读清单 `MODELS.json`

和本文件一起放在发行包根目录，给 Agent 用。字段：

```text
schema       版本标识（tela-canvas.models/1）
telaVersion  对应 tela 版本
modelsRoot   模型根目录（相对安装目录，= models）
presets[]    内置预设 -> 需要的文件列表
minimal[]    最小可用集
files[]      file / dir / label / kind / sizeBytes / sha256 / urls{modelscope,huggingFace,hfMirror}
manualOnly[] 无公开来源、需手动放置的文件
```

### 8.3 这份清单怎么来的

- 文件清单、落盘目录、sha256 取自 `internal/modeldownload/registry.go`；预设需求取自 `internal/presets/builtin/*.json` 的 `base` 段。
- 精确大小取自 hf-mirror 仓库元数据（HF LFS oid），并与注册表里的 sha256 逐条比对；一致时用 HF 大小，不一致时保留 registry 的 sha256/大小并告警。
- ModelScope 可用性按各仓库文件列表逐个比对路径：43/66 条有同文件。
- 改了注册表/预设，重跑 `python3 tools/07-gen-model-list.py` 同步。
- 2026-12-25：生成器补上 ACE / YuE2 元数据并重跑 `tools/models-manifest.json`（66 个文件、29 个内置预设，含音频预设）；docs/30 的 §2.x/§3.3b 手工章节保留，生成器只重写 manifest（`--manifest-only`），避免整篇重写。
- 2026-12-25：上游漂移告警——5 个 H3 INT4 权重在 HF 上游的 sha256 已变化（`minimax-h3-fl2va-int4`、`minimax-h3-image-int4`、`minimax-h3-ref2va-int4`、`viggle-remake-swap-int4`、`viggle-remake-edit-int4`）；生成器保留 registry 的既有 sha256/大小，应用内下载仍按 registry sha 校验。此为既有问题记录，本次不改注册表/下载逻辑。
