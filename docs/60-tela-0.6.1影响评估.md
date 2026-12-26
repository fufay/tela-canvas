# 60 · tela 0.6.0 / 0.6.1 对 TelaCanvas 的影响评估

> 记录：2026-12-26。状态：**仅评估；未合并、未构建、未部署、未改 TelaCanvas 业务代码**。当前随包/线上运行版本仍是 fork 的 0.5.26（`feature/ace-music` 线）。
>
> **2026-12-26 后续**：用户已确认“必须跟进上游”；已创建隔离升级 worktree `_build/tela-upgrade-061`（分支 `feature/upstream-061`）并开始 merge v0.6.1，当前冲突/迁移进行中，发布线未动。
>
> 上游范围：<https://github.com/sfumato-ai/tela/releases/tag/v0.6.0>、<https://github.com/sfumato-ai/tela/releases/tag/v0.6.1>。
> `v0.5.26 (653beed9, 12-21) → v0.6.0 (13a2268c, 12-25) → v0.6.1 (f606750b, 12-25)`：25 个提交、490 个文件（+53,406 / −9,661）。拉取时 `origin/main` 已与 v0.6.1 一致，没有 v0.6.1 之后的提交。
>
> 评估基线：`_build/tela-ace` 的 `feature/ace-music` HEAD `5c5dd97`；相对 v0.5.26 有 47 个自有提交；上游没有我们的 `qwenimage / mossimage / krea2 / qwen35 / yue2 / ace_music` 六个自定义家族。
> 证据：`_build/tela-061-eval/`（上游提交、文件清单、merge-tree 输出等）。
> 此前评估：docs/52（0.5.26 合并）、docs/53（#499/#500/#506/#507 等上游 PR）；本次 #499/#500 与 #506 已正式进入 0.6.0，#507 的 host-RAM guard 路径已被后续内存重构替换。

## 1. 结论

- **值得升级，但这不是小补丁，应该按一次大版本重构来安排。** `0.6.0` 是 Waves 级重构（内存账本、帧流式解码、WDDM/WSL2、tokenizer 等），`0.6.1` 接着收尾和修 bug；总改动 25 个提交、490 个文件。
- **C ABI 仍是 v5**：`native/include/tela/engine.h` 只改 `TELA_VERSION`，`tela_inputs/tela_outputs` 和导出函数没有变化。因此接口上旧 sidecar/Go 不需要跟着改；但引擎必须重建，且我们的自定义家族要做源码迁移。
- **最大的直接收益**：H3/RelayVSR 流式解码降低主机内存（官方 PR 在 RTX 3090 E1 实测 15,064 MiB → 1,076 MiB）、统一的宿主/显存/WDDM/WSL2 容量判断、cu128 热 spill 清零、H3-Image 二采 sheet 修复、UTF-8 路径修复、INT8 量化元数据/scale 兼容修复、C ABI 并发锁与错误隔离修复。
- **最大的成本**：上游删除了 `models/common/tokenizer.*` 和 `models/common/vram.*`；我们的自定义模型（Qwen-Image / MOSS / Krea2 / YuE2 / ACE）依赖旧接口。`merge-tree` 有 **12 个文本冲突**（其中 3 个是 tokenizer 的 modify/delete），此外还有大量“不冲突但编译不过”的语义迁移。
- **建议**：先在独立升级分支（例如 `feature/upstream-061`，基于当前 `feature/ace-music`）做时间盒合并与编译验证；确认自定义家族全部通过后，再决定切换。不要把 v0.6.1 直接合进当前发布线。若只做零散 cherry-pick，多数高价值修复依赖 Waves D/E/F 的底座，收益/风险不如完整迁移。

## 2. 上游发布内容

### 2.1 0.6.0（17 个提交）

- **内存/低显存基础（Waves D/E/F/G）**：
  - Wave D：checked math、NVML 客户端（SEH/TDR）、WDDM/WSL2 单一真相、HostCapacity、NTFS/WDDM Heap 修正（#542）。
  - Wave E：统一 `MemoryLedger`/`MemoryGrant`，全部 VMM/arena/pinned/ring 分配接入账本，删除 legacy `vram::` raw 查询（#545）。
  - Wave F：CUDA-free `memory_plan`、H3/RelayVSR 的流式 `FrameSink`、serve 驱逐/重载生命周期（#546；关闭 #497/#501/#502）。
  - Wave G：ControlNet Ring streaming（#465）、cu128 热 spill 清零（#326）、100× 矩阵/分配追踪（#551）。
