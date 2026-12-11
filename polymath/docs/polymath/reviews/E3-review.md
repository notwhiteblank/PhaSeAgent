# E3 Code Review

> 按 §16.0 协议第 5 步执行。本 session 运行环境无子派发通道（无 task 工具），故由实施 session 在本包全量 diff 上按同一标准执行严格自查：对照规格 §9/§10/§11/§14（C4/C5/C12/C13/C18/W2）、仓库与 `packages/polymath` 风格、E2 遗留结论、基线回归证据。阻断级发现须在提交前修复。

## Review Scope

`git diff`（18 个已跟踪文件）+ 未跟踪新增（`docs/superpowers/` 除外，非本包）+ 新增源码/测试 — E3 全部 diff。

## Files Reviewed

| File | Type |
|------|------|
| `packages/polymath/src/faculty/env/activate.ts` | 新增（快照捕获/读写/失效/合并/缓存） |
| `packages/polymath/src/faculty/env/index.ts` | 修改（activate/ensure/notes 填壳、manifes 进 EnvStatus、僵死回收、批次去重、Layer deps + Permission) |
| `packages/polymath/src/faculty/env/provision.ts` / `registry.ts` | 修改（`provisioning_since`） |
| `packages/polymath/src/faculty/env/adapters/*.ts` | 修改（`Adapter.manual` 契约） |
| `packages/polymath/src/tool/faculty-env.ts` | 新增（§10 工具） |
| `packages/polymath/src/tool/{tool,registry,shell}.ts` | 修改（Context.env / 注册 / shellEnv 注入） |
| `packages/polymath/src/session/{prompt,system,tools,compaction}.ts` | 修改（两入口 ensure、env 下发、状态块、handoff 环境列表） |
| `packages/polymath/src/agent/agent.ts` | 修改（权限默认 be asked） |
| `packages/core/src/session/compaction.ts` | 修改（buildPrompt targetEnvironmentNames 模板） |
| 测试：activate/lazy-install/runtime-injection/status-block/tool-faculty-env（新增）、ceremony（追加 2 测） | 新增/修改 |

## Spec 逐条对照（§16.4 内容 1-6）

1. **`env/activate.ts`（§9.3）**：`captureWithHook` 双跑 `env -0` 基线/激活，NUL 解析、diff 入 vars、PATH 段去基线保序；手工构造型（venv/uv/renv）直接写结构不跑 shell；`readSnapshotFile`/`writeSnapshotFile`，缺失/hash 不符/损坏（Schema 解码失败）视同缺失重算（W2）；多 env 合并逐行实现伪码（MUTEX 仅 primary、声明序靠前者胜、`.tools/bin` 段排自身段后、静态最后叠加）；合并进程内缓存键 = faculty+各快照 hash 拼接。✓
2. **`activate`/`ensure`（§9.2）**：实时状态 → 全 installed 且新鲜返回合并变量；declared/stale/failed → `faculty_install` ask（pattern `<faculty>`，metadata 枚举本批 env）→ 批准 `forkIn(scope)` 后台逐 env 串行 provision、本轮降级返回、`provisioned/failed` 事件由 provision 管线发布；拒绝降级 + `install declined` 注记 + 同批不重问（`batchDecisions` 按 session/message 批键）。30 分钟僵死经 `provisioning_since` 重置 `failed`。✓
3. **注入**：`Tool.Context.env?`、`SessionTools.resolve` 透传、`prompt.ts` 两入口接 ensure、`:1387`（现 ~1397）下发 `env`、`shellEnv` = host → ctx.env → 插件。✓
4. **状态块（§9.5）**：`system.ts` `formatEnvironmentBlock`（30 行截断、降级注记、激活方式行），`sys.env` 挂在 system 组装单点（`facultyBlock` 旁）。✓
5. **handoff（§9.6）**：core `buildPrompt` handoff 参数注入环境键列表（无实时状态），polymath 侧由目标 faculty `environments` 键列表透传。✓
6. **`faculty_env`（§10）+ 注册**：`{action,faculty?,env?}`；faculty 缺省取当前 session；status 不 ask、install ask（`faculty_install`）、remove ask（`env_remove`）；ToolRegistry builtin 注册 + ToolRegistry.node deps。✓

## 边界核对

