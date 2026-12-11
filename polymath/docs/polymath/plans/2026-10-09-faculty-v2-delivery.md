# Faculty 与 V2 Session runner 交付说明

日期：2026-10-09。任务分支：`faculty-v2`。基线：`f21f542aee73bdd263787e71350db0a211ad2935`。

本次已实现 Faculty/V2 主链：声明发现和迁移、持久选择、逐轮提示词与能力约束、通用 MCP 工具、三种交接及显式恢复、原生 API/SDK 和 TUI 普通发送/对话。按用户最新的汇报时间要求，复杂外围采用显式兼容或延期清单，不再将全部外围重写作为当前交付前置条件。它不是“旧运行时所有功能均已原生化”的声明。

## 可用于汇报的完成项

| 范围 | 交付行为 | 主要证据 |
| --- | --- | --- |
| 配置 | JSONC/Markdown/远程发现、默认选择、旧配置迁移；共享组件不复制 | Core Faculty/config/discovery 测试 |
| 选择与模型 | 默认/显式/null 三态；安全边界提升；本次显式 > Agent > Faculty > 已存/默认 | Session inbox、policy、runner、真实 provider 请求 |
| 约束 | Skill/MCP 展示、正文、指引及执行硬门控；Session allow 和保存授权不能越权 | Core policy/permission/Skill/MCP 回归 |
| 上下文 | overlay/replace、instructions、workdir、共享环境、并发隔离 | Context Epoch、真实文件/环境与并发用例 |
| 交接 | carry/summarize/isolate，持久摘要、原子笔记、幂等完成、失败/中断后的显式恢复 | handoff/replay/HTTP runner 测试 |
| 会话 API | 创建/输入/历史/撤销/标题/删除/wait/resume；删除不依赖工作目录存在 | Core 数据库与原生 HTTP/生成 SDK 集成 |
| TUI 主链 | 原生 SSE、历史分页、实时展示、权限/问题回复、Faculty 选择/清除、只读重连 | TUI 全量回归、实际编辑器/可见终端回复、生产 HTTP/provider/tool 往返 |
| 原生 CLI | api 操作解析、正确 HTTP 失败退出码、复用已运行服务、组合服务器 OpenAPI 兼容 | 真实 CLI 子进程 provider/tool/Faculty 往返 |

## 兼容补丁与明确限制

| 入口 | 当前处理 | 后续替换 |
| --- | --- | --- |
| 常规斜杠命令 | 展开 `$ARGUMENTS`/位置参数后提交原生 durable prompt，携带 Faculty 与模型来源 | 原生 server-side command admission；内联 shell 展开暂不支持 |
| 子任务命令 | 明确提示在当前会话执行，使用配置的 agent | 原生子会话及任务编排 |
| shell 模式 | 原始命令作为 V2 请求，经模型的 bash 工具与当前权限执行；界面明确提示 | 独立的原生手动 shell operation；当前不保证直接 shell 的无模型执行语义 |
| 分叉 | 从 canonical 历史生成新会话检查点，入队但不自动执行；选择处不包含被选输入 | 原生 fork 的完整事件/附件身份、parent 关系、历史配置边界恢复；当前不是原执行结构的复制 |
| 旧插件通知 | 将原生 permission/question/step 等转换为旧插件 envelope；完成通知依据 owner 空闲而非某一个 provider turn 结束 | 版本化 canonical plugin event API；其他旧消息事件未宣称全部适配 |
| MCP 登录/退出 | 复用现有 MCP CLI/OAuth 与共享凭据；更新/退出清除 native endpoint copies | 原生 MCP 生命周期管理、状态查询与前端鉴权。登录、重新鉴权或退出后重启服务，使既有缓存连接失效；旧连接开关不代表 native pool 开关 |
| 手动压缩 | 提示当前使用 V2 自动压缩；不调用旧摘要循环 | 原生 manual compact admission/execution |
| 分享 | 提示使用 transcript 导出，不发布旧格式的空历史 | 原生分享存储与访问协议 |
| workspace、diff、todo 等外围 | 原有兼容模块保留；native 生命周期/差异展示及重启 hydration 尚未逐项完成迁移 | 各模块独立原生化与回归 |
| 旧 `polymath run`/mini | 仍属于旧 CLI，不作为原生 V2 执行入口验收 | 全部旧 CLI 交互模式迁移；当前原生 CLI 使用新包的 `api`/默认 TUI |

兼容适配不调用旧 `SessionPrompt.loop` 完成 V2 普通发送、命令或 shell。硬白名单仍由服务端执行叶子强制检查，客户端适配不能放开它。

## 演示入口