- **H3 功能**：
  - `--prefix-noise-aug`（#499，默认保持 bit-exact）。
  - 无损 latent `--extend` 与连续多 latent `tela decode`（#500）。
  - H3 图像模型二采的 sheet 尺寸保持（#549，#557）。
- **Bugfix 与服务**：
  - Wave C（#541，合并多个 P0）：中文/Unicode 路径修复（#537/#511/#516）、参考视频原地压缩（#506）、CodecOPSD 图像-only gaze（#503）、INT8 scale 读取器与 scalar OOB 修复（#525/#531）、sm_86 INT8 GEMM/RelayFlashVae 回归（#514）、H3 40Hz 音频试验/告警（#523）。
  - serve/shots reset 修复（#544；TelaCanvas 不走 tela serve）。
  - UTF-8 路径、C ABI 锁定等还延续到 0.6.1。
- **Tokenizer/文本（0.6.1 收尾）**：utf8proc/Unicode/pretokenize 1:1 移植（#554）、多线程 EncodePool tokenizer（#556）。
- **注意**：#523 虽然标题带 H3 40Hz，但生产音频实现没有修改（只有测试、告警与日志）；不要把它当作音频音质修复。`#527` 的 `VideoWriter` 音频裁剪修复也只覆盖会走 tela 自身 VideoWriter 的路径。

### 2.2 0.6.1（8 个提交）

- Wave H1a/H1b/H1c（#553/#555/#559）：死代码清理、kernel/core 去重、无状态 clone 去重、test-only kernel 迁移等；主要影响代码结构和构建目标。
- Wave I1/I2（#554/#556）：新的文本/tokenizer 子系统（`native/src/text/`、`native/third_party/seppia_text`），并移除旧 `models/common/tokenizer.*`。
- Wave H2（#557）：7 个审计修复 + H3 图像二采 sheet 修复；包括 Ring/Pinned 的事务性重新 pin、Ring teardown 修复、DiT graph hash 覆盖、HTTP serve 安全/一致性、**C ABI v5 两层锁 + thread_local `tela_error` + 锁定无关的 preview/cancel**、长 PCM trim、CodecOPSD 日志、FrameSink 状态机、VAE tile 边界/ramp 权重等。
- Wave M1（#558）：统一 WDDM/WSL2 判定、CMA/DXGI/NVML 加固与 admission 安全；这是对 Wave D 的进一步收敛。
- #561：版本串 0.6.1；修正 OOM report 的 live PID 碰撞。
- 无新增模型家族，也无 C ABI 结构/导出变化。

### 2.3 发行形态

- 每个版本同时提供 Linux/Windows 的 `cu134`（推荐）和 `cu128`（兼容）包，以及 `libtela_w4a4` 等独立产物；`TELA_VERSION` 变为 0.6.1，ABI 仍为 v5。
- TelaCanvas 当前 Windows 构建是 **CUDA 12.8**，可继续走 `cu128`；上游建议 `cu134` 不是强制升级条件。
- 正式发布包缺少我们的自定义模型家族，且我们发布口径包含 `sm_75/86/89/120`；升级后仍必须**从我们 fork 源码自行构建**，不能直接用上游包替换 `tela.dll`/`tela.exe`。

## 3. 对 TelaCanvas 的直接价值

