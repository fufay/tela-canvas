# 49 · 生成时二采（3D split）使用说明

> 记录：2026-12-20。适用版本：0.0.6 开发中（代码/单测/前端构建已完成，已部署 kevin gateway/web，待用户冒烟）。
> 关联：`docs/0.0.6-updates.md`、`HANDOFF.md`、`internal/jobs/latent_upscale.go`、`internal/presets/preset.go`。
> 本文说明当前采用的 **3D split 二采**方案怎么用；不含 tela 源码改动。

> **2026-12-20 实测补充**：社区文件名 `minimax_h3_latent_upscaler_3d_fp16_V2.safetensors` 与 LBH 官方 `minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors` 的 sha256 完全相同（`043e5a48…55c2`），只是改名副本；已放到 kevin `F:\TelaCanvas\models\latent_upscale_models\`，并用 tela 0.5.25 跑通 `--latent-upscaler <V2>:1+1:x2`（256x256→512x512）。当前默认仍引用 v1 bf16 文件名；要在预设里用 V2，把 `secondPass.model` 填成 V2 文件名即可。

## 1. 方案是什么

当前采用的二采方案是 **3D latent split**（tela 原生 `--latent-upscaler` 的 split 模式，不改 tela 代码）：

```
一采：按所选分辨率和预设步数采样，跑到 split 点（S1 步）
  ↓
latent 放大：用 3D latent 放大器（时间一致的视频 3D 卷积模型）把视频 latent 升到目标尺寸
  ↓
二采：在更高分辨率下继续采样（S2 步，从 split sigma 走到 0）
  ↓
