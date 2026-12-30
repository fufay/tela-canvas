# 63 · 内置 Pi Harness 接入方案（0.0.9）

> 状态：已实现并随 TelaCanvas 0.0.9（2026-12-30）发布；已知限制见 [docs/0.0.9-updates.md](0.0.9-updates.md)。立项日期：2026-12-26。
> 取代 `docs/11` 阶段及 D-022 中「v1 移除画布内 Agent」的决定；恢复画布内 Agent，但接入方式、权限和产品边界以本文件为准。
> 第一版只接 Pi，不对外提供其他 harness、远程 MCP 或独立 CLI 产品。

## 1. 产品定位

TelaCanvas 是无限画布，Agent 是画布里的副驾驶，不是 Studio，也不是无头优先产品：

- 用户始终留在画布界面；Agent 是画布内可拖动的小图标，点击后展开可拖动、可缩放、可收起的长条聊天窗口。
- 画布数据仍由浏览器 IndexedDB 持有（当前项目的浏览器存储体系），不做无头优先、服务端项目存储迁移或多人协作。
- 不新增剧本、场景、镜头、分镜、时间线、导演工作台等 Studio 页面或专属数据模型。导演/分镜类能力由用户自行安装的 Pi skills 组织；画布只提供通用画布操作。
- 第一版目标：用户通过 Pi 几乎可以操作画布的全部功能；生成、删除等操作必须在画布内确认，并可停止/取消。

## 2. 已确认的决策

| 议题 | 决定 |
|---|---|
| 画布/前端 | 画布优先，浏览器 IndexedDB 为项目状态权威；不做服务端项目存储 |
| harness | 第一版只接 Pi；不接 Claude Code/Codex 等外部 harness，不做公开 CLI |
| Pi 分发 | 随 TelaCanvas 打包 Pi standalone binary；不打包 Node 运行时 |
| Gateway | 可做无状态本地转发：启动 Pi、转发 RPC 消息与 Canvas 工具调用；不存聊天、不存 API key |
| Pi 权限 | 开放 `read` + Canvas MCP 工具；默认关闭 `bash`/`write`/`edit`；其他权限后续按反馈开放 |
| Skills | 支持拖入/安装；只允许纯指令型 skill；带脚本的 skills 一律拒绝 |
| 会话 | 每个画布可有多个 Pi 会话；新建会话用于重置上下文、节省 token；会话由 Pi 本地管理 |
| 聊天 UI | 可拖动图标 + 可拖动聊天面板；显示流式消息、工具调用、审批/停止；会话可新建/切换/恢复 |
| 生成/删除 | 由 Pi 发起，Canvas 工具层等待用户确认；用户可拒绝、停止、取消任务 |

## 3. Pi 调研结论

参考 Pi 文档（社区镜像，落盘前按当前版本再核对）：

- RPC：`pi --mode rpc`，JSONL stdin/stdout，支持 `prompt`、`steer`、`follow_up`、`abort`、`new_session`、`get_state`、模型切换等；输出文本、工具调用、扩展 UI 事件。画布使用自定义精简聊天 UI，嵌入 Pi TUI 不可行且没必要。
- 会话：默认 `~/.pi/agent/sessions/`，JSONL 树结构；支持 `--session`、`--session-dir`、`--no-session`、`-c` 等；可恢复、分叉。
- 凭证：`~/.pi/agent/auth.json` 或环境变量；支持 ChatGPT/Claude 订阅 OAuth 和 API key provider（DeepSeek 等）；由 Pi 直接调用 LLM。
- Skills：Agent Skills 标准，`SKILL.md` + 引用文件；从 `~/.pi/agent/skills/`、项目 `.pi/skills/` 等目录发现。
- MCP：Pi 支持 stdio 和 Streamable HTTP server，工具名通常为 `mcp__<server>__<tool>`。
- 权限风险：Pi 默认自带 `read`/`write`/`edit`/`bash` 等工具，且**没有内置权限系统**；必须用 `--tools` 白名单和 Canvas 侧策略控制。
- 分发：Pi 提供 standalone binary；npm/SDK 路径需要 Node 22.19+。本方案选择 standalone + RPC，不打包 Node。