| 变化 | TelaCanvas 相关性 | 说明 |
|---|---|---|
| Wave F 流式 FrameSink 与 H3 host RAM 降低 | **高** | 官方 PR 在 RTX 3090 E1 测得主机 RSS 15,064 MiB → 1,076 MiB（−92.9%）；对 8GB/32GB 机、长视频和多卡同时加载模型很有价值。 |
| Wave D/E/M 内存账本、HostCapacity、WDDM/WSL2 真相、NVML 加固 | **高** | 直接改善 Windows/WSL2 的宿主内存、pin、显存预算判断；我们的 Go 侧 WDDM 外部进程误判修复是自己的一套逻辑，**仍需要保留**。 |
| cu128 hot spill 清零（#326/#551） | **高** | 我们 Windows 构建正是 cu128；主要影响 sm_86/sm_89 INT4 swiglu 等路径，需在实际卡上做速度/显存回归。 |
| H3 图像模型二采 sheet 尺寸修复（#549/#557） | **高（若用 H3-Image 二采/参考）** | 修复 stage2 在 `sheet_megapixels` 未设置时丢 sheet 尺寸；TelaCanvas 图片二采和 H3-Image 需要回归。 |
| UTF-8/Unicode 路径修复（#537/#557） | **高** | Windows 下中文用户名/安装路径/模型目录的加载问题；目前我们的用户环境常见中文路径，升级后应专门回归。 |
| INT8 scale 读取、`_quantization_metadata` 兜底（#525/#531/#498） | **高** | 相容更多社区/转换量化权重；与我们模型下载 registry 的多来源 safetensors 直接相关。 |
| C ABI v5 并发锁/thread_local error/预览/取消（#557） | **中高** | 我们的 sidecar 正好用 C ABI 做预览、取消和错误获取；接口不变，但需用真实 sidecar 协议回归。 |
| CodecOPSD 图像-only gaze 修复（#503） | **中** | 若使用 CodecOPSD 参考剪枝/图像 VAE sheet 组合会受益。 |
| Tokenizer EncodePool 多线程与 Unicode（#554/#556） | **中（性能）** | 冷启动 prompt 编码可能变快；同时也是自定义家族最大的迁移点之一。 |
| H3 `--extend` 无损 latent、连续 decode、`--prefix-noise-aug`（#499/#500） | **中（功能/后续）** | 我们的续接通过 `extend=<视频>` C ABI 选项；升级后必须回归续接/长视频。latent extend 是否要暴露给画布是后续产品决定。 |
| `#527` 音频裁剪 | **低-中** | sidecar 自己用 ffmpeg 编码原始 PCM，不直接走 tela VideoWriter；超分/CLI 路径可能受益。 |
| `#544` shots reset、`#557` serve 安全、ControlNet Ring | **低** | 我们不用 tela serve、多 shot 或 ControlNet；不构成升级理由。 |
| H3 40Hz（#523） | **不要把当 bugfix 期待** | 生产音频代码未改；是测试/告警层面的工作。 |

## 4. 对自定义 fork 的合并影响

### 4.1 文本冲突（`git merge-tree --write-tree --name-only HEAD v0.6.1`）

两个分支的共同祖先是 **v0.5.26 (`653beed9`)**。当前 HEAD 与 v0.6.1 的文本冲突共 12 个文件：

```text
native/CMakeLists.txt
native/src/core/check.cpp
native/src/core/os/mem.cpp
native/src/engine/engine.cpp
native/src/engine/media.cpp
native/src/engine/options.h
native/src/models/common/tokenizer.cpp   (modify/delete: 上游删除)
native/src/models/common/tokenizer.h     (modify/delete: 上游删除)
native/src/models/common/tokenizer_load.cpp (modify/delete: 上游删除)
native/src/models/h3/codecs.cpp
native/src/models/h3/options.cpp
native/src/models/ideogram4/vae.cpp
```

这 12 个只是 **文本冲突**；`native/src/models/common/vram.*` 被上游删除而我们的自定义源码仍引用，它不会都出现在 merge-tree 冲突里，但会在编译时爆出来。

### 4.2 非冲突但会阻断编译/行为的迁移

- **Tokenizer 迁移**：上游把旧 `tela::text_encoder::Tokenizer` 换成新 `tela::text::Tokenizer`，并删除 `models/common/tokenizer.*`。我们的自定义家族中至少 **11 个文件**仍包含旧头文件（QwenImage、MOSS、Krea2、YuE2、ACE）。ACE 还使用了旧 tokenizer 上的自定义 `decode_keep_special`，新 API 没有直接等价函数，需要补实现或在新 tokenizer 层加兼容封装。
- **VRAM/宿主内存迁移**：旧 `models/common/vram.*` 被 `gpu/memory_plan` / `MemoryLedger` 取代；自定义家族至少 **4 个文件**直接包含旧 `vram.h`。我们之前移植的 **#507 (`require_host_ram` reserve cap)** 所在文件 `core/os/mem.cpp` 已被上游替换/删除该路径；升级时应放弃重复补丁，避免两套宿主管控叠加。
- **#506**：我们已移植，上游也有同样修复；合并时保留上游版本即可。
- **CMake / registry / engine options**：自定义家族的源文件列表、family 注册、canvas/mask/denoise 通用选项需要重新对齐；Wave B 的 CMake/测试重构也会带来目标名和测试布局变化。
- **语义验证**：即使编译通过，也必须验证自定义家族的 T2I/Edit/LoRA/二采/长视频、ACE/YuE2 音频，以及 H3 的 `extend` 选项。
- 我们相对 v0.5.26 有 47 个自有提交；仅 `native/src/models` 的引擎差异就有 178 个文件、约 2.1 万行新增，其中大部分是自研模型家族。这次升级的工作量明显高于 0.5.26（当时只有 2 个文本冲突）。

