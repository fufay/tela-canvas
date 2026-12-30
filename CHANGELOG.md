# 更新记录

> 0.0.9 详细更新记录（含实现与修复明细）：[docs/0.0.9-updates.md](docs/0.0.9-updates.md)
>
> 长视频卡快速上手：[docs/43-长视频卡快速上手.md](docs/43-长视频卡快速上手.md)

> ⚠️ **0.0.8 及更早版本升级 0.0.9**：0.0.9 起使用 CUDA 13.4 运行时，要求 NVIDIA 驱动 **R580+**，请先升级驱动。已经是 0.0.8 的直接解压 `TelaCanvas-0.0.9-win64.zip` 覆盖程序文件即可（保留 `models/`、`data/`、`logs/`）；从 0.0.6 及更早版本升级，请先把原安装目录 `TeleCanvas` 改名为 `TelaCanvas`，再解压覆盖合并。

## 0.0.9（2026-12-30）

Windows x64 / Linux x86_64。0.0.8 → 0.0.9 建议下载完整包覆盖程序文件（保留 `models/`、`data/`、`logs/`）。本版新增内置 Pi Harness、Kandinsky ImageSR 2.0 Flash 2B 图片超分，并升级到 tela 0.6.3（cu134）。

### 新功能

- **内置 Pi Harness**：画布内 Pi 面板与 Canvas MCP（画布/节点/连线/分组/生成流程/预设/提示词/资产/宿主动作）；支持自定义 OpenAI-compatible 模型与 API Key、图片输入、思考强度、Canvas 受控 skill、`@` 引用画布节点、生成/删除审批与停止。Pi standalone 1.12.0 随包；暂不支持 OAuth，部分 Pi TUI 命令/扩展/脚本 skill 不可用。详见 [docs/0.0.9-updates.md](docs/0.0.9-updates.md)。
- **Kandinsky ImageSR 2.0 Flash 2B 图片超分**：图片超分新增「Kandinsky Flash 2B」×2/×4；模型 `Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot.safetensors`（约 2.08GB）与 `kandinsky_flash_vae.safetensors`（约 168MB）不随包，需在应用内下载；4060 8GB 实测 768×512 ×4 约 18.6s、1024² ×4 约 40.7s。
- **tela 引擎升级到 0.6.3（cu134）**：合并上游 v0.6.2/v0.6.3（ABI 仍 v5），保留 Qwen-Image 2.1 / MOSS-Image / Krea 2 / YuE2 / ACE Music / Kandinsky SR；带来 H3 step-cache/显存预算、多 guide/ref ledger、多 GPU Ring 加固、LoRA `:sigma=`/`:blocks=` gating、seppia tokenizer 等；要求 NVIDIA 驱动 R580+；Windows/Linux 0.0.9 包均已内置。
- **Pi/画布体验**：卡片设置记忆、`@` 全量节点/缩略图/键盘导航/唯一短 ID、Skill 拖入限制与错误提示、节点右键菜单修正、自动生成审批与重复提交拦截。

### 修复

- 资源监控条手动「释放」现在同时释放显存和宿主内存（关闭全部空闲 sidecar 并归还 Go 堆页）；下一任务自动重启 sidecar。
- Pi 写回提示词后已打开的图片/视频/音乐/长视频卡片输入框同步；Pi 看不了画布图片（模型未声明视觉输入）问题修复。
- Pi 重复提交造成 GPU OOM、Skill 包拖入 JSON 截断/限制过严、`@` 列表显示不全、节点右键误开提示词面板等修复。

### 说明

- 完整细节、已知限制与验证记录见 [docs/0.0.9-updates.md](docs/0.0.9-updates.md)；Pi 方案见 [docs/63](docs/63-内置Pi-Harness接入方案.md)，tela 升级见 [docs/65](docs/65-tela-0.6.3升级与seppia-tokenizer.md)。
- 模型权重仍不随包；Windows/Linux 0.0.9 正式包均包含 tela 0.6.3、CUDA 13.4 运行库、Pi standalone 与 ffmpeg。

## 0.0.8（2026-12-24；Linux 版 2026-12-26）

