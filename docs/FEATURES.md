# TelaCanvas 功能说明（0.0.9）

> 这份文档也在仓库根目录：<https://atomgit.com/Kevin911/tela-canvas/blob/main/FEATURES.md>
> 应用内点右上角/状态栏的**书本图标**可以看到同样的帮助内容。
> 长视频卡快速上手：[docs/43-长视频卡快速上手.md](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/43-长视频卡快速上手.md)
> 完整更新记录：<https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/0.0.9-updates.md> · 简短摘要见仓库 `CHANGELOG.md`

## 0. 特色

| 特色 | 说明 |
|---|---|
| **tela 本地推理** | 不用云 API：MiniMax-H3、Qwen-Image 2.1、MOSS-Image、Krea 2、YuE2、ACE Music 与 Kandinsky SR 跑在本机 NVIDIA 显卡上，图片/视频/音频都在本地生成；tela 引擎（BSL 1.1，fork 0.6.3；Windows/Linux 0.0.9 包内置，CUDA 13.4） |
| **跨平台发行** | Windows x64 与 Linux x86_64 发行包；Windows 用 TelaCanvasPanel，Linux 用等参数的 `start-gateway.sh`（默认 lan:6008，环境变量配置） |
| **Sidecar 常驻进程** | Go 网关通过 C ABI 驱动一个常驻 sidecar，模型只加载一次；渲染/取消/释放显存都由网关调度，任务与显存串行，不会多任务抢爆 8G 卡 |
| **多卡空闲调度** | 自动扫描 NVIDIA 卡与 CUDA 占用；每张空闲卡一个独立 sidecar worker，单任务单卡、多卡并发，共享待跑队列；外部 CUDA 进程占用的卡自动跳过，自家 sidecar 不计占用；顶部设备组件和设置→设备页显示总卡数 / 空闲数与逐卡状态（单卡布局保持原样） |
| **采样预览** | H3 视频用 TAEH3 做多帧采样预览（每步最多 8 帧轮播，0.5.22）；Qwen-Image 2.1 / MOSS-Image 在采样阶段用模型 VAE 解码低分辨率预览；缺 TAEH3 时回退单帧 PCA |
| **预设系统** | 底模 + 量化 + VAE + 采样参数打包成预设；内置 / 随包（官方 · 前缀）/ 我的三层；缺模型自动列出并可在应用内下载；预设可复制、改步数/cfg、挂 LoRA |
| **一块画布** | 图片、视频、音频、音乐、文本、组自由连线，上游参考喂下游，所有结果都是一张卡片 |
| **Pi Harness（0.0.9）** | 画布内 Pi 面板：自定义 OpenAI-compatible 模型/API Key、图片输入、思考强度、Canvas MCP 画布工具、Canvas 受控 skill、`@` 引用画布节点与生成/删除审批；Pi standalone 1.12.0 随包 |
| **超分 + 抽帧 + 配音** | 图片/视频超分（RelayVSR、SeedVR2 3B/7B）、视频首/当前/尾帧抽帧、MiniMax 音色库 + 台词合成，全部收在节点工具里 |
| **Kandinsky ImageSR（0.0.9）** | 图片超分新增「Kandinsky Flash 2B」放大器，支持 ×2 / ×4；主模型与 `kandinsky_flash_vae` 需下载；视频超分仍只有 RelayVSR / SeedVR2 |
| **YuE2 带唱 BGM** | 独立的「音乐」卡片：风格 + 歌词 + 1–240 秒时长 + 可选种子 → 带唱歌曲 mp3；中英歌词；固定官方采样默认；不写进现有音频/配音卡片 |
| **ACE 纯音乐** | 「音乐」卡片切到「纯音乐 · ACE」：风格 + 1–600 秒时长 + 可选种子 → 纯器乐 mp3；无歌词；固定 `ab3`/15 步/CFG 1；AI 只写风格；模型约 6.92GB，社区许可非开源 |
| **视频续接** | 取源视频尾部合法锚点，续接新内容后裁掉重复帧，拼回完整视频 |
| **生成增强** | 设置里可开「加强画质（SLG）」「加强提示词跟随（Guidance）」，默认关，需手动重启 |
| **生成时二采** | 视频卡片里选「关闭 / 二采（预设）/ 2×（RefVSR）」，在采样中途抬升 latent 后继续采样；预设可用 `secondPass` 指定配方 |
| **分层更新** | 程序层 / 资源层分开更新，应用内检查、下载应用、失败回滚 |
| **Qwen-Image 2.1** | tela fork 原生支持文生图与单图参考编辑（INT8 Turbo，1K/2K）；4 个内置预设，支持 LoRA fold |
| **MOSS-Image** | tela fork 原生文生图 + Edit LoRA 图片编辑（任意 rank / 部分层，读取 `adapter_config` alpha）；Qwen3.5-9B 文本编码器；内置 T2I / Edit 两个预设；8GB 可运行 |
| **Krea 2** | tela fork 原生文生图（Turbo 8 步 / Raw 52 步 CFG 3.5）+ 1–3 张参考图生成（Turbo 8 步）；Qwen3-VL 4B 编码器；INT8 ConvRot + 8GB 块流式；内置 3 个预设；权重适用 Krea 2 Community License（非 Apache-2.0） |
| **MOSS-Image Spectrum** | MOSS 新增 ER-SDE 采样与 `--spectrum`（manual / adaptive 隐状态预测）/ `--skip-layer`；支持小 VAE `flux2-vae_small`；内置 T2I（adaptive）与 Edit（manual）两个 Spectrum 加速预设 |
| **H3 负面提示词 / 多段进度** | H3 预设 CFG > 1 时必须填写负面提示词，卡片增加折叠输入框；sidecar 接入 `tela_get_progress_pass`，二采等多段任务进度连续映射 |
| **真遮罩局部重绘** | 「局部编辑」支持真遮罩 + 底图 + denoise 滑块；预设选「局部重绘（底模）」（Krea 2 / H3 / Qwen-Image 2.1 / MOSS-Image 底模预设），遮罩外保持底图 |
| **H3 性能与 CodecOPSD** | H3 预设可透传 `spark` / `stepCache` / `spectral` / `refTokens`；合入 tela 0.6.3 的 H3 端到端加速/流式解码改进；内置 CodecOPSD 参考剪枝预设（需相应 LoRA 与 `codec_gazer`） |
| **H3 渐进流 · INT8** | 新增 Cobijada H3 Hybrid 精炼 INT8 底模与「H3渐进流·INT8」Ref2VA 预设（15 步 er_sde、V2 渐进 Sigma、默认 8 秒/720p/16:9）；Singularity V2/V3 模型加入白名单；默认全尺寸质量/速度仍在验证（experimental） |
| **H3 视频 Spark 默认开启** | 内置 H3 视频预设默认 `spark=on`（FL2VA / Ref2VA / FastH3 / Pika / Viggle / H3渐进流；H3-Image 图片预设不变）。**成本**：Spark 是默认 `topk=0.2` 的稀疏注意力近似，不是 dense 逐位等价，速度更快但可能损失细节/运动质量；需要严格复现时复制预设后关闭 |
| **自定义 LoRA** | 预设可填写自定义 LoRA 文件名、模式和强度；由引擎在运行时校验并显示错误；每个预设最多 5 个 LoRA |
| **模型可搬** | 模型目录可指向外置 SSD，程序与模型分离；下载器中转/断点续传/进度恢复 |
| **设备监控** | 顶部小组件实时显示显存/内存/温度、GPU 卡数与闲置数，多卡时聚合显示并悬停看逐卡明细；一键释放显存/宿主内存 |
| **长视频专用卡** | 最长 60s；默认整段提示词自动拆窗、H3 三段式用法、窗口参数/时间轴/参考作用域/多帧预览；预设没有 window 时自动使用参考窗口，直接显示窗口数 |
| **Windows 管理面板** | `TelaCanvasPanel.exe`：Windows 唯一启动/重启入口；启停/重启网关、查看日志、设置启动参数；`data/panel.json` 保存参数；支持无界面 `--service` 更新重启；窗口可收进托盘，Windows 包不再带 bat/cmd |
| **画布交互** | 拖动/缩放显示对齐参考线（不吸附）；参考内容支持拖动排序，Prompt 标签顺序同步 |