### 4.3 不能直接用上游 release 二进制

- 上游 v0.6.1 的 Windows/Linux 包不含我们的 `qwenimage/mossimage/krea2/yue2/ace_music` 家族；
- 正式包是否覆盖 `sm_75` 不是我们能依赖的口径，TelaCanvas 自己的发布要求是 `sm_75;86;89;120`；
- 因此升级 = **在本 fork 合并上游 + 重新构建**，不是替换两个运行时文件。

## 5. TelaCanvas 其他面的影响

- **sidecar / C ABI**：ABI v5 未变，`engine.h` 仅版本串改变；旧 sidecar 的 `open/render/cancel/free/shutdown` 接口不需要重写。但 #557 改了锁与 `tela_error` 的线程语义，新版库必须用真实 sidecar 协议做烟雾和并发回归。
- **Go 网关**：不直接依赖引擎内部；升级后只需更新 `capabilities.TelaVersion`/文档，并确认 `--extend` 等引擎选项行为。若未来暴露 `--prefix-noise-aug` 或连续多 latent decode，才需要 UI/API 改动。
- **多卡空闲调度**：按卡 worker 和 `nvidia-smi` 外部进程判定逻辑不变。新内存账本/WDDM/WSL2 修正会改善每个 sidecar 的显存/宿主内存行为，不会改变我们“一卡一任务”的调度语义。
- **Windows WDDM**：上游改的是引擎内部显存/宿主内存判断；我们的 Go `parseGPUProcesses` 修复（忽略 `N/A`/0 的图形进程）仍然必要，两者不是同一层。
- **Linux 编译**：Linux 侧继续等待用户开机；上游 v0.6.1 有官方 Linux 构建可供对照，但我们的 fork 仍要按自定义家族构建。ABI v5 不变，之前写的 sidecar Linux loader 方向不受影响；如果先升级引擎，Linux 构建应基于升级后的 fork 进行。
- **许可/合规**：tela 仍为 BUSL-1.1 分发；没有新增模型家族/权重依赖；升级后继续沿用现有 NOTICE/许可文件。
- **发行/版本**：`VERSION` 当前 0.0.8，Tela 版本串仍是 0.5.26；升级成功后需要同步 `capabilities`、`docs/33`、README/CHANGELOG/FEATURES 等，且要重跑全架构 doctor 和真实生成回归。

## 6. 建议

1. **暂不直接合并进发布线**：另开 `feature/upstream-061`（从当前 `feature/ace-music`/`5c5dd97` 出发），只做升级验证；当前发布线保持不动。
2. 先做**时间盒编译与迁移 spike**：合并 `v0.6.1` → 解决 12 个文本冲突 → 先让 H3/Ideogram/RelayVSR 等上游家族编译 → 再迁移 QwenImage/MOSS/Krea2/YuE2/ACE 的 tokenizer、vram/memory_plan 与选项。
3. 构建参数沿用 `-DCMAKE_CUDA_ARCHITECTURES="75;86;89;120"`、CUDA 12.8；升级后跑 CPU 测试、doctor 校验和真实 GPU 回归（至少 H3 图/视频/续接/二采、QwenImage、MOSS、Krea2、YuE2、ACE）。
4. 用**现有 sidecar**（ABI v5）对新 `tela.dll` 做加载、渲染、取消、预览回归；再决定是否更新 sidecar/TelaCanvas 的版本与文档。
5. 若时间/人力不允许完整迁移，再考虑只摘少量低耦合 bugfix；但 Waves 是高耦合重构，**不建议把 cherry-pick 作为首选长期方案**。此前 docs/53 已指出 #499/#500 已在 0.6.0 里；#506 已有；#507 的宿主 guard 已被新内存架构覆盖。
6. 评估时不修改 `features/*` 分支、不部署、不提交；2026-12-26 用户确认后已开工，实施结果见 §8。

## 7. 证据与限制

- 上游 tags 已拉取到 `_build/tela-ace`（以及 `_build/tela-upstream-0522`）仅用于对比：
  - `v0.6.0`：`13a2268cf752046bc14068cd9a1cd5d00e46167e`
  - `v0.6.1`：`f606750be9eb8a3dc5a6f14f314ebca2c767b374`
  - merge base：`653beed99c32d467e848fbab55383c0b1ef86e99`