Windows x64 / Linux x86_64。0.0.7 → 0.0.8 建议下载完整包覆盖程序文件（保留 `models/`、`data/`、`logs/`）。本版新增 YuE2 文生带唱 BGM、ACE Music 文生纯音乐与画布独立「音乐」卡片。

- **Linux x86_64 版首发**：新增 `TelaCanvas-0.0.8-linux-x86_64.tar.gz`；tela fork 0.6.1 自编（ABI v5、CUDA 12.8、`sm_75/86/89/120`），含 `libtela.so`/`tela`、Linux sidecar、Go 网关与 Web/资源层；`runtime/lib` 随包 CUDA 12 与 libstdc++/libgcc_s；启动脚本 `start-gateway.sh` 按 Panel 参数口径（默认 lan:6008，`TELA_CANVAS_PASSCODE` 必填）。
- **反向代理/DDNS 兼容**：修复 Cookie 会话在反向代理下 Host 不带公网端口导致的 `403 CSRF_ORIGIN` 误判；跨站请求仍拒绝。

### 2026-12-26 热升级：tela 0.6.1（版本号仍 0.0.8）

- 合并上游 v0.6.0/v0.6.1（ABI 仍 v5），保留 Qwen-Image 2.1 / MOSS-Image / Krea 2 / YuE2 / ACE Music；`capabilities.TelaVersion` 更新为 0.6.1。
- 统一内存账本/HostCapacity、WDDM/WSL2/NVML 加固；H3/RelayVSR 流式解码；H3 `--extend` 无损 latent；多线程 tokenizer；UTF-8 路径；INT8 scale/quant metadata 与 C ABI 并发修复。全量 CPU 132/132，GPU 烟测、旧 sidecar 协议与临时网关 E2E 通过。
- 已部署 kevin：备份 `backup-before-tela061-20261226_120255`；新 `tela.dll` `7D10CA71…`、`tela.exe` `600CFC90…`、gateway `ec4b7e1e…`、capabilities `940FC4AA…`；生产 `tela.exe --version` = `sfumato tela 0.6.1 (abi v5)`。**0.0.8 正式安装包（Windows/Linux）已包含本次升级。**

### 新功能

- **YuE2 文生带唱 BGM**：tela fork 新增全新实现的 `yue2` 家族（AR 语义/ABC + dpm_2 声学 + Oobleck VAE）；TelaCanvas 增加音频预设、模型下载、`kind=audio` 任务与 sidecar mp3 输出；画布新增独立的「音乐」卡片（风格、歌词、1–240 秒时长、可选种子），不修改现有音频/配音卡片；支持取消、失败重试和刷新后恢复任务。中英歌词均可，固定官方采样默认，输出 48 kHz 立体声 mp3。模型 `yue2_3b_int8_convrot.safetensors`（约 3.96 GB，CC-BY-NC-4.0 非商用）不随包。
- 引擎测试：5 秒英文/中文歌词、请求 240 秒均出 mp3；后端/前端测试与构建记录见 `docs/57-YuE2-带唱BGM支持决议.md`。
- **ACE Music V1 Flash 文生纯音乐**：tela fork 新增 `ace_music` 家族（24 层循环 Qwen3.5 LM、prompt/lyrics 0.8B 文本塔、24 层双向 DiT、频谱解码器 + centered ISTFT）；1–600 秒、固定 `ab3`/15 步/CFG 1、无歌词，48 kHz 立体声；TelaCanvas 增加音频预设、模型下载与任务参数；音乐卡增加「带唱 · YuE2」/「纯音乐 · ACE」切换与创建菜单「纯音乐」入口，纯音乐隐藏歌词、AI 只写风格。模型 `ace_music_v1_flash_int8_convrot.safetensors`（约 6.92 GB，ACE Music v1 Flash Community License，非开源）不随包。纯音乐同样纳入 0.0.8（用户确认不升 0.0.9）。
- ACE 引擎测试套件 16 项通过；decoder 对 ComfyUI CPU F32 golden 4/32/160 帧 `max_abs ≤ 9.02e-7`；临时网关+sidecar 1 秒任务产出 42,285 B mp3（48 kHz 双声道 1.032 s）；用户 240 秒纯音乐生成冒烟通过，600 秒未实测；完整记录见 [docs/0.0.8-updates.md](docs/0.0.8-updates.md)。