> 一块无限画布 + 本地 H3 推理。节点之间连线即“喂参考”，选预设即“选模型组合”，点生成后在卡片里看结果。
> 模型不在安装包内，先在「设置 → 模型下载」补齐缺件。
> 用户已确认（2026-12-21）：Qwen-Image 2.1 / MOSS-Image / Krea 2 image 系列、H3 video 冒烟通过。

## 1. 画布基础

- 底部/空白处右键或拖出创建菜单：**图片、视频、音频、音乐、纯音乐、文本、组**；
- 创建菜单有独立 **音乐**（YuE2 带唱）与 **纯音乐**（ACE）入口，二者都创建音乐卡片、卡片内可切换模式，见 §5.1 / §5.2。
- 节点右侧圆点拖到另一个节点左侧圆点即建立连线（“上游 → 下游”），上游的图/视频/音频/文本会作为下游的参考；
- 选中节点后上方出现工具条（图标 + 悬停提示）；右键菜单有同一套工具；
- 画布可缩放、平移、框选、成组、复制粘贴；顶部有设备监控小组件；
- 生成中可点「停止」；停止只影响当前任务，不会丢已完成结果。
- 拖动或四角缩放卡片时显示对齐参考线（和空间左邻卡比，6px 内显示；只显示，不吸附、不改坐标）；
- 「参考内容」缩略图支持拖动排序，刷新后保持；参考顺序、Prompt 的 `<Picture N>` 标签和任务参考顺序同步，拖图不会复制到画布。

## 2. 预设（模型组合）

预设 = 底模 + 量化 + VAE + 采样参数 + 输入要求。来源三种：

