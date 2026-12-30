# 65 · tela v0.6.3 升级（seppia tokenizer / LoRA gating）

> 记录：2026-12-30。状态：v0.6.3 已合入 fork；Windows（kevin）CUDA 13.4.3 构建、CPU 回归、GPU 烟测、旧 sidecar 协议与 TelaCanvas 0.0.9 网关 E2E 通过；AutoDL（RTX 5090）Linux CUDA 13.4 构建、GPU 烟测与 TelaCanvas 0.0.9 Linux 暂存 E2E 也通过；Linux **0.0.9 发行包已生成并部署到 AutoDL `/root/TelaCanvas`**（备份保留，生产网关未启动）；**TelaCanvas 0.0.9 已发布（2026-12-30），kevin 生产暂未热升级**。
> 上游：v0.6.3 正式 Release（tag `2fad9cd`，2026-12-30）。fork 分支 `feature/upstream-063`（工作树 `_build/tela-upgrade-063`），合并提交 `3e7f1bc`，后续提交 `5a87ed2`、`55a85b2`。
> 证据：`_build/tela-063-eval/`（构建/回归日志与脚本）。

## 1. 结论

- v0.6.3 已正式发布，按之前的约定合并；C ABI 仍 v5，旧 sidecar/Go 协议兼容；**没有新增内置模型家族**，`internal/modeldownload/registry.go` 与 `docs/30` 不需要新增条目。
- 与 TelaCanvas 直接相关的上游变化：tokenizer 统一到 `seppia::text::Tokenizer`（原 `native/src/text/tokenizer.*` 删除）、LoRA 通用 `:sigma=`/`:blocks=` gating、MAGI-2 Wave M0/GQA/sinks/3D LoRA & VAE 底层原语、serve 图片 SSE 预览与断连取消（TelaCanvas 不用 `tela serve`）、`TELA_VERSION` 迁到 `include/tela/version.h`。
- 合并的文本冲突只有 `native/src/lora/types.h` 与 `native/src/lora/stack.cpp`；主要工作量在自定义家族从旧的 `tela::text::Tokenizer` 迁移到 `seppia::text::Tokenizer`，以及 ACE Music / YuE2 嵌入 tokenizer 的 Qwen2 pre-tokenizer 兼容。

## 2. 上游 v0.6.3 变化

`v0.6.2 → v0.6.3` 约 160 个文件、+9,032/−4,977，7 个提交：

- `#615`：serve 通过 SSE 流式返回图片预览，客户端断连时取消渲染。
- `#616`：通用的 `:sigma=` / `:blocks=` LoRA gating（single CUDA Graph）。
- `#617`：MAGI-2 Wave M0 共享流式、GQA/sinks attention、3D LoRA & VAE 原语；只是底层原语，未新增模型家族。
- `#620`：LLM tokenizer 统一为 1:1 `seppia::text::Tokenizer`，删除 `native/src/text` 旧实现；自定义家族的 tokenizer 调用需要迁移。
- `#622`/`#624`：`TELA_VERSION` 隔离到 `native/include/tela/version.h`，版本推到 0.6.3。
- 发布页仍提供 cu134（推荐，R580+）与 cu128 回退；本项目保持 **cu134**，不恢复 cu128 包。

## 3. 合并与迁移

- 基线：`feature/upstream-062` HEAD `074bcb8`（已含 v0.6.2 与 Kandinsky SR 等全部自定义家族）。
- 冲突解决：保留 fork 的 `Linear/Alias::rope_head_dim` 与 LoRA `RowOrder`/rotary 行重排，合并上游新增的 `step_invariant`、`block`、`SigmaGate`、`BlockMask`、`slice_axis0`、`KeyOps::aliases`；`rope_head_dim` 放在上游字段之后，保证上游按位置构造 `Linear` 的代码仍对齐。
- 自定义家族 tokenizer 迁移：`qwenimage`、`krea2`、`mossimage`、`yue2`、`ace_music` 全部改用 `seppia::text::Tokenizer`，`encode(text, true)`、`token_id()`；MOSS/本地 tokenizer 目录加载使用新增的 `text_encoder::load_tokenizer_path()`（`models/common/tokenizer_dir.h`，支持 `tokenizer.json` 或 `vocab.json+merges.txt`）；qwenimage/krea2 继续走上游 `text_encoder::open`。
- ACE Music 的 LM tokenizer 与 YuE2 嵌入 tokenizer 使用 Qwen2 pre-tokenizer regex（无 `\p{M}`），v0.6.3 的 seppia JSON 解析器只接受 Qwen3.5 regex。加载前用 `normalize_qwen2_split_pattern()` 做等价正则归一；旧 tela 的 qwen2 split 本来就映射到 seppia `cl100k_digit1`，因此 token id 不变。ACE DiT 的 regex 本身是受支持的 cl100k_digit1 形式。
- 自定义 CPU/GPU 测试中的 tokenizer 构造与 `special_id` 调用同步迁移；`models/common/quant_meta.*` 拆分与版本头由上游自动合并。
- 提交：`3e7f1bc`（merge）、`5a87ed2`（seppia tokenizer 迁移）、`55a85b2`（ACE/YuE2 pre-tokenizer 兼容）。

