# 47 · tela v0.5.25 影响评估

- 评估日期：2026-12-19
- 上游：`v0.5.25`（2026-12-18T17:04:09Z 发布），`v0.5.24...v0.5.25` 共 4 个提交、60 个文件
- 结论状态：**已合并并部署（2026-12-19）；TelaCanvas 侧完成版本对齐，用户冒烟测试待做**
- 参考：<https://github.com/sfumato-ai/tela/releases/tag/v0.5.25>、<https://github.com/sfumato-ai/tela/compare/v0.5.24...v0.5.25>

## 1. 版本层面

- `TELA_VERSION` 0.5.24 → **0.5.25**；`TELA_ABI_VERSION` **仍是 5**，C ABI 未变。TelaCanvas 的 sidecar/Go 网关不需要改协议。
- 官方提供 CUDA 12.8（cu128）和 CUDA 13.4（cu134）两套；cu134 需要 R580+ 驱动。kevin 当前驱动 621.01，版本上支持 cu134，但 TelaCanvas 线上 runtime 与我们的 fork 构建仍使用 CUDA 12.8；本次不建议顺带切 cu134。
- 官方 release 二进制不含我们 fork 的 Qwen-Image 2.1 / MOSS-Image 支持，**不能直接替换线上 tela.dll/tela.exe**；要先把 v0.5.25 合入 `feature/mossimage-int8` 再重编。

## 2. 四个上游变更

### 2.1 [PR #458](https://github.com/sfumato-ai/tela/pull/458)：H3 Spark + Spectral 分块音频嗡声、分块 attention 统计修复

- 修复在 `qkv_chunk=ON` 时，Spark 仅用 chunk 0（text tokens）估计 V peak、错误裁剪音频 V 的根因。
- 同时修复 chunked Dense attention 只从 chunk 0 计算/复制 `k_mean`、以及 per-tile `mma_int8` V peak 的问题。
- 还修了 Spark `--reuse` Q sampling、multi-window `qkv_stats_valid`、`spark_eligible` 浪费显存、ReblockCache D2H 重叠（9GB streamed DiT 约快 11.3%）。
- **对 TelaCanvas**：TelaCanvas 内置 H3 预设均未开启 `spark`，且未设置 `spectral`，所以“Spark + Spectral 嗡声”这个特定组合默认不触发。但 chunked attention 统计修复会影响 H3 长片段/低显存下自动 `qkv_chunk` 的路径，属于条件性收益，需用 TelaCanvas 的长 H3 预设实测。自定义预设若同时打开 spark + spectral，会直接受益。

### 2.2 [PR #461](https://github.com/sfumato-ai/tela/pull/461)：fast-path 契约/守卫 + 8 个真实慢路径修复

上游 RTX 4090 实测（均为像素级 parity `PSNR=∞`）：

| 模型/场景 | before | after | 变化 |
|---|---:|---:|---:|
| RelayVSR ×2（73f） | 3.92 s | 3.27 s | -16.6% |
| SeedVR2 7B ×2 | 6.55 s | 4.22 s | -35.6% |
| Ideogram 4.6 INT8（1536×2048） | 14.67 s | 12.52 s | -14.7% |
| MiniMax-H3 Ref2VA INT8（73f） | 45.18 s | 44.62 s | -1.2% |

修复点包括：RelayVSR/SeedVR2 的每步 pageable H2D 改为 pinned ring；Relay/SeedVR2/Flux2 VAE/Ideogram4 的 scratch 改为单调 `ensure_scratch`（不再每块 `cudaFree/cudaMalloc` 并清 graph cache）；Ideogram4 预分配 scratch、静默 eager fallback 记录；H3 `dwd_cap_arena` 移出 denoise 循环；Qwen3-VL 元数据 H2D 用单个 sync guard 批量拷贝，修复栈上 vector 异步拷贝生命周期风险。