最终解码输出
```

- 使用的是 **v1 3D 放大器**：`minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors`（690,592,992 字节，约 0.64 GiB）。
- **不需要下载额外 LoRA**：两段共用当前预设已有的 LoRA（turbo / ref2va 等）。社区二采专用 refiner LoRA（`open_h3_regenerate_2k_refiner`）和 V2 放大器当前未接入、也不在线上模型目录里。
- 两段共用同一个模型、LoRA、采样器、CFG、prompt、seed（二采内部 seed 自动 +1）。

> 同一设置面板里还有 `2×（RefVSR）`（TaoMate-RefVSR 2K），它是另一条超分路线，不是本文的 3D split 二采。

## 2. 前置条件

1. **已安装 3D 放大器模型**：
   - 路径：`<模型目录>/latent_upscale_models/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors`
   - 应用内安装：设置 → 模型下载 → 独立组件（放大器 / 后期）→ **Latent Upscaler 3D**（视频设置面板二采描述下方也有「去模型下载安装放大器」按钮可直接打开）。
   - kevin 当前生效的模型根是 `F:\TelaCanvas\models`（面板 `extraArgs=--tela-models F:\TelaCanvas\models`）；`F:\TelaCanvas\models\latent_upscale_models` 和 `E:\TelaCanvas\models\latent_upscale_models` 都已有该文件。
2. **普通视频卡片 + H3 视频预设**（如 H3 FL2VA 文生视频、H3 Ref2VA、官方 FastH3 8 步等）。
3. **显存/耗时**：二采阶段在目标高分辨率下采样，会明显增加显存占用和耗时；目标越大、二采步数越多越吃资源。8GB 卡建议先用较低的一采分辨率或 1.5× 倍率试跑，确认不 OOM 再加大（当前尚未在 kevin 上实测 3D split 二采）。

## 3. 在画布里怎么用（用户操作）

二采开关是**每张普通视频卡片独立保存**的，不需要 clone 或修改内置预设。

1. 在画布上选中或新建一张**普通视频卡片**（**不是**长视频卡）。
2. 选择一个 H3 视频预设，设置清晰度 / 尺寸 / 秒数 / 参考素材等。
3. 打开卡片下方的视频设置弹出层，找到 **「生成时二采」** 分组：
   - **关闭**：只做一采，不发送 `latent-upscaler`（行为与以前完全一致）。
   - **2×（3D）**：当前预设没有 `secondPass` 配方时显示；开启后走内置默认 3D split（2× 放大，最后 2 步二采）。
   - **二采（预设）**：当前预设带 `secondPass` 配方时显示；开启后按预设配方执行。
   - **2×（RefVSR）**：TaoMate-RefVSR 2K 路线，与 3D split 相互独立（按需选择）。
4. 点「生成」。完成态卡片里就是二采后的输出（默认输出尺寸 = 一采尺寸 ×2）。
5. 开关状态存在节点 `metadata.latentUpscaler`（`off` / `on` / `taomate`），随画布保存，刷新/重启后仍保留；同一预设可以在 A 卡开启、B 卡关闭。

**长视频卡**：不提供二采（开关禁用并提示），因为长视频本身耗时长且 tela split 模式不支持 `window-frames`。长视频成片后请用视频节点工具栏的「视频超分」手动处理。

### 默认行为（预设没有 `secondPass` 时）

- 引擎选项：`latent-upscaler=minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors:<S1>+<S2>`
- `S2 = 2`（最后 2 步放在高分辨率阶段）；`S1 = 总步数 - 2`，总步数取预设 `sampler.steps`（有 `knots` 时取 knots 步数）。
- 例：8 步预设 → `6+2`；15 步预设 → `13+2`。
- 放大倍数：tela 默认 `scale=2.0`，输出为一采宽高 ×2（宽高以 32 为倍数对齐）。

## 4. 自定义预设配方（高级，可选）

预设新增可选只读字段 `secondPass`。**内置预设只读**；要换参数需要 clone 成用户预设后修改（用户预设 JSON 在 `<安装目录>/data/presets/<uuid>.json`，默认数据目录下）。目前前端预设编辑器还没有 `secondPass` 表单，自定义配方需直接编辑用户预设 JSON（改前备份、编辑后重启网关生效）或由开发者维护内置预设。

### 4.1 字段

| 字段 | 说明 |
|---|---|
| `mode` | 二采模式：`split`（本方案；tela split 两段采样）或 `refine`（保留，供以后使用） |
| `model` | 放大器文件名，相对 `<模型目录>/latent_upscale_models/`；建议 `minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors` |
| `scale` | 放大倍数（如 `1.5`、`2`）；填 `0`/省略时用 tela 默认 2.0；与 `size` 二选一 |
| `size` | 目标尺寸 `WxH`（宽高均为 32 的倍数）；与 `scale` 二选一 |
| `stage1Steps` | split 一采步数（≥1） |
| `stage2Steps` | split 二采步数（≥1） |
| `splitSigma` | 可选，split 交接 sigma（0 < σ < 1，需小于一采最后一步的 sigma）；不填用 tela 按总步数计算的 split 点 |
| `denoise` | 仅 `refine` 模式使用；`split` 模式不能填 |

约束（保存/提交时校验）：

- 只允许 **H3 视频预设**；长视频窗口、Viggle/Viggle 编辑、带 DWD 适配器的预设、开启了 `spectral` 的预设、续接任务不支持。
- split 模式：`stage1Steps + stage2Steps` 之和；若预设带 `sampler.knots`，要求 `len(knots) - 1 == stage1Steps + stage2Steps`。
- 开启二采且是 split 配方时，网关把本单 `steps` 覆盖为 `stage1Steps + stage2Steps`（tela 要求 `--steps` 等于 S1+S2）；关闭二采时仍用预设原来的 `sampler.steps`。
- `split` 解析出来的选项形如：`latent-upscaler=<model>:<S1>+<S2>[:split=<σ>][:x<scale>|:size=WxH]`。

### 4.2 示例：8+4 步、1.5×、split σ=0.3

在 H3 视频预设 JSON 里加（`sampler.steps` 保持关闭二采时的 8 步）：

```json
"sampler": { "name": "euler", "steps": 8, "cfg": 1, "shift": "6/3" },
"secondPass": {
  "mode": "split",
  "model": "minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors",
  "scale": 1.5,
  "stage1Steps": 8,
  "stage2Steps": 4,
  "splitSigma": 0.3
}
```

- 卡片开二采时：`steps=12`，追加 `latent-upscaler=minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors:8+4:split=0.3:x1.5`。
- 卡片关二采时：`steps=8`，不追加 `latent-upscaler`。

注意：tela split 模式在预设没有 `knots` 时，按 `S1+S2` 总步数重新生成 shift sigma 阶梯，**一采的 sigma 分布会与原来的 8 步预设不同**；如果要保留一采原本的 sigma 阶梯，需要在预设里显式给 `sampler.knots`（长度为 `S1+S2+1`），并保证 knots 步数等于 S1+S2（目前没有内置预设填了 `secondPass`，默认行为仍是原 8 步预设的 6+2 split）。

### 4.3 调参建议（经验值，需实测）

- `splitSigma`：越低（如 0.25–0.3）越保留一采构图/运动、只补细节；越高（0.4–0.5）重画更多、细节更多但也更容易漂移。建议先 0.3 左右。
- `stage2Steps`：2 步较保守、4 步细节更充分但更慢/更吃显存。
- `scale`：1.5× 更稳、更省显存；2× 更清晰但显存需求明显上升，8GB 卡要谨慎。
- 显存不足时：降低一采分辨率/放大倍数/二采步数，或关闭二采、成片后手动超分。

## 5. 常见问题

| 现象 | 原因 / 处理 |
|---|---|
| 设置里「生成时二采」置灰 | 当前是长视频卡；或预设是 Viggle、带长视频窗口、带 DWD 适配器、开启了 spectral |
| 提交报「缺少生成时二采模型 …」/「缺少二采放大器模型 …」 | 到 设置 → 模型下载 安装 Latent Upscaler 3D，或把 `minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors` 放到 `<模型目录>/latent_upscale_models/` |
| 提交报「续接任务不支持生成时二采」 | 续接任务先关闭二采；成片后再续接或手动超分 |
| 开启后没变化/画面太糊 | split σ 太低、二采步数太少或倍率太小；调 `stage2Steps`/`scale`，或换预设配方 |
| 显存不足 / 很慢 | 降低一采分辨率、倍率或二采步数；长视频请用长视频卡并成片后手动超分 |

## 6. 代码与验证入口

- 后端：`internal/presets/preset.go`（`secondPass` 字段与校验）、`internal/jobs/latent_upscale.go`（配方 → `latent-upscaler` 选项、校验、steps 覆盖）、`internal/jobs/preset_options.go`、`internal/jobs/sidecar_runner.go`、`internal/api/jobs.go`。
- 前端：`packages/workbench/src/components/video-settings-panel.tsx`、`components/canvas/canvas-video-settings-popover.tsx`、`components/canvas/canvas-node-prompt-panel.tsx`、`lib/canvas/latent-upscaler-compat.ts`、`services/api/models/tela.ts`。
- 单测：`go test ./internal/presets ./internal/jobs ./internal/api`；前端构建：`sh tools/02-build-web-ohos.sh`。
- tela 选项参考：`Common/tela-canvas/_build/tela-fork-local/docs/cli.md` §10e / `--latent-upscaler`。
- 状态：**代码/单测/前端构建已完成，已部署 kevin gateway/web（2026-12-20，gateway sha256 `f639a287…`、web index sha256 `595c2430…`），未启动服务，待用户冒烟**；内置预设暂未填写 `secondPass` 配方，开启二采用默认 3D split（2×、最后 2 步）。