### 修复

- **MOSS-Image LoRA 任意 rank**：不再写死 rank=64，按每层 LoRA A/B 实际 shape 读取（支持逐层不同 rank、部分层 LoRA），LoRA arena 按实际字节分配；读取 `adapter_config` 的 alpha 并按 `strength*alpha/rank` 应用。官方 rank64 与截断 rank16 的 `test_mossimage_moss_dit_model` 通过，rank64/alpha64 输出等价；Qwen-Image 2.1 / Krea 2 / H3 走公共 LoRA stack，无固定 rank。

### 说明

- 完整细节见 [docs/0.0.8-updates.md](docs/0.0.8-updates.md)；0.0.7 待办总表已迁至 [docs/0.0.8-待办清单.md](docs/0.0.8-待办清单.md)。
- 2026-12-24 14:40 已将含本功能的构建部署到 kevin 生产目录（备份 `backup-before-yue2-20261224_144017`）；随后源码版本号/文档升级为 0.0.8，**0.0.8 版本号构建已于 2026-12-24 15:14 重新构建并部署到 kevin（备份 `backup-before-0.0.8-20261224_151428`）**；ACE 纯音乐已部署（详细记录见 HANDOFF.md 与 docs/58），音乐卡/播放卡片、模型下载页与 tela CLI 已加可点击的 ACE Music 署名。0.0.8 正式发行包（Windows/Linux）与公共仓库/Release 已同步发布。界面视觉验收待用户自测。
- 范围限制：YuE2 不做纯音乐（由 ACE 单独提供）、翻唱、ABC 输入/编辑、外部参考音频、两遍去人声、SheetSage2/MelBandRoformer 与高级参数；ACE 纯音乐不做带唱、翻唱、参考音频、ABC 与高级参数，600 秒为官方 10 分钟上限。

## 0.0.7（2026-12-23）

Windows x64。0.0.6 → 0.0.7 建议下载完整包覆盖程序文件（保留 `models/`、`data/`、`logs/`）。本版起 Windows 不再附带 bat/cmd，由 `TelaCanvasPanel.exe` 统一启动和重启；应用内分层更新继续支持，但 Panel 自身暂不进入 0.0.7 增量清单。

### 新功能

- **H3 渐进流 · INT8**：新增 Cobijada H3 Hybrid 精炼 INT8 底模与「H3渐进流·INT8」Ref2VA 预设（15 步 er_sde、V2 渐进 Sigma、默认 8 秒/720p/16:9）；Singularity V2/V3 等模型加入白名单。
- **真遮罩局部重绘**：局部遮罩编辑支持原始底图 + 黑白 mask + denoise；Krea 2 / H3-Image / Qwen-Image 2.1 / MOSS-Image 图片路径可用，遮罩外保持底图；预设入口改为「局部重绘（底模）」。
- **多卡空闲调度与多卡监控**：每张空闲卡一个 sidecar worker，单任务单卡、多卡并发；画布设备组件和设置→设备页统计总卡数、空闲数、逐卡状态；外部 CUDA 占用卡跳过。超分/拼接暂不纳入。
- **Panel 单一启动/更新重启**：去掉 Windows bat/cmd，`data/panel.json` 为唯一启动参数源；Panel 增加无界面 `--service` 模式，网关更新重启由 Panel 停服、替换 `*.new`、按 JSON 参数启动；任务运行中拒绝重启。
- **模型常驻/缓存**：模型空闲释放默认 0；sidecar 按模型配置缓存，Krea 2/Qwen 复用 host 权重，Qwen 编码器不再每张图重开；移植 tela PR #507/#506。
- **体验**：H3 内置视频预设默认 Spark（稀疏近似，可在复制预设后关闭）；生图默认 1k；LoRA 上限 2→5；模型下载类别分组、搜索与按预设筛选。

### 修复

