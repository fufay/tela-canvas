# 56 · GPU 占用判定与 Windows WDDM 误判（含 Linux 注意事项）

> 2026-12-24。状态：Windows WDDM 修复已随 0.0.7 发布并通过群内验证；**Linux 编译/运行时尚未验证，不能假定行为与 Windows 相同**。
> **2026-12-26 暂停存档**：sidecar Linux 适配已写但未编译；本检查清单尚未执行，恢复见 [docs/59](59-Linux编译进展与暂停存档.md)。
> 关联：[docs/54 多卡空闲调度与多卡监控方案](54-多卡空闲调度与多卡监控方案.md)、[docs/0.0.7-updates](0.0.7-updates.md)。

## 1. 事故现象

0.0.7 引入多卡 sidecar 池与 GPU 外部占用判定后，在 Windows WDDM 机器上出现：

- 唯一显卡被标成 `external`，`idle=0`；
- 任务提交后是 `queued` / `progress=0`，**gateway 不报错，sidecar 从未拉起**；
- 画布没有生成进度，也没有采样预览；
- 同一机器旧版（单卡 sidecar 执行器）生成正常。

## 2. 根因

后端用：

```text
nvidia-smi --query-compute-apps=gpu_uuid,pid,process_name,used_memory
```

判断外部 CUDA 计算进程。Windows WDDM 下，这个查询会把 Chrome、微信、QQ、explorer、NVIDIA Overlay 等桌面图形进程也列进来；它们的 `used_memory` 是 `N/A`（或 0）。原解析把 `N/A` 当成 0 但仍保留进程条目，多卡池于是永远认为显卡有外部占用。

## 3. 修复

`internal/sysinfo` 的 `parseGPUProcesses` 现在只把 **`used_memory` 能解析为正数** 的条目当作外部计算进程；`N/A` / 0 / 缺字段的 WDDM 图形进程忽略。补了带 `N/A`、`0`、正数和 `No running processes found` 的解析单测。

- 不再需要用户改 `nvidia-smi` 名称、加 `nvsmi-shim` 或替换自制 exe；这些都是临时绕过，建议移除。
- 修复随 0.0.7 发布；Windows WDDM 已通过群内测试。**Linux 尚未实机测试。**

## 4. 给将来 Linux 编译/移植的检查清单

Linux 上通常只有 CUDA 计算进程出现在 `--query-compute-apps`，但不要直接依赖这个假设：

- [ ] 空闲 Linux（有桌面/Wayland/Xorg）时 `external=0`，多卡池可正常调度。
- [ ] 外部 CUDA 进程（独立 Python/自己的 tela 进程等）出现时，对应卡被判为 `external`，不调度。
- [ ] 自有 sidecar（包括模型缓存进程）不会被误判为外部。
- [ ] Linux/MIG：`gpu_uuid` 可能是 MIG UUID 而非物理卡 UUID；当前池按 GPU UUID 匹配，需验证 MIG 环境下能否正确对应。
- [ ] 容器 / 不同 PID namespace / 多用户：`nvidia-smi` 可能看不到其他容器的进程，或返回不同的 PID/名称；不能把“看不到”当成“没有占用”。
- [ ] 确认 Linux 真实计算进程的 `used_memory` 是否始终为正数；若某些驱动/MIG 给 `N/A` 或 0，当前过滤会漏判真实外部占用，需要另行评估 NVML 或其他判定，而不是简单放宽。
- [ ] `nvidia-smi` 缺失、执行失败或 GPU 扫描失败时，现有回退是单卡路径并记录告警；Linux 容器环境要验证这条回退确实生效。
- [ ] 设置 `CUDA_VISIBLE_DEVICES` 时仍按单卡回退，不能把可见卡索引和物理卡索引混用。
- [ ] 真机验证“空闲—外部占用—释放恢复空闲”的状态变化；不能只跑单测。

可选的后续改进：解析时记录被忽略的 WDDM/N/A 条目数量和样例，在 `/api/system/live` 或日志中暴露，便于 Linux 上快速发现“查询返回了图形进程/字段不可用”的差异；当前版本没有做，避免把进程名/PID 暴露给前端。

## 5. 已知边界

- 多卡池在“确实所有卡都被外部占用”时仍会等待，不额外报错；这是调度器现有行为，本次只修误判，不改变真实外部占用的排队语义。
- 仅桌面图形负载不阻止调度，但会与生成共享 GPU 性能；这与 docs/54 的口径一致。
- 现有修复只依据 `used_memory` 数值，无法区分“真实 CUDA 计算但显存字段异常”和“图形进程”；Linux 上必须实测后再决定是否需要平台专属判定。