## 4. Windows 构建（kevin，CUDA 13.4.3）

- 环境：RTX 4060 Laptop 8GB，驱动 621.01，CUDA 13.4.3 / nvcc 13.4.92，CMake 3.28.0-msvc1，Ninja，MSVC 19.39.33519；源码 `E:\tela-upgrade-063`，构建目录 `E:\tela-upgrade-063\build`。
- 配置：`-G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES="75;86;89;120" -DTELA_TESTS=ON`，CUDA 编译器指向 v13.4 的 nvcc；`tela tela-cli` 352 个构建步通过；CPU 测试目标 294 步通过。
- 最终产物：
  - `tela.dll` 202,312,704 B sha256 `c14b49741c2f6b13eb20f74dd426df4243ddcce821aab1991ca68e944c2ef0fb`
  - `tela.exe` 203,661,312 B sha256 `34d0d323442b15e933d845a1ed68b99f48ff5fd4165f7a579aa7015ad16f0248`
  - `--version` → `sfumato tela 0.6.3 (abi v5)`；`doctor --json` → `ok=true`、`cuda_architectures=75,86,89,120`、`cuda_toolkit=13.4`、`l2_hints=true`、`kernel_image_ok=true`；`dumpbin` 运行期依赖 `cublasLt64_13.dll`。
- v0.6.2 的 Windows 构建产物（docs/64）已被本版取代，未部署过。

## 4.1 AutoDL Linux 构建（CUDA 13.4.3）

- AutoDL 预检：Ubuntu 22.04.5，RTX 5090 32GB，驱动 620.73.04；原只有 CUDA 12.8（nvcc 12.8），经用户确认后安装 **CUDA 13.4.3 Toolkit**：官方 runfile `cuda_13.4.3_linux.run`（4,191,013,652 B，sha256 `4592f804…`），`--toolkit --toolkitpath=/usr/local/cuda-13.4 --no-man-page --override`，未安装/修改驱动；安装器临时改写的 `/usr/local/cuda` 符号链接已恢复为原来的 `/etc/alternatives/cuda`（→ `/usr/local/cuda-12.8`）。
- 源码：`/root/tela-upgrade-063`，归档 `tela-063-src-final.zip`（27,733,998 B，sha256 `0d520f52…`，commit `55a85b2`）。工具链：CMake 3.31.11、Ninja 1.13.2、g++-13.4.0、CUDA 13.4.92；`TELA_TESTS=OFF`、`TELA_ROOFLINE_BENCH=OFF`，`-DCMAKE_CUDA_ARCHITECTURES="75;86;89;120"`。构建 373 步成功。
- 产物：`libtela.so` 208,495,184 B sha256 `9d33bb0ea3df00405c6ddbeee5fe7e06f4a5854201b04a357598f344d8555ac4`；`tela` 210,473,632 B sha256 `a4338b985502b8d67d1ec74cd74e77cb5ff44f3ba3869a2584904b4d50acf82e`。`tela --version` → `sfumato tela 0.6.3 (abi v5)`；doctor：`ok=true`、`abi_version=5`、`cuda_architectures=75,86,89,120`、`cuda_toolkit=13.4`、`kernel_image_ok=true`、GPU `RTX 5090` / cc 120 / driver 13050 / runtime 13040 / supported。`libtela.so` 运行期额外依赖 `libcudart.so.13`、`libcublasLt.so.13`、`libstdc++.so.6`、`libgcc_s.so.1`（另有 glibc 系统库；RPATH 含 `$ORIGIN`）。

## 4.2 TelaCanvas 0.0.9 Linux 暂存