- `git diff --shortstat v0.5.26..v0.6.1`：`490 files, +53406/-9661`。
- merge-tree 输出在 `_build/tela-061-eval/merge-tree-v0.6.1.txt`；冲突清单、上游提交/文件清单、自定义差异统计同目录。
- 评估时未合并、未运行构建/测试、未启动或修改任何服务；上述“收益/影响”来自上游 release/PR 说明和本地 diff/merge-tree 分析。实际实施与验证结果见 §8。



## 8. 升级实施进展（2026-12-26）

> 本节是评估完成后的实施记录。**2026-12-26 已热升级并部署 kevin 生产；TelaCanvas 版本保持 0.0.8，未重新打包正式 0.0.8 安装包。**

- **分支与提交**：在 `_build/tela-upgrade-061` 建 worktree，分支 `feature/upstream-061`；合并 `v0.6.1` → `58b8365`，自定义家族迁移 → `38ae728`，测试适配 → `b6ba406`，MSVC 19.39 ICE/过时断言规避 → `a339199`/`b89a622`/`c42f476`，选项元数据修复 → `6c78191`/`564b806`。12 个冲突全部解决；旧 `models/common/tokenizer.*`、`vram.*` 删除；自定义家族改用 `tela::text::Tokenizer`、`core/capacity.h`/`core/checked.h`/`gpu/memory_plan.h`，并补本地 `tokenizer_dir.h` 与 ACE 本地 bias kernel；H3/Ideogram 的 `canvas/mask/denoise` 解析走通用引擎路径，但家族 OptionDef 元数据按上游恢复，QwenImage/MOSS/Krea2 也补充了 canvas 元数据。
- **Windows 构建**：kevin `E:\tela-upgrade-061`，CUDA 12.8、`75;86;89;120`；`tela.dll` 242,928,640 B sha256 `7D10CA71B46EC39B2BD2BF47323A0594D400B5C804F64C2E37DA5F0CFF3240E9`，`tela.exe` 244,296,704 B sha256 `600CFC9037DC958372226AC8FF5B6F60B95DA49FBF2D5FB0678B1CDD79408F39`；`--version` = `sfumato tela 0.6.1 (abi v5)`；doctor `build.cuda_architectures=75,86,89,120`、`kernel_image_ok=true`。
- **生产部署（2026-12-26）**：用户确认后热升级 kevin `E:\TelaCanvas`，TelaCanvas 版本号保持 0.0.8。备份 `backup-before-tela061-20261226_120255`；替换 gateway.exe（`ec4b7e1e…`）、runtime/bin/tela.dll（`7D10CA71…`）、tela.exe（`600CFC90…`）、assets/capabilities.json（`940FC4AA…`）；web/sidecar/presets/VERSION 未改。部署时 gateway/sidecar/tela 未运行，未启动服务；生产 `tela.exe --version` = `sfumato tela 0.6.1 (abi v5)`，doctor `ok=true`；根目录 README/FEATURES/CHANGELOG/INSTALL 同步并替换。**0.0.8 正式安装包未重打**。
- **CPU/ABI 测试**：上游全量 CPU **132/132** 通过（含自定义 21 项、`c_abi_smoke`、`h3_av_latent`、`engine_serve`、`ideogram4_cpu`；H3-Image sheet 二采由 `latent_upscaler_cpu` 覆盖）。
- **GPU/协议/E2E 验证（RTX 4060 Laptop 8GB，模型只读）**：Qwen-Image 512²/8 步 18.5s；MOSS-Image 256²/4 步 45.7s；Krea2 512²/8 步 16.6s；YuE2 5s 36.3s；ACE 1s 33.6s（真实权重）；H3-Image 256²/2 步 49.9s（最终构建 21.1s）；H3 FastH3 视频 49 帧/256² 73.2s；H3 续接 124 帧 52.2s；H3 视频 3D split 二采 256→512/22 帧 42.4s。旧 sidecar 真实协议通过 open/ready、render/done、3 个 preview 事件、free/freed、shutdown/bye 与 cancel/cancelled。TelaCanvas 临时网关（0.0.8 + 新 `tela.dll` + 旧 sidecar，临时端口/数据目录）Qwen 512² job completed，PNG 326,764 B/512²，`/` 返回 200；未触碰生产服务/数据。烟测产物副本在 `_build/tela-061-eval/smoke/`，kevin 原目录 `E:\tela-upgrade-061\smoke`。
- **状态**：升级与生产部署完成；TelaCanvas 版本号保持 0.0.8，未重新打包正式 0.0.8 安装包；Linux 编译仍暂停。
