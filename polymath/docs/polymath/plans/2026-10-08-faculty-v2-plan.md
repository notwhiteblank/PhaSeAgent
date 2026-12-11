# Faculty 与 V2 Session runner 兼容计划

日期：2026-10-08。任务分支：`faculty-v2`。

## 目标与范围

在原生 V2 runner 完整支持 Faculty：JSONC/Markdown/远程发现、默认和显式选择、提示词与 instructions、模型、Skill/MCP、权限、工作目录、共享环境、切换交接，以及必要 API/SDK/CLI/TUI 入口。完成实现、测试、代码审查和文档，不能以 TODO 或未验证能力代替验收。

## 已确认行为

- Faculty 是声明式约束；Skill、MCP 和环境为共享组件，不创建 Faculty 私有业务管线。
- `skills` / `mcp` 是硬白名单。会话权限和已记住授权均不能放开名单外能力。省略表示不限制，空集合表示禁用全部；能力展示、正文加载、指引和执行保持一致。
- 模型优先级：本次显式指定 > Agent > Faculty > 已存会话模型/默认模型。历史保存值不等于本次显式指定。
- `workdir` 不移动 Session Location，不改变项目配置来源。
- Faculty 随 durable inbox 入队，在输入提升的安全边界生效；`queue` 不得提前影响当前执行。精确重试包含 Faculty 选择。
- 运行、模型、工具、权限与文件系统保持 Location 作用域；执行协调保持进程全局且仅接收 Session ID。不得调用旧 `SessionPrompt.loop`。
- 一轮 provider 请求只有一次显式 `llm.stream`；工具先持久记录再执行，继续前重新读取投影历史。

## 里程碑

1. **配置与持久化**：当前 Schema、配置迁移与发现、Session 选择/清除及事件投影。验证旧配置不丢失、重放及重启状态。
2. **每轮生效**：统一有效选择、模型优先级、提示词、instructions、Skill 硬门控、工作目录与环境引用。验证上下文更新及并发隔离。
3. **通用 MCP**：连接、标准工具注册、服务器身份、指引、白名单、生命周期和执行授权。验证本地/远程服务器及并发 Faculty 隔离。
4. **切换交接**：`faculty_switch` / `faculty_env`，carry/summarize/isolate，交接笔记、失败/中断恢复、幂等完成与继续。
5. **入口与回归**：V2 Protocol/Server/Client/SDK 与 CLI/TUI 必要入口、生成代码、完整回归与最终审查。

### 原生交接的实施与验证

- `faculty_switch` 只提交 durable steer intent；执行叶子检查权限，当前 drain 在工具结算后继续。普通 prompt、排队 prompt 和切换工具共用安全边界，不另建内存工具循环。
- 将“当前选中 Faculty”与“最后完成交接的 Faculty”分开持久化。每个 Session 仅保留一个进行中的交接；历史通过 durable events 追溯，不能用选择字段推断完成。
- 边界捕获输入 ID 和旧历史的 sequence，再持久化 Started；恢复时只提升该批尚未提升的输入。交接期间新到的 steer/queue 保留在 inbox，完成后按已有语义处理，不并入正在生成的摘要。
- `carry` 不调用摘要模型。只有旧 Faculty 不为空且自上次完成后产生了 assistant message，进入不同目标时才执行摘要仪式；首次选择、相同选择和清除到 bare 不制造摘要。
- `summarize` 保留标准尾部，`isolate` 尾部为空；复用通用 compaction 序列化及交接模板，包含目标 description/context_needs/环境清单，避免 Faculty 私有执行逻辑。
- 摘要使用旧上下文的模型，作为独立、显式、无工具的 provider 请求；不借旧 runner 或 SDK 内存循环。主 provider turn 仍各有一次 `llm.stream`。
- 成功摘要先写 Prepared durable event，再写确定性路径的交接笔记，最后通过 Completed 原子投影 compaction 和完成状态。笔记写入失败或在写入前后中断，可以复用 Prepared 内容，不重复摘要。
- 交接 compaction 记录旧历史截止 sequence，保留该边界之后已提升的输入；不能按 compaction 完成时间截断而吞掉新输入。Context Epoch 在完成后按已有 compaction 替换逻辑刷新。
- 摘要失败或中断保留进行中状态。跨进程/失败后的 provider 重试只由显式 resume 触发，advisory wake 不重试已开始的摘要；Prepared 恢复不需要再调用 provider。完成事件幂等，完成后继续主任务。
- 原生 runner 已接入以上设计；真实 HTTP provider、失败、Prepared 前后中断、完成后中断、笔记失败复用、输入到达，以及持久状态的重放/重开数据库验证见工作日志。必要用户入口仍单独验收。

- Context Epoch 记录所属 Faculty。进入不同 Faculty 前必须成功观察新上下文并建立新 baseline；同一 Faculty 的临时不可用仍保留已观察内容，避免将旧 Faculty instructions/能力指引带入新 Faculty。
- 提交历史撤销会清理 pending handoff 和 Context Epoch，并依据保留 transcript 边界重放 Faculty 选择/完成状态；此前的撤销同样纳入重建，避免恢复已删除输入。

### TUI 范围确认（2026-10-09）

用户明确要求本次将 TUI 的发送与对话完整迁到原生 V2，而非只补 Faculty 数据接口。验收包括原生会话创建/发送/历史与事件、权限与问题交互、Faculty 查询/选择/清除/切换状态及恢复。现有 TUI 有 V2 DataProvider，但发送和大部分对话页面仍依赖 V1 Session；必须完成真实 native API 链路，不能以保留旧执行路径或仅增加查询方法代替迁移。CLI 同样使用原生服务完成 provider/tool/切换往返。

