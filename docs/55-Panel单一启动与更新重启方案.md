# 55 · TelaCanvasPanel 单一启动入口与更新重启方案

> 2026-12-23。状态：**核心已实现（Panel --service、Panel 重启、任务保护、Windows 去脚本）；Panel 自更新 helper 代码已接，但 Panel 暂未进入 0.0.7 增量清单**。
> 相关：[docs/34 发布与更新架构](34-发布与更新架构.md)、[docs/40 Windows 服务面板](40-Windows服务面板.md)。

## 1. 背景

当前 Windows 安装包同时存在两套启动参数来源：

- `TelaCanvasPanel.exe` 读 `data/panel.json`，自己拼 `--addr`、`--auth`、`--allow-remote`、`--tela-checkpoint`、`--tela-free-after`、附加参数；
- `start-gateway.bat` / `start-gateway.sh` / `restart-service.cmd` 等脚本又维护一套端口、口令、模型目录和启动参数。

程序层更新时，网关把 `gateway.exe`、`tela-sidecar.exe`、`runtime/**` 写成 `*.new`，随后由 `internal/app/restart_windows.go` 的 `spawnRestart()` 写 `restart-gateway.cmd`，最终调用 `start-gateway.bat` 重启。Panel 通过命令行传入的参数不会自动出现在 bat 里：

- `--addr`/端口、`--allow-remote` 可能丢失；
- `--tela-models`、`--tela-free-after`、兜底底模、`extraArgs` 可能丢失；
- 口令是 `TELA_CANVAS_PASSCODE` 环境变量，是否保留取决于脚本，不能作为契约；
- 若 `start-gateway.bat` 不存在，`spawnRestart()` 回退 `launchSelf()`，不会处理 `.new`，可能出现“下载成功但仍是旧版本”。

这会导致“更新后服务以另一套参数启动”，属于 Windows 产品路径上的实际风险。

## 2. 目标

1. Windows 桌面安装包只保留 **TelaCanvasPanel 一个启动/重启入口**；
2. 启动参数唯一来源是 `data/panel.json`，不再维护 bat/cmd 参数副本；
3. 程序层更新不直接调用开始脚本，而是由 Panel 负责停服、替换 `.new`、按 JSON 参数重启、校验结果；
4. 更新重启不丢端口、口令、监听模式、模型目录、模型空闲释放等任何启动参数；
5. 有任务运行中时不被自动更新重启悄然打断。

## 3. 方案

### 3.1 唯一参数源：`data/panel.json`

Panel 启动网关时从 `panel.json` 生成**一次**完整参数与环境变量；更新重启读取同一份文件，不重新解析 bat。

当前字段：

```json
{
  "mode": "local|lan",
  "port": 7416,
  "checkpoint": "",
  "modelFreeAfter": "0",
  "extraArgs": "--tela-models F:\\TelaCanvas\\models",
  "passcode": "<DPAPI 密文>"
}
```

实现时建议把目前散落在 `extraArgs` 的常用启动参数提升为显式字段：

- `telaModels`（模型根目录）
- `telaTokenizer`
- `vramBudget` / `ramBudget` / `spillDir`
- `allowRemote`
- `telaFreeAfter`
- `logLevel`
- `webDir` / `assetsDir`（可选）

`extraArgs` 保留为高级旁路，但仍是 JSON 的一部分；口令继续用 Windows DPAPI 加密保存，不能明文写入 JSON、bat 或命令行。

### 3.2 Panel 增加无界面服务模式

同一个 `TelaCanvasPanel.exe` 增加命令行模式，不创建窗口和托盘：

```text
TelaCanvasPanel.exe --service start
TelaCanvasPanel.exe --service stop
TelaCanvasPanel.exe --service restart
TelaCanvasPanel.exe --service apply-update-and-restart
TelaCanvasPanel.exe --service status
```

行为：

- 读取 `panel.json`；
- `start`：按参数启动网关（需要时先处理更新留下的 `.new`）；
- `stop`：停止本安装目录的 gateway、所有 sidecar（含模型缓存）、tela；
- `restart`：stop + start，参数完全来自 JSON；
- `apply-update-and-restart`：stop → 校验并替换更新 `.new` → 失败回滚 → start → 校验网关端口、口令、版本/健康状态；
- 不要求 GUI 进程正在运行；同目录有 GUI 时，优先通过命名管道/本地 IPC 交给 GUI 执行，避免两个管理器同时操作；无 GUI 时由服务模式独立执行。

### 3.3 更新流程

1. 前端下载并应用更新；
2. 资源层 `web/`、`assets/*.json` 直接替换并热重载；
3. 程序/运行时只写 `*.new`，同时写入待重启状态（如 `data/update/pending-restart.json`，包含版本和待替换文件）；
4. `/api/update/restart` 不再写 `restart-gateway.cmd`，也不再调用 `start-gateway.bat`：
   - Panel GUI 正在运行：通知 Panel 执行“重启服务”；
   - Panel 未运行：启动 `TelaCanvasPanel.exe --service apply-update-and-restart`；
