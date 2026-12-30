# TelaCanvas

面向 **MiniMax-H3 / Qwen-Image 2.1 / MOSS-Image / Krea 2** 的本地无限画布：文生图、改图、文生视频、首尾帧、全能参考、视频编辑、视频续接、生成增强、生成时超分、超分、配音、文生带唱、文生纯音乐，全部在一块画布上连节点完成。

- Go 网关 + C++ sidecar + tela 本地推理引擎，Windows x64 / Linux x86_64
- **不需要** Node、Python、CUDA Toolkit；需要 NVIDIA 显卡与驱动
- 模型不在安装包内，由应用内「模型下载」或 Agent 代下
- 当前版本 **0.0.9**

> ⚠️ **0.0.9 起运行时升级到 CUDA 13.4（cu134）**：Windows/Linux 均要求 NVIDIA 驱动 **R580+**；不再提供 cu128 回退。升级前请先升级显卡驱动。

> ⚠️ **从 0.0.6 及更早版本升级：必须先改目录名，再解压覆盖**
>
> 旧包解压后目录是 `TeleCanvas/`，0.0.7 起改为 `TelaCanvas/`。请先关闭 `TelaCanvasPanel.exe`/网关，把原安装目录 **`TeleCanvas` 改名为 `TelaCanvas`**，再把 `TelaCanvas-0.0.9-win64.zip` **解压覆盖（合并）到该目录**。直接解压会在旁边生成一个新的 `TelaCanvas/`，原来的 `models/`、`data/`、`logs/` 仍留在旧目录，不会自动迁移。自定义安装目录可保持原名，解压后合并到原目录即可。
> 已经是 0.0.8 的安装：直接下载 `TelaCanvas-0.0.9-win64.zip` 覆盖程序文件即可，`models/`、`data/`、`logs/` 保留（需驱动 R580+）。
> 带迁移修复的 0.0.7 及之后的包在启动时会自动把 `data/settings/settings.json` 和 `data/panel.json` 中旧的 `TeleCanvas` 绝对路径改到 `TelaCanvas`（仅当旧目录已不存在、新目录存在时）；但仍请按上面先改目录名再解压，避免生成第二个文件夹。
>

> ⚠️ **Windows 请用 `TelaCanvasPanel.exe` 启动，不要再用旧版 bat/脚本。**
>
> Panel 的模型空闲释放默认是 `0`（模型常驻、不自动卸载）。旧版 bat/脚本没有显式设置 `--tela-free-after 0`，空闲 **60 秒**就会释放模型显存，导致下一次生成重新加载模型、等待变慢；命令行启动请务必显式加 `--tela-free-after 0`。