- 未做工具链探测/`.tools` 安装/renv 真实 provision（E4）——仅 `companion_tools_bin` 段在合并算法内预留。✓
- 未做 HTTP/SDK/TUI/import 侦察（E5）。✓
- 未改既有测试使其通过（`ceremony.test.ts` 仅追加两个独立断言，未动既有断言）；未改生成代码；`docs/superpowers/` 未提交。✓

## Findings

### 阻断项

无。自查中发现问题均于提交前修复（见下）。

### 已修复的问题（自我审查迭代）

1. **测试层 `Layer.mock` 经 `Layer.provideMerge` 不生效**：对 `LayerNode.compile` 产物的顶层 provideMerge 未改写内部已解析服务。改用 `LayerNode.compile(group, replacements)` 以 `[[Faculty.node, Layer.mock(...)], [Session.node, Layer.mock(...)]]` 替换，工具路径测试全部转绿。
2. **`ensure` R/E 类型与 Interface 不符**：`permission` 与 services 的 R 泄漏进方法签名、Registry 写失败进 E。改为 `permission`/`facultyEnv` 等在层构造处捕获（R=never），`reapStaleProvisioning` 外包 `Effect.catch` 收敛 E=never，`ensure` R 仅剩 `Scope.Scope`（类型即文档）。
3. **tool 联合 metadata 类型冲突**：`{count} | {removed} | {results} | {}` 与 `Tool.ExecuteResult` 不兼容，给 execute 加显式返回注记 `Effect.Effect<Tool.ExecuteResult>`。
4. **`Provider/error.ts`、`prompt.ts:1526` 等 warning 为既有行**：lint 逐行核对，本包新增 warning 仅 `no-unnecessary-type-assertion`/`consistent-return`/`unbound-method`/`no-unused-vars` 四类 10 条，与仓库同类新代码一致。
5. **并行 pip 拥塞致既有 `provision` 漂移测 5000ms 超时**（非逻辑回归）：本包新增多个 venv 安装测加剧并发。已将本包集成测对真实 venv 安装数收敛到 3 个（runtime-injection 1、lazy-allow 1、tool install 1），移除多余 `{git:true}`，漂移测复原（`test/faculty/env/` 103 pass 复跑通过，全量 5 项失败 ⊆ 基线）。
6. **`faculty_env` status 输出不含 faculty 列**：改为每行带 faculty，测试断言对齐。

### 非阻断/记录在案

1. E2 遗留 `Effect.cached` 并发窗口结论（详见 work-log）：进程内 get→set 同步、跨进程由 C3+僵死回收兜底，不追加互斥。
2. `ensure` 与 `permission.ask` 阻塞语义与既有会话权限一致；headless 无应答时等待属既有行为。
3. `snapshot capture failed`（C18）：shell 捕获失败 → 该 env 注记降级，不阻断其他 env。
4. `provider/error.ts:18 no-useless-constructor` 为既有 warning（非本包新增）。

## 风格一致性检查

- 模块自导出（`export * as Activate from "./activate"`）：✓；Effect `const` 优先、绑定命名、无解构、无 import 别名、避免 try/catch（仅 `parseSnapshot` 的 JSON.parse 容错，W2 必需要求）：✓
- 子进程一律 `ChildProcessSpawner` + `ChildProcess.make`；超时沿用 provision `Effect.timeout`：✓
- 测试 bun:test + testEffect + it.instance，不 mock 全局对象，权限断言走真实 `Permission.Service`（`waitForPending`+`reply`），子进程/fs 全真实：✓
- 新测试命名"先写名字呈现预期行为"、单行为断言：✓
- 未安装新依赖：✓

## 回归与证据

- `test/faculty/env/` + `test/faculty/ceremony.test.ts`：**103 pass / 0 fail**。
- `test/session/ test/tool/ test/permission/`：**830 pass / 7 skip / 1 todo / 1 fail**（失败 ⊆ 基线名单）。
- 全量 `packages/polymath`：**3468 pass / 22 skip / 1 todo / 5 fail**（基线 3444/22/1/5；+24 均来自本包；5 项失败与基线名单逐名一致）。
- `bun typecheck`（polymath、core）：exit 0。
- `bun run lint`（根）：**4960 warnings / 1 error**（基线 4950/1；error 仍为生成代码 `client-error.ts`）。

## 结论

符合规格 E3 内容 1-6 项、验收 1-6 项与基线回归要求；E2 遗留 `Effect.cached` 并发窗口结论已入 work-log（维持现状 + 风险边界）；无阻断问题，可提交。