# 安装 TelaCanvas 0.0.7（Windows x64）

> 推荐让 Agent 代做安装；手动步骤在最后。安装包：`TelaCanvas-0.0.7-win64.zip`（含 tela fork 0.5.26 运行时与 ffmpeg，**不含模型**）。
> 新增长视频卡的最短操作流程见 [长视频卡快速上手](https://atomgit.com/Kevin911/tela-canvas/blob/main/docs/43-长视频卡快速上手.md)。

> ⚠️ **从 0.0.6 及更早版本升级必须先改目录名**
>
> 旧包解压后目录是 `TeleCanvas/`，0.0.7 起改为 `TelaCanvas/`。请先关闭 `TelaCanvasPanel.exe`/网关，把原安装目录 **`TeleCanvas` 改名为 `TelaCanvas`**，再把 `TelaCanvas-0.0.7-win64.zip` **解压覆盖（合并）到该目录**；否则会生成新的 `TelaCanvas/`，旧 `models/`、`data/`、`logs/` 不会自动迁移。自定义安装目录可保持原名，解压后合并到原目录即可。

> ⚠️ **Windows 请用 `TelaCanvasPanel.exe` 启动，不要用旧版 bat/脚本。**
>
> Panel 默认 `modelFreeAfter=0`，模型常驻；旧版 bat/脚本没有显式 `--tela-free-after 0` 时，空闲 **60 秒**会释放模型显存，下一次生成需要重新加载。命令行启动请显式加 `--tela-free-after 0`。

## 一、让 Agent 安装（推荐）

把下面这段发给你的 Agent，把 `<安装目录>` 换成你想要的位置（例如 `D:\Apps\TelaCanvas`）：

```text
请帮我安装 TelaCanvas 0.0.7：
1. 主仓 https://atomgit.com/Kevin911/tela-canvas ，到 Releases 的 v0.0.7 下载 TelaCanvas-0.0.7-win64.zip；
   国内 AtomGit 为主，GitHub 镜像 https://github.com/fufay/tela-canvas 备用。
2. 解压到 <安装目录>，解压后应得到 TelaCanvas 目录（含 TelaCanvas.exe、TelaCanvasPanel.exe、runtime、sidecar、web、assets、licenses、models）。
3. 用包内 SHA256SUMS 校验（PowerShell: Get-FileHash 或 certutil -hashfile），确认 zip 的 sha256。
4. 检查 runtime/bin 中存在：tela.exe、tela.dll、cudart64_12.dll、cublas64_12.dll、cublasLt64_12.dll、ffmpeg.exe、ffprobe.exe。
5. 不要自动启动服务、不要设置开机自启；装完把安装路径、校验结果、缺失文件列表告诉我。
```

Agent 需要更多上下文时，让它读本文件与仓库 README。

## 二、手动安装

1. 下载 `TelaCanvas-0.0.7-win64.zip`（Releases → v0.0.7）；
2. 解压到任意目录，建议目录名 `TelaCanvas`，**路径不要含中文/空格**；
3. 双击 `TelaCanvasPanel.exe`：
   - 首次填写访问口令（至少 6 位，记牢；局域网访问需要）；
   - 模式选「本机」，点「启动服务」；
   - 打开 <http://127.0.0.1:7416>；
4. 需要局域网其他设备访问时，在 Panel 里切到「局域网」模式、保存并重启服务；用 `http://<本机IP>:7416`，并放行 Windows 防火墙的 7416 端口；
5. 停止服务：在 Panel 里点「停止服务」；关闭 Panel 窗口/退出面板**不会**停止服务。

## 三、模型（安装包不含）

首次打开画布后，任何预设都会提示缺件。两种下载方式：

1. **应用内**：设置 → 模型下载，按提示勾选缺失文件下载（支持断点续传、进度恢复）；
2. **Agent 代下**：把解压目录里的 `MODELS.md` 交给 Agent，让它按清单下载到 `models/` 对应子目录；也可以自己从网盘/夸克拷贝。

模型目录结构：

```
models/
  diffusion_models/   主模型（H3/Ref2VA/Image/超分主模型）
  text_encoders/      文本编码器 + tokenizer
  vae/                视频 / 图像 / 音频 VAE、Flash VAE、EMA VAE
  loras/              LoRA / 加速器
  latent_upscale_models/（可选）
  model_patches/      （可选，ControlNet）
```

磁盘紧张时可在 设置 → 偏好设置 → **模型目录** 指向外置 SSD，保存后网关与 sidecar 会自动重启。

## 四、目录说明

```
TelaCanvas/
  TelaCanvas.exe        网关（内嵌 Web UI、预设、提示词模板）
  TelaCanvasPanel.exe   Windows 唯一启动/重启入口（窗口/托盘；启停、日志、启动设置）
  web/                  外置前端资源
  assets/               预设/能力/模型清单/提示词模板（可热更新）
  runtime/bin           tela 引擎、CUDA 运行库、ffmpeg/ffprobe
  runtime/assets        tokenizer 等运行时资源
  runtime/presets       tela 引擎预设
  sidecar/              tela-sidecar.exe
  licenses/             第三方许可
  models/               模型（自行下载）
  data/                 首次启动自动创建：preset、设置、资产、音色库、任务；panel.json 保存启动参数
  logs/                 网关日志
```

## 五、常见问题

| 现象 | 处理 |
|---|---|
| 服务启动失败 | 在 Panel 里查看网关日志；常见是端口 7416 被占用或模型目录不对；也可在安装目录运行 `TelaCanvas.exe --help` |
| 打开页面提示要口令 | 输入启动窗口里设置的口令；忘记就重设：关闭网关，删除 `data/session*` 相关文件或重新设置环境变量 `TELA_CANVAS_PASSCODE` 后重启 |
| 提示缺少 tela.dll / cudart | 确认 `runtime/bin` 完整（zip 没解压全，或被杀软隔离） |
| 找不到 ffmpeg | 确认 `runtime/bin/ffmpeg.exe` 存在；或启动时加 `--ffmpeg "<路径>"` |
| 显存不足（OOM） | 降低分辨率/帧数；INT8 换 INT4 预设；关掉其他占显存程序 |
| 模型下载很慢 | 设置 → 模型下载里换源；或让 Agent 按 `MODELS.md` 用 ModelScope 链接下载 |
| 杀软报毒 | 网关是自签名 Go 程序，常见误报；加白名单即可 |

## 六、更新

0.0.2 起支持分层更新（程序层 / 资源层 / 模型层），0.0.7 继续支持：应用内检查 AtomGit 上的新版本，可下载并应用更新；`models/`、`data/`、`logs/` 保留，失败会回滚。详见源码仓库的 `docs/34`。

也可以下载新的完整 zip，解压覆盖程序文件；**保留** `models/`、`data/`、`logs/`。