| 来源 | 说明 |
|---|---|
| 内置 | 随程序，只读 |
| **随包（「官方 · 」前缀）** | 作者调优后随版本分发，只读，可复制成自己的 |
| 我的 | 用户自己建、可改，存在 `data/presets/` |

预设缺模型时列表会标出来，点「去下载」跳到模型下载页。预设可以复制、改采样步数/cfg、换 LoRA（最多 2 个）。

- **Ref2VA 全能编辑（INT8 / INT4）**：源视频 1 段 + 参考图 0–6 张；输出尺寸跟源视频（按界面分辨率档取像素量），源音轨直接保留；提示词走专门的六段式模板，预设自带可改写的示例和优化模板。
- **Ideogram 4.6**：文生图 / 多图改图预设；用自然语言（中文/英文均可）和“第 N 张图”指代，不使用 `<Picture N>` 标签；模型另行下载，许可为非商业。
- **Qwen-Image 2.1**：文生图（8 步 / 9 步·细节强化）与图片编辑（8 步 / 9 步·细节强化）4 个预设；INT8 Turbo，底模/文本编码器/VAE 在模型下载页补件；编辑预设用 `<imageN>` 引用参考图。单图参考编辑已验证，多图仍待系统验收。
- **MOSS-Image**：文生图（SFT INT8、25 步 / 30 步）与图片编辑（Edit LoRA）；另有两个 Spectrum 加速预设（T2I：ER-SDE、CFG 2.5、小 VAE、adaptive；Edit：30 步 Euler、CFG 4、manual）；模型/编码器/VAE 在模型下载页补件。
- **Krea 2**：文生图（Turbo 8 步 / Raw 52 步 CFG 3.5）与参考图生成（1–3 张 + Style Reference LoRA）3 个预设；底模/文本编码器/VAE/LoRA 在模型下载页补件；提示词用“第一张图/第二张图”指代参考图（不使用 `<imageN>`）。Raw 52 步预设已内置，CFG 3.5 需要负面提示词时可填写卡片输入框。

## 3. 图片

- **文生图**：写提示词 → 选 T2I 预设 → 出 1–15 张；
- **图片参考 / 改图**：连 1–9 张参考图，提示词里用 `<Picture 1>`… 指代；支持 H3-Image INT8 与 Qwen-Image 2.1 改图预设（Qwen 编辑预设用 `<imageN>`）；
- **Ideogram 4.6**：文生图与多图改图，支持 snapback 锁未改像素（尺寸跟第一张参考图）；模型需另下，非商业许可；提示词按“第一张图/第二张图”自然语言描述。
- **Krea 2**：文生图与参考图生成（参考图是视觉条件，输出是整张重新生成，不是遮罩重绘）；1–3 张参考图，Style Reference LoRA 强度 1.0；提示词用“第一张图/第二张图”指代。
- 图片节点工具：
  - **放大（AI 超分）**：RelayVSR（快，×2/×4）、SeedVR2 3B / 7B Sharp（慢、细节好）或 Kandinsky ImageSR 2.0 Flash 2B（×2/×4，0.0.9 新增）；缺模型会列清单并可「去下载」；
  - **裁剪**：框选区域生成新节点；
  - **切图**：按行列切分；
  - **多角度**：基于当前图生成不同视角；
  - **局部编辑（真遮罩）**：在「局部遮罩编辑」选「真遮罩重绘」，涂抹要重绘的区域，写修改要求并调整重绘强度 denoise（0.05–1.00），导出到画布后用 **局部重绘（底模）** 预设生成（Krea 2 / H3 / Qwen-Image 2.1 / MOSS-Image 的底模预设；参考图编辑预设不适用于遮罩、在真遮罩卡片上不显示）；引擎使用底图 + 黑白遮罩 + denoise，遮罩外保持底图，输出尺寸跟随底图。1.00 = 遮罩内完全重绘，越低越保留原图细节。
  - **局部编辑（蓝标参考图）**：选「蓝标参考图」则把蓝色半透明标注图作为参考图交给模型；兼容所有预设，但模型可能重绘整张图、不保证遮罩外不变；其他家族（如 Ideogram）或想用参考图编辑时可用该路线。
  - **反推提示词**：生成一个文本节点，含描述当前图的提示词；
  - **存资产 / 下载 / 查看大图 / 锁定比例**。

## 4. 视频