## 验收矩阵

| 项目                                                      | 必需证据                                            |
| --------------------------------------------------------- | --------------------------------------------------- |
| JSONC、Markdown、远程、默认、禁用、来源优先级、旧配置迁移 | 实现测试，真实临时文件/本地 HTTP 服务               |
| Session 默认/显式/清除 Faculty，事件重放和重启            | 数据库与事件投影集成测试                            |
| 模型优先级、overlay/replace、instructions 移除与不可用    | runner 请求及 Context Epoch 测试                    |
| Skill/MCP 展示、正文、指引、执行硬门控                    | session allow/记住授权/直接调用绕过测试             |
| workdir、scratch、共享环境及并发隔离                      | 实际文件/进程/环境清单验证                          |
| 三种交接、重复切换、权限拒绝、摘要失败/中断/恢复          | V2 runner 集成测试与交接文件                        |
| 交接期间输入、steer/queue、精确重试                       | durable inbox / runner 集成测试                     |
| 必要用户入口完成 provider/tool 往返与切换                 | 本地可控 provider、工具和入口集成验证               |
| 公开契约与生成代码                                        | Client generate、受影响包 typecheck、SDK 必要再生成 |
| 最终审查                                                  | 需求逐条映射到代码、测试、提交与文档                |

测试和 `bun typecheck` 从包目录运行。改变公开 Protocol/Server HttpApi 后在 `packages/client` 执行 `bun run generate`；禁止直接编辑生成目录。需要更新旧 SDK 时执行 `./packages/sdk/js/script/build.ts`。

## Git 与文档追溯

基线 HEAD：`f21f542aee73bdd263787e71350db0a211ad2935`，原分支 `faculty-env-redesign`。开始时有 13 个已修改文件，完整清单与阶段证据见工作日志。原始工作区/index diff 已备份至 `/tmp/faculty-v2-baseline/`，不纳入 Git。

保留用户已有修改，只暂存本任务的文件或精确补丁；每个里程碑使用 conventional commit 本地提交，不改写已有历史。工作日志持续记录命令、结果、决定、提交和剩余事项。涉及既有脏文件时，以开始时 diff 为边界核对提交内容。

重大语义变化或扩大范围的问题向用户说明并等待相关决定，同时推进独立工作。缺失外部条件如实记录；未完成验收不标记目标完成。

### 完整 TUI 迁移的后续执行边界

- 对话页面从 canonical SessionMessage/原生事件构建展示数据。可以用纯展示投影复用现有组件；生产 history、创建、发送与执行不得再调用旧 Session 路由。
- 补齐列表/历史分页、订阅重连后的恢复和 HTTP hydration 与 live delta 的竞争处理；Faculty、模型、权限和 question 在恢复过程中不能被旧快照覆盖。
- permission/question 的读取与回复都使用原生 Session-owned API；auto mode 仍须经过服务端硬门控。
- 迁移命令、shell、撤销、恢复及对话操作时检查原生 API 的实际可用性。原生 wait 与显式 resume 已补齐并通过真实 Catalog/API/provider 验证；Core 的 shell/compact 仍返回 OperationUnavailable，须继续实现，不能调用旧循环或仅给不可用操作换 URL。
- 最后从真实 Catalog、HTTP Server、原生 CLI 与实际 TUI 入口验证 provider/tool/Faculty 往返；数据 fixture 和普通 wire 测试只作为阶段验证。

### TUI 下一阶段验收边界

生产 App 的 NativeSync 已接通历史分页、展示投影、权限/问题回复、原生列表、撤销以及重连只读刷新；实际 App 已注册原生 `/resume`，交接失败提示使用该显式恢复入口。真实 Catalog、SDK、API 和可控 HTTP provider 已验证 Faculty 模型来源、失败交接恢复与 `faculty_switch` 往返；并发清理时的 resume 丢失已修复。原生重命名使用标题专属持久事件，实际 App 对话框已验证请求和显示更新，不以旧完整 Session 快照覆盖并发选择。下一阶段继续补齐原生命令与 shell 发送、compact、delete/fork/辅助会话数据，并迁移通知/plugin 事件入口和 MCP 鉴权用户入口。最后以实际 CLI/TUI provider 往返验收完整链路；当前 API 和 App 命令测试不替代这些未完成项。

### 汇报交付调整（2026-10-09）

用户最新指示优先尽快完成可汇报交付，复杂部分允许兼容补丁并记录后续迁移。此前“外围入口全部原生化后才能交付”的边界由此调整：保留 Faculty/V2 主链、安全约束及测试证据；用明确的兼容清单追踪外围适配和限制，不把后续原生化计为本次已实现。原生 delete 已覆盖真实 provider 中断、子会话、后台任务、日志清除及 Location 丢失，客户端与实际 TUI 删除入口也已接入。

### 本次交付验收结果（2026-10-09）

已完成实际 TUI 编辑器及终端展示、实际 native CLI 子进程到生产 Catalog/HTTP/provider/tool/Faculty handoff 的完整往返。常规命令、shell、检查点分叉和插件通知采用明确的兼容实现；manual compact/分享等未原生化入口提示当前替代方式。硬白名单、模型优先级、原生 runner、durable admission 与三种交接保持既定语义。按用户最新交付边界完成本次验收，后续原生化清单和代码/测试/提交映射见 [交付说明](./2026-10-09-faculty-v2-delivery.md)，详细测试结果见实施记录。