参考链接：[Pi RPC](https://pi.ubitools.com/rpc/)、[Sessions](https://pi.ubitools.com/sessions/)、[Skills](https://pi.ubitools.com/skills/)、[Providers](https://pi.ubitools.com/providers/)、[Quickstart](https://docs.pi.dev/latest/quickstart)、[Pi MCP](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/mcp.md)。

## 4. 架构

```
Canvas UI（浏览器）
 ├─ 画布：IndexedDB / 节点 / 边 / 撤销
 ├─ Pi 浮动图标 + 可拖动聊天面板（精简 UI）
 └─ 本地 WebSocket：聊天流（经 gateway 无状态转发）
                  │
Gateway（本地，cross-platform）
 ├─ Pi Host：启动/管理 pi --mode rpc，转发 JSONL
 ├─ Canvas MCP Server/Bridge：Pi 工具调用 → 当前画布
 ├─ jobs / presets / models / assets（现有职责）
 └─ 不持久化聊天、API key、skills 内容
                  │ MCP（stdio 或 localhost）
Pi standalone（子进程）
 ├─ LLM provider、会话、skills、工具循环
 └─ 只允许 read + Canvas MCP 工具
```

### 4.1 为什么需要本地 host

Pi RPC 是 stdin/stdout，浏览器不能直接启动本地进程。第一版允许 Gateway 作为无状态 host：

- Gateway 只转发消息/事件、管理子进程；聊天正文不写入 gateway 数据目录；
- 会话 JSONL、auth.json、skills 仍由 Pi 持有；
- Gateway 重启会中断当前 Pi 进程，但 Pi 会话文件还在，可恢复；
- 后续若要求聊天完全不经过 Gateway，可把同一 Pi Host 拆成独立本地进程；Canvas MCP 工具 schema 不变。

### 4.2 聊天与会话存储

| 数据 | 位置 | 说明 |
|---|---|---|
| 画布文档/节点/边/撤销 | 浏览器 IndexedDB | 不迁网关 |
| Pi 会话正文/会话树 | Pi 本地 `~/.pi/agent/sessions/` | gateway 不复制 |
| Pi API key/OAuth | Pi 本地 `~/.pi/agent/auth.json` 或环境变量 | 不下发前端、不入网关 |
| Pi skills | 受控的 Pi skill 目录 | 仅允许纯指令 skill |
| 画布项目 ↔ Pi 会话引用 | 浏览器项目元数据 | 只存 `sessionId`、标题、最后活跃时间等轻量信息 |
| 生成任务/预设/模型/设置 | Gateway | 现有职责 |

每个画布支持多个会话：聊天面板提供会话列表、新建、切换、删除、改名。新建会话会创建新的 Pi session，不继承旧上下文；会话过长时用户应新建会话。Canvas 不保存聊天正文，需要显示历史时由 Pi host 通过 Pi RPC/SessionManager 读取会话文件。

### 4.3 会话的创建方式

- 默认每画布一个 Pi host 进程，按需启动；同一时刻只驱动一个 active session；切换会话可通过 Pi RPC 的 `new_session`/session 切换能力或重新启动 host 并传 `--session`。
- 默认 Pi 工作目录按画布设置到本地项目工作区，保证会话按项目分组；具体目录在实现时确定，不写入网关数据目录。
- 会话标题可由 UI 设置（Pi session name），Canvas 只保存引用。
- 删除会话需用户确认，并同步删除本地 Pi session；画布项目里清理引用。

## 5. Canvas MCP 工具与审批

Canvas 工具层第一版至少覆盖：

- 读：画布快照、节点/边/分组、选中节点、视口、节点详情、资产、预设、模型能力；
- 写：新增/修改/删除卡片、连线、分组、移动/布局、设置提示词/预设/模型/参数；
- 生成：提交图片/视频/音频任务、查询进度、取消、重试、附加产物；
- 现有画布功能逐步补齐：超分、局部重绘、视频续接/拼接等，以能力清单为准。

实现约束：

- 写操作采用批量 `apply` + `baseRevision` 乐观锁 + 临时 ID 映射；一批变更对应一个 undo 事务。
- 删除、生成、覆盖/批量等有成本或破坏性的操作进入审批：MCP handler 向画布聊天 UI 发送确认请求，等待用户确认/拒绝/停止；确认后执行或提交任务。
- 用户停止：向 Pi RPC 发送 `abort`，取消挂起的工具调用，并取消对应 job。
- 工具调用使用异步 job：提交后返回 job id；进度由事件/查询返回，不让模型长时间阻塞等待。
- 画布 UI 仍是状态权威；MCP 工具不直接操作 DOM，只调用 Canvas Core 的语义操作。

## 6. Skills 的安装与限制

- 支持用户把 skill 文件夹/`SKILL.md` 拖入聊天面板；Canvas 负责校验与安装，不依赖 Pi 浏览器原生拖拽。
- 只允许 `SKILL.md` 和纯文本/Markdown 参考资料/必要图片；脚本、可执行文件、符号链接、脚本目录一律拒绝。
- Canvas 使用受控 skill 目录，启动 Pi 时关闭默认技能发现，只通过显式白名单加载审核过的 skill（实现时按 Pi 当前 CLI 参数确认，如 `--no-skills` + `--skill`）。
- 因 `bash` 默认关闭，带 shell 脚本的 skill 无法执行；这是第一版安全边界。后续如需允许，必须另行设计和用户授权，不包含在 0.0.9 首版。
- 用户可在 Pi 本地安装/维护 skill；Canvas 不提供导演/分镜专属 skill，也不内置 Studio 数据模型。

## 7. 第一版范围 / 非目标

第一版（0.0.9 首版）：

- 打包 Pi standalone binary（Windows/Linux，按发行平台），固定版本、校验和、许可证说明；
- Gateway Pi Host 与浏览器聊天 WebSocket；无状态转发；
- 画布内可拖动图标 + 可拖动聊天面板；多会话；
- Pi 工具白名单：`read` + Canvas MCP；关闭 bash/write/edit；
- Canvas MCP 核心读写与生成/删除审批、停止/取消；
- 受控 skills 安装与脚本拒绝；
- 0.0.8 遗留事项继续按 0.0.9 待办推进，不与本功能混在一个里程碑。

非目标：

- 不做 Studio/导演工作台/脚本/分镜/时间线专属功能；
- 不做服务端项目存储、无头画布、多人协作；
- 不接外部 harness，不对外提供 MCP/CLI 服务；
- 不开放 shell；不支持带脚本 skills；
- 不保证 Pi 全部 TUI 特性都出现在精简聊天 UI 中；只保证工具、模型、会话和 Canvas 操作链路。

## 8. 开发阶段

### P0 方案与基线

- 落盘本方案、0.0.9 updates、0.0.9 待办、决策记录；
- 确认 Pi 当前版本/RPC 协议、standalone 包、skill/MCP 参数；
- 确认现有 TelaCanvas 前端画布状态桥接点和 gateway 路由挂载点。

### P1 Pi Host 与聊天链路

- Gateway 新增 Pi Host：启动 `pi --mode rpc`、JSONL 读写、会话事件转发、abort；
- 浏览器 WebSocket 聊天通道；会话列表/新建/切换/恢复；无聊天持久化；
- 打包/检测 Pi binary；错误与版本诊断。

### P2 Canvas MCP 与核心操作

- Canvas MCP server/bridge；工具 schema、Canvas 状态桥接；
- 读画布、建卡、连线、分组、改提示词、提交/取消生成、删除审批；
- 工具白名单和权限策略；Canvas 事件与 UI diff；
- 审批卡片、停止按钮、撤销事务。

### P3 Skills 与完整覆盖

- 受控 skill 安装、脚本拒绝、显式加载；
- 逐步补齐画布全部功能工具，并建立 UI 能力 ↔ tool 覆盖表；
- 真机/浏览器冒烟，构建、回归、修复。

### P4 打包与发布

- Windows/Linux 构建、Pi binary 校验、安装包/更新清单；
- 0.0.9 updates/FEATURES/README/CHANGELOG/待办/HANDOFF；
- 发布前不把未验证项写成已支持。

## 9. 验收标准

- 用户始终可在画布内打开/拖动/收起聊天窗口；聊天数据本地 Pi，gateway 不保存。
- Pi 通过 Canvas MCP 能完成：读当前画布、创建卡片、连线、分组、改提示词、提交生成、取消任务。
- 删除/生成操作出现确认；拒绝/停止后不执行，正在跑的生成可取消。
- `bash`/`write`/`edit` 不在 Pi 工具列表；含脚本的 skill 被拒绝；纯指令 skill 可拖入并使用。
- 每个画布可新建/切换多个会话，新会话不继承旧上下文；旧会话可恢复。
- 打包版不要求安装 Node；Pi binary 版本/校验和可查；测试与文档一致。

## 10. 待核实项

- Pi 当前版本 CLI 的 `--mode rpc`、`--tools`、`--no-skills`/`--skill`、MCP 配置的确切参数；
- Pi session 列表/切换在 RPC 模式下的可用 API，必要时读取本地 session JSONL；
- 审批挂起时 MCP/Pi 超时行为；优先测试能否等待用户确认；
- Pi standalone binary 在 Windows/Linux 的实际体积、许可证和随包支持文件；
- Canvas 当前前端所有功能到 tool 的完整映射。

## 11. 首版实施进度（2026-12-26）

已落地（开发中，未发布）：

- `tools/13-prepare-pi.sh`：固定 Pi 1.12.0 standalone 包（Windows/Linux），校验 sha256；`tools/06-package-release.sh` 将完整 `runtime/pi` 目录打进发行包，不打包 Node。
- `internal/canvasbridge`：浏览器 SSE 画布连接、`/canvas/state`、`/canvas/activate`、`/canvas/result`，以及 MCP 工具请求/结果转发；前端复用 `CanvasMcpBridge`，改用 SSE。
- `internal/api/mcp.go`：无第三方依赖的本地 MCP JSON-RPC 端点 `/mcp`，16 个 Canvas 工具 + `canvas_apply_ops.stop_generation` + `canvas_host_action`（15 个宿主动作白名单）；独立 MCP token 校验；客户端看不到网关口令/API key。
- `internal/pihost`：`pi --mode rpc` 子进程，JSONL 流、会话 `get_state`/`get_messages`、`prompt`/`abort`、会话切换；受控 skill 目录、脚本/可执行文件/符号链接拒绝。
- Pi 进程参数：`--mode rpc --session-id ... --tools read,mcp__canvas__* --no-extensions --extension builtin:mcp --no-skills --no-context-files --approve`；默认关闭 `bash`/`write`/`edit`。
- 前端：画布内可拖动图标/聊天窗口、多会话、本地 localStorage 仅存 sessionId/标题、Pi 历史由 `get_messages` 恢复；生成前必须先由 `canvas_list_presets` 选 `presetUuid`（支持 t2i/image-edit/t2v/t2va/i2v/flf/ref2va/viggle/viggle-edit/t2m；FL2VA 可按关键词查找），`canvas_create_generation_flow` 会校验并写入节点 metadata，缺预设直接报错而不是生成坏卡；Pi 对话支持 `@` 引用当前画布节点（标题/ID/类型选择，缩略图/文本摘要，↑/↓/Enter 键盘选择，消息里附带节点 ID，供 Pi 用 canvas_get_nodes / canvas_view_image 查看）；画布右键节点可「给 Pi」（仅 Pi 窗口打开时可用，插入输入框、不发送）；节点右键不再触发左键打开面板（图片等所有类型一致）。Pi 自定义模型配置支持“模型支持图片输入（视觉）”（input: text,image），否则 canvas_view_image 的图片会被 Pi 按模型不支持图片丢弃；同名节点 @ 标签附短节点 ID；Pi 自定义模型配置支持思考强度（off..max），写入 defaultThinkingLevel 和模型的 reasoning/supportsReasoningEffort；画布图片/视频/音频/Long video 卡片会把上次的预设、尺寸/分辨率、比例、视频时长/质量/模式等写回全局配置，新卡片自动继承（预设按 kind 记忆，只记用户显式选择）。Pi 可通过 `canvas_install_skill` 持久安装用户给的纯指令 skill（需用户确认，脚本仍拒绝；当前会话不热加载，新建会话生效）；单文件 SKILL.md 拖入也按 skill 安装；Pi 面板支持 `/` 命令自动补全：调用 Pi RPC `get_commands` 列出 prompt templates 和已加载 skill（`skill:name`），点击插入；Pi 内置 TUI 命令（`/model`、`/login`、`/settings` 等）不在 RPC 命令表，`--no-extensions` 下扩展命令也不可用。Pi 面板可删除当前会话（带确认；关闭 Pi 进程并删除 Pi 本地 session JSONL；画布内容/附件不删）；`canvas_create_generation_flow` 只创建/连接卡片，不自动提交；需要用户明确要求后再用 `canvas_apply_ops.run_generation` 提交（弹审批）；生成失败/OOM 不自动重试，节点正在生成时拒绝重复提交；`canvas_list_presets` 会附带相关提示词模板和预设写法参考（非强制）；生成/删除工具调用会弹出确认；图片/文本/任意文件拖入为附件（图片通过 Pi RPC images 传入，其他文件保存到会话工作区后以路径传给 Pi）；带 `SKILL.md` 的文件夹按 Pi skill 安装，后端拒绝脚本；会话下拉选项已显式使用主题背景色/前景色。
- 验证：`go test ./internal/api ./internal/canvasbridge ./internal/pihost ./internal/app` 通过；kevin 临时网关验证 Pi 启动、sessionFile、`get_messages`、MCP initialize/tools/list、skill 安装与脚本拒绝；Windows/Linux 临时包均包含 Pi：`_build/harness-pkg-test/TelaCanvas-0.0.9-dev-win64.zip` sha256 `9ce95434…`、`_build/harness-pkg-test-linux/TelaCanvas-0.0.9-dev-linux-x86_64.tar.gz` sha256 `c1676ac3…`（不含 Node 运行时，Pi 完整目录在 `runtime/pi`）。

已完成：Pi 配置 API/UI。`GET/POST /api/pi/config` 读取/写入本机 Pi 的 `auth.json` 与 `settings.json`；面板齿轮内由用户填写服务商名称、API 地址（Base URL）、模型、API key；网关把该 provider 按 OpenAI 兼容协议写入 Pi 的 `models.json`/`auth.json`/`settings.json`（没有固定服务商枚举）；key 只写入 Pi 本机文件，网关不回传、不持久化、不写日志；用户不需要打开 Pi 终端；空闲时保存配置会通过 `POST /api/pi/sessions/{id}/restart` 自动重启当前会话并保留历史。kevin 临时网关用独立 `PI_CODING_AGENT_DIR` 验证写入且启动新 Pi 会话不再报无模型。

尚未完成：

- 浏览器/真机 UI 冒烟（拖动、切换会话、流式文本、审批）。
- Pi 的 ChatGPT/Claude OAuth 订阅登录未接入这个入口；当前只支持 API-key provider（OpenAI API 与 ChatGPT API 等同）。
- 生成/删除审批的真实交互与 abort 取消链路验证。
- Canvas 全部功能覆盖：当前 16 个工具覆盖画布/节点/连线/分组/生成流程/资产，并新增 `canvas_list_presets` 指定预设目录与 `canvas_get_prompt_guide` 提供卡片写法/设置模板参考（不强制、不自动改写），并可通过 `canvas_host_action` 调用超分、裁剪、切分、角度、局部重绘、视频续接、抽帧、配音、音乐、反推提示词等宿主动作；下载/剪贴板/导出和部分弹窗动作仍未覆盖。
- 0.0.9 正式发布文档与生产部署。