- **文生视频**：提示词 + 时长/分辨率/比例；
- **采样预览**：H3 视频生成中由 sidecar 取 TAEH3 多帧（每步最多 8 帧）轮播；需要可选模型 `taeh3_decoder_int8`，缺失时回退单帧 PCA；H3 预设统一加 `preview=auto:fps=4` 降低首尾帧场景的 TAE 显存。
- **生成时二采**：视频卡片设置里选「关闭 / 二采（预设）/ 2×（RefVSR）」，采样中途抬升 latent 后在更高分辨率继续采样（不是成片后的像素超分）；需要 Latent Upscaler 3D 模型（0.69GB）；按预设 `secondPass` 或默认 split 配方（如 8 步→6+2）执行；长视频窗口/长视频卡、Viggle 重绘、带 DWD 适配器的预设、spectral、续接会自动禁用并提示。只做 2×，不支持自定义倍率；长视频成片后请用视频超分。
- **负面提示词**：普通图片 / 视频卡和长视频卡的提示词下方有折叠的「负面提示词（可选）」输入框；H3 预设 CFG > 1 时必须填写，否则报错并提示补填；Qwen-Image / MOSS / Krea 2 也可填写。
- **生成增强**：设置 → 偏好设置里的「加强画质（SLG）」「加强提示词跟随（Guidance）」全局开关，默认关闭；只对 H3 视频生效，预设 CFG≤1 会自动按 4.5 跑；改完要手动重启网关和 sidecar；可能变慢，风险提示写在设置页。
- **视频续接**：视频节点工具/右键「续接」，填续接秒数（2–30 秒，默认 6）+ 提示词（原文直传，不优化改写）；自动取源视频尾部锚点、裁掉重复帧并拼回原片；带预设的源视频沿用预设，导入/独立视频必须手选全能参考预设；实际长度按 17 帧对齐。
- **首尾帧**：连 1–2 张图当首帧/尾帧；
- **全能参考（Ref2VA）**：最多 9 图 + 3 视频 + 6 音频；音频用 `<Audio 1>`… 指代，可以做音色/对白/音效参考；
- **全能编辑（Ref2VA）**：源视频 + 参考图（0–6）；源视频尺寸跟随、源音轨复用；提示词与参考角色外形写法见预设示例；
- **视频编辑（Viggle Remake）**：
  - 「角色物品替换」：源视频 + 角色/物品图；
  - 「视频编辑」：源视频 + 文字描述目标画面，**没提到的元素默认保留**；
- 视频节点工具：
  - **视频超分**：RelayVSR（×2/×4）或 SeedVR2 3B/7B，完成后生成新视频节点，保留原音轨；
  - **截取首帧 / 当前帧 / 尾帧**：抽成图片节点；
  - **下载 / 存资产 / 替换视频**。

### 长视频专用卡（0.0.4）

- 卡内「长视频」：参考图接入视频节点，节点类型选长视频；最长 60s，普通视频卡仍 30s。
- 预设没有 `window` 时自动填 `124/22/warmup:4:5/local`，按当前时长直接显示窗口数（例如 26s → 6 窗、30s → 7 窗）；预设有 window 时按预设。
- 默认只显示一个「整段提示词」框：把 agent 写的各窗提示词整段粘贴，按 ` || ` 自动拆成各窗段；共享设定、逐窗微调、窗口参数、参考作用窗口收在「高级」。标题栏「复制」可一次复制当前任务、H3 格式、用法和用例给 agent。
- 「用法」按 H3 生成三段式：Ref2VA 第一段 `detailed_description`，T2V/FLF 第一段 `integrated_multimodal_description`，第二段 `overall_soundscape`，第三段 `non_diegetic_music: N/A`。对象/主体定义写在第一段开头，有/无参考图都要文字定义；六段式是编辑类，不用于长视频。
- 参考作用窗口用 `w0`、`0-2`、`0,2` 等高级字段限定，不写进提示词；提示词里只用 `<Picture N>` / `<Video N>` / `<Audio N>`。
- 实测（RTX 4060 Laptop 8GB）：26s / 480p / INT4 / 3 张参考 / 6 窗，总耗时 1045s，连续性非常好、几乎看不出接缝，切镜和运镜可用；480p 画质偏低。完整记录见 `docs/42-长视频26s-INT4-480p实测.md`，最短操作见 `docs/43-长视频卡快速上手.md`。
- 长视频窗口与生成时超分、生成增强等互斥，卡片会自动提示/禁用；生成时超分可在成片后用视频超分。

时长受显存影响；60s 和 5090 32G 真机、720p 以上画质/耗时仍待验证。

## 5. 音频与音色（MiniMax Speech 2.8）

### 音色库（左侧菜单「音色」）

- **新建音色**：写一段音色描述（性别/年龄/音色质感/语速/情绪）+ 试听文本 → MiniMax 生成 `voice_id` 和试听音频；
- **试听**：播本地缓存的 mp3，不联网、不重复计费；
- **从账号导入**：把 MiniMax 账号下已有的设计音色拉进本地库（无试听音频）；
- **改名 / 删除**（只删本地记录）/ **标签分组**（列表按标签分组，未填标签进「未分组」）；
- 资费（MiniMax 国内站）：音色设计本身不单独收费，试听按 2 元/万字符；台词合成 `speech-2.8-hd` 3.5 元/万字符（1 汉字 = 2 字符）；
- 需要先在 设置 → API 服务 → **MiniMax 语音** 填 API Key 与区域，并点「保存语音设置」；
- 余额不足会返回明确提示（402），不会静默失败。

### 配音（画布音频卡片）

音频卡片下方面板：**音色 + 台词 + 语气 + 合成**。