- **WDDM GPU 占用误判**：0.0.7 多卡池把 Windows 桌面图形进程（显存 N/A/0）误判为外部计算进程，导致唯一显卡一直 external、任务静默排队、无进度/预览；现在只统计显存为正数的计算进程。
- **升级路径自动迁移**：带此修复的 0.0.7 启动时会把 `settings.json` / `panel.json` 里旧的 `TeleCanvas` 绝对路径迁移到 `TelaCanvas`（仅在旧目录已消失且新目录存在时），避免改名后模型目录仍指向旧路径。
- H3-Image 切换底模阶段提前提示；真遮罩交互、提示词误导（白色遮罩/蒙版）与 MOSS 横向条纹、Krea 2 1536×864 真遮罩 OOM；默认 1k、模型缓存与 sidecar 重复加载；详见 [docs/0.0.7-updates.md](docs/0.0.7-updates.md)。

### 说明

- 完整细节见 [docs/0.0.7-updates.md](docs/0.0.7-updates.md)。
- 未完成/限制：H3 渐进流默认 720p/8 秒全尺寸验证、四卡实机冒烟、Panel 自身增量自更新（0.0.7 首次需完整包）等见更新记录「未完成」。模型不随包。

## 0.0.6（2026-12-21）

Windows x64。0.0.5 → 0.0.6 可下载整包覆盖程序文件（保留 `models/`、`data/`、`logs/`）；继续支持应用内分层更新。

### 新功能

- **Krea 2 Image 原生支持**：tela fork 新增 `krea2` 家族（INT8 ConvRot + host 块缓存 / 8GB 流式），内置 Krea 2 Turbo 文生图、参考图生成（1–3 张 + Style Reference LoRA）与 Raw 52 步文生图 3 个预设；支持半分辨率采样预览与 Raw CFG 负向分支。RTX 4060 8GB 实测 992² / 8 步 T2I 22.5s、参考图生成 43.0s；权重适用 Krea 2 Community License（非 Apache-2.0）。
- **MOSS-Image Spectrum 预测加速**：MOSS 新增 `er_sde` 采样器、`--spectrum`（manual / adaptive）与 `--skip-layer`，支持官方小 VAE `flux2-vae_small`；新增「文生图（Spectrum 加速）」与「图片编辑（Edit LoRA + Spectrum 加速）」预设。4060 8GB 实测 T2I 预设采样 46.18s（1.88×）、总耗时 73.68s，Edit 采样 154.83s（1.85×）。
- **tela 引擎升级到 0.5.26**：与 Qwen-Image 2.1 / MOSS-Image / Krea 2 同一构建，ABI v5、CUDA 12.8、`sm_75` / `sm_86` / `sm_89` / `sm_120`；合入 H3 端到端加速、RelayVSR 长视频 O(1) 内存、H3 spectral 振铃与 NVMe spill 修复。
- **H3 CFG > 1 负面提示词**：普通图片 / 视频卡与长视频卡新增折叠的「负面提示词（可选）」输入框并透传给 tela；未填写时给出中文引导。Qwen-Image / MOSS / Krea 2 也可使用。
- **多阶段进度带**：sidecar 接入 `tela_get_progress_pass`，生成时二采等多段任务按进度带映射整单进度。
- **生成时二采**：视频卡片新增「关闭 / 二采（预设）/ 2×（RefVSR）」开关；预设可用 `secondPass` 指定 split / refine 配方。
- **界面与存储**：卡片完成后显示生成总耗时；`data/assets` 新产出按日期分目录，旧平铺文件继续可读；界面版本号显示 0.0.6。

### 修复

- **RTX 30 系 `no kernel image`**：Windows 引擎此前只编入 `sm_89`，现按 tela 设备列表重编为 `sm_75` / `sm_86` / `sm_89` / `sm_120`；Qwen-Image 2.1 / MOSS-Image / Krea 2 / H3 均可使用 30 系显卡（需对应驱动）。
- **错误信息不再暴露构建机路径**：CUDA 错误只显示 `src\...` 相对源码路径。
- **H3 CFG > 1 缺负面提示词的提示更明确**：报错追加中文引导，指向「负面提示词（可选）」输入框。
- **tela 0.5.26 上游修复**：H3 spectral LCM 振铃与音频窗口 / 二采边界问题、RelayVSR 长视频内存（约 112GiB→2.2GiB）、NVMe spill / 显存驻留健壮性、Windows CUDA 13.4 编译与无驱动主机查询。
- **生成时二采与界面**：修复二采开关在提交链路上被误转为 `false`、MOSS/Qwen/Krea 采样预览与显存释放等问题。