源码环境的原生 TUI：`bun run packages/cli/src/index.ts`。Faculty 配置放入目标项目的 `polymath.jsonc`，在 TUI 选择后发送普通任务或使用 `faculty_switch` 工具；交接失败使用 `/resume`。

原生 CLI 可通过同一服务调用：

```sh
bun run packages/cli/src/index.ts api v2.session.create --data '{"location":{"directory":"/absolute/project"},"faculty":"research"}'
bun run packages/cli/src/index.ts api v2.session.prompt --param sessionID=ses_example --data '{"prompt":{"text":"检查输入并给出证据"},"resume":false}'
bun run packages/cli/src/index.ts api v2.session.resume --param sessionID=ses_example
```

替换目录、已配置的 Faculty 名和 create 返回的真实 Session ID。`resume:false` 是 admit-only；显式 resume 才执行。API 输出错误时进程退出非零。

## Git、文档与验证

逐阶段 conventional commits、测试命令/统计、中间失败与修正均见 [实施记录](../work-log/2026-10-08-faculty-v2.md)。架构契约见 [V2 Session spec](../../../specs/v2/session.md)，原始范围与用户最新调整见 [实施计划](./2026-10-08-faculty-v2-plan.md)。

开始时已有 13 个用户修改文件。代码与 Faculty 草稿保持原样；开发指南和参考手册仅精确暂存本任务追加的 V2 说明，没有把用户原有文档草稿混入提交。未 push、未创建 PR。

本交付包含临时兼容和明确延期项。不能在汇报中写成“所有旧功能原生迁移完成”。验证结果及最终提交索引随实施记录更新。

## 验收追溯

| 要求 | 代码与测试入口（仓库相对路径） | 里程碑提交 |
| --- | --- | --- |
| 声明发现、迁移、默认与三态 | `packages/core/src/config/faculty.ts`、`src/faculty.ts`；`test/faculty.test.ts`、`test/session-faculty.test.ts`、`test/config/config.test.ts` | `67ebabe`、`0fd14c4` |
| 模型、上下文、硬白名单、workdir、共享环境与隔离 | Core `src/session/policy.ts`、`src/faculty/context.ts`、`src/environment.ts`；`test/session-policy.test.ts`、`test/faculty-runner.test.ts`、`test/tool-skill.test.ts`、`test/permission.test.ts` | `7de08e7` |
| MCP 命名、工具、生命周期与约束 | Core `src/mcp.ts`；`test/mcp.test.ts`、`test/session-runner-tool-registry.test.ts` | `8f84f34` |
| 三种交接、失败/中断恢复、输入边界与重放 | Core `src/session/handoff.ts`、`src/session/runner/index.ts`；`test/session-handoff.test.ts`、`test/faculty-handoff-runner.test.ts`、`test/session-projector.test.ts`、`test/tool-faculty.test.ts` | `3fd21b8`、`aeb40de`、`1a46c1c` |
| 原生数据/API、上下文查询、并发恢复 | Server/Protocol native Session endpoints；Core `test/session-run-coordinator.test.ts`；Polymath `test/server/httpapi-native-execution.test.ts`、`test/server/httpapi-public-openapi.test.ts` | `e95db3b`、`a6c35d6`、`0439f2b`、`cd57b4b` |
| TUI 发送、历史、事件、权限/问题、重连与标题/删除 | TUI `src/context/data.tsx`、`src/context/native-sync.tsx`、`src/component/prompt/index.tsx`；`test/cli/tui/native-hydration.test.tsx`、`test/app-lifecycle.test.tsx` | `08f1c97`、`c4fdc82`、`100782e`、`f7e05bb`、`de2316b` |
| 兼容入口与真实 TUI/CLI 验收 | TUI `src/util/native-compat.ts`、`src/util/native-session.ts` 及对应 util tests；CLI `src/commands/handlers/api.ts`；Polymath `test/server/httpapi-native-execution.test.ts`、`test/mcp/auth.test.ts` | `3bc4a5c` |

表中 `src/`、`test/` 简写均相对于该行标明的包。每个里程碑的完整验证命令、结果和中间问题均在实施记录，不以此表替代证据。

最终验证：TUI **239 pass、1 个既有 skip、0 fail**；原生 API/OpenAPI/MCP auth **31 pass、0 fail**，包含真实 TUI 和 CLI 往返；受影响包类型检查通过。Core 最后全量有一次既有 npm 缓存超时，单独复核 4 pass；如实记录，未通过改超时或跳过来掩盖。没有以真人交互或外部真实模型服务验证代替可控 provider 测试的声明。

最终实现提交为 `3bc4a5c`；之后的文档封存提交补齐本索引。分支 `faculty-v2` 从上述基线起保留独立里程碑提交，工作区只剩开始时的 13 个用户修改文件。