- 语气：自动 / 高兴 / 悲伤 / 愤怒 / 害怕 / 厌恶 / 惊讶 / 中性；
- 语速：0.8× / 1.0× / 1.2× / 1.5×；
- 力度：默认 / 强硬 / 轻柔（`voice_modify.intensity`）；
- 插入语气词：`(laughs)`、`(sighs)`、`(gasps)`、`(coughs)` 等 19 种；
- 停顿：插入 `<#0.5#>` 这类标记（0.01–99.99 秒）；
- 合成结果直接填进卡片，可连到视频卡做 Ref2VA 参考音频。

> 说明：TTS 没有画面上下文，情绪是“标”出来的，不如 H3 联合生成“演”得自然。建议把 TTS 音频当**台词与音色参考**，让 Ref2VA 去表演。

### 5.1 音乐卡片（带唱 · YuE2）

画布上独立的「音乐」卡片，**不写进现有音频/配音卡片**。卡片内可切换「带唱 · YuE2」/「纯音乐 · ACE」；本节为带唱模式，纯音乐见 §5.2。带唱模式面板只暴露四项：

- **风格**：音乐描述，建议英文，中文也允许；
- **歌词**：中文、英文都可以；
- **时长**：1–240 秒，默认 240 秒；
- **种子**：可留空表示随机，填入后用于复现。

生成结果直接填进卡片，输出 48 kHz 立体声 mp3；固定官方采样默认（ABC / 语义 / dpm_2 声学 / Oobleck VAE），不开放高级参数。生成中显示阶段与进度，可停止；失败可重试；刷新页面后会自动接续当前任务。

不做：翻唱、ABC 输入/编辑、外部参考音频、两遍去人声等（纯音乐由 §5.2 的 ACE 单独提供）。模型文件 `yue2_3b_int8_convrot.safetensors`（约 3.96GB，CC-BY-NC-4.0 非商用）不随包，从「设置 → 模型下载」或 [docs/30 §2.3](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/30-模型清单与离线下载.md) 获取。详细范围和实现状态见 [docs/57](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/57-YuE2-带唱BGM支持决议.md)。

### 5.2 纯音乐（ACE Music）

音乐卡切到「纯音乐 · ACE」，或从创建菜单的「纯音乐」进入。面板只暴露：

- **风格**：纯音乐描述，建议英文，中文也允许；
- **时长**：1–600 秒，默认 240 秒；600 秒是官方 10 分钟上限；
- **种子**：可留空表示随机，填入后用于复现；留空时系统选定并回写节点；
- 没有歌词输入；切回「带唱」时恢复歌词。

AI 写歌在纯音乐模式只写风格（含中文风格说明），不写歌词。生成结果直接填进卡片，输出 48 kHz 立体声 mp3；固定 `ab3` / 15 步 / CFG 1，不开放高级参数。生成中显示阶段与进度，可停止；失败可重试；刷新页面后会自动接续当前任务。预设按模式自动选择：纯音乐走 ACE，带唱走 YuE2。