### 说明

- 用户已完成 TelaCanvas 界面冒烟：Qwen-Image 2.1 / MOSS-Image / Krea 2 image 系列、H3 视频生成通过（2026-12-21）。
- 已知限制：Krea 2 真 mask 画布链路未接、参考图为参考条件生成；MOSS Spectrum 未实现与 ComfyUI 插件等价的 ER-SDE solver-space bridge；H3 窗口化 MultiDiffusion 不支持 CFG > 1；30 系真机复测与 H3 性能 benchmark 未单独记录；`tela pull` / serve 新接口 / `--stop-preview` 未接入。
- 完整细节见 [docs/0.0.6-updates.md](docs/0.0.6-updates.md)。

## 0.0.5（2026-12-19）

Windows x64。0.0.4 → 0.0.5 可下载整包覆盖程序文件（保留 `models/`、`data/`、`logs/`）；继续支持应用内分层更新。

### 新功能

- **MOSS-Image 原生 T2I + Edit LoRA**：tela fork 新增 `mossimage` 家族、Qwen3.5-9B 文本编码器、MOSS DiT 与 Edit LoRA；内置 MOSS 文生图和图片编辑两个预设。RTX 4060 Laptop 8GB 实测：T2I 1024² / 25 步 93.4s，Edit LoRA 1024² / 30 步 293.3s。
- **预设自定义 LoRA 放开**：不再要求 adapter 命中已知白名单；预设可填写自定义 LoRA 文件名、模式和强度，由引擎运行时校验并在界面显示错误；每个预设最多 2 个 LoRA。
- **tela fork 升级到 0.5.25**：Qwen-Image 2.1 与 MOSS-Image 同一构建，ABI v5、CUDA 12.8；合入 0.5.24 / 0.5.25 上游热路径修复（RelayVSR、SeedVR2、Ideogram4、H3、Qwen3-VL）与 H3 Spark+Spectral 分块统计修复；Windows 包补齐 `codec_gazer` 所需的 AV 运行库。
- **H3 性能与 CodecOPSD**：H3 预设的 `spark` / `stepCache` / `spectral` / `refTokens` 透传 tela，新增 CodecOPSD 参考剪枝预设（需 CodecOPSD `:ref` LoRA）；新增 TaoMate-RefVSR 生成时超分（标注 12GB+）和可选 NVENC 输出。
- **Qwen / MOSS 采样预览**：采样阶段用模型 VAE 解码低分辨率画面；MOSS 同时补齐 encode / sample / step / decode 进度回调。

### 修复

- **H3 `spark` 真正生效**：修复前端有此选项、后端未透传的问题；0.0.5 gateway 已按源码重建，旧任务慢是因为运行在旧 gateway 上。
- **MOSS 画面与显存**：修复 VAE latent BN 导致的灰雾、Edit 参考图编码 BN、主图 latent 的 H/W 顺序、任务后显存不释放，以及切换底模状态不结束的问题。
- **MOSS 预设与路径**：补齐 `vae=`、`qwen35-tokenizer` 映射和同级目录解析；缺 tokenizer 时给出明确错误。
- **预设与画布**：修复切换底模时误删不兼容 LoRA、图片/视频卡片「再次运行」把自身输出当参考、CodecOPSD adapter 模式错误等问题。

### 说明

- MOSS-Image 在 8GB 卡上可跑当前预设；Edit LoRA 对不同源图/指令的泛化仍需更多验证。真 MASK、长视频 60s、TaoMate 12GB+ 实机验收仍待后续。
- 完整细节见 [docs/0.0.5-updates.md](docs/0.0.5-updates.md)。

## 0.0.4（2026-12-17）

Windows x64。0.0.3 → 0.0.4 可下载整包覆盖程序文件（保留 `models/`、`data/`、`logs/`）；继续支持应用内分层更新。