**对 TelaCanvas**：
- TelaCanvas 有 RelayVSR（默认超分）和 SeedVR2 3B/7B 超分选项，`internal/jobs/upscale_runner.go` 直接调用 `tela.exe render --upscaler ...`，因此这是**最直接、最实在的收益**。
- TelaCanvas 有 Ideogram 4.6 T2I/Edit 预设，预计受益于约 15% 的 Ideogram Dit 加速。
- Qwen-Image 2.1 使用 Qwen3-VL 文本编码器，Qwen3-VL 的 H2D 生命周期修复直接覆盖它（也覆盖 Ideogram4 的 Qwen3-VL 路径）；这是稳定性修复，不是新功能。
- H3 的 `dwd_cap_arena` 和 chunked/reblock 修复对长视频有部分性能/质量收益；Spark 相关默认预设不开启。
- 新增的 `--strict-fastpath` / `TELA_STRICT_FASTPATH`、`/health` 的 perf JSON、nsys/perf_lint guards 主要服务 CLI/CI/HTTP serve；TelaCanvas 走 sidecar C ABI，当前无法直接看到这些信息。`strict-fastpath` 可以作为以后的诊断选项，但不是本次收益点。

### 2.3 [PR #462](https://github.com/sfumato-ai/tela/pull/462)：只读 HuggingFace Hub 缓存回退

- 在 `$COMFYUI_MODELS` 之后增加 `$HF_HUB_CACHE` / `$HF_HOME/hub` 等只读回退，支持裸文件名、`org/repo[@rev][/subpath]`、`hf://`/HuggingFace URL 的本地缓存命中。
- **关键限制：`--models <dir>` 下忽略 ComfyUI 与 HuggingFace 回退。**
- TelaCanvas 现在总是给 sidecar 传 `models=<modelRoot>`（`internal/app/app.go`），超分 CLI 也传 `--models`；因此当前 TelaCanvas **用不上**这个回退。它更适合直接使用 `tela` CLI、或未显式指定模型根的用户。
- 同 PR 的模型解析重构（多 folder 的 `resolve_model`）属于内部健壮性改进，TelaCanvas 的显式路径/裸文件名调用应保持兼容。

### 2.4 [PR #463](https://github.com/sfumato-ai/tela/pull/463)：版本号 0.5.25

无功能变化。

## 3. 对 TelaCanvas 的收益排序

| 能力 | 收益 | 说明 |
|---|---|---|
| RelayVSR / SeedVR2 超分任务 | **高** | 上游 -16.6% / -35.6%；TelaCanvas 的 upscale runner 直接走 tela CLI，能在 4060 上重测 |
| Ideogram 4.6 T2I/Edit | 中高 | 上游 Ideogram Dit/VAE scratch 优化，约 -14.7% |
| Qwen3-VL 相关（Qwen-Image 2.1、Ideogram4） | 中 | H2D 生命周期/批量拷贝修复，提升稳定性 |
| H3 长视频/低显存 | 中（条件性） | chunked attention 统计修复；Spark+Spectral 特定组合需要用户开启 |
| MOSS 自定义分支 | 低-中 | 共享 Flux2 VAE 的 `ensure_scratch` 能减少预览/分块的 scratch 重分配；上游没有 MOSS 模型改动 |
| HF Hub 缓存 | **当前几乎无** | TelaCanvas 显式传 `models=`/`--models`，回退被禁用；除非以后调整模型根策略 |
| strict-fastpath / perf guards | 开发/诊断价值 | 运行期不改变 TelaCanvas UI；可后续接入诊断 |

## 4. 合并与适配成本

- 需合并进 fork，再构建；不能直接用官方 release 替换。
- 我们的 `feature/mossimage-int8`（HEAD `ab18235`，已合 v0.5.24）与 v0.5.25 有 4 个已提交文件重叠：`docs/cli.md`、`native/CMakeLists.txt`、`native/src/engine/engine.cpp`、`native/src/models/h3/options.cpp`；另有工作树 `native/CMakeLists.txt` 的测试目标改动。检查后两边的改动位置基本不同（Qwen/MOSS 库和测试 vs 上游新测试/解析/硬路径），预计冲突很少，但合并前应先提交/保存当前未提交的 MOSS/Qwen 修复。
- `TelaCanvas` 需要把 `internal/capabilities/capabilities.go` 的 `TelaVersion` 从 `0.5.24` 改为 `0.5.25`（以及相关文档/版本说明）；ABI 5 不变，sidecar 无需更新。
- 合并后用 CUDA 12.8 重建 `tela` + `tela-cli`，重新打引擎包。回归至少包括：MOSS T2I 四视图、MOSS Edit、Qwen-Image 1024、RelayVSR/SeedVR2 超分、Ideogram4、H3 长片段（有无 spark/spectral 各一组）。
- 可选后续：kevin 驱动支持 cu134，且上游推荐 cu134；但 TelaCanvas 当前 runtime 是 cu128，切 cu134 需要 CUDA 13.4 工具链和 runtime DLL 一起换，不建议与这次合并捆绑。