5. Panel 停止网关和所有 sidecar，替换 `.new`，按 JSON 参数启动；启动后校验端口、鉴权、版本/健康接口；
6. 校验失败时恢复备份并重新启动旧版本，返回明确错误；
7. 前端等待原地址恢复后刷新页面；若参数不一致导致端口变化，应视为失败，而不是让页面卡住。

### 3.4 任务保护

更新重启前 Panel 必须检查：

- gateway 队列和 sidecar Busy；
- 是否有 running 任务或已排队任务；
- 有任务时返回“任务运行中”，默认拒绝自动重启，由用户确认后才能执行。

这避免更新变成强制中断生图/改图/视频任务。

### 3.5 Panel 自身更新（helper 机制，计入 0.0.7 待办）

Panel 运行中无法替换自己的 exe，采用**临时副本 helper**，不使用脚本：

1. 更新包提供 `TelaCanvasPanel.exe.new`（后续可纳入 update manifest，type=program）；
2. 当前 Panel 把自身复制到 `data/update/helper/TelaCanvasPanel.selfupdate.exe`，启动：
   `TelaCanvasPanel.selfupdate.exe --service apply-panel-update --wait-pid <旧PanelPID> --new <TelaCanvasPanel.exe.new> --restart`；
3. gateway 先写 `data/update/panel-restart` marker；旧 Panel 的轮询看到 marker 后退出并释放 exe 锁；helper 等待旧 Panel（及需要更新的 gateway）退出并删除 marker；
4. helper 替换 Panel/其他 `.new` 文件；启动新 Panel；新 Panel 读 `panel.json` 启动服务；
5. 新 Panel 启动或健康校验失败时，helper 恢复旧 Panel/gateway 并重新启动旧版本；
6. helper 进程自身应退出，不成为常驻服务。

约束：

- helper 必须是 **Panel 的临时副本**，不能从被替换的目标 exe 位置运行；
- 需要旧 Panel 已支持 helper；0.0.6 的 Panel 不包含该逻辑，第一次需要完整包/手动更新到带 helper 的 0.0.7，之后才能自更新；
- Panel + gateway/runtime 同时更新时，由 helper 统一停服、替换全部 `.new`、再启动新 Panel，不能让 gateway 先调用旧 restart 路径；
- 单实例锁、权限（Program Files 需提权）、哈希校验和失败回滚都要覆盖。

当前实现：Panel 自更新 helper 的 `--service apply-panel-update`、Panel marker、gateway 复制临时 helper 并替换 Panel 的路径已接；**0.0.7 仍不把 `TelaCanvasPanel.exe` 放进增量 manifest**，因为 0.0.6 的旧 Panel 没有 helper。首次升级到带 helper 的 Panel 仍需完整包/手动替换；下一版再把 Panel 纳入增量更新。

## 4. 去掉脚本的范围

Windows 安装包收敛为：

- 删除/不再依赖 `start-gateway.bat`、`stop-gateway.bat`、`restart-service.cmd`；
- 删除网关生成的 `restart-gateway.cmd` 与相关 `spawnRestart()` 路径；
- Panel 只通过自身的 `--service` 模式或 GUI 操作管理服务；
- 文档、README、INSTALL、`docs/34`、`docs/40` 中的 bat/cmd 用法同步改为 Panel 用法。

**范围注意**：TelaCanvasPanel 是 Windows GUI。若还要支持 Linux、AutoDL、远程无桌面或 Agent 自动部署，需要保留一个**非脚本的** launch 入口（例如 gateway 自身提供 `--service start`，或 Panel 服务模式支持无界面运行）；不能在没有替代入口的情况下直接删掉非 Windows 的启动脚本。Cobra 式入口由后续实现决定。

## 5. 验收用例

1. Panel 以局域网模式、自定义端口、DPAPI 口令、`--tela-models`、`--tela-free-after 0` 启动；应用一次包含 `gateway.exe`/`tela.dll` 的增量更新并重启；重启后端口、口令、监听地址、模型目录、空闲释放参数完全一致。
2. 同一用例分别覆盖 `panel.json` 有 `extraArgs`、无 `extraArgs`。
3. 更新时 `start-gateway.bat` 不存在；仍能替换 `.new` 并启动新版本。
4. 有任务 running/queued 时请求更新重启：拒绝或先确认，不中断任务。
5. `.new` 替换失败或新网关健康检查失败：回滚并恢复旧版本。
6. 程序层更新后 `gateway.exe --version`/服务健康接口/版本号确认新版本生效。
7. Panel GUI 运行时由 GUI 执行重启；GUI 退出但服务仍运行时由 `--service` helper 执行重启。

## 6. 待决定项

- Linux/远程/无界面部署是否保留 gateway 自身命令入口；
- Panel GUI 与 `--service` helper 的 IPC/互斥细节；
- `.new` 待应用状态文件放在 `data/update/` 还是安装目录 `.update/`；
- 是否把 `extraArgs` 全部字段化（建议先保留旁路，避免破坏现有安装）；
- Panel 自身 helper 自更新的具体实现与首个带 helper 的 Panel 发布方式（0.0.7 待办，未实现）。
