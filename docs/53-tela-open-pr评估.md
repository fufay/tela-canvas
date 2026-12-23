# 53 · tela 上游 PR 评估（2026-12-22）

> **2026-12-23 更新**：#507（host-RAM guard reserve 修复）与 #506（参考视频降采样峰值内存优化）已移植进 `feature/upstream-0526` fork，并通过 `test_host_ram_guard` / `test_engine_media`；#504/#512 仍待评估（见下方结论）。

> 范围：<https://github.com/sfumato-ai/tela/pulls> 当前 16 个 open PR，排除已参考使用的 #209（Qwen-Image 2.1）与 #223（Krea 2）。
> 结论：**最值得先拿的是宿主内存相关的 #507 / #504 / #506 / #509**；其中 #507 是 0.5.26 引入的回归，我们 0.0.6 随包正是 0.5.26，32GB Windows + 大 INT8 模型/长视频可能触发假 OOM。新模型家族 #517（Z-Image）可作下一阶段候选；#518/#519 与已有家族重复，#201 体量不适合消费级机器。

## 1. 一页总表

| PR | 标题（简） | 类型 | 规模/改动面 | 对 TelaCanvas 的价值 | 建议 | 与我们的文件重叠 |
|---|---|---|---|---|---|---|
| #507 | fix(os): cap host-RAM guard reserve at what is actually available | 修复 | 2 files, +18/-5 | **高**：0.5.26 回归；32GB 机 + 18.5GiB 权重时 decode 被误判 headroom=0（#497/#501/#502）；修后多出 1.5–1.8GiB 余量 | **P0 先拿** | 无 |
| #509 | fix(os): stop advising --ram-budget when it cannot add headroom | 修复/提示 | 3 files, +59/-5 | 中：`--ram-budget` 是上限不是配额，现在的报错会让用户白调参数；和 #507 配套 | P1（随 #507 一起） | docs/cli.md（我们改过，合并时保留我们的 CLI 说明） |
| #504 | h3: evict DiT before decode in oneshot or tight host RAM | 修复 | 1 file, +31/-22 | **高**：32GB RAM/10GB 显存跑长 INT8/二采时 decode 因 DiT 仍驻留主机内存而 OOM；改后同一任务成功 | **P0 候选** | 无 |
| #512 | fix(h3): reduce host memory pressure during preload and video decoding | 修复 | 18 files, +411/-54 | **高**：启动 preload 13.88GiB 文本缓存导致可用 RAM 0.27GiB；解码/参考加载按顺序释放、必要时驱逐 DiT、帧所有权零拷贝。范围比 #504 大，含 `os`/`qwen3vl`/`codecs` 改动 | P0/P1：先 #504 或直接评估 #512（和 #504 选一个主线，避免重复） | 5 个：engine.cpp / options.h / h3/codecs.cpp / qwen3vl.{cpp,h} |
| #506 | perf(engine): reduce peak host memory usage during video frame resampling | 性能/修复 | 2 files, +17/-6 | **高**：参考视频降采样时同时保留整段 RGB+新缓冲，32GB 机器触发 `read_clip ... needs 0.70 GiB, headroom 0.36`；改后峰值工作集 1609→905MiB（−43.8%），输出字节一致 | **P0 先拿**（小、干净） | 无 |
| #510 | fix(h3): only offer --vram-budget while the cap is the limit | 提示 | 5 files, +81/-13 | 低/中：H3 报错文案纠正，不影响功能 | 可跟 #507/#509 一起 | docs/cli.md |
| #505 | h3: add Temporal State Transport (--tst) | 新功能（质量） | 16 files, +742/-12 | 中/可选：H3 视频去闪烁、保细节的可选开关，默认关；实测 DiT +3.9%，需要改 attention/hot path，且我们改过 h3/options/pack/CMake | 后续评估，不建议现在硬塞 0.0.7 | h3/options.cpp、h3/pack.cpp、CMakeLists（3 个） |
| #517 | Add Z-Image family: Flux-style DiT pipeline with flow-match sampling | 新家族 | 18 files, +2344/-7 | **潜在高**：新的图像模型家族（U-RoPE/Sandwich-Norm、Qwen3-VL layer-34 tap、flux2 VAE）；但 PR 只有代码，未带权重来源/默认 checkpoint（`find_default_ckpt=nullptr`）和 TelaCanvas 所需的预设/下载/UI；且与我们改过的 qwen3vl/ideogram4/vae 有重叠 | 先观察/做可行性验证；作为下一个图像家族候选 | 6 个：CMake、registry、ideogram4/vae.*、qwen3vl.* |
| #519 | Add MOSS image family: hybrid TE unlock, GDN linear-attention layers and flux2 fp32 VAE decode | 新家族（与现有 MOSS 重复） | 40 files, +10766/-26 | 中/参考：独立 MOSS 实现，走 Qwen3.5 hybrid TE + GDN + fp32 flux2 VAE，有 13 个对照 probe 和零像素差测试；但我们已有 `mossimage`（含 Spectrum、Edit、小 VAE）且冒烟通过 | 不整体移植；可借其 fp32 VAE/guidance/schedule 校验思路或做对照测试 | 5 个：CMake、engine.cpp、registry、qwen3vl.* |
| #518 | Add QwenImage family: int8 ConvRot DiT loader and Euler sampling pipeline | 新家族（与 #209 重复） | 23 files, +5219/-1 | 低：另一种 Qwen-Image 路线（int8 ConvRot + 独立 VAE）；我们已基于 #209 落地且实测可用 | 不移植；仅当要重做 Qwen INT8 loader 时参考 | 9 个（qwenimage 目录/CMake/registry 冲突面大） |
| #515 | Fix two MSVC portability issues across seven existing tests | 测试移植 | 7 files, +43/-43 | 低：仅影响在 Windows/MSVC 下编译上游测试（`near` 宏、宽字符路径 printf） | 如果我们跑全量上游 CPU/L0 测试可收；不影响产品 | 无 |
| #516 | Relax flaky bitwise-parity assertion in the multiclip cached-prefix-KV test | 测试稳定 | 1 file, +20/-2 | 低：只放宽一个 L0 测试阈值，避免 cuBLASLt 选核差异误报 | 跑全量测试时再收 | 无 |
| #511 | docs(cli): document four CLI-only flags the option table already accepts | 文档 | 1 file, +4/-0 | 无（TelaCanvas 不直接暴露这四个 CLI flag） | 跳过 | — |
| #201 | feat(magi2): native MAGI-2 Preview (114B mHC MoE...) | 新家族 | 75 files, +16195/-937 | 低：114B 巨型模型，stacked on #197，mergeable dirty；不适合 8GB/消费级 TelaCanvas | 跳过 | 4 个 |