- 暂存目录 `/root/tela-upgrade-063/TelaCanvas-0.0.9`（**非生产**）：0.0.9 Linux gateway（sha256 `dbe35cf5…`）、`runtime/bin/tela`、`runtime/lib/libtela.so` + `libcudart.so.13` + `libcublasLt.so.13` + `libstdc++.so.6` + `libgcc_s.so.1`、`sidecar/tela-sidecar`（ABI v5，沿用 0.0.8 现有二进制）、`runtime/assets`、`assets`（capabilities 0.6.3）、`web`、`start-gateway.sh`、`VERSION=0.0.9`。
- 生产 `/root/TelaCanvas` 未触碰。

## 4.3 Linux 0.0.9 发行包

- 最终发布包：`_build/dist/TelaCanvas-0.0.9-linux-x86_64.tar.gz`，673,710,147 B，sha256 `e66a96f258c8ff88b707ea5768e8aebd99ccaa5f900d4fd31c085622185a0be3`，355 个 tar 条目；同目录 `.sha256`、`latest.json`。此前部署到 AutoDL 的构建为 673,705,302 B（sha256 `b72c1060…`），运行时相同、用户文档为 0.0.8。
- 内容：gateway `dbe35cf5…`、`runtime/bin/tela`（`a4338b98…`）+ `runtime/bin/ffmpeg`（pin `e7e7fb30…`）、`runtime/lib/libtela.so`（`9d33bb0e…`）+ CUDA 13 库 + libstdc++/libgcc、`runtime/assets`、sidecar（`503eafb8…`）、Pi 1.12.0 Linux、`assets`（`telaVersion=0.6.3`）、`web`、licenses、docs、启动脚本。未含模型权重；`SHA256SUMS` 305 项逐项校验通过。
- 说明：最终发布包内 `README.md`/`CHANGELOG.md`/`INSTALL.md`/`FEATURES.md` 已同步到 0.0.9；`VERSION` 与运行时/资源为 0.0.9 / tela 0.6.3。AutoDL 仍是此前 b72c1060 构建，未重部署最终包。

## 4.4 AutoDL 部署（0.0.9 包）

- 备份：部署前把旧 `/root/TelaCanvas` 的 `tela-canvas/runtime/sidecar/assets/web/start-gateway.sh` 打包到 `/root/tela-upgrade-063/backup-TelaCanvas-0.0.8-20261230_223415.tar.gz`（691M，sha256 `73461b13…`）；`data/`、`models/`、`logs/` 未备份也未覆盖，已确认保留。
- 部署：上传包到 AutoDL，解包到 `/root/tela-upgrade-063/deploy-0.0.9`，按包内 `SHA256SUMS` 校验后替换 `/root/TelaCanvas` 顶层程序/运行时/资源/文档，跳过 `data`、`models`、`logs`；部署后再次校验包内 305 项 SHA256；所有权归一为 root:root。`VERSION=0.0.9`，`capabilities` `telaVersion=0.6.3`、`updatedAt=2026-12-30`。
- 部署后验证：`/root/TelaCanvas/runtime/bin/tela --version` → `sfumato tela 0.6.3 (abi v5)`；doctor `ok=true`、CUDA 13.4、75/86/89/120、`kernel_image_ok=true`；用部署目录起隔离 gateway（临时 data dir、Qwen 模型软链）E2E：`/api/status` version `0.0.9`、tela `0.6.3`，Qwen 512² completed PNG 349,294 B，`E2E_RC=0`，无残留 tela/gateway/sidecar 进程。
- 生产服务未启动：部署前 `/root/TelaCanvas` 没有 gateway 进程，部署后仍保持停止；启动需要 `TELA_CANVAS_PASSCODE`（≥6 位），本次未获得口令，未擅自启动公网 6008。

## 5. Windows 回归

- CPU：`ctest -L cpu` 共 143 项，**141 通过 / 2 跳过 / 0 失败**（串行 `-j 1` 最终结果）；跳过的是 `ace_music_tokens`、`ace_music_checkpoint`（`TELA_ACE_TOKENIZER_DIR` / `TELA_ACE_CHECKPOINT` 未设）。
  - 备注：并行 `-j 2` 跑时曾出现 serve 相关的偶发问题：`serve_route_contract` 一次 `0xC0000409`（v0.6.3 新增的图片 SSE 测试附近），`engine_serve` 一次 “oversized body returns 413” 断言失败；两者单独/串行均通过，疑似上游 serve 测试在 Windows 上的时序竞态，与本次 fork 合并及自定义家族改动无关。TelaCanvas 不使用 `tela serve`。