> **Linux 版**：下载 `TelaCanvas-0.0.9-linux-x86_64.tar.gz`，解压后 `export TELA_CANVAS_PASSCODE=你的口令` 再运行 `./start-gateway.sh`（默认 `lan` 模式、端口 `6008`；仅本机可 `export TELA_CANVAS_MODE=local`，改端口用 `TELA_CANVAS_PORT`）。详见下方「Linux 安装」与 INSTALL.md。
>
> **0.0.9 更新记录**：[完整更新记录](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/0.0.9-updates.md) · [简短更新摘要](https://atomgit.com/Kevin911/tela-canvas/blob/main/CHANGELOG.md) · [下载 v0.0.9](https://atomgit.com/Kevin911/tela-canvas/releases/v0.0.9)
>
> **长视频卡快速上手**：[docs/43-长视频卡快速上手.md](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/43-长视频卡快速上手.md)

## 仓库

| 用途 | 地址 |
|---|---|
| 主仓（国内推荐） | <https://atomgit.com/Kevin911/tela-canvas> |
| GitHub 镜像 | <https://github.com/fufay/tela-canvas> |
| 更新记录 | [CHANGELOG.md](https://atomgit.com/Kevin911/tela-canvas/blob/main/CHANGELOG.md) · [docs/0.0.9-updates.md](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/0.0.9-updates.md) |

发布包在 **Releases** 里：Windows `TelaCanvas-0.0.9-win64.zip`、Linux `TelaCanvas-0.0.9-linux-x86_64.tar.gz`。源码将在后续开放（包括 tela fork 的 Qwen / MOSS / Krea 2 / TAEH3 / YuE2 / ACE Music / Kandinsky SR 改动）；当前仓库先放发行包、安装说明与许可。

## 0.0.9 主要更新

- **内置 Pi Harness**：画布内 Pi 面板与 Canvas MCP（画布/节点/连线/分组/生成流程/预设/提示词/资产/宿主动作）；支持自定义 OpenAI-compatible 模型与图片输入、思考强度、Canvas 受控 skill、`@` 引用画布节点、生成/删除审批与停止。Pi standalone 1.12.0 随包；仅支持 API Key，OAuth 与部分 Pi 内置命令暂不可用。详见 [docs/63](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/63-内置Pi-Harness接入方案.md) 与 [docs/0.0.9-updates.md](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/0.0.9-updates.md)。
- **Kandinsky ImageSR 2.0 Flash 2B 图片超分**：图片超分新增「Kandinsky Flash 2B」，支持 ×2 / ×4；需要 `Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot.safetensors`（约 2.08GB）与 `kandinsky_flash_vae.safetensors`（约 168MB），不随包；4060 8GB 实测 768×512 ×4 约 18.6s、1024² ×4 约 40.7s。
- **tela 引擎升级到 0.6.3（cu134）**：合并上游 v0.6.2/v0.6.3（ABI 仍 v5），保留 Qwen-Image 2.1 / MOSS-Image / Krea 2 / YuE2 / ACE Music / Kandinsky SR；新增 H3 step-cache/显存预算、多 guide/ref ledger、多 GPU Ring 加固、LoRA `:sigma=`/`:blocks=` gating、seppia tokenizer 等；**CUDA 13.4 运行时，驱动 R580+**；Windows/Linux 0.0.9 包均已内置。详见 [docs/65](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/65-tela-0.6.3升级与seppia-tokenizer.md)。
- **修复与体验**：资源监控手动「释放」现在同时释放显存和宿主内存；Pi 写回提示词后卡片输入框同步；`@` 引用支持全量节点、缩略图/摘要、键盘导航与唯一短 ID；Skill 包拖入限制/错误提示；Pi 生成不再自动重复提交；节点右键不再误开提示词面板。
- **验证**：Windows（RTX 4060 8GB）CUDA 13.4.3 构建、旧 sidecar 协议、TelaCanvas 0.0.9 网关 E2E；Linux（RTX 5090，Ubuntu 22.04）构建、Qwen-Image/YuE2/ACE 烟测与 0.0.9 全链 E2E；完整记录见 [docs/0.0.9-updates.md](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/0.0.9-updates.md)。

## 0.0.8 主要更新

- **Linux x86_64 版首发**：新增 `TelaCanvas-0.0.8-linux-x86_64.tar.gz`；tela fork 0.6.1 自编（ABI v5、CUDA 12.8、`sm_75/86/89/120`），含 `libtela.so`/`tela`、Linux sidecar、Go 网关与 Web/资源层；`runtime/lib` 随包 CUDA 12 与 libstdc++/libgcc_s；启动脚本 `start-gateway.sh` 按 Panel 参数口径（默认 lan:6008，`TELA_CANVAS_PASSCODE` 必填）。
- **反向代理/DDNS 兼容**：修复 Cookie 会话在反向代理（AutoDL/花生壳/frp 等）下 Host 不带端口导致的 `403 CSRF_ORIGIN` 误判；Windows 直连/局域网不变。
- **YuE2 文生带唱 BGM**：tela fork 新增全新实现的 `yue2` 家族；TelaCanvas 新增音频预设、模型下载、`kind=audio` 任务与 sidecar mp3；画布新增独立「音乐」卡片（风格、歌词、1–240 秒、种子），不改现有音频/TTS 卡片。中英歌词、48 kHz 立体声 mp3；模型不随包（CC-BY-NC-4.0，约 3.96 GB）。
- **ACE Music V1 Flash 文生纯音乐**：tela fork 新增 `ace_music` 家族（循环 Qwen3.5 LM + prompt/lyrics 文本塔 + 双向 DiT + 频谱解码器）；1–600 秒、固定 `ab3`/15 步/CFG 1、无歌词，48 kHz 立体声；音乐卡增加「带唱 · YuE2」/「纯音乐 · ACE」切换与创建菜单「纯音乐」入口，纯音乐隐藏歌词、AI 只写风格。模型 `ace_music_v1_flash_int8_convrot.safetensors`（约 6.92 GB，ACE Music v1 Flash Community License，非开源）不随包。纯音乐同样纳入 0.0.8（用户确认不升 0.0.9）。
- **tela 引擎热升级到 0.6.1（2026-12-26，kevin 线上；版本号仍 0.0.8）**：合并上游 0.6.0/0.6.1（ABI 仍 v5），保留 Qwen-Image 2.1 / MOSS-Image / Krea 2 / YuE2 / ACE Music；带来统一内存账本、H3/RelayVSR 流式解码、H3 无损续接、多线程 tokenizer、UTF-8 路径、INT8 metadata 与 C ABI 并发修复。Windows/Linux 0.0.8 包已包含该版本；详见 `docs/0.0.8-updates.md`。
- **MOSS-Image LoRA 任意 rank**：不再写死 rank=64，按每层 LoRA A/B 实际 shape 读取（支持逐层不同 rank、部分层 LoRA），LoRA arena 按实际字节动态分配；读取 `adapter_config` 的 alpha 并按 `strength*alpha/rank` 应用。官方 rank64 与截断 rank16 测试通过；Qwen-Image 2.1 / Krea 2 / H3 走公共 LoRA stack，无固定 rank。
- **验证**：YuE2 AR greedy 64 token 与 ComfyUI 0.49.0 一致，VAE raw 输出 RMS/peak 对齐，5 秒英文/中文与 240 秒请求均出 mp3；ACE 引擎测试套件 16 项通过，decoder 对 ComfyUI CPU F32 golden 4/32/160 帧 `max_abs ≤ 9.02e-7`，临时网关+sidecar 1 秒任务产出 42,285 B mp3（48 kHz 双声道 1.032 s）；sidecar/网关 E2E 通过。完整记录见 `docs/0.0.8-updates.md`；ACE 用户 240 秒冒烟通过，600 秒长曲与 YuE2 界面视觉验收待后续验证。

## 0.0.7 主要更新

- **H3 渐进流 · INT8**：新增 Cobijada H3 Hybrid 精炼 INT8 底模登记与「H3渐进流·INT8」Ref2VA 预设（15 步 er_sde、V2 渐进 Sigma、默认 8 秒/720p/16:9）；同时补充 Singularity V2/V3 等模型白名单。渐进流预设默认全尺寸质量/速度仍在验证，当前按 experimental 提供。
- **真遮罩局部重绘**：局部遮罩编辑支持真遮罩（原始底图 + 黑白 mask + denoise）；Krea 2 / H3-Image / Qwen-Image 2.1 / MOSS-Image 图片路径已接，遮罩外保持底图；预设自动改为「局部重绘（底模）」。
- **多卡空闲调度与监控**：自动扫描 NVIDIA 卡与 CUDA 占用，空闲卡各起一个 sidecar worker，单任务单卡、多卡并发；顶部设备组件与设置→设备页显示总卡数、空闲数、逐卡状态；外部占用卡跳过，超分/拼接暂不纳入多卡池。
- **Panel 成为 Windows 唯一启动/重启入口**：去掉 bat/cmd；`data/panel.json` 保存启动参数；Panel 新增无界面 `--service start|stop|restart|apply-update-and-restart|status`，更新重启由 Panel 停服、替换 `.new`、按 JSON 参数启动；更新时有任务运行中会拒绝重启。**Panel 自身暂不进入 0.0.7 增量更新清单，首次升级请使用完整包**。
- **模型常驻与缓存**：Panel 模型空闲释放默认 0（不自动释放）；sidecar 按模型配置缓存，Krea 2/Qwen 换参数不再重载，Qwen 文本编码器 host 权重复用；移植 tela 上游 PR #507/#506，降低宿主内存误判与参考视频峰值内存。
- **体验与性能**：内置 H3 视频预设默认开启 Spark（topk=0.2 稀疏注意力，速度换细节，可复制预设关闭）；画布生图默认 1k；预设 LoRA 上限 2→5；模型下载按类别分组、搜索、按预设筛选。
- **修复**：H3-Image 切换底模阶段提示、真遮罩交互/提示词误导、MOSS 真遮罩横向条纹、Krea 2 1536×864 真遮罩 OOM、LoRA 上限/默认清晰度/模型缓存等；详见 `docs/0.0.7-updates.md`。

## 0.0.6 主要更新

- **Krea 2 Image 原生支持**：tela fork 新增 `krea2` 家族（INT8 ConvRot + host 块缓存 / 8GB 流式），内置 Krea 2 Turbo 文生图、参考图生成（1–3 张 + Style Reference LoRA）与 Raw 52 步文生图 3 个预设；支持半分辨率采样预览、Raw CFG 3.5 负向分支。8GB 实测 992² / 8 步 T2I 22.5s、参考图生成 43.0s；权重适用 Krea 2 Community License（非 Apache-2.0，请先阅读许可）。
- **MOSS-Image Spectrum 预测加速**：MOSS 新增 `er_sde` 采样器、`--spectrum`（manual / adaptive 隐状态预测）与 `--skip-layer`，支持官方小 VAE `flux2-vae_small`；内置「文生图（Spectrum 加速）」与「图片编辑（Edit LoRA + Spectrum 加速）」预设。RTX 4060 8GB 实测 T2I 预设采样 46.18s（1.88×）、总耗时 73.68s，Edit 采样 154.83s（1.85×）。
- **tela 引擎升级到 0.5.26**：Qwen-Image 2.1 / MOSS-Image / Krea 2 同一构建，ABI v5、CUDA 12.8、`sm_75`/`sm_86`/`sm_89`/`sm_120`；合入上游 H3 端到端加速（4090 Spark ON −23.6%、3090 −18.0%）、RelayVSR 长视频 O(1) 内存、H3 spectral 振铃与 NVMe spill 修复。修复 Windows 构建只含 `sm_89` 导致 RTX 30 系 `no kernel image` 的问题，错误信息不再暴露构建机路径。
- **H3 CFG > 1 负面提示词**：普通图片 / 视频卡和长视频卡新增折叠的「负面提示词（可选）」输入框并透传给 tela；未填写时给出中文提示。内置 H3 预设 CFG 均为 1 不受影响；Qwen-Image / MOSS / Krea 2 也可填写。
- **多阶段进度带**：sidecar 接入 `tela_get_progress_pass`，生成时二采等多段任务按进度带映射整单进度，不再卡在第一段末尾。
- **生成时二采**：视频卡片新增「关闭 / 二采（预设）/ 2×（RefVSR）」开关；预设可用 `secondPass` 指定 split / refine 配方；长视频卡、续接、Viggle、DWD 等不兼容场景自动禁用并提示。
- **界面与体验**：卡片完成后显示生成总耗时；`data/assets` 新产出按日期分目录（旧平铺文件继续可读）；界面版本号显示 0.0.6。
- **验证**：用户已完成 TelaCanvas 界面冒烟：Qwen-Image 2.1 / MOSS-Image / Krea 2 image 系列与 H3 视频生成通过（2026-12-21）。

## 0.0.5 主要更新

- **MOSS-Image 原生 T2I / Edit LoRA**：tela fork 新增 `mossimage` 家族与 Qwen3.5-9B 文本编码器，内置 MOSS 文生图和图片编辑两个预设；8GB 实测 1024² / 25 步 T2I 93.4s、512² / 8 步 Edit 26.8s。
- **tela fork 升级到 0.5.25**：Qwen-Image 2.1 与 MOSS-Image 同编，ABI v5、CUDA 12.8；合入 0.5.24 / 0.5.25 上游的 RelayVSR、SeedVR2、Ideogram4、H3、Qwen3-VL 热路径修复及 H3 Spark+Spectral 修复；Windows 运行库补齐 AV DLL 与 `codec_gazer` 支持。
- **H3 预设性能参数真正接通**：`spark` / `stepCache` / `spectral` / `refTokens` 现在会透传给 tela，修复 spark 选项前端有、后端未透传的问题；新增 CodecOPSD 参考剪枝预设。
- **预设自定义 LoRA**：不再只允许已登记 adapter 白名单；可填写自定义 LoRA 文件名、模式和强度，由引擎在运行时校验并显示错误（每个预设最多 5 个 LoRA）。
- **采样预览与修复**：Qwen-Image 2.1 / MOSS-Image 增加低分辨率采样预览；修复 MOSS VAE latent BN 灰雾、Edit 参考编码 BN、任务后显存释放、图片节点「再次运行」自引用等问题。

## 0.0.4 主要更新

- **长视频专用卡片**：新增长视频卡（最长 60s），按预设类型支持 T2V/T2VA、FL2VA、Ref2VA（含用户 clone）；默认「整段提示词」粘贴、自动按 ` || ` 拆窗，H3 用法统一为生成三段式；窗口参数在预设未提供时自动填 `124/22/warmup:4:5/local`，卡片直接显示窗口数；可一键复制用法给 agent。26s / 480p / INT4 / 3 张参考 / 6 窗已在 RTX 4060 Laptop 8GB 实测：总耗时 1045s，连续性非常好、几乎看不出接缝，切镜和运镜可用；480p 画质偏低。
- **Windows 管理面板**：新增 `TelaCanvasPanel.exe`（窗口 + 托盘），可启停/重启网关、查看日志、设置端口/口令/兜底底模；兜底底模可以留空，网关首单按任务预设懒加载模型，不再强制 `--tela-checkpoint`。
- **画布交互**：卡片拖动/缩放时显示对齐参考线（只显示，不吸附）；参考内容缩略图支持拖动排序，Prompt 参考标签顺序与任务参考顺序同步；拖动参考图不再把图片复制到画布。
- **运行时**：随包 tela fork 升级到 **0.5.23**（ABI v5，CUDA 12.8，`sm_75`/`sm_86`/`sm_89`/`sm_120`）；MP4 输出统一 BT.709 颜色标签；Qwen-Image 2.1 与 H3 回归通过，并合入 tela 0.5.23 上游修复。
- **启动与日志修复**：`--tela-checkpoint` 改为可选，无默认模型也能启动；网关日志文件打不开时回退到 stderr，避免自定义启动脚本重定向冲突。
- 长视频卡操作见 **[长视频卡快速上手](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/43-长视频卡快速上手.md)**。

## 0.0.3 主要更新

- **Qwen-Image 2.1 原生接入（tela fork）**：新增 `qwen-image` 家族与 4 个预设（文生图 8/9 步、图片编辑 8/9 步）；支持 INT8 Turbo、LoRA（`:fold`）、单图参考编辑、1K/2K；8GB 显卡可跑，4K 产品路径为 2K 生成 + RelayVSR 放大。
- **H3 视频 TAEH3 多帧采样预览**：升级 tela fork v0.5.22，生成中每步最多 8 帧轮播；缺 TAEH3 模型或旧 DLL 时自动回退单帧 PCA。
- **运行时**：随包 tela 为 fork v0.5.22（ABI v5，CUDA 12.8），同时含 Qwen-Image 2.1 与 TAEH3 预览支持；本包 CUDA 内核含 sm_75 / sm_86 / sm_89 / sm_120。
- **修复**：H3 首尾帧带参考图时 TAEH3 预览显存不足回退单帧、Ideogram 大图改图卡 16%、切换模型触发 sidecar 重启、0.0.2 同版本更新误报、Qwen LoRA `img_mlp.gate_up` 漏接、视频卡片完成态无缩略图、以及随 tela 0.5.22 合入的上游修复。

## 0.0.2 主要更新

- **视频续接**：视频节点工具/右键「续接」，填写续接秒数和提示词；自动取源视频尾部合法锚点，生成后把新段拼回原片，输出完整视频。
- **生成增强**：设置 → 偏好设置新增「加强画质（SLG）」「加强提示词跟随（Guidance）」两个全局开关，默认关闭；打开后在 TelaCanvasPanel 里点「重启服务」手动重启网关和 sidecar 才生效（不会自动重启）。
- **生成时超分**：视频卡片设置新增「生成时超分」关闭 / 2×（3D）；按预设自动拆两段采样；长视频窗口、Viggle 重绘、带 DWD 适配器的预设自动禁用；需要先下载 Latent Upscaler 3D 模型。
- **Ideogram 4.6**：新增文生图 / 多图改图预设（模型需另下，许可为非商业）。
- **分层更新**：程序层 / 资源层分开更新，支持应用内检查、下载、应用更新与回滚。
- **运行时**：随包 tela 升级到 0.5.21，支持低内存启动参数 `--tela-ram-budget` / `--tela-spill-dir`。

## 安装（推荐：让 Agent 帮你装）

把下面这段直接丢给你的 Agent（DeepSeek Harness / Claude Code / Codex / WorkBuddy 等），把 `<安装目录>` 换成你想要的位置（例如 `D:\Apps\TelaCanvas`）：

```text
请帮我安装 TelaCanvas 0.0.9：
1. 主仓 https://atomgit.com/Kevin911/tela-canvas ，到 Releases 下载 TelaCanvas-0.0.9-win64.zip；
    AtomGit 下载不了时用 GitHub 镜像 https://github.com/fufay/tela-canvas 。
2. 解压到 <安装目录>（解压后目录名应为 TelaCanvas，里面有 TelaCanvas.exe、TelaCanvasPanel.exe、runtime、sidecar、web、assets、models）。
3. 检查 runtime/bin 里是否有 tela.exe、tela.dll、cudart64_13.dll、cublas64_13.dll、cublasLt64_13.dll、ffmpeg.exe、ffprobe.exe；确认 runtime/pi/pi.exe 存在。
4. 不要自动启动服务；安装完成后告诉我：安装路径、包内 SHA256SUMS 是否校验通过、缺失了哪些文件。
```

手动安装（Windows）：下载 zip → 解压到任意目录（目录名建议 `TelaCanvas`）→ 双击 `TelaCanvasPanel.exe`（首次设置访问口令，“本机”模式）→ 点「启动服务」→ 浏览器打开 <http://127.0.0.1:7416>。

### Linux 安装

1. 下载 `TelaCanvas-0.0.9-linux-x86_64.tar.gz` 并解压，进入 `TelaCanvas/`；
2. `export TELA_CANVAS_PASSCODE='至少6位口令'`；默认 `lan` 模式监听 `0.0.0.0:6008`，仅本机可 `export TELA_CANVAS_MODE=local`，改端口用 `export TELA_CANVAS_PORT=xxxx`；
3. 运行 `./start-gateway.sh`（后台：`setsid nohup ./start-gateway.sh > logs/start.out 2>&1 < /dev/null &`），浏览器打开 `http://<主机IP>:6008`（本机 `http://127.0.0.1:6008`）；防火墙放行对应端口；
4. Linux 无 Panel，其余参数用 `TELA_CANVAS_CHECKPOINT`、`TELA_CANVAS_MODEL_FREE_AFTER`、`TELA_CANVAS_EXTRA_ARGS` 传入（字段含义与 Panel 一致）；重启用 `./restart-service.sh`。

详细步骤、端口、口令、杀软误报等见 **[INSTALL.md](INSTALL.md)**（仓库里在 `docs/INSTALL.md`，安装包内也有）。

## 用法：本机 / 局域网

服务默认只允许监听回环地址；要给别人访问，必须显式加 `--allow-remote`，并且**必须**启用口令鉴权。

### 方式 A：仅本机（最安全，默认推荐）

打开 `TelaCanvasPanel.exe`，模式选「本机」、填访问口令，点「启动服务」。等价于：

```text
TelaCanvas.exe --addr 127.0.0.1:7416 --auth passcode --tela-free-after 0
```

网关启动参数只保存在 `data/panel.json`；无面板/高级用户也可以直接运行上面的命令，但必须显式带 `--tela-free-after 0`；不要再用旧版 bat/cmd 脚本启动。

浏览器打开 <http://127.0.0.1:7416>。只有本机能访问，不会被局域网扫到。

### 方式 B：局域网共享（家里/公司多台设备用）

在 `TelaCanvasPanel.exe` 里模式选「局域网」、填访问口令，点「启动服务」。等价于：

```text
TelaCanvas.exe --addr 0.0.0.0:7416 --allow-remote --auth passcode --tela-free-after 0
```

其他设备访问 `http://<本机IPv4>:7416`（`ipconfig` 查，例如 `192.168.1.23`）。

首次需要在**管理员** PowerShell 里放行防火墙：

```powershell
netsh advfirewall firewall add rule name="TelaCanvas 7416" dir=in action=allow protocol=TCP localport=7416
```

注意：

- 口令至少 6 位，`TELA_CANVAS_PASSCODE` 环境变量优先于命令行（口令不会出现在进程列表里）；
- 不要把 7416 端口映射到公网；要在公网用，请自己在前面加反向代理 + HTTPS；
- 不确定用哪种就选方式 A。

### 参数速查

| 参数 / 环境变量 | 作用 |
|---|---|
| `--addr 127.0.0.1:7416` | 监听地址；回环 = 仅本机 |
| `--addr 0.0.0.0:7416` + `--allow-remote` | 监听所有网卡（局域网） |
| `--auth passcode` / `TELA_CANVAS_AUTH` | 口令鉴权（局域网必须开） |
| `TELA_CANVAS_PASSCODE` / `--passcode` | 访问口令（建议用环境变量） |
| `--data-dir <目录>` | 数据目录（预设/设置/资产/音色库），默认程序目录下 `data/` |
| `--tela-models <目录>` | 模型目录，默认程序目录下 `models/`（也可在设置里改） |
| `--ffmpeg <路径>` | 指定 ffmpeg，默认自动找 `runtime/bin/ffmpeg.exe` |
| `--web-dir <目录>` | 用外部前端目录（默认内嵌 UI） |
| `--log-level debug` | 日志级别 |

改端口：把上面命令里的 `7416` 换成你要的端口，同时改防火墙规则和书签。

## 特色

- **tela 本地推理**：MiniMax-H3、Qwen-Image 2.1、MOSS-Image、Krea 2、YuE2、ACE Music、Kandinsky SR 跑在本机 NVIDIA 显卡（BSL 1.1 引擎随包），不依赖云端；
- **Pi Harness（0.0.9）**：画布内的 Pi Agent 面板，可读画布、查询预设/提示词、创建/连线/运行卡片并走画布内确认；模型与 API Key 由用户配置；
- **Sidecar 常驻 + 显存串行**：常驻 C++ sidecar 只加载一次模型，渲染/取消/释放显存由网关调度，超分与生成共用一把 GPU 闸门，8G 卡也不会被多任务抢爆；
- **采样预览**：H3 视频用 TAEH3 做多帧采样预览（0.5.22，每步最多 8 帧）；缺 TAEH3 模型时回退单帧 PCA；
- **预设系统**：底模 + 量化 + VAE + 采样参数 = 预设；内置 / 随包（官方 · 前缀）/ 我的三层，缺件可应用内下载，预设可复制、改参数、挂 LoRA；
- **一块画布**：图片/视频/音频/音乐/文本自由连线，参考即上游；裁剪、切图、超分、抽帧、配音都在节点工具里；
- **模型可搬**：模型目录可指向外置 SSD，程序和模型分离；下载器支持断点续传与进度恢复；
- **设备可见**：顶部小组件实时显示显存/内存/温度，一键释放显存。

详细功能（每个卡片怎么用、参数与限制）见根目录 **[FEATURES.md](FEATURES.md)**；应用内点书本图标也能看同一份说明。

## 功能

> 0.0.9 新增：内置 Pi Harness、Kandinsky ImageSR Flash 2B 图片超分、tela 0.6.3（cu134）；见 [docs/0.0.9-updates.md](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/0.0.9-updates.md)、[docs/63](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/63-内置Pi-Harness接入方案.md)、[docs/65](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/65-tela-0.6.3升级与seppia-tokenizer.md)。

画布节点：图片 / 视频 / 音频 / 音乐 / 文本 / 组，任意拖线组合。核心能力：

- **文生图 / 改图**：H3-Image、Qwen-Image 2.1（INT8 Turbo，4 个内置预设，单图参考编辑）、MOSS-Image、Krea 2（Turbo 8 步文生图 / 1–3 张参考图生成；Raw 52 步文生图）与 Ideogram 4.6；H3 参考图最多 9 张
- **文生视频 / 首尾帧 / 全能参考（Ref2VA）**：图片、视频、音频都可以当参考；支持 6 段参考音频
- **长视频专用卡**：最长 60s；默认整段提示词自动拆窗、H3 三段式用法、窗口时间轴/参考作用域/多帧预览；窗口参数和窗口数自动显示，支持参考图拖动排序；详见 [长视频卡快速上手](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/43-长视频卡快速上手.md)
- **视频编辑（Viggle Remake）**：文字换环境、换主体，未提到的元素自动保留
- **视频续接**：视频节点工具/右键「续接」，只填续接秒数和原文提示词；自动取尾部锚点、裁掉重复帧后拼回原片
- **生成增强**：设置 → 偏好设置里的「加强画质」「加强提示词跟随」全局开关（默认关，改完手动重启网关和 sidecar）
- **生成时超分**：视频卡片设置「生成时超分」关闭 / 2×（3D Latent Upscaler）；长视频窗口、Viggle 重绘、DWD 预设自动禁用
- **Ideogram 4.6**：文生图 / 多图改图（模型需另下，许可为非商业）
- **图片超分**：RelayVSR ×2/×4、SeedVR2 3B/7B Sharp、Kandinsky ImageSR Flash 2B ×2/×4（0.0.9 新增），弹窗直接出结果
- **视频超分**：视频节点工具/右键菜单，保留原音轨
- **抽帧**：视频节点工具菜单取首帧/当前帧/尾帧
- **音色 + 配音**：「音色」页用文字描述生成音色（MiniMax Speech 2.8），画布音频卡片写台词合成，带情绪/语速/力度/语气词
- **YuE2 文生带唱**：画布新增独立的「音乐」卡片，只填风格、歌词、1–240 秒时长和可选种子；中英歌词，输出 mp3；固定官方采样默认，不做翻唱/参考音频（纯音乐由 ACE 条目单独提供）。模型需在应用内下载（`yue2_3b_int8_convrot.safetensors`，约 3.96GB，CC-BY-NC-4.0 非商用）
- **ACE Music 文生纯音乐**：音乐卡切到「纯音乐 · ACE」（或创建菜单「纯音乐」），只填风格、1–600 秒时长和可选种子；无歌词，输出 mp3；固定 `ab3`/15 步/CFG 1，不做带唱/翻唱/参考音频/ABC。模型需在应用内下载（`ace_music_v1_flash_int8_convrot.safetensors`，约 6.92GB，ACE Music v1 Flash Community License 非开源）；模型不随包。
- **Pi Harness（0.0.9）**：画布内 Pi 面板；自定义 OpenAI-compatible 模型/API Key、图片输入、思考强度、Canvas MCP 工具、Canvas 受控 skill、`@` 引用画布节点与生成/删除审批
- **设备监控**：顶部小组件显示显存/内存/温度，一键释放；手动「释放」会同时关闭空闲 sidecar 并归还宿主内存
- **Windows 管理面板**：独立 `TelaCanvasPanel.exe`，启停/重启网关、查看日志、设置端口/口令/兜底底模，窗口可收起托盘；不替代 `.bat`
- **模型管理**：应用内下载（预设缺件 + 独立超分组件）、自定义模型目录（可放外置 SSD）

每项功能的用法、参数与限制见 **[FEATURES.md](FEATURES.md)**（安装包里同样带一份）。

## 模型

安装包**不含模型权重**（几十 GB）。两种方式：

1. 应用内「设置 → 模型下载」：按预设缺件和独立组件逐个下载（支持断点、进度恢复）；
2. 把 `MODELS.md` 甩给 Agent，让它按清单代下，或自己从网盘/夸克拷贝（模型来源与分享方式由作者在发布平台说明，本仓库不提供模型分发）。

生成时超分需要先下载独立组件 **Latent Upscaler 3D**（`minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors`，约 0.69GB，在「设置 → 模型下载」里）。Qwen-Image 2.1 预设需要 `qwen_image_2.1_turbo_int8_convrot.safetensors`（约 7.26GB）、`qwen3vl_8b_int8_convrot.safetensors`（约 9.35GB）和 `texture_fix_vae_for_qwen_image_2.1_bf16.safetensors`（约 0.68GB）；它们都已登记在模型下载页。MOSS-Image 预设需要 `moss_image_sft_int8_convrot.safetensors`（约 5.4GB）、`qwen3.5_9b_int8_convrot.safetensors`（约 7.3GB）和 `moss_image_edit_lora_rank_64_bf16.safetensors`（约 0.3GB），VAE 复用 `flux2-vae.safetensors`。Krea 2 预设需要 `krea2_turbo_int8_convrot.safetensors`（约 13.5GB）、`qwen3vl_4b_int8_convrot.safetensors`（约 4.9GB）、`qwen_image_vae.safetensors`（约 0.25GB）和参考图生成用的 `krea2_style_reference.safetensors`（约 0.46GB），Raw 文生图预设另需 `krea2_raw_int8_convrot.safetensors`（约 13.5GB）；均已登记在模型下载页。H3 TAEH3 预览模型 `taeh3_decoder_int8.safetensors`（约 9.9MB，放 `vae_approx/`）是可选的。YuE2 音乐卡片需要 `yue2_3b_int8_convrot.safetensors`（约 3.96GB，CC-BY-NC-4.0 非商用）；ACE 纯音乐需要 `ace_music_v1_flash_int8_convrot.safetensors`（6,916,029,163 B，放 `diffusion_models/`，ACE Music v1 Flash Community License，非开源）。0.0.9 图片超分新增 Kandinsky Flash 2B：需要 `Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot.safetensors`（约 2.08GB）与 `kandinsky_flash_vae.safetensors`（约 168MB，FLUX VAE），均在模型下载页。Ideogram 4.6、Qwen-Image 2.1、MOSS-Image、Krea 2、YuE2、ACE Music、Kandinsky ImageSR 权重有各自的模型许可，下载与使用前请留意。

模型目录可改：设置 → 偏好设置 → 模型目录，保存后网关与 sidecar 自动重启。

## 许可与来源（重要）

本软件由多部分组成，许可各自独立：

| 组成 | 来源 | 许可 |
|---|---|---|
| TelaCanvas 自有代码（Go 网关、C++ sidecar、前端胶水） | 本项目 | **MIT**（见 `LICENSE`） |
| **tela 推理引擎**（`runtime/bin/tela.exe`、`tela.dll`，当前 0.0.9 包为 fork 0.6.3（Windows/Linux）；含 Qwen-Image 2.1、MOSS-Image、Krea 2、TAEH3 预览、YuE2、ACE Music、Kandinsky SR） | [Sfumato AI](https://sfumato.ai) 的 tela（含本项目的 fork 改动；ACE Music 家族代码基于 [ACE-Music 官方仓库](https://github.com/ACE-Music/ACE-Music-V1-Flash)，Apache-2.0） | **BSL 1.1**（见 `licenses/tela-LICENSE.txt`）；ACE 代码许可见 `licenses/ace-music-code-LICENSE-APACHE-2.0.txt` |
| **FFmpeg / ffprobe**（`runtime/bin`） | Windows：gyan.dev 2024-01-04 full_build；Linux：johnvansickle 7.0.2 amd64-static | **GPL v3**（`licenses/ffmpeg-GPL.txt`；源码要约见 `licenses/ffmpeg-SOURCE-OFFER.txt`） |
| **Pi standalone 1.12.0**（`runtime/pi`） | [earendil-works/pi](https://github.com/earendil-works/pi) 1.12.0 | **MIT**（`licenses/pi-LICENSE-MIT.txt`） |
| CUDA 运行库（Windows `cudart64_13.dll`、`cublas64_13.dll`、`cublasLt64_13.dll`；Linux `libcudart.so.13`、`libcublasLt.so.13`） | NVIDIA CUDA 13.4 发行包 | NVIDIA CUDA EULA（`licenses/NVIDIA-CUDA-EULA.txt`） |
| 无限画布前端 | fork 自 [basketikun/infinite-canvas](https://github.com/basketikun/infinite-canvas) | MIT（`licenses/infinite-canvas-LICENSE.txt`） |
| 随包预设（「官方 · 」前缀） | 本作者调优 | MIT |
| **模型权重**（MiniMax-H3、Qwen-Image 2.1、MOSS-Image、Krea 2、YuE2、ACE Music V1 Flash、Kandinsky ImageSR、LoRA、Ideogram 等） | 各模型仓库 | 各模型自己的许可，**不在本包内** |

tela 使用门槛（BSL 1.1 Additional Use Grant 摘要）：

- 个人使用、非商业用途：免费；
- 高校/非营利机构的非商业研究与教学：免费；
- 个人、个体经营者或公司，总财力低于 100 万美元：免费；
- 超过上述范围，或要白标托管 / 对外提供 H3 推理 API：需向 Sfumato AI 购买商业许可；
- 2030-12-07 之后该版本自动转为 Apache-2.0。

FFmpeg 是 GPL 程序，源码与编译配置见 gyan.dev（Windows）或 johnvansickle（Linux）的对应构建页；本包只分发未修改的官方二进制。

模型权重不在上述许可范围内，商用前请自行确认所用模型（MiniMax-H3、Qwen-Image 2.1、MOSS-Image、Krea 2、YuE2、ACE Music V1 Flash、LoRA、Ideogram 4.6 等）的许可。其中 Qwen-Image 2.1 权重适用 Qwen Research License，商用需另行确认授权；**Krea 2 权重适用 Krea 2 Community License**（非 Apache-2.0，含营收门槛、内容过滤、AI 披露及分发展示许可副本/Notice 条款；全文见 `licenses/krea2-community-license.txt`）。**ACE Music V1 Flash 权重适用 [ACE Music v1 Flash Community License](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE)**（非开源；全文见 `licenses/ace-music-v1-flash-community-license.txt`）：年营收首次超过 50 万美元需在 30 天内书面告知，已有使用可继续 90 天，之后继续使用需单独书面许可；以音乐生成为主要目的的对外服务无论营收多少都需单独书面许可（具体例外见许可全文）。使用其权重的产品还须在音乐创建/播放界面与项目页展示可点击的 [ACE Music](https://acemusic.ai) 链接（本项目已补齐：音乐卡/播放卡片与模型下载页，tela CLI `--version`/`--help` 也已加署名；本仓库 README 已展示；无 about/credits 页）。

## 硬件与系统

- Windows 10/11 x64 / Linux x86_64（glibc 2.35+，Ubuntu 22.04 实测）；NVIDIA 显卡（具体型号见下节「支持的显卡」），本包使用 CUDA 13.4 运行时（驱动 R580+）
- 显存：8GB 可跑 INT4/INT8 主流程与超分；12GB+ 更稳；7B Sharp 超分 8GB 也能跑；ACE 纯音乐按 LM → 文本塔 → DiT → 解码器分阶段驻留，8GB 可用（600 秒长曲未实测）
- 磁盘：程序 + 运行时约 2GB，模型按需 20–100GB
- 端口：Windows 默认 7416（可在 `TelaCanvasPanel` 的启动设置里改）；Linux 默认 6008（`TELA_CANVAS_PORT` 可改）

## 支持的显卡

> 本表跟随 tela 版本更新，当前对应 0.0.9 包内 tela fork 0.6.3（Windows/Linux，CUDA 13.4，驱动 R580+）。

`tela` 只支持 NVIDIA 显卡。本包 fork 内置 **Turing / Ampere / Ada / Blackwell** 的 CUDA 内核（`sm_75` / `sm_86` / `sm_89` / `sm_120`）。0.0.2 及之前官方预编译包只含 `sm_86` / `sm_89` / `sm_120`；`sm_75` 以前需自行编译，本包已加入。`sm_xx` 是 NVIDIA 的「计算能力」编号，同一架构的卡共用一套内核。按显卡系列对照：

| 显卡系列 | 架构 | 常见型号 | 支持 |
|---|---|---|---|
| RTX 30 系 | Ampere `sm_86` | RTX 3050 / 3060 / 3060 Ti / 3070 / 3070 Ti / 3080 / 3080 Ti / 3090 / 3090 Ti | ✅ 支持 |
| RTX 40 系 | Ada `sm_89` | RTX 4060 / 4060 Ti / 4070 / 4070 SUPER / 4070 Ti / 4070 Ti SUPER / 4080 / 4080 SUPER / 4090 / 4090 D | ✅ 支持 |
| RTX 50 系 | Blackwell `sm_120` | RTX 5060 / 5060 Ti / 5070 / 5070 Ti / 5080 / 5090 / 5090 D | ✅ 支持（可选用 NVFP4 权重） |
| 工作站 / 专业卡 | `sm_86` / `sm_89` / `sm_120` | A10、A40、RTX A4000 / A5000 / A6000、L4 / L40 / L40S、RTX 6000 Ada、RTX PRO 6000 Blackwell | ✅ 同架构可跑（未逐一验证） |
| DGX Spark | Blackwell `sm_121` | DGX Spark（GB10） | 🟡 需 ARM64 包 / 源码构建 |
| RTX 20 系、GTX 16 系 | Turing `sm_75` | RTX 2060 / 2060 SUPER / 2070 / 2070 SUPER / 2080 / 2080 SUPER / 2080 Ti、GTX 1650 / 1660 / 1660 SUPER / 1660 Ti、T4 | ✅ 本包已含 `sm_75` 内核 |
| GTX 10 系及更早 | Pascal / Maxwell `sm_60` / `sm_61` / `sm_50` | GTX 1050–1080 Ti、GTX 9 系 | ❌ 不支持 |
| 数据中心卡 | `sm_70` / `sm_80` / `sm_90` / `sm_100` | V100、A100、H100 / H200、B200 | ❌ 不支持 |

- **Qwen-Image 2.1 / MOSS-Image / Krea 2 图片家族、YuE2 / ACE Music 与 H3 使用同一套 CUDA 内核和显卡支持列表**：`sm_75` / `sm_86` / `sm_89` / `sm_120` 已编入本包，`sm_121`（DGX Spark）与 tela 上游一样需 ARM64 包 / 源码单独构建；能力清单里的 `architectures` 与 tela 支持列表一致（`sm_80` 不支持）。
- **0.0.9 起使用 CUDA 13.4 运行时**：需要 NVIDIA 驱动 R580+；CUDA 12.8/cu128 包不再提供；上述显卡架构支持列表不变。
- 笔记本版 RTX 30 / 40 / 50 系与同名桌面卡架构相同，同样支持，只是显存更小。
- 显存门槛见上一节：8GB 起步（INT4/INT8 主流程），12GB+ 更从容。
- 不确定自己的卡：Windows 上执行 `nvidia-smi` 看型号，再对照上表。

## 低显存 / 低内存（tela 启动参数，给用户 Agent 的说明）

这些是 **tela 启动参数**，由网关在启动 tela/sidecar 时传入，**不是预设参数、也不是画布/任务参数**；改完要**重启 TelaCanvas** 才生效，不支持每个任务热切。

- `--tela-vram-budget` / 环境变量 `TELA_CANVAS_TELA_VRAM_BUDGET`：显存上限（**默认 `auto`**，让 tela 按本机可用显存自己规划；需要限制时再手动设，如 `6gb`/`8gb`）。
- `--tela-free-after` / 环境变量 `TELA_CANVAS_TELA_FREE_AFTER`：空闲多久释放模型显存（默认 `0`，即不自动释放，类似 ComfyUI；需要释放时设 `30m`/`60s`）；面板的「模型空闲释放」可直接设置。**旧版脚本若不显式传 `--tela-free-after 0`，仍会在 60s 后释放；请用 Panel 启动或显式加该参数。**
- `--tela-ram-budget` / 环境变量 `TELA_CANVAS_TELA_RAM_BUDGET`：主机内存上限（留空 = auto）。
- `--tela-spill-dir` / 环境变量 `TELA_CANVAS_TELA_SPILL_DIR`：内存/显存不够时 tela 流式溢写的目录（需可写、建议 NVMe、预留足够空间；留空 = tela 默认）。
- **`--tela-ram-budget` 与 `--tela-spill-dir` 是 tela 0.5.21 才有的参数**；如果你的 `runtime\bin\tela.exe --version` 低于 0.5.21，不要设这两项（只设 vram-budget）。

给用户 Agent 的配置提示（可直接复制）：

```text
请按本机配置决定 TelaCanvas 的低显存/低内存启动参数（改完需重启 TelaCanvas 才生效）：
1. 看显卡显存（nvidia-smi）和系统内存，再看磁盘空间；不要无脑把预算设到最小。
2. 在 TelaCanvasPanel 的「附加参数」里设置（Linux 无面板时可在启动命令里设置环境变量）：
   - TELA_CANVAS_TELA_VRAM_BUDGET=auto（默认，全部档位都适用；要保守可设 6gb/8gb 等）
   - TELA_CANVAS_TELA_RAM_BUDGET=8gb（仅 tela 0.5.21+；内存紧张时设，留空=auto）
   - TELA_CANVAS_TELA_SPILL_DIR=D:\tela-spill（仅 tela 0.5.21+；必须是可写 NVMe，容量要够）
3. 预算越低，tela 越频繁从内存/磁盘流式读权重，速度会越慢；显存/内存/磁盘不够会直接报错。
4. 不要把这些写进预设或任务参数；它们只在 TelaCanvas 启动时传给 tela。
```

Windows 端启动参数统一在 Panel 的 `data/panel.json` / 启动设置里维护；Linux 端通过 `TELA_CANVAS_*` 环境变量与 `TELA_CANVAS_EXTRA_ARGS` 传入。

## 更新策略

0.0.2 起支持分层更新（程序层 / 资源层 / 模型层），0.0.9 继续支持，见 `docs/34-发布与更新架构.md`（开发文档，随源码分发）：

- 启动后自动/手动检查更新（只查 AtomGit，状态栏版本号或「版本更新」入口）；有新版本时，版本弹窗可「下载并应用更新」；
- `web/`、`assets/` 资源层热替换；程序层 / 运行时写入 `.new`，重启时替换；`models/`、`data/`、`logs/` 不动；应用失败会自动回滚；
- Release 没有 `manifest.json` 时退回整包下载；也可以直接下载完整的 `TelaCanvas-<版本>-win64.zip` 或 `TelaCanvas-<版本>-linux-x86_64.tar.gz` 覆盖程序文件（保留 `models/`、`data/`、`logs/`）。

## 开发

源码将在后续版本开放（包括 tela fork 的 Qwen / TAEH3 改动）。开发文档（架构、sidecar ABI、模型矩阵、发布流程）目前在私有工作区维护。

---

## 交流群

有关使用和意见建议等请加群讨论，群内公告里有夸克盘链接，需要的模型都已经在云盘里，可以一次性下载到本地。

![TelaCanvas QQ 群二维码](qq-group-qrcode.png)