## 2. 分优先级建议

### P0 · 宿主内存修复（建议进 0.0.7 优先处理）

1. **#507**：修复 0.5.26 的 `require_host_ram()` 误杀。项目已有迹象：0.0.7 正在收集 Windows 32GB 用户问题；#507 只改 `core/os/mem.cpp`，不碰我们的自定义文件，风险最小、收益最大。
2. **#509**：`--ram-budget` 提示文案；与 #507 配套，解释“上限不是配额”。
3. **#506**：参考视频 `read_clip` 降采样峰值内存 −43.8%，输出逐字节一致；不动我们的自定义文件，适合直接拿。
4. **#504**：#504 单文件让 `tela render` oneshot 在 VAE decode 前释放 DiT，`tela serve` 只在主机内存不够时懒驱逐；修 32GB/10GB 长 INT8 视频 decode OOM。若后面决定接 #512，需在 #504/#512 之间选主线（两者目标重叠，别重复叠）。
5. **#512**：更完整的 preload/decode/参考加载内存治理（18 文件），但会碰 `engine.cpp`、`h3/codecs.cpp`、`qwen3vl.*` 等我们改过的文件；建议先评估差异，再决定是否替换 #504。

以上都是**上游 open PR，不会随下次同步自动进来**，需要 cherry-pick/移植并回归；建议 0.0.7 至少拿 #507 + #506，然后评估 #504/#512。

### P1 · 可选/提示/测试

- **#510**：H3 `--vram-budget` 文案纠正，可和 #507/#509 一起拿；不改变行为。
- **#505**：TST 去闪烁选项，默认关、+3.9% DiT；涉及 h3 attention 热路径与 options/pack，需专门 GPU 对照（RTX 3080 sm_86 作者数据）。若用户反馈 H3 视频闪烁，再评估。
- **#515 / #516**：只在跑全量上游测试时有价值；不涉及产品功能。若 0.0.7 要跑全量 ctest，再收。

### P2 · 新模型家族

- **#517 Z-Image**：形似 Krea 2/Qwen 的独立图像家族，能复用 Qwen3-VL 与 flux2 VAE；值得做一次可行性/权重来源/许可核查。落地需要新增 family、TelaCanvas 预设/模型下载/提示词模板/许可/测试，工作量和 Krea 2 同量级；PR 未附权重链接，不能直接进发布。
- **#519 MOSS**：和我们的 MOSS 重复，不建议整体替换；可对照其 fp32 VAE decode、hybrid TE/GDN 测试，挑有实际差异的修复验证我们 `mossimage`（尤其是 parity / 浮点舍入 / 无 `comfy_quant` 等）。
- **#518 QwenImage**：和已使用的 #209 重复，跳过。
- **#201 MAGI-2**：114B mHC MoE，非消费级；跳过。

## 3. 已合并但晚于 v0.5.26（下次上游同步自动获得）

这些不是 open PR，但 **2026-12-21 已合入上游 main**，当前我们的 0.5.26 fork 还没有：

- **#500** `feat(h3): lossless latent --extend and continuous multi-latent tela decode`：无损 AV latent 续接 `--extend`、`tela decode` 连续多 latent 解码；和 TelaCanvas 续接/长视频非常相关，建议下次同步 tela main 时重点回归。
- **#499** `feat(h3): add asymmetric prefix noise augmentation (--prefix-noise-aug)`：可选 H3 前缀噪声增强，默认 0 保持 bit-exact；对续接/窗口链的接缝质量可能有用。
- #500/#499 已在上游 main（2026-12-22 查询 main head `1e3c35d…`），不属于 v0.5.26 release；不要和 open PR 混在一起 cherry-pick，等下一次合并上游更省事。

## 4. 结论

- 真正对当前 TelaCanvas（0.0.6 / tela 0.5.26）有直接价值的是 **#507、#509、#506、#504、#512**，核心都是宿主内存/低内存稳定性；其中 **#507 是 0.5.26 的回归修复，优先级最高**。
- 下一个模型家族候选是 **#517 Z-Image**，但需要先确认模型权重/许可与 TelaCanvas 产品工作量；#519/#518 与已有 MOSS/Qwen 实现重复，#201 MAGI-2 不可行。
- #505 TST 可作为后续 H3 画质选项观察；#510/#515/#516/#511 属于提示/测试/文档层，按需。