## 5. 结论

**建议合并 v0.5.25。** 它是 v0.5.24 之后仅 4 个提交的小版本，ABI 不变，合并风险低；对 TelaCanvas 的直接影响集中在超分（RelayVSR/SeedVR2）和 Ideogram4 性能、Qwen3-VL 稳定性，以及条件性的 H3 长视频质量修复。对 MOSS 本身没有上游新模型改动，但有共享 VAE scratch 的小收益。HF 缓存回退在 TelaCanvas 当前“显式 models 根”的调用方式下基本无效。

建议顺序：先完成当前 0.5.24 `tela-qwen-moss` 引擎包的验证/交付；再提交现有未提交修复，合入 v0.5.25，更新版本号并重建，最后用 TelaCanvas 的超分/长 H3/Qwen/MOSS 回归决定是否替换线上引擎。


## 6. 实际合并与部署（2026-12-19）

- 合并：先在 `feature/mossimage-int8` 提交当前 MOSS/Qwen 修复（`555c228`），再合入上游 tag `v0.5.25`；合并提交 `638463c`（父 `555c228`、`864dd15`）。上游 60 个文件全部合入，无冲突；`docs/cli.md`、`native/CMakeLists.txt`、`engine.cpp`、`h3/options.cpp` 四处重叠均为自动合并。
- 构建：`E:\tela-fork-0524\build`，CUDA 12.8；`tela` + `tela-cli` 成功。`tela.dll` 55,886,848 B SHA256 `b69c2f576f598aa65167c23a11bf6469d82fa260d4dcdd262e602e0205afab87`；`tela.exe` 57,107,456 B SHA256 `513d6cbabcfe795d16f28bdba6e74ff1e528ed5fbcadb309a6f9cec1bbd10c5d`；`tela.exe --version` = `sfumato tela 0.5.25 (abi v5)`。
- TelaCanvas 对齐：`internal/capabilities/capabilities.go` 的 `TelaVersion` 0.5.24→0.5.25、`UpdatedAt`→2026-12-19；重建 Windows gateway 与 `assets/capabilities.json`。HF 缓存回退没有接线（TelaCanvas 显式传 `models=`/`--models`，回退被禁用）；`strict-fastpath`/perf 也不走 sidecar；未改内置 H3 预设的 spark/spectral 默认值。0.5.25 的引擎侧热路径/质量修复通过现有 CLI/sidecar 自动生效。
- 部署到 kevin `E:\TelaCanvas`（备份 `E:\TelaCanvas\backup-before-0.5.25-20261219_150611`）：`gateway.exe` SHA256 `a04f3fdd9785342e5fc34f259de94ff7fd0a91716a33e66a722709bab5b4f7bb`、`assets/capabilities.json` SHA256 `c6be050b5914268a9425743a8fbed934a9b962f21028d0641a585c180ada56c0`、`runtime/bin/tela.dll` 与 `runtime/bin/tela.exe` 如上。ABI 仍为 5，sidecar 未更新。
- 部署时没有 `gateway`/`tela-canvas`/`tela-sidecar` 进程；`TelaCanvasPanel.exe` 保持运行。未启动服务，等用户冒烟测试。
- 部署后核验：线上 `tela.exe --version` = `0.5.25 (abi v5)`；`capabilities.json` 的 `telaVersion=0.5.25`、`updatedAt=2026-12-19`；用线上 `tela.dll` 做 sidecar open/ready/shutdown 加载检查通过。用户之前指定不做 0.5.24 的 Qwen/MOSS 完整回归，本轮也未跑生成任务，交给用户冒烟。