### 新功能

- **长视频专用卡片**：新增独立长视频卡（最长 60s），不新增长视频预设；按类型选择 T2V/T2VA、FL2VA、Ref2VA（含用户 clone，排除 Viggle / 源视频编辑型）；支持参考作用窗口、窗口时间轴、进度和多帧预览。
- **长视频卡快捷用法**：「用法」统一为 H3 生成三段式（`detailed_description` / `integrated_multimodal_description`、`overall_soundscape`、`non_diegetic_music: N/A`），对象/主体定义写在第一段开头；用例同步改成分窗完整写法。默认「整段提示词」粘贴并自动按 ` || ` 拆窗；标题栏可一键复制用法和当前窗口设置给 agent。
- **窗口参数默认生效**：预设没有 `window` 时自动使用 `124/22/warmup:4:5/local`，选好预设和时长后卡片直接显示窗口数（如 26s → 6 窗），并写入任务参数。
- **长视频实测**：RTX 4060 Laptop 8GB 上 26s / 480p / INT4 / 3 张参考 / 6 窗，总耗时 1045s；连续性非常好、几乎看不出接缝，切镜和运镜可用；480p 画质偏低。完整记录见 [docs/42-长视频26s-INT4-480p实测.md](docs/42-长视频26s-INT4-480p实测.md)，操作见 [长视频卡快速上手](docs/43-长视频卡快速上手.md)。
- **Windows 管理面板**：新增 `TelaCanvasPanel.exe`（窗口 + 系统托盘），支持启停/重启网关、打开网页、启动设置、实时日志与日志目录；口令用 Windows DPAPI 保存，不写明文、不放命令行；不替代任何 `.bat`。
- **画布交互**：卡片拖动/四角缩放显示对齐参考线（只显示，不吸附）；参考内容缩略图支持拖动排序，Prompt 参考标签和任务参考顺序同步；拖动参考图不再复制到画布。
- **运行时升级**：随包 tela fork 升级到 **0.5.23**（ABI v5，CUDA 12.8，`sm_75`/`sm_86`/`sm_89`/`sm_120`）；MP4 颜色统一 BT.709；Qwen-Image 2.1 与 H3 回归通过；合入 tela 0.5.23 上游修复。

### 修复

- **启动不再强制默认底模**：`--tela-checkpoint` 可选，没有兜底底模时不预加载模型；首单按任务预设懒加载 sidecar；面板「兜底底模」可留空，不再出现旧版启动报“sidecar 模式需要 --tela-checkpoint”。
- **日志文件打开失败**：网关回退到 stderr，不再因自定义启动脚本重定向冲突而启动失败。
- **参考图拖动复制**：参考内容拖动只用于排序，不再把图片复制到画布；Prompt 参考图片 chip 同样禁拖。
- **Qwen-Image 2.1 适配 tela 0.5.23**：模型文件去 stutter 改名适配、LoRA `skip_in_cols` 兼容；1K/2K 回归通过。
- **上游 tela 0.5.23**：Windows WDDM 显存规划回退、H3 自定义 LoRA 键容错、显式默认 checkpoint 行为等随包合入。

### 说明

- 长视频 60s、5090 32G 真机以及 720p 以上的画质/耗时仍待验证；480p 主要受分辨率和模型细节限制。
- H3 自定义 LoRA 的 `#415` 场景仍缺一次针对性实测；`--spectral` 暂未提供画布开关。
- 完整细节见 [docs/0.0.4-updates.md](docs/0.0.4-updates.md)。

## 0.0.3（2026-12-16）

Windows x64。0.0.2 → 0.0.3 可下载整包覆盖程序文件（保留 `models/`、`data/`、`logs/`）；0.0.3 继续支持应用内分层更新。

### 新功能