- GPU 烟测（10 项全部 exit 0，产物在 `E:\tela-upgrade-063\smoke`）：Qwen-Image 512²、MOSS-Image 256²、Krea 2 512²、H3-Image 256²、H3 视频 49 帧、H3 `--extend` 124 帧、H3 3D split 二采 22 帧、Kandinsky SR ×2、ACE Music 1s、YuE2 5s。
  - ACE/YuE2 首次烟测曾报 `tokenizer.json: unsupported pre_tokenizer.Split`；加入第 3 节的正则归一后重编，两者均 exit 0 并产出 mp3。
- 旧 sidecar（`E:\tela-upgrade-061\sidecar-test\tela-sidecar.exe`）+ 新 `tela.dll` 协议冒烟通过：ready、normal render/done/free/bye、cancel_requested/cancelled，`SIDECAR_SMOKE_RC=0`。
- TelaCanvas 0.0.9 Windows 网关（`TelaVersion=0.6.3`）+ 新 tela 0.6.3 + 旧 sidecar 的临时 E2E 通过：`/api/status` 返回 version `0.0.9`、tela `0.6.3`，Qwen-Image 512² 任务 completed，PNG 326,764 B，`E2E_RC=0`；测试用 gateway/assets 放在 `E:\tela-upgrade-063\e2e`，未触碰生产 `E:\TelaCanvas`。

## 5.1 Linux 回归（AutoDL RTX 5090）

- GPU 烟测（直接调用 `build-linux/tela`）：Qwen-Image 512² success（1.29s，429,282 B PNG）；YuE2 5s success（15.11s，80,877 B mp3）；ACE Music 1s success（14.49s，16,749 B mp3）。后两项验证了 Qwen2 pre-tokenizer 归一在 Linux 上也正常，无 `unsupported pre_tokenizer.Split`。
- 暂存全链 E2E：`/root/tela-upgrade-063/TelaCanvas-0.0.9` 的 gateway 0.0.9 + `libtela.so`/`tela` 0.6.3 + sidecar + 新 assets，经临时 Qwen 模型软链目录运行：`/api/status` version `0.0.9`、tela `0.6.3`；Qwen-Image 512² completed，PNG 349,294 B（512×512），`E2E_RC=0`；gateway 优雅退出。未部署生产，验证后无残留 tela/gateway/sidecar 进程、GPU 空闲。

## 6. TelaCanvas 同步

- `internal/capabilities/capabilities.go`：`TelaVersion=0.6.3`、`UpdatedAt=2026-12-30`；`go test ./internal/capabilities` 通过。
- `VERSION` / `vendor/basketikun-infinite-canvas/VERSION` 已是 `0.0.9`；`sh tools/04-build-go.sh --with-web --all` 重编：Windows gateway `_build/release/tela-canvas-windows-amd64.exe` 15,636,992 B sha256 `e3e4d924b692448956b173308b129a3dc6e7229738303bbc262806cfbb3d7405`（0.0.9 @ 1b16f81，二进制 0.0.9 命中 2、0.0.8 命中 0）；Linux gateway 15,488,240 B sha256 `dbe35cf5…`；assets `telaVersion=0.6.3`、`updatedAt=2026-12-30`，presets 30 条。
- Linux 0.0.9 包已部署到 AutoDL `/root/TelaCanvas`（备份与验证见 4.3/4.4）；生产 gateway 未启动。
- 文档：本文件、`docs/33`、`docs/0.0.9-updates.md`、`HANDOFF.md` 已更新；`docs/64` 保留 v0.6.2 过程并指向本文。
- 未改：`internal/modeldownload/registry.go`、`docs/30`（无新模型）、README 显卡矩阵（架构未变）；`README.md` / `docs/INSTALL.md` / `FEATURES.md` / `CHANGELOG.md` 仍对应 0.0.8，等正式发布/部署时同步。

## 7. 后续

- TelaCanvas 0.0.9 已发布，Windows/Linux 包与公开仓库文档同步完成；AutoDL 生产 gateway 未启动（需要口令）；kevin 生产未热升级；Linux CPU 全量测试未做。
- 观察上游是否修复 `serve_route_contract` 的 Windows 偶发崩溃；TelaCanvas 暂不需要接入 serve。
