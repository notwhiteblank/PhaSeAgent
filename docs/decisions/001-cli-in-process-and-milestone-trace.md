# ADR 001：纯 CLI 进程内本地直连架构与里程碑事件流留痕

> **状态**：`现行有效`  
> **关联规范**：[PhaSeAgent-重构与环境设计规范.md](../PhaSeAgent-重构与环境设计规范.md)

## 1. 背景与问题

在连续并发开展五项代表性相分离实证实验（`cases/01`～`05`）期间，偶发出现两类前端失联故障：
1. TUI 右上角弹出 Socket 连接错误（`Unable to connect` / `socket connection was closed unexpectedly`）；
2. TUI 审批或追问按钮无法交互，持续一小段时间后前端自动关闭退出。

经代码与五项实验 `.phaseagent/traces/` 留痕复盘，定位到底层三项耦合缺陷：
- **全局单点后台守护进程互杀与端口漂移**：原 CLI 默认连接 `~/.local/state/polymath/server.json` 注册的单一后台进程；一旦任意嵌套仓库发生提交导致 `POLYMATH_BUILD_ID` 变化，新启动的命令会终止旧后台并可能顺延绑定新端口，而旧 TUI 固定持有初始端口导致永久失联。
- **GB 级流式碎片落盘与全量快照同步序列化阻塞**：单场实验流式吐字产生 50 万～275 万行 `*.delta` 碎片（单文件达 1.26 GB），且每次工具调用都在单线程事件循环中对 20～30 MB 全量 `snapshot.json` 执行同步 `JSON.stringify` 重写，5 场实验共享单进程时造成秒级阻塞。
- **前端运行期重刷异常直接触发 `exit()`**：`NativeSyncProvider.bootstrap` 将运行期重刷异常视同启动致命错误调用 `exit(error)`，且后台以 `stdio: "ignore"` 运行无崩溃日志落盘。

## 2. 架构决策

当前阶段聚焦本地科研 CLI 实证稳定性与交付效率，做出以下四项底层调整：

1. **废除后台守护进程与本地网络 Socket，锁定纯 CLI 进程内直连（In-Process Embedded）**
   - 移除 `polymath/packages/cli` 中的 `daemon.ts`、`serve` 与 `service/*` 守护进程层及 `phaseagent restart`。
   - `phaseagent`（TUI 与 `run`）统一在当前进程内挂载 `createEmbeddedRoutes()` + `HttpRouter.toWebHandler`，通过进程内存直接处理请求与事件流，零端口占用、零跨进程重连。
2. **项目级数据库与运行日志物理隔离**
   - 各项目默认将 SQLite 会话库与运行日志分别落盘至 `<项目根>/.phaseagent/state/polymath.db` 与 `<项目根>/.phaseagent/logs/runtime.log`（`--scratch` 分配独立临时状态目录，自动写入 `.gitignore`）。
   - 多终端并行开展多个课题时，进程、内存与磁盘数据库完全独立。
3. **里程碑语义事件流留痕 + 未闭合中断残余兜底**
   - `events.jsonl` 不再落盘仅供实时打字机渲染的 `*.delta` 单字碎片，完整保留 `prompt.admitted`、`reasoning.ended`、`text.ended`、`tool.called/success/failed`、`step.*`、`handoff.*`、`permission.*` 等全部语义事件（体积缩减 50～100 倍，信息零丢失）。
   - 内存保留当前未闭合流的轻量拼接缓冲；若步骤报错中断（`step.failed`）或进程退出，自动将残余半句话刷入 `*.partial` 事件。
   - 运行期常规工具边界仅轻量刷新 `run.json` 与增量 `events.jsonl`，终态或异常边界再生成紧凑 `snapshot.json`；`phaseagent trace` 直接从语义事件流实时归约完整对话链、各子会话真实 Faculty 归属与 `runtime.log` 后端错误告警。
4. **前端异常降级提示替代进程退出**
   - 运行期状态重刷异常改为右上角 Toast 告警，不再调用 `exit()` 销毁界面；权限与追问交互按钮增加 15 秒超时保护、失败提示与状态解锁复位。

## 3. 影响与权衡

- **收益**：从物理上消除 Socket 断连、后台互杀与跨课题串流；多课题真正多核并行；留痕归档从 GB 级降至 MB 级且完整保留科学观点偏移追溯与后端报错堆栈。
- **边界**：当前锁定本地 CLI 单机使用；未来若扩展远程 Web 多端协同，可在独立服务端入口演进，不影响本地 CLI 直连主路径。