- **Qwen-Image 2.1 原生接入（tela fork）**：新增 `qwen-image` 家族和 4 个内置预设——文生图（8 步 / 9 步·细节强化）、图片编辑（8 步 / 9 步·细节强化）；支持 INT8 Turbo、LoRA `:fold`、单图参考编辑、1K/2K；8GB 显存可跑；4K 产品路径为 2K 原生生成 + RelayVSR 放大。
- **H3 视频 TAEH3 多帧采样预览**：生成中每步最多取 8 帧轮播；需要可选模型 `taeh3_decoder_int8`；旧 DLL、非 H3、缺模型或 TAE 失败时自动回退单帧 PCA。
- **tela 运行时升级**：随包 tela 为 fork v0.5.22（ABI v5，CUDA 12.8），包含 Qwen-Image 2.1 与 TAEH3 预览支持；CUDA 内核覆盖 `sm_75` / `sm_86` / `sm_89` / `sm_120`。
- **应用内下载**：Qwen-Image 2.1 底模、文本编码器、官方 VAE / texture-fix VAE 与相关预设的缺件提示已接入模型下载页；新增可选 `previewVae`（TAEH3）下载项。
- **提示词模板**：新增 `qwen-image-t2i`、`qwen-image-edit`（参考图用 `<imageN>` 指代），settings schema 26→27。

### 修复

- **Windows cmd 启动/停止/重启脚本报错（2026-12-16 重新打包）**：发行包内的 `start-gateway*.bat`、`stop-gateway.bat`、`restart-service.cmd` 和两个「启动」.cmd 原为 LF + UTF-8，cmd.exe 会把路径片段（`odels`/`tokenizer`/`DE` 等）当成命令；现统一为 CRLF（非 ASCII 脚本加 `chcp 65001`）、路径变量加引号、修正局域网提示里会被当作重定向的 `<本机IPv4>`。**这批根目录脚本不在增量清单内，已安装旧包的用户请重新下载完整 zip 覆盖一次。**
- **H3 首尾帧带参考图时 TAEH3 多帧预览退回单帧**：H3 预设统一加 `preview=auto:fps=4`，降低 TAE scratch；复测每步 8 帧。
- **Ideogram 改图卡在采样 16%**：`followSource` 不再直接用原始大图尺寸，改为保持比例、像素量跟随界面所选分辨率；大图改图恢复正常。
- **切换模型触发 sidecar 重启**：每单选项先 `reset=on` 再重放公共选项和本单预设参数，跨家族选项不再残留。
- **0.0.2 同版本被误报为可更新**：仅远端版本严格更高才提示更新。
- **Qwen 真实 LoRA `img_mlp.gate_up` 漏接**：补齐融合线性目标；`:branch` 明确拒绝、`:fold` 正常。
- **视频卡片完成态没有缩略图**：生成完成时把最后一帧采样预览写入本地封面，播放器对缺失/透明封面回退离屏首帧截帧。
- **tela 0.5.22 上游修复**：Windows WDDM 显存下限/host pin 守卫、MSVC + CUDA 12.8 CUTLASS INT8 编译、CUDA Batch 2 竞态/数值、H3 SelfLift 音频状态、`is_oneshot` codec retention、`text=int4` 路由等。
- **画布侧**：修复超大原图在 Ideogram 改图/换线后的尺寸与显存问题。

### 说明

- 真 mask 局部重绘仍在后续（暂缓）；当前「局部编辑」是蓝色标注参考图路线，对 H3-Image 与 Qwen-Image 均可使用（具体效果依赖提示词）。
- Qwen 多图参考编辑预设已开放 1–8 张输入，但目前只实测了单图编辑；多图组合尚未系统验收。
- 模型权重不随包分发；Qwen-Image 2.1 权重适用 Qwen Research License，商用需另行确认授权。
- 完整细节见 [docs/0.0.3-updates.md](docs/0.0.3-updates.md)。

## 0.0.2（2026-12-15）

Windows x64。0.0.1 → 0.0.2 需要下载整包覆盖程序文件；**0.0.2 起**支持应用内分层更新。

### 新功能