不做：带唱、翻唱、参考音频、ABC 输入/编辑、高级参数。模型 `ace_music_v1_flash_int8_convrot.safetensors`（6.92 GB，ACE Music v1 Flash Community License，非开源；年营收首次超过 50 万美元的告知义务、已有使用 90 天宽限与对外音乐生成服务的单独许可要求见许可全文）不随包，从「设置 → 模型下载」或 [docs/30 §2.4](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/30-模型清单与离线下载.md) 获取。8GB 显卡按 LM → 文本塔 → DiT → 解码器分阶段驻留；用户 240 秒生成冒烟通过，600 秒长曲未实测。许可见 `licenses/ace-music-v1-flash-community-license.txt`；界面署名已补：音乐卡/播放卡片与模型下载页可点击的 [ACE Music](https://acemusic.ai)，tela CLI `--version`/`--help` 也已加署名（无 about/credits 页）。详细范围见 [docs/58](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/58-ACE-Music-Flash-文生纯音乐支持计划.md)。

## 6. 文本

- 文本节点可当提示词上游，自动拼进取词框（可改）；
- 「优化提示词」按当前预设的模板改写，可设置提示词模板（设置 → 提示词）；
- 文字可被下游节点引用为 `<Text 1>` 等。

## 7. 模型管理

- **设置 → 模型下载**：扫描预设缺件；另列「独立组件（放大器 / 后期）」，含 RelayVSR ×2/×4 + Flash VAE、SeedVR2 3B/7B + EMA VAE、latent upscaler、ControlNet；
- **模型下载列表**：按 DiT 主模型 / 文本编码器 / VAE / LoRA·适配器 / 放大模型 / 补丁·其他 分组并稳定排序；支持搜索（模型名 / 文件名 / 预设名）、按预设多选筛选、分组折叠、组内与当前筛选结果全选；独立组件同类别排序，已安装项排在最后。
- 支持断点续传、进度恢复、取消；下载源优先国内可达（ModelScope）；
- **模型目录**：设置 → 偏好设置 → 模型目录，可指向外置 SSD；保存后网关 + sidecar 自动重启，已下载模型需手动迁移；
- 模型清单：包内 `MODELS.md` / `MODELS.json` 可交给 Agent 代下。
- **生成时超分**：独立组件里需要安装 **Latent Upscaler 3D**（`minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors`，约 0.69GB）；未安装时提交任务前会直接报错并提示去下载。
- **Ideogram 4.6**：DiT、Qwen3-VL 编码器和 Flux.2 VAE 需单独下载；模型许可为非商业，下载前请确认用途。
- **Krea 2**：需 `krea2_turbo_int8_convrot.safetensors`、`qwen3vl_4b_int8_convrot.safetensors`、`qwen_image_vae.safetensors` 与参考图生成用的 `krea2_style_reference.safetensors`；Raw 文生图预设另需 `krea2_raw_int8_convrot.safetensors`。权重适用 Krea 2 Community License（非 Apache-2.0，含营收门槛、内容与命名条款），下载前请阅读。
- **MOSS-Image / Spectrum**：SFT 底模 + `qwen3.5_9b_int8_convrot.safetensors` + Flux.2 VAE；Spectrum 加速预设使用小 VAE `flux2-vae_small.safetensors`，Edit 预设另需 `moss_image_edit_lora_rank_64_bf16.safetensors`。
- **ACE Music**：`ace_music_v1_flash_int8_convrot.safetensors`（6.92GB，放 `diffusion_models/`）；权重适用 ACE Music v1 Flash Community License（非开源，含营收告知/书面许可与对外音乐生成服务限制），下载前请阅读。
- **Kandinsky ImageSR 2.0 Flash 2B（0.0.9）**：图片超分独立组件 `Kandinsky-ImageSR-2.0-Flash-INT8-ConvRot.safetensors`（约 2.08GB）+ `kandinsky_flash_vae.safetensors`（约 168MB，FLUX VAE）；模型不随包，下载页按缺件提示。

## 8. 设置

| 页签 | 内容 |
|---|---|
| API 服务 | 提示词优化（OpenAI 兼容）、MiniMax 语音（Key/区域/模型） |
| 模型下载 | 预设缺件 + 独立组件下载、下载引擎/并发 |
| 偏好设置 | 模型目录、画布默认生图张数、选中自动居中、生成增强（加强画质 / 加强提示词跟随，需手动重启） |
| 提示词 | 各类工作流的提示词模板（可改，改过的不会被升级覆盖） |
| 设备性能 | 显存/内存/温度、每卡调度状态（空闲 / 任务中 / 外部占用）与 sidecar/外部 PID、进程列表、一键释放显存 |

### Linux 启动脚本

- Linux 包无 Panel，使用 `start-gateway.sh`；参数与 Panel 字段对应：`TELA_CANVAS_MODE`（local/lan，默认 lan）、`TELA_CANVAS_PORT`（默认 6008）、`TELA_CANVAS_PASSCODE`（必填）、`TELA_CANVAS_CHECKPOINT`、`TELA_CANVAS_MODEL_FREE_AFTER`（默认 0）、`TELA_CANVAS_EXTRA_ARGS`。
- 脚本自动使用包内 `runtime/lib` 运行库与 `runtime/bin` 中的 `tela`/`ffmpeg`；`restart-service.sh` 可在保持口令环境变量的 shell 中重启。
- 反向代理/DDNS 访问时，Host 不带公网端口也能通过 Cookie 会话 CSRF 校验；跨站 Origin 仍拒绝。

### Windows 管理面板 TelaCanvasPanel

- 随包提供独立 `TelaCanvasPanel.exe`（窗口 + 托盘），与 `TelaCanvas.exe` 同目录；不替代原有 `.bat`。
- 面板里可启动/停止/重启网关、打开网页、设置本机/局域网、端口、访问口令、兜底底模（可留空）和附加参数、查看实时日志、打开日志目录。
- 口令用 Windows DPAPI 保存在 `data/panel.json`，不写明文、不放命令行；关闭窗口只是最小化到托盘，托盘退出面板不停止服务。
- 兜底底模留空时网关不预加载模型，首单按任务预设懒加载；没有预设且没有兜底底模时任务会明确报错。

### 启动参数（低显存 / 低内存，给用户 Agent）

- `--tela-vram-budget` / `TELA_CANVAS_TELA_VRAM_BUDGET`：显存预算，默认 `auto`；
- `--tela-ram-budget` / `TELA_CANVAS_TELA_RAM_BUDGET`：主机内存预算（tela 0.5.21+）；
- `--tela-spill-dir` / `TELA_CANVAS_TELA_SPILL_DIR`：内存/显存不足时的流式溢写目录（tela 0.5.21+）；
- 这些是 tela 启动参数，不是预设/任务参数；改完要重启 TelaCanvas。

## 8.1 内置 Pi Harness（0.0.9）

- 画布内的 Pi 面板：可拖动图标/聊天窗口；每画布可建多个 Pi 会话，切换/恢复 Pi 本地历史；流式回复、工具调用状态、思考内容与错误展示。
- 模型配置：在 Pi 面板齿轮里填服务商名称、API 地址、模型 ID、API Key（OpenAI-compatible）；写入 Pi 本机 `models.json`/`auth.json`/`settings.json`；API Key 不回传、不保存到网关数据目录；支持思考强度 `off/minimal/low/medium/high/xhigh/max` 与图片输入开关。
- Canvas MCP：`canvas_get_state`、`canvas_get_nodes`、`canvas_list_models`、`canvas_list_presets`、`canvas_get_prompt_guide`、`canvas_install_skill`、`canvas_apply_ops`、`canvas_list_references`、`canvas_insert_media`、`canvas_view_image`、`canvas_create_text_nodes`、`canvas_create_generation_flow`、`generation_get_status`、`prompts_search`、`assets_list`、`assets_add`、`canvas_host_action` 等画布工具；画布仍在浏览器 IndexedDB 中，Pi 通过网关桥接读写。
- 生成流程：`canvas_create_generation_flow` 只创建/连线卡片，不自动提交；只有用户明确要求后才通过 `canvas_apply_ops.run_generation` 提交，并在画布内确认；生成中拒绝重复提交；失败（含 GPU OOM）不自动重试。
- 审批与停止：生成、删除与 skill 安装有画布内确认；可拒绝、可停止当前任务。
- 安全边界：Pi 默认只开放 `read` + Canvas MCP；关闭 `bash`/`write`/`edit`、扩展与 Pi 默认 skill 目录；只加载 Canvas 受控 skill。
- `@` 引用当前画布图片/视频/音频/文本节点（带缩略图/摘要、键盘导航与唯一短 ID）；画布节点右键「给 Pi」可把节点加入输入框。
- Pi 会话删除会关闭对应 Pi 进程并删除 Pi 本地 session JSONL，不删除画布内容、附件和项目文件。OAuth、Pi 终端 TUI 命令、扩展与带脚本 skill 暂不支持。

## 9. 已知限制（0.0.9）

- 0.0.9 起使用 CUDA 13.4 运行时，要求 NVIDIA 驱动 R580+；不再提供 cu128 回退；Windows/Linux 0.0.9 包均内置 tela 0.6.3。
- Pi Harness：仅支持 API Key 服务商，OAuth 未接；Pi 终端 TUI 内置命令（`/model`、`/login`、`/settings`、`/resume` 等）在 RPC 模式下不可用；Pi 扩展、`bash`/`write`/`edit` 仍关闭；Pi 默认目录的 skill 不加载，带脚本 skill 拒绝；`canvas_host_action` 与 MCP 仍缺下载/剪贴板/导出与部分弹窗动作；网关重启后的 Pi 重连体验未完善；`@` 只列当前画布节点；卡片默认值保存在浏览器本地、跨画布共享。
- Kandinsky ImageSR 2.0 Flash 2B：仅图片超分、只开放 ×2/×4，视频超分仍只有 RelayVSR/SeedVR2；模型不随包；依赖 0.0.9 包内 tela fork 的 Kandinsky SR 家族。

- 从 0.0.7 起，Windows 包不再附带 bat/cmd，必须通过 `TelaCanvasPanel.exe`（或自建命令行）启动；Linux 包使用 `start-gateway.sh`（无 Panel，参数环境变量与 Panel 字段一致）；Panel 自身增量更新清单与首次升级方式以对应版本的发布记录为准。
- YuE2 音乐卡片：界面视觉冒烟由用户执行；声学采样尚未逐项与 ComfyUI 数值对拍（同一 seed 在本引擎内可复现，但不保证与 ComfyUI 逐样本一致）；`--tela-url` 模式暂不支持音频；模型 CC-BY-NC-4.0 非商用、不随包。
- ACE 纯音乐：尚无官方 LM/DiT 数值 golden（仅音频 decoder 与 ComfyUI CPU F32 golden 对拍 4/32/160 帧）；600 秒端到端未实测；同 seed 不保证跨引擎逐位一致；8GB 长曲耗时/显存未实测；用户 240 秒生成冒烟通过；模型 ACE Music v1 Flash Community License 非开源、不随包；音乐卡/播放卡片、模型下载页与 tela CLI 的 ACE Music 署名已补（无 about/credits 页）。
- H3 渐进流默认 720p/8 秒全尺寸质量与速度、四卡实机多卡调度、真遮罩全尺寸画质（尤其 MOSS 随机 seed）仍待实测；四卡环境当前不可用。
- 模型权重不随包，首次使用必须下载；
- 真遮罩局部重绘目前已支持 Krea 2 / H3 / Qwen-Image 2.1 / MOSS-Image 图片预设（引擎 canvas/mask/denoise）；Ideogram 仍走蓝标参考图；H3 视频遮罩未接。
- MiniMax `whisper`（低语）/`fluent`（生动）情绪 2.8 不支持，未放进下拉；
- Linux 版首发于 0.0.8；0.0.9 在 Ubuntu 22.04 + RTX 5090 上完成构建、Qwen/YuE2/ACE 烟测与 TelaCanvas 0.0.9 全链 E2E 验证；Linux CPU 全量测试未做；多卡调度、GPU 占用清单、非 Ubuntu 发行版与容器环境尚未实测；
- 生成增强改完需手动重启网关和 sidecar 才生效；
- 生成时超分不支持长视频窗口 / Viggle 重绘 / DWD 预设（卡片会自动禁用）；长视频请生成后再用视频超分。
- 生成增强只对 H3 视频任务生效；生成时超分只支持 2×，不支持自定义目标尺寸。
- Qwen-Image 2.1：4K 直出质量下降，产品路径走 2K + RelayVSR；真遮罩局部重绘已接（canvas/mask/denoise；CLI/sidecar 最小 256² 2 步冒烟通过，全尺寸画质待验收）；多图参考编辑尚未系统验收；text encoder `keep` 路径尚未在更大显存卡验证；模型权重适用 Qwen Research License。
- Qwen-Image 2.1 的真遮罩局部编辑已可用（canvas/mask/denoise）；蓝标参考图路线仍保留。
- 长视频 60s / 5090 32G 真机及 720p 以上仍未验收；480p 的 26s / 6 窗实测总耗时约 1045s，画质受 480p 限制。
- 长视频分窗模式的“接缝”目前按实测为准；超长/复杂分镜需要自行验证。参考图拖动排序只改参考顺序，不改变图本身。
- MOSS-Image 在 8GB 卡上 1024² / 25 步 T2I 约 93s、Edit LoRA 1024² / 30 步约 293s；Spectrum 加速预设 T2I 采样 46.18s（1.88×）、总 73.68s，Edit 采样 154.83s（1.85×）。真遮罩局部重绘已接（canvas/mask/denoise；CLI/sidecar 256² 2 步冒烟通过，全尺寸与 Spectrum 组合画质待验收）；Edit LoRA 对不同源图/指令的泛化仍需验证；未实现与 ComfyUI 插件等价的 ER-SDE solver-space bridge；社区模型未系统验证；模型权重适用相应许可。
- Krea 2 在 8GB 卡上 992² / 8 步 T2I 约 22.5s、参考图生成约 43.0s；Raw 52 步预设已内置（992² / 52 步 CFG 3.5 实测 164.3s）；参考图生成是参考条件生成，不是 in-place 改图；真遮罩局部重绘已接（canvas/mask/denoise）；多张参考组合、2K 与 ComfyUI 同 seed 数值对照未系统验证；权重适用 Krea 2 Community License。
- H3 的 `spark` / `stepCache` / `spectral` 为高级性能参数，可能与窗口化、部分调度器或采样器组合不兼容；按预设/引擎实际回退为准。**内置 H3 视频预设默认开启 Spark**（topk=0.2 稀疏注意力），以部分近似换速度，画质/动作细节可能变化，对画质敏感时可复制预设后关闭。H3 预设 CFG > 1 必须填写非空负面提示词；窗口化 MultiDiffusion 与 CFG > 1 组合仍被引擎拒绝；`tela pull` / serve 新接口 / `--stop-preview` 暂未接入。
- 30 系（sm_86）CUDA 内核已编入并通过 cubin/doctor 核验；本次用户冒烟覆盖 Qwen/MOSS/Krea 2 image 与 H3 video，Kevin（4060）未做 30 系真机复测；sm_121 需 ARM64/CUDA 12.9+ 单独构建。
- TaoMate-RefVSR 标注 12GB+ 显存，8GB 卡未实跑；CodecOPSD 需要单独下载 CodecOPSD LoRA 并需要 patched AV 运行库。

## 10. 版本与更新

- 0.0.1 → 0.0.2、0.0.2 → 0.0.3、0.0.3 → 0.0.4、0.0.4 → 0.0.5、0.0.5 → 0.0.6、0.0.6 → 0.0.7、0.0.7 → 0.0.8、0.0.8 → 0.0.9 都可以下载整包覆盖程序文件；`models/`、`data/`、`logs/` 保留。
- 0.0.2 起支持应用内分层更新（只查 AtomGit），0.0.9 继续支持：有新版本时会提示，点击「下载并应用更新」后下载变更文件；资源层（`web/`、`assets/`）热替换，程序层/运行时重启网关后生效，失败可回滚。
- 没有 `manifest.json` 的 Release 会回退为整包下载；也可以手动下载整包覆盖程序文件。
- 完整更新记录：<https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/0.0.9-updates.md>；简短摘要：仓库 `CHANGELOG.md`。
- 长视频卡快速上手：<https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/43-长视频卡快速上手.md>。

## 11. 术语

- `<Picture N>` / `<Video N>` / `<Audio N>` / `<Text N>`：H3 提示词里引用第 N 个参考；`<imageN>`：Qwen 图片编辑预设的参考图标签；
- Ref2VA：全能参考（Reference to Video + Audio）；
- Viggle Remake：保结构的视频编辑/换主体；
- Snapback：Ideogram 4.6 的像素级保背景；真遮罩局部重绘目前已接 Krea 2 / H3 / Qwen-Image 2.1 / MOSS-Image 图片预设；H3 视频遮罩未接。