- **视频续接**：视频节点工具/右键「续接」，只填续接秒数和提示词；自动取源视频尾部合法锚点，生成后裁掉重复帧并拼回原片。
- **生成增强**：设置 → 偏好设置新增「加强画质（SLG）」「加强提示词跟随（Guidance）」全局开关，默认关闭；改完运行安装目录里的 `restart-service.cmd` 重启网关和 sidecar 生效。
- **生成时超分**：视频卡片设置「生成时超分」关闭 / 2×（3D）；按预设自动拆两段采样；长视频窗口、Viggle 重绘、带 DWD 适配器的预设自动禁用；需要 Latent Upscaler 3D 模型。
- **Ideogram 4.6**：新增文生图 / 多图改图预设；模型需另下，许可为非商业。
- **分层更新**：程序层 / 资源层分开更新，支持应用内检查、下载并应用、回滚。
- **tela 0.5.21 运行时**：随包升级；支持 `--tela-ram-budget` / `--tela-spill-dir` 低内存启动参数。
- **Ref2VA 全能编辑**：新增 INT8 / INT4 全能编辑预设、尺寸跟随源视频、源音轨复用、提示词示例与优化模板。
- **资源层外置与热重载**：`web/`、`assets/` 磁盘优先，改预设/能力清单/提示词模板无需重启。
- **长视频上下文窗口**：网关与 sidecar 已支持；UI 与提示词指南安排到 0.0.3。
- **支持的显卡**：README 增加 RTX 30/40/50、工作站卡、Turing、Pascal 等对照表。

### 修复

- 续接任务选项会残留到下一单，影响后续任务音轨/锚点。
- tela 读续接源视频时找不到 ffmpeg/ffprobe。
- 全能编辑提示词写成 `<Video 1>: 原视频人物（…）；动作…` 导致换人/换背景误解，已改回正确写法。
- 显存预算默认写死 6gb，改为 `auto`（仍可手动设置）。
- 全能编辑 `followSource` 无视界面选择的分辨率、输出上下黑边。
- 修改模型目录后重启卡住；重启脚本补齐日志、失败兜底和 45 秒超时提示。
- 提示词模板修改后需重启的问题，现改为热重载。
- 预设的 VAE 选项未传给引擎，现已按预设透传。
- 画布参考标签统一为 `<Picture N>` / `<Video N>` / `<Audio N>`。
- 视频节点封面图缺失、以及模型下载清单/资源层校验的若干问题。

### 说明

- 0.0.1 没有分层更新器，升级 0.0.2 需要整包覆盖；`models/`、`data/`、`logs/` 保留。
- 长视频窗口 UI、Linux 版、真 mask 局部重绘等仍在后续版本。
- 完整细节见 [docs/0.0.2-updates.md](docs/0.0.2-updates.md)。

## 0.0.1（2026-12-13）

首个 Windows x64 发行版。

- 画布：文生图 / 改图 / 文生视频 / 首尾帧 / 全能参考（Ref2VA）/ 视频编辑（Viggle Remake）
- 图片工具：AI 超分（RelayVSR ×2/×4、SeedVR2 3B/7B Sharp）、裁剪、切图、多角度、局部编辑、反推提示词
- 视频工具：视频超分、抽帧（首/当前/尾帧）
- 音频：Ref2VA 参考音频（wav/mp3/m4a/flac/ogg）；MiniMax Speech 2.8 音色库 + 台词配音（情绪/语速/力度/语气词/停顿）
- 模型：应用内下载（预设缺件 + 独立超分组件、断点续传）、自定义模型目录（外置 SSD）
- 设备监控小组件（显存/内存/温度 + 一键释放显存）
- 随包预设：官方 · FastH3 8 步（快）、官方 · 全能参考 INT8（Pika 优化）、官方 · H3-Image INT8 改图
- 安装包内含 tela 运行时与 ffmpeg；**不含模型权重**
- README 增加「本机 / 局域网」两种启动方式（回环 vs `--addr 0.0.0.0 --allow-remote`、防火墙、口令）
- 画布状态栏书本图标改为应用内「使用帮助」，内容与根目录 FEATURES.md 同步
- 许可材料补齐：无限画布前端 MIT 全文、FFmpeg GPL v3 书面源码要约、NVIDIA CUDA EULA 正文
- 模型分享链接不写入仓库（避免再分发纠纷），由作者在发布平台评论区置顶说明

已知限制见 docs/FEATURES.md 第 9 节。
